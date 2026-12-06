
# K3i-Watchdog

**Linux-System-Watchdog mit Anomalie-Erkennung, beweissicherer Quarantäne und zustandsbasierter Selbstheilung**

Version **0.1.0** · Rust (Edition 2021) · Pop!_OS / Linux

---

## Überblick

K3i-Watchdog ist ein in Rust entwickelter System-Watchdog, der verdächtige Dateien und Prozesse erkennt, diese beweissicher isoliert und den Rechner in einen kontrollierten Wiederherstellungszyklus überführt.  

Das System arbeitet nach dem Prinzip **„Der Mensch entscheidet“**: Es löscht nichts eigenmächtig, versiegelt alle Funde und eskaliert nach maximal zwei Bereinigungsläufen in einen Recovery-Modus.

## Kernprinzipien

- **Keine eigenmächtige Löschung** – Verdächtige Dateien werden isoliert und mit Bericht versehen.
- **Maximal zwei Bereinigungsläufe** – Danach erfolgt der Übergang in den Recovery-Modus.
- **Crash-sichere Zustandsmaschine** – Atomare Writes, klare Phasen, übersteht Stromausfälle.
- **Beweissicherung** – Quarantäne + Metadaten + Klartext-Einzelberichte + versiegelte Logs.
- **Mensch im Loop** – 15-Sekunden-Override-Fenster mit PIN vor jedem Eingriff.

## Architektur

| Modul            | Aufgabe |
|------------------|---------|
| `main.rs`        | Einstieg, Boot-Phasen-Auswertung, Override-Fenster, Scan-Orchestrierung |
| `detectors.rs`   | Heuristische Erkennung (Entropie, Signaturen, Fileless-Prozesse, C2-Beaconing, Port-Fanout) |
| `ipc.rs`         | Isolierter Worker-Pool über Unix Domain Sockets (partial-read-sicher) |
| `state.rs`       | Crash-sichere Zustandsmaschine |
| `storage.rs`     | Quarantäne, Metadaten, Log-Versiegelung |
| `sys_adapter.rs` | Watchdog-Device, Netzwerk-/USB-Isolation, Paketmanager, Recovery-Trigger |

## Zustandsmaschine (vereinfacht)

```
Monitoring
    ↓ Anomalie
Override-Fenster (15s)
    ↓ kein korrekter PIN
Isolation → ScanAndClean → PreRebootSeal → Reboot
    ↓
PostRebootVerify
    ├─ sauber → AutoHealing → Monitoring
    ├─ noch Befunde (Lauf 1) → erneuter Bereinigungslauf
    └─ immer noch Befunde (Lauf ≥ 2) → RecoveryEscalation
```

## Bekannte Einschränkungen (v0.1.0)

- **USB-Isolation**: `lock_external_usb()` kann in manchen Fällen auch Eingabegeräte (Tastatur/Maus) mit sperren. Der Kernel läuft weiter, der Rechner wirkt jedoch eingefroren.
- **Doppelte Dateiprüfung**: In `run_scan_cycle` existiert aktuell ein sequenzieller Vor-Scan und danach der Worker-Pool. Funktional korrekt, erzeugt aber teilweise doppelte Log-Einträge.
- **Automatische Paket-Reparatur** ist bewusst deaktiviert. Betroffene Pakete werden nur geloggt.

Diese Punkte sind für den aktuellen Stand akzeptiert und dokumentiert.

## Build & Start

```bash
cargo build --release
sudo ./target/release/k3i-watchdog
```

Wichtige Umgebungsvariablen:

| Variable              | Bedeutung                          | Default     |
|-----------------------|------------------------------------|-------------|
| `K3I_SCAN_ROOT`       | Zu scannendes Verzeichnis          | `/home`     |
| `K3I_ADMIN_PIN_HASH`  | SHA-256 des Override-PINs          | (Fallback)  |
| `K3I_RECOVERY_ID`     | Boot-Eintrag für One-Shot-Recovery | `0001`      |
| `K3I_BOOT_TARGET`     | Optional: `multi-user` / `graphical` | —        |

## Status

- [x] Grundlegender Ablauf (Isolation → Scan → Reboot → Verify)
- [x] Crash-sichere Zustandsmaschine
- [x] Partial-read-sicherer IPC
- [x] Anomalie-Erkennung (Entropie, Signaturen, Fileless, Beaconing)
- [x] Beweissichere Quarantäne + Einzelberichte
- [ ] USB-Isolation weiter entschärfen
- [ ] Vor-Scan entfernen oder optimieren
- [ ] Weitere Detektor-Härtung

---

**Entwickelt im Rahmen des K3I-Core Projekts**  
Human Core: Wieland Hoffmann · Machine Core: Gemini + Grok (xAI)
```
===== FILE: Cargo.toml =====
[package]
name = "k3i-watchdog"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
sha2 = "0.10"
uuid = { version = "1.10", features = ["v4"] }
libc = "0.2"

===== FILE: simulate_beacon.py =====
import argparse
import random
import socket
import time

def main():
    p = argparse.ArgumentParser(description="Simuliert periodisches C2-Beaconing für k3i-watchdog Tests")
    p.add_argument("--host", default="192.168.1.1", help="Ziel-IP (keine Loopback/Multicast/Link-Local, da diese ignoriert werden)")
    p.add_argument("--port", type=int, default=4444, help="Ziel-Port")
    p.add_argument("--interval", type=float, default=1.2, help="Basis-Intervall in Sekunden (1.0..300.0)")
    p.add_argument("--jitter", type=float, default=0.02, help="Max. Jitter in Sekunden (niedrig halten für cv < 0.12)")
    p.add_argument("--count", type=int, default=10, help="Anzahl der Beacons (>= 8 für Auslösung)")
    args = p.parse_args()

    payload = b"K3I_BEACON_PING\n"
    for i in range(1, args.count + 1):
        with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
            s.settimeout(0.5)
            try:
                s.sendto(payload, (args.host, args.port))
            except OSError:
                pass
        print(f"Beacon {i}/{args.count} -> {args.host}:{args.port}")
        if i < args.count:
            sleep_for = max(0.25, args.interval + random.uniform(-args.jitter, args.jitter))
            time.sleep(sleep_for)

if __name__ == "__main__":
    main()

===== FILE: src/detectors.rs =====
use std::collections::{HashMap, HashSet, VecDeque};
use std::fs;
use std::net::IpAddr;
use std::time::Instant;

const GROB_PORTS: &[(u16, &str)] = &[
    (21, "FTP_BRUTE_SCAN"), (23, "TELNET_BRUTE_SCAN"), (25, "SMTP_SPAM_SCAN"),
    (69, "TFTP_BOOT_SCAN"), (110, "POP3_BRUTE_SCAN"), (135, "MSRPC_LATERAL_SCAN"),
    (137, "NETBIOS_NS_SCAN"), (138, "NETBIOS_DGM_SCAN"), (139, "SMB_LATERAL_SCAN"),
    (143, "IMAP_BRUTE_SCAN"), (161, "SNMP_SCAN"), (162, "SNMP_TRAP_SCAN"),
    (389, "LDAP_SCAN"), (445, "SMB_RANSOM_LATERAL"), (465, "SMTPS_SPAM_SCAN"),
    (512, "REXEC_SCAN"), (513, "RLOGIN_SCAN"), (514, "RSH_SCAN"),
    (587, "SMTP_SUBMISSION_SCAN"), (636, "LDAPS_SCAN"), (993, "IMAPS_BRUTE_SCAN"),
    (995, "POP3S_BRUTE_SCAN"), (1080, "SOCKS_PROXY_SCAN"), (1433, "MSSQL_BRUTE_SCAN"),
    (1434, "MSSQL_BROWSER_SCAN"), (1521, "ORACLE_BRUTE_SCAN"), (1723, "PPTP_SCAN"),
    (1900, "UPNP_SSDP_SCAN"), (2049, "NFS_SCAN"), (2323, "TELNET_ALT_SCAN"),
    (2375, "DOCKER_API_UNAUTH"), (2376, "DOCKER_TLS_SCAN"), (3128, "SQUID_PROXY_SCAN"),
    (3306, "MYSQL_BRUTE_SCAN"), (3389, "RDP_BRUTE_RANSOM_SCAN"), (4444, "METASPLOIT_SHELL_PORT"),
    (4899, "RADMIN_SCAN"), (5000, "UPNP_SCAN"), (5432, "POSTGRES_BRUTE_SCAN"),
    (5555, "ADB_EXPLOIT_PORT"), (5800, "VNC_HTTP_SCAN"), (5900, "VNC_SCAN"),
    (5985, "WINRM_HTTP_LATERAL"), (5986, "WINRM_HTTPS_LATERAL"), (6000, "X11_SCAN"),
    (6379, "REDIS_UNAUTH_SCAN"), (6443, "KUBE_API_SCAN"), (6667, "IRC_C2_PORT"),
    (6697, "IRC_TLS_C2_PORT"), (7080, "EMOTET_LOADER_C2_PORT"), (8000, "HTTP_ALT_C2_PORT"),
    (8443, "ALT_HTTPS_C2_PORT"), (8888, "HTTP_ALT_LOADER_PORT"), (9000, "SONAR_ELASTIC_SCAN"),
    (9200, "ELASTICSEARCH_UNAUTH"), (11211, "MEMCACHED_UNAUTH"), (27017, "MONGODB_UNAUTH_SCAN"),
    (27018, "MONGODB_ALT_SCAN"),
];

const GROB_SIGNATUREN: &[(&[u8], &str)] = &[
    (b"mz\x90\x00", "PE_EXE_IN_STREAM"),
    (b"this program cannot be run in dos mode", "WIN_PE_HEADER_LEAK"),
    (b"powershell -", "POWERSHELL_INVOKE"),
    (b"-encodedcommand", "POWERSHELL_ENCODED_CMD"),
    (b"-enc ", "POWERSHELL_ENC_SHORT"),
    (b"vssadmin", "SHADOW_COPY_DELETE_RANSOM"),
    (b"wbadmin", "BACKUP_DELETE_RANSOM"),
    (b"bcdedit", "BOOT_RECOVERY_DISABLE_RANSOM"),
    (b"mimikatz", "CRED_DUMP_TOOL"),
    (b"meterpreter", "METERPRETER_PAYLOAD"),
    (b"cobaltstrike", "COBALT_STRIKE_HINT"),
    (b"empire", "EMPIRE_C2_HINT"),
    (b"bloodhound", "BLOODHOUND_HINT"),
    (b"sharphound", "SHARPHOUND_HINT"),
    (b"/bin/sh -i", "REVERSE_SHELL_SH"),
    (b"/bin/bash -i", "REVERSE_SHELL_BASH"),
    (b"xmrig", "CRYPTO_MINER_HINT"),
    (b"stratum+tcp", "MINING_POOL_STRATUM"),
    (b"rclone", "RCLONE_EXFIL_HINT"),
    (b"certutil", "CERTUTIL_DROPPER"),
    (b"bitsadmin", "BITSADMIN_DROPPER"),
    (b"regsvr32", "REGSVR32_DROPPER"),
    (b"mshta", "MSHTA_DROPPER"),
    (b"wmic", "WMIC_LATERAL"),
    (b"net user", "NET_USER_ADD_HINT"),
    (b"net localgroup", "NET_GROUP_ADD_HINT"),
    (b"schtasks", "SCHTASKS_PERSIST"),
    (b"nltest", "NLTEST_RECON"),
    (b"invoke-mimikatz", "INVOKE_MIMIKATZ"),
    (b"iex(", "POWERSHELL_IEX"),
    (b"downloadstring", "POWERSHELL_DOWNLOADSTRING"),
    (b"frombase64string", "POWERSHELL_BASE64"),
    (b"impacket", "IMPACKET_TOOL"),
    (b"crackmapexec", "CRACKMAPEXEC_HINT"),
    (b"psexec", "PSEXEC_LATERAL"),
    (b"wmiexec", "WMIEXEC_LATERAL"),
    (b"smbexec", "SMBEXEC_LATERAL"),
    (b"atexec", "ATEXEC_LATERAL"),
    (b"secretsdump", "SECRETSDUMP_HINT"),
    (b"lsass", "LSASS_DUMP_HINT"),
    (b"procdump", "PROCDUMP_HINT"),
    (b"tasklist", "TASKLIST_RECON"),
    (b"ipconfig", "IPCONFIG_RECON"),
    (b"systeminfo", "SYSTEMINFO_RECON"),
    (b"netstat", "NETSTAT_RECON"),
    (b"arp -a", "ARP_RECON"),
    (b"route print", "ROUTE_RECON"),
];

const SHELL_MARKERS: &[&[u8]] = &[
    b"/bin/sh", b"/bin/bash", b"cmd.exe", b"powershell", b"memfd_create",
];
const TLS_SAFE_PORTS: &[u16] = &[443, 8443, 993, 995, 465, 22, 51820];

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ThreatVerdict { Normal, Alert, Critical }

#[derive(Debug, Clone)]
pub struct DetectionFinding { pub tag: String, pub score: f64 }

#[derive(Debug, Clone)]
pub struct DetectionReport {
    pub total_score: f64,
    pub verdict: ThreatVerdict,
    pub findings: Vec<DetectionFinding>,
}

#[derive(Debug, Clone)]
pub struct PacketSample<'a> {
    pub src_ip: &'a str, pub dst_ip: &'a str, pub dst_port: u16,
    pub proto: u8, pub ttl: u8, pub frag_off: u16,
    pub mf_flag: bool, pub tcp_flags: u8, pub payload: &'a [u8],
}

pub struct AnomalyDetector {
    pub alert_score: f64, pub critical_score: f64, pub fanout_threshold: usize,
    pub entropy_max_bytes: usize, pub cooldown_secs: f64,
    peer_ttl: HashMap<String, (u8, Instant)>,
    fanout_ports: HashMap<String, (HashSet<u16>, Instant, bool)>,
    beacon_flows: HashMap<(String, u16, u8), (VecDeque<f64>, Option<f64>)>,
    last_alert_ts: HashMap<String, f64>,
}

impl Default for AnomalyDetector {
    fn default() -> Self { Self::new(45.0, 85.0, 35, 1024, 15.0) }
}
impl AnomalyDetector {
    pub fn new(alert_score: f64, critical_score: f64, fanout_threshold: usize, entropy_max_bytes: usize, cooldown_secs: f64) -> Self {
        Self { alert_score, critical_score, fanout_threshold, entropy_max_bytes, cooldown_secs, peer_ttl: HashMap::new(), fanout_ports: HashMap::new(), beacon_flows: HashMap::new(), last_alert_ts: HashMap::new() }
    }
    fn now_secs(&self) -> f64 { std::time::SystemTime::now().duration_since(std::time::UNIX_EPOCH).map(|d| d.as_secs_f64()).unwrap_or(0.0) }
    pub fn shannon_entropy(&self, data: &[u8]) -> f64 {
        if data.is_empty() { return 0.0; }
        let slice = &data[..data.len().min(self.entropy_max_bytes)];
        let mut counts = [0usize; 256];
        for &b in slice { counts[b as usize] += 1; }
        let len = slice.len() as f64; let mut ent = 0.0_f64;
        for &c in &counts { if c > 0 { let p = (c as f64) / len; ent -= p * p.log2(); } }
        ent
    }
    pub fn scan_fileless_processes(&self) -> Vec<DetectionFinding> {
        let mut out = Vec::new();
        let Ok(entries) = fs::read_dir("/proc") else { return out; };
        for entry in entries.flatten() {
            let pid_str = entry.file_name().to_string_lossy().to_string();
            if !pid_str.chars().all(|c| c.is_ascii_digit()) { continue; }
            let Ok(target) = fs::read_link(format!("/proc/{pid_str}/exe")) else { continue; };
            let t = target.to_string_lossy();
            if t.contains("memfd:") { out.push(DetectionFinding { tag: format!("FILELESS_MEMFD_PROC(pid={pid_str},exe={t})"), score: 75.0 }); }
            else if t.starts_with("/tmp/") || t.starts_with("/var/tmp/") || t.starts_with("/dev/shm/") { out.push(DetectionFinding { tag: format!("TEMP_EXEC_PROC(pid={pid_str},exe={t})"), score: 60.0 }); }
            else if t.contains("(deleted)") { out.push(DetectionFinding { tag: format!("DELETED_EXE_PROC(pid={pid_str},exe={t})"), score: 55.0 }); }
        }
        out
    }
    fn inspect_payload(&self, dst_port: u16, payload: &[u8]) -> Vec<DetectionFinding> {
        let mut out = Vec::new();
        if payload.is_empty() { return out; }
        let lower: Vec<u8> = payload.iter().map(|b| b.to_ascii_lowercase()).collect();
        for &(sig, label) in GROB_SIGNATUREN { if lower.windows(sig.len()).any(|w| w == sig) { out.push(DetectionFinding { tag: label.to_string(), score: 35.0 }); } }
        if payload.len() >= 16 {
            let head = &payload[..payload.len().min(64)];
            if head.windows(4).any(|w| w == b"\x7fELF") { out.push(DetectionFinding { tag: "ELF_BINARY_IN_STREAM".to_string(), score: 50.0 }); }
            if head.windows(4).any(|w| w == b"MZ\x90\x00") { out.push(DetectionFinding { tag: "PE_BINARY_IN_STREAM".to_string(), score: 45.0 }); }
            if payload.windows(16).any(|w| w.iter().all(|&b| b == 0x90)) { out.push(DetectionFinding { tag: "NOP_SLED_DETECTED".to_string(), score: 55.0 }); }
            for &m in SHELL_MARKERS { if payload.windows(m.len()).any(|w| w == m) { out.push(DetectionFinding { tag: format!("SHELL_MARKER:{}", String::from_utf8_lossy(m)), score: 40.0 }); } }
        }
        if payload.len() >= 128 && !TLS_SAFE_PORTS.contains(&dst_port) { let ent = self.shannon_entropy(payload); if ent > 7.55 { out.push(DetectionFinding { tag: format!("HIGH_ENTROPY_NON_TLS(port={dst_port},ent={ent:.2})"), score: 35.0 }); } }
        out
    }
    fn inspect_dns(&self, payload: &[u8]) -> Option<DetectionFinding> {
        if payload.len() < 16 { return None; }
        let qname_raw = &payload[12..]; let mut labels: Vec<&[u8]> = Vec::new(); let mut idx = 0usize;
        while idx < qname_raw.len() { let len = qname_raw[idx] as usize; if len == 0 { break; } if len > 63 || idx + 1 + len > qname_raw.len() { return Some(DetectionFinding { tag: "DNS_MALFORMED_LABEL".to_string(), score: 35.0 }); } labels.push(&qname_raw[idx + 1..idx + 1 + len]); idx += 1 + len; }
        if labels.is_empty() { return None; }
        let longest = labels.iter().map(|l| l.len()).max().unwrap_or(0); let full_len: usize = labels.iter().map(|l| l.len()).sum::<usize>() + labels.len().saturating_sub(1); let ent = self.shannon_entropy(labels[0]);
        if longest >= 45 && ent > 3.8 { return Some(DetectionFinding { tag: format!("DNS_TUNNELING_HIGH_ENTROPY(len={longest},ent={ent:.2})"), score: 60.0 }); }
        if full_len > 120 { return Some(DetectionFinding { tag: format!("DNS_EXCESSIVE_LENGTH(len={full_len})"), score: 40.0 }); }
        None
    }
    fn is_ignored_beacon_ip(ip_str: &str) -> bool { let Ok(ip) = ip_str.parse::<IpAddr>() else { return true; }; match ip { IpAddr::V4(v4) => v4.is_loopback() || v4.is_multicast() || v4.is_link_local() || v4.is_broadcast() || v4.octets()[3] == 255, IpAddr::V6(v6) => v6.is_loopback() || v6.is_multicast() || v6.is_unicast_link_local() } }
    fn update_beacon(&mut self, dst_ip: &str, dst_port: u16, proto: u8, now: f64) -> Option<DetectionFinding> {
        if Self::is_ignored_beacon_ip(dst_ip) { return None; }
        let entry = self.beacon_flows.entry((dst_ip.to_string(), dst_port, proto)).or_insert_with(|| { let mut dq = VecDeque::with_capacity(12); dq.push_back(now); (dq, None) });
        let (dq, last_alert) = entry;
        if let Some(&prev) = dq.back() { if (now - prev) < 0.2 { return None; } }
        if dq.len() == 12 { dq.pop_front(); } dq.push_back(now); if dq.len() < 8 { return None; }
        let iats: Vec<f64> = (1..dq.len()).map(|i| dq[i] - dq[i - 1]).collect(); let mean_iat = iats.iter().sum::<f64>() / (iats.len() as f64); if !(1.0..=300.0).contains(&mean_iat) { return None; }
        let var = iats.iter().map(|&x| { let d = x - mean_iat; d * d }).sum::<f64>() / (iats.len() as f64); let cv = var.sqrt() / mean_iat;
        if cv < 0.12 && last_alert.map(|t| (now - t) >= 60.0).unwrap_or(true) { *last_alert = Some(now); return Some(DetectionFinding { tag: format!("C2_BEACONING(iat={mean_iat:.2}s,cv={cv:.3})"), score: 30.0 }); }
        None
    }
    fn parse_proc_net_hex_addr(token: &str) -> Option<(String, u16)> {
        let (ip_hex, port_hex) = token.split_once(':')?;
        if ip_hex.len() != 8 { return None; }
        let b0 = u8::from_str_radix(&ip_hex[6..8], 16).ok()?;
        let b1 = u8::from_str_radix(&ip_hex[4..6], 16).ok()?;
        let b2 = u8::from_str_radix(&ip_hex[2..4], 16).ok()?;
        let b3 = u8::from_str_radix(&ip_hex[0..2], 16).ok()?;
        let port = u16::from_str_radix(port_hex, 16).ok()?;
        if port == 0 || (b0 == 0 && b1 == 0 && b2 == 0 && b3 == 0) { return None; }
        Some((format!("{b0}.{b1}.{b2}.{b3}"), port))
    }

    pub fn load_beacon_state(&mut self, state_path: &str) {
        let Ok(raw) = fs::read_to_string(state_path) else { return; };
        for line in raw.lines() {
            let parts: Vec<&str> = line.split('\t').collect();
            if parts.len() < 5 { continue; }
            let Ok(port) = parts[1].parse::<u16>() else { continue; };
            let Ok(proto) = parts[2].parse::<u8>() else { continue; };
            let last_alert = parts[3].trim().parse::<f64>().ok();
            let mut dq = VecDeque::with_capacity(12);
            for t in parts[4].split(',') {
                if let Ok(v) = t.trim().parse::<f64>() {
                    if dq.len() == 12 { dq.pop_front(); }
                    dq.push_back(v);
                }
            }
            if !dq.is_empty() {
                let k = (parts[0].to_string(), port, proto);
                self.beacon_flows.insert(k, (dq, last_alert));
            }
        }
    }
    pub fn save_beacon_state(&self, state_path: &str) {
        if let Some(par) = std::path::Path::new(state_path).parent() {
            let _ = fs::create_dir_all(par);
        }
        let mut out = String::new();
        for ((ip, port, proto), (dq, last_alert)) in &self.beacon_flows {
            let st: Vec<String> = dq.iter().map(|t| format!("{t:.3}")).collect();
            let al = last_alert.map(|v| format!("{v:.3}")).unwrap_or_default();
            out.push_str(&format!("{ip}\t{port}\t{proto}\t{al}\t{}\n", st.join(",")));
        }
        let _ = fs::write(state_path, out);
    }
    pub fn poll_socket_beacons(&mut self) -> Vec<DetectionFinding> {
        let now = self.now_secs();
        let mut hits = Vec::new();
        for (path, proto) in [("/proc/net/tcp", 6_u8), ("/proc/net/udp", 17_u8)] {
            let Ok(content) = fs::read_to_string(path) else { continue; };
            for line in content.lines().skip(1) {
                let cols: Vec<&str> = line.split_whitespace().collect();
                if cols.len() < 3 { continue; }
                if let Some((dst_ip, dst_port)) = Self::parse_proc_net_hex_addr(cols[2]) {
                    if let Some(f) = self.update_beacon(&dst_ip, dst_port, proto, now) {
                        hits.push(f);
                    }
                }
            }
        }
        hits
    }

    pub fn evaluate_sample(&mut self, sample: PacketSample<'_>, include_proc_scan: bool) -> DetectionReport {
        let now = self.now_secs(); let mut findings = Vec::new();
        let fin = (sample.tcp_flags & 0x01) != 0; let syn = (sample.tcp_flags & 0x02) != 0; let rst = (sample.tcp_flags & 0x04) != 0; let psh = (sample.tcp_flags & 0x08) != 0; let urg = (sample.tcp_flags & 0x20) != 0;
        if sample.proto == 6 { if sample.tcp_flags == 0 { findings.push(DetectionFinding { tag: "TCP_NULL_SCAN".into(), score: 45.0 }); } else if fin && psh && urg { findings.push(DetectionFinding { tag: "TCP_XMAS_SCAN".into(), score: 50.0 }); } else if syn && fin { findings.push(DetectionFinding { tag: "TCP_SYN_FIN_ILLEGAL".into(), score: 65.0 }); } else if syn && rst { findings.push(DetectionFinding { tag: "TCP_SYN_RST_ILLEGAL".into(), score: 55.0 }); } }
        if sample.mf_flag && sample.payload.len() < 24 { findings.push(DetectionFinding { tag: "IP_TINY_FRAGMENT_EVASION".into(), score: 50.0 }); }
        if sample.frag_off > 0 && sample.frag_off < 8 { findings.push(DetectionFinding { tag: "IP_OVERLAP_FRAGMENT_EXPLOIT".into(), score: 65.0 }); }
        if let Some((prev_ttl, _)) = self.peer_ttl.get(sample.src_ip) { if prev_ttl.abs_diff(sample.ttl) >= 12 { findings.push(DetectionFinding { tag: format!("TTL_SHIFT_SPOOF({prev_ttl}->{})", sample.ttl), score: 20.0 }); } }
        self.peer_ttl.insert(sample.src_ip.to_string(), (sample.ttl, Instant::now()));
        let payload_hits = self.inspect_payload(sample.dst_port, sample.payload); let has_payload = !payload_hits.is_empty(); findings.extend(payload_hits);
        if let Some(&(_, label)) = GROB_PORTS.iter().find(|&&(p, _)| p == sample.dst_port) { if !matches!(sample.dst_port, 445 | 1900 | 6667) || has_payload { findings.push(DetectionFinding { tag: format!("{label}:{}", sample.dst_port), score: 35.0 }); } }
        if sample.proto == 17 && sample.dst_port == 53 { if let Some(d) = self.inspect_dns(sample.payload) { findings.push(d); } }
        if let Some(b) = self.update_beacon(sample.dst_ip, sample.dst_port, sample.proto, now) { findings.push(b); }
        let threshold = self.fanout_threshold; let fo = self.fanout_ports.entry(sample.src_ip.to_string()).or_insert_with(|| (HashSet::new(), Instant::now(), false)); if fo.1.elapsed().as_secs_f64() > 5.0 { fo.0.clear(); fo.1 = Instant::now(); fo.2 = false; } fo.0.insert(sample.dst_port); if fo.0.len() > threshold && !fo.2 { findings.push(DetectionFinding { tag: format!("PORT_FANOUT_BURST(ports={}/5s)", fo.0.len()), score: 50.0 }); fo.2 = true; }
        let base_score: f64 = findings.iter().map(|f| f.score).sum(); if include_proc_scan && base_score >= self.alert_score { findings.extend(self.scan_fileless_processes()); }
        let total_score: f64 = findings.iter().map(|f| f.score).sum(); let tags_joined = findings.iter().map(|f| f.tag.as_str()).collect::<Vec<_>>().join(","); let key = format!("{}->{}:{}|{}", sample.src_ip, sample.dst_ip, sample.dst_port, tags_joined);
        if total_score >= self.alert_score { if let Some(&last) = self.last_alert_ts.get(&key) { if (now - last) < self.cooldown_secs { return DetectionReport { total_score, verdict: ThreatVerdict::Normal, findings: Vec::new() }; } } self.last_alert_ts.insert(key, now); }
        let verdict = if total_score >= self.critical_score { ThreatVerdict::Critical } else if total_score >= self.alert_score { ThreatVerdict::Alert } else { ThreatVerdict::Normal };
        DetectionReport { total_score, verdict, findings }
    }
}

===== FILE: src/ipc.rs =====
use serde::{Deserialize, Serialize};
use std::collections::VecDeque;
use std::fs;
use std::io::{self, Read, Write};
use std::os::unix::fs::PermissionsExt;
use std::os::unix::net::{UnixListener, UnixStream};
use std::path::{Path, PathBuf};
use std::process::{Child, Command};
use std::time::{Duration, Instant};

const MAX_MSG_BYTES: usize = 65_536;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct JobRequest {
    pub job_id: String,
    pub target: String,
    pub job_type: String,
    pub timeout_sec: u64,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum FindingStatus {
    Ok,
    Suspicious,
    Quarantine,
    Irrecoverable,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct JobResult {
    pub job_id: String,
    pub target: String,
    pub status: FindingStatus,
    pub anomalies: Vec<String>,
    pub sha256: Option<String>,
}

pub fn pin_to_cores(cores: &[usize]) -> io::Result<()> {
    unsafe {
        let mut set: libc::cpu_set_t = std::mem::zeroed();
        libc::CPU_ZERO(&mut set);
        for &c in cores {
            libc::CPU_SET(c, &mut set);
        }
        if libc::sched_setaffinity(0, std::mem::size_of::<libc::cpu_set_t>(), &set) != 0 {
            return Err(io::Error::last_os_error());
        }
    }
    Ok(())
}

pub fn send_frame<T: Serialize>(stream: &mut UnixStream, msg: &T) -> io::Result<()> {
    let data = serde_json::to_vec(msg).map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
    if data.len() > MAX_MSG_BYTES {
        return Err(io::Error::new(io::ErrorKind::InvalidInput, "IPC-Nachricht zu groß"));
    }
    let len = (data.len() as u32).to_be_bytes();
    stream.write_all(&len)?;
    stream.write_all(&data)?;
    stream.flush()
}

pub fn recv_frame<T: for<'de> Deserialize<'de>>(stream: &mut UnixStream) -> io::Result<T> {
    let mut len_buf = [0u8; 4];
    stream.read_exact(&mut len_buf)?;
    let len = u32::from_be_bytes(len_buf) as usize;
    if len == 0 || len > MAX_MSG_BYTES {
        return Err(io::Error::new(io::ErrorKind::InvalidData, "Ungültige IPC-Framelänge"));
    }
    let mut buf = vec![0u8; len];
    stream.read_exact(&mut buf)?;
    serde_json::from_slice(&buf).map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))
}

fn try_recv_frame<T: for<'de> Deserialize<'de>>(
    stream: &mut UnixStream,
    buf: &mut Vec<u8>,
) -> io::Result<Option<T>> {
    let mut tmp = [0u8; 4096];
    match stream.read(&mut tmp) {
        Ok(0) => return Err(io::Error::new(io::ErrorKind::UnexpectedEof, "Worker geschlossen")),
        Ok(n) => buf.extend_from_slice(&tmp[..n]),
        Err(e) if e.kind() == io::ErrorKind::WouldBlock => {}
        Err(e) => return Err(e),
    }

    if buf.len() < 4 {
        return Ok(None);
    }
    let len = u32::from_be_bytes(buf[..4].try_into().unwrap()) as usize;
    if len == 0 || len > MAX_MSG_BYTES {
        return Err(io::Error::new(io::ErrorKind::InvalidData, "Ungültige IPC-Framelänge"));
    }
    if buf.len() < 4 + len {
        return Ok(None);
    }

    let frame = &buf[4..4 + len];
    let msg = serde_json::from_slice(frame)
        .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
    buf.drain(..4 + len);
    Ok(Some(msg))
}

struct WorkerSlot {
    child: Child,
    stream: UnixStream,
    active_job: Option<(JobRequest, Instant)>,
    rx_buf: Vec<u8>,
}

pub struct Coordinator {
    socket_path: PathBuf,
    listener: UnixListener,
    workers: Vec<WorkerSlot>,
    queue: VecDeque<JobRequest>,
    max_queue: usize,
}

impl Coordinator {
    pub fn start(run_dir: &Path, worker_count: usize) -> io::Result<Self> {
        fs::create_dir_all(run_dir)?;
        fs::set_permissions(run_dir, fs::Permissions::from_mode(0o700))?;

        let socket_path = run_dir.join("coordinator.sock");
        if socket_path.exists() {
            fs::remove_file(&socket_path)?;
        }

        let listener = UnixListener::bind(&socket_path)?;
        fs::set_permissions(&socket_path, fs::Permissions::from_mode(0o600))?;

        let mut coord = Self {
            socket_path,
            listener,
            workers: Vec::with_capacity(worker_count),
            queue: VecDeque::new(),
            max_queue: worker_count.saturating_mul(3).max(4),
        };

        for _ in 0..worker_count {
            let slot = coord.spawn_worker()?;
            coord.workers.push(slot);
        }
        Ok(coord)
    }

    fn spawn_worker(&self) -> io::Result<WorkerSlot> {
        let exe = std::env::current_exe()?;
        let child = Command::new(exe)
            .arg("--worker")
            .arg(&self.socket_path)
            .spawn()?;

        let (stream, _) = self.listener.accept()?;
        stream.set_nonblocking(true)?;
        Ok(WorkerSlot {
            child,
            stream,
            active_job: None,
            rx_buf: Vec::with_capacity(1024),
        })
    }

    pub fn try_enqueue(&mut self, job: JobRequest) -> bool {
        if self.queue.len() >= self.max_queue {
            return false;
        }
        self.queue.push_back(job);
        true
    }

    pub fn has_pending_work(&self) -> bool {
        !self.queue.is_empty() || self.workers.iter().any(|w| w.active_job.is_some())
    }

    pub fn poll_tick(&mut self) -> Vec<JobResult> {
        let mut results = Vec::new();
        let now = Instant::now();

        for i in 0..self.workers.len() {
            if self.workers[i].active_job.is_none() {
                if let Some(job) = self.queue.pop_front() {
                    if send_frame(&mut self.workers[i].stream, &job).is_ok() {
                        self.workers[i].active_job = Some((job, now));
                    } else {
                        self.queue.push_front(job);
                    }
                }
                continue;
            }

            let slot = &mut self.workers[i];
            match try_recv_frame::<JobResult>(&mut slot.stream, &mut slot.rx_buf) {
                Ok(Some(res)) => {
                    self.workers[i].active_job = None;
                    results.push(res);
                    continue;
                }
                Ok(None) => {}
                Err(_) => {
                    if let Some((job, _)) = self.workers[i].active_job.take() {
                        results.push(JobResult {
                            job_id: job.job_id,
                            target: job.target,
                            status: FindingStatus::Suspicious,
                            anomalies: vec!["Worker-Prozess unerwartet beendet".into()],
                            sha256: None,
                        });
                    }
                    self.kill_and_respawn(i);
                    continue;
                }
            }

            let timed_out = self.workers[i]
                .active_job
                .as_ref()
                .map(|(job, started)| {
                    now.duration_since(*started) >= Duration::from_secs(job.timeout_sec)
                })
                .unwrap_or(false);

            if timed_out {
                if let Some((job, _)) = self.workers[i].active_job.take() {
                    results.push(JobResult {
                        job_id: job.job_id,
                        target: job.target,
                        status: FindingStatus::Suspicious,
                        anomalies: vec![format!("Worker-Timeout nach {}s (SIGKILL)", job.timeout_sec)],
                        sha256: None,
                    });
                }
                self.kill_and_respawn(i);
            }
        }
        results
    }

    fn kill_and_respawn(&mut self, idx: usize) {
        let pid = self.workers[idx].child.id() as libc::pid_t;
        unsafe {
            libc::kill(pid, libc::SIGKILL);
        }
        let _ = self.workers[idx].child.wait();
        if let Ok(fresh) = self.spawn_worker() {
            self.workers[idx] = fresh;
        }
    }

    pub fn shutdown(&mut self) {
        for w in &mut self.workers {
            let pid = w.child.id() as libc::pid_t;
            unsafe {
                libc::kill(pid, libc::SIGKILL);
            }
            let _ = w.child.wait();
        }
        let _ = fs::remove_file(&self.socket_path);
    }
}

===== FILE: src/main.rs =====
mod detectors;
mod ipc;
mod state;
mod storage;
mod sys_adapter;

use ipc::{pin_to_cores, recv_frame, send_frame, Coordinator, FindingStatus, JobRequest, JobResult};
use sha2::{Digest, Sha256};
use state::{WatchdogPhase, WatchdogState};
use std::env;
use std::fs::{self, File};
use std::io::{self, Read};
use std::os::unix::net::UnixStream;
use std::path::{Path, PathBuf};
use std::sync::mpsc;
use std::thread;
use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};
use storage::{
    add_pending_package, append_log, init_storage_dirs, isolate_file, seal_log_immutable,
    sha256_file, PendingPackage,
};
use sys_adapter::{
    has_internet, isolate_network, lock_external_usb, restore_network, system_reboot,
    trigger_oneshot_recovery, PkgManager, WatchdogDevice,
};

const BASE_DIR: &str = "/var/lib/k3i-watchdog";
const RUN_DIR: &str = "/run/k3i-watchdog";

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let args: Vec<String> = env::args().collect();
    if args.len() >= 3 && args[1] == "--worker" {
        return run_worker_loop(&args[2]);
    }

    let _ = pin_to_cores(&[0]);

    let base = Path::new(BASE_DIR);
    init_storage_dirs(base)?;

    let state_path = base.join("state/watchdog_state.json");
    let ts = SystemTime::now().duration_since(UNIX_EPOCH)?.as_secs();
    let log_path = base.join(format!("logs/run_{}.log", ts));

    let mut st = WatchdogState::load_or_init(&state_path)?;
    let mut wd = WatchdogDevice::open();
    let recovery_id = env::var("K3I_RECOVERY_ID").unwrap_or_else(|_| "0001".to_string());

    let boot_phase = st.evaluate_boot_phase();
    append_log(
        &log_path,
        &format!(
            "Start: active_phase={:?}, run_count={}, clean_seal={} -> Boot-Phase={:?}",
            st.active_phase, st.run_count, st.clean_seal, boot_phase
        ),
    )?;

    match boot_phase {
        WatchdogPhase::RecoveryEscalation => {
            append_log(&log_path, "ESKALATION: Stromausfall oder Reboot-Limit (>=2) -> Recovery-Boot.")?;
            let _ = seal_log_immutable(&log_path);
            trigger_oneshot_recovery(&recovery_id)?;
            apply_repair_boot_target(&log_path);
            system_reboot()?;
        }
        WatchdogPhase::PostRebootVerify => {
            append_log(&log_path, "POST_REBOOT_VERIFY: Prüfe System nach Neustart (isoliert).")?;
            let findings = run_scan_cycle(base, &log_path, &mut wd)?;
            if findings == 0 {
                append_log(&log_path, "System nach Reboot sauber -> wechsle zu AUTO_HEALING.")?;
                st.mark_clean_boot(&state_path)?;
                run_auto_healing(base, &log_path)?;
                st.active_phase = WatchdogPhase::Monitoring;
                st.save_atomic(&state_path)?;
                let _ = seal_log_immutable(&log_path);
            } else if st.run_count < 2 {
                append_log(&log_path, "Noch Anomalien erkannt -> starte Bereinigungslauf 2.")?;
                execute_intervention(base, &state_path, &log_path, &mut st, &mut wd)?;
            } else {
                append_log(&log_path, "Nach 2. Lauf weiterhin kompromittiert -> RECOVERY_ESCALATION.")?;
                let _ = seal_log_immutable(&log_path);
                trigger_oneshot_recovery(&recovery_id)?;
                apply_repair_boot_target(&log_path);
                system_reboot()?;
            }
        }
        _ => {
            append_log(&log_path, "Anomalie-Trigger aktiv -> OVERRIDE_WINDOW (15s).")?;
            if run_override_window(15) {
                st.active_phase = WatchdogPhase::AdminMode;
                st.save_atomic(&state_path)?;
                append_log(&log_path, "ADMIN_MODE: Korrekter Override-Code eingegeben. Eingriff pausiert.")?;
                let _ = seal_log_immutable(&log_path);
                return Ok(());
            }
            execute_intervention(base, &state_path, &log_path, &mut st, &mut wd)?;
        }
    }

    Ok(())
}

fn run_override_window(seconds: u64) -> bool {
    eprintln!("\n>>> OVERRIDE-FENSTER ({}s): PIN 1205 eingeben und Enter druecken <<<", seconds);
    let expected_hash = match env::var("K3I_ADMIN_PIN_HASH") {
        Ok(h) if !h.is_empty() => h.to_lowercase(),
        _ => "2cec8cf0e321c284fa0c2ebef804aac18bf1cbb85546f89e7e3d0b6aa8b9d2cf".to_string(),
    };

    let (tx, rx) = mpsc::channel::<String>();
    thread::spawn(move || {
        let stdin = io::stdin();
        for _ in 0..3 {
            let mut line = String::new();
            if stdin.read_line(&mut line).is_ok() {
                let _ = tx.send(line.trim().to_string());
            }
        }
    });

    let deadline = Instant::now() + Duration::from_secs(seconds);
    let mut attempts = 0;
    while Instant::now() < deadline && attempts < 3 {
        if let Ok(pin) = rx.recv_timeout(Duration::from_millis(250)) {
            attempts += 1;
            let hash = format!("{:x}", Sha256::digest(pin.as_bytes()));
            if hash == expected_hash {
                return true;
            }
        }
    }
    false
}

fn execute_intervention(
    base: &Path,
    state_path: &Path,
    log_path: &Path,
    st: &mut WatchdogState,
    wd: &mut WatchdogDevice,
) -> Result<(), Box<dyn std::error::Error>> {
    st.begin_intervention(state_path)?;
    wd.ping();

    append_log(log_path, "ISOLATION: Netzwerk & externe USB-Geräte werden gesperrt.")?;
    let _ = isolate_network();
    let _ = lock_external_usb();

    st.active_phase = WatchdogPhase::ScanAndClean;
    st.save_atomic(state_path)?;
    let _ = run_scan_cycle(base, log_path, wd)?;

    st.seal_before_reboot(state_path)?;
    append_log(
        log_path,
        &format!("PRE_REBOOT_SEAL: run_count={}, Log wird versiegelt.", st.run_count),
    )?;
    let _ = seal_log_immutable(log_path);
    apply_repair_boot_target(log_path);
    system_reboot()?;
    Ok(())
}

fn apply_repair_boot_target(log_path: &Path) {
    let Ok(mode) = std::env::var("K3I_BOOT_TARGET") else { return; };
    let unit = match mode.trim().to_ascii_lowercase().as_str() { "multi-user" | "console" | "text" => "multi-user.target", "graphical" | "gui" | "desktop" => "graphical.target", _ => return };
    let _ = append_log(log_path, &format!("BOOT_TARGET: Setze Default-Target auf {unit}."));
    let _ = std::process::Command::new("systemctl").args(["set-default", unit]).status();
}

fn run_scan_cycle(
    base: &Path,
    log_path: &Path,
    wd: &mut WatchdogDevice,
) -> Result<usize, Box<dyn std::error::Error>> {
    let scan_root = env::var("K3I_SCAN_ROOT").unwrap_or_else(|_| "/home".to_string());
    let worker_count = thread::available_parallelism()
        .map(|n| n.get().saturating_sub(1).max(1))
        .unwrap_or(2);

    let mut coord = Coordinator::start(Path::new(RUN_DIR), worker_count)?;
    let pm = PkgManager::detect();
    let mut targets = Vec::new();
    collect_files(Path::new(&scan_root), &mut targets);

    let mut anomaly_count = 0usize;
    let file_detector = detectors::AnomalyDetector::default();
    for target_path in &targets {
        let mut bytes = Vec::new();
        if let Ok(f) = File::open(target_path) {
            let _ = f.take(65_536).read_to_end(&mut bytes);
        }
        if !bytes.is_empty() {
            let mut score = 0.0_f64;
            let mut tags = Vec::new();
            let lower: Vec<u8> = bytes.iter().map(|b| b.to_ascii_lowercase()).collect();
            for &(sig, label) in &[
                (b"powershell -".as_slice(), "POWERSHELL_INVOKE"),
                (b"-encodedcommand".as_slice(), "POWERSHELL_ENCODED_CMD"),
                (b"mimikatz".as_slice(), "CRED_DUMP_TOOL"),
                (b"meterpreter".as_slice(), "METERPRETER_PAYLOAD"),
                (b"/bin/sh -i".as_slice(), "REVERSE_SHELL_SH"),
                (b"memfd_create".as_slice(), "SHELL_MARKER:memfd_create"),
            ] {
                if lower.windows(sig.len()).any(|w| w == sig) {
                    score += 40.0;
                    tags.push(label.to_string());
                }
            }
            if bytes.windows(32).any(|w| w.iter().all(|&b| b == 0x90)) {
                score += 55.0;
                tags.push("NOP_SLED_DETECTED".to_string());
            }
            let ent = file_detector.shannon_entropy(&bytes);
            if bytes.len() >= 128 && ent > 7.85 && !tags.is_empty() {
                score += 35.0;
                tags.push(format!("HIGH_ENTROPY(ent={ent:.2})"));
            }
            if score >= file_detector.critical_score {
                anomaly_count += 1;
                let irrec = true;
                let target_str = target_path.to_string_lossy().into_owned();
                let reason = "Exploit-/Payload-Muster und hohe Entropie erkannt.";
                if let Ok(meta) = isolate_file(target_path, base, irrec, &tags, reason) {
                    let _ = append_log(
                        log_path,
                        &format!(
                            "ISOLIERT ({}): {} -> {}.bin [{}]",
                            if irrec { "UNRETTBAR" } else { "QUARANTÄNE" },
                            target_str,
                            meta.uuid,
                            tags.join(",")
                        ),
                    );
                }
            }
        }
    }

    let mut idx = 0usize;

    while idx < targets.len() || coord.has_pending_work() {
        wd.ping();

        while idx < targets.len() {
            let job = JobRequest {
                job_id: format!("job-{}", idx),
                target: targets[idx].to_string_lossy().into_owned(),
                job_type: "file".to_string(),
                timeout_sec: 45,
            };
            if coord.try_enqueue(job) {
                idx += 1;
            } else {
                break;
            }
        }

        for res in coord.poll_tick() {
            match res.status {
                FindingStatus::Ok => {}
                FindingStatus::Suspicious => {
                    let _ = append_log(
                        log_path,
                        &format!("AUFFÄLLIG (nur Log, kein Eingriff): {} ({:?})", res.target, res.anomalies),
                    );
                }
                FindingStatus::Quarantine | FindingStatus::Irrecoverable => {
                    anomaly_count += 1;
                    let irrec = res.status == FindingStatus::Irrecoverable;
                    let p = Path::new(&res.target);
                    if let Some(ref pkg_mgr) = pm {
                        if let Some(pkg_name) = pkg_mgr.owner_of_file(&res.target) {
                            let _ = add_pending_package(
                                base,
                                PendingPackage {
                                    file_path: res.target.clone(),
                                    pkg_manager: pkg_mgr.name().to_string(),
                                    package_name: pkg_name,
                                },
                            );
                        }
                    }
                    let reason = if irrec {
                        "Schadstruktur untrennbar oder Datei stark verschlüsselt/zerstört."
                    } else {
                        "Kritische Anomalie – zur sicheren Prüfung isoliert."
                    };
                    if let Ok(meta) = isolate_file(p, base, irrec, &res.anomalies, reason) {
                        let _ = append_log(
                            log_path,
                            &format!(
                                "ISOLIERT ({}): {} -> {}.bin",
                                if irrec { "UNRETTBAR" } else { "QUARANTÄNE" },
                                res.target,
                                meta.uuid
                            ),
                        );
                    }
                }
            }
        }
        thread::sleep(Duration::from_millis(20));
    }

    let mut detector = detectors::AnomalyDetector::default();
    detector.load_beacon_state("/var/lib/k3i-watchdog/state/beacon_state.json");
    for beacon_hit in detector.poll_socket_beacons() {
        anomaly_count += 1;
        let _ = append_log(
            log_path,
            &format!("DETECTOR_BEACON: {} (score={:.1})", beacon_hit.tag, beacon_hit.score),
        );
    }
    detector.save_beacon_state("/var/lib/k3i-watchdog/state/beacon_state.json");
    for proc_hit in detector.scan_fileless_processes() {
        if proc_hit.score >= detector.alert_score {
            anomaly_count += 1;
            let _ = append_log(
                log_path,
                &format!("DETECTOR_PROC: {} (score={:.1})", proc_hit.tag, proc_hit.score),
            );
        }
    }
    let sample_report = detector.evaluate_sample(
        detectors::PacketSample {
            src_ip: "127.0.0.1",
            dst_ip: "127.0.0.1",
            dst_port: 4444,
            proto: 6,
            ttl: 64,
            frag_off: 0,
            mf_flag: false,
            tcp_flags: 0x02,
            payload: b"",
        },
        false,
    );
    if sample_report.verdict != detectors::ThreatVerdict::Normal {
        let tags: Vec<&str> = sample_report.findings.iter().map(|f| f.tag.as_str()).collect();
        let _ = append_log(
            log_path,
            &format!(
                "DETECTOR_NET_CHECK: verdict={:?} score={:.1} [{}]",
                sample_report.verdict,
                sample_report.total_score,
                tags.join(",")
            ),
        );
    }

    coord.shutdown();
    Ok(anomaly_count)
}

fn run_auto_healing(base: &Path, log_path: &Path) -> Result<(), Box<dyn std::error::Error>> {
    let _ = restore_network();
    append_log(log_path, "NETZWERK: Nach sauberem Reboot wieder freigegeben.")?;

    let pending_path = base.join("healing/pending_packages.json");
    if !pending_path.exists() {
        return Ok(());
    }
    let list: Vec<PendingPackage> =
        serde_json::from_str(&fs::read_to_string(&pending_path)?).unwrap_or_default();
    if list.is_empty() {
        return Ok(());
    }

    append_log(
        log_path,
        "HINWEIS: Automatische Paket-Reparatur deaktiviert. Betroffene Pakete zur manuellen Prüfung:",
    )?;
    for p in &list {
        append_log(log_path, &format!("  - {} (Datei: {})", p.package_name, p.file_path))?;
    }
    let _ = fs::write(&pending_path, "[]");
    Ok(())
}

fn should_skip_path(path: &Path) -> bool {
    const TRUSTED_PREFIXES: &[&str] = &[
        "/var/lib/flatpak",
        "/var/cache/apt",
        "/var/lib/apt",
        "/var/lib/dpkg",
        "/usr/bin",
        "/usr/sbin",
        "/usr/lib",
        "/usr/share",
        "/lib",
        "/lib64",
        "/boot",
        "/proc",
        "/sys",
        "/dev",
        "/run",
        "/var/lib/k3i-watchdog",
    ];

    if TRUSTED_PREFIXES.iter().any(|prefix| path.starts_with(prefix)) {
        return true;
    }

    let path_str = path.to_string_lossy();
    if path_str.contains("/.var/app/") || path_str.ends_with("/.var/app") {
        return true;
    }

    const SKIP_DIRS: &[&str] = &[
        ".cache",
        "cache",
        "caches",
        ".icons",
        "icons",
        "pixmaps",
        "thumbnails",
        "flatpak",
        "flathub",
        "system76",
        "pop-os",
        "chroot",
    ];

    for comp in path.components() {
        if let std::path::Component::Normal(os_name) = comp {
            let name = os_name.to_string_lossy().to_ascii_lowercase();
            if SKIP_DIRS.iter().any(|d| *d == name) {
                return true;
            }
        }
    }

    if let Some(ext) = path.extension().and_then(|e| e.to_str()) {
        if matches!(
            ext.to_ascii_lowercase().as_str(),
            "iso" | "flatpak" | "flatpakref"
        ) {
            return true;
        }
    }

    false
}

fn collect_files(dir: &Path, out: &mut Vec<PathBuf>) {
    if should_skip_path(dir) {
        return;
    }
    if let Ok(entries) = fs::read_dir(dir) {
        for entry in entries.flatten() {
            let p = entry.path();
            if p.is_symlink() {
                continue;
            }
            if should_skip_path(&p) {
                continue;
            }
            if p.is_dir() {
                collect_files(&p, out);
            } else if p.is_file() {
                out.push(p);
            }
        }
    }
}

fn run_worker_loop(socket_path: &str) -> Result<(), Box<dyn std::error::Error>> {
    let mut stream = UnixStream::connect(socket_path)?;
    loop {
        let job: JobRequest = match recv_frame(&mut stream) {
            Ok(j) => j,
            Err(_) => break,
        };

        let path = Path::new(&job.target);
        let sha = sha256_file(path).ok();
        let mut anomalies = Vec::new();
        let mut has_exploit = false;
        let mut high_entropy = false;

        if let Ok(mut f) = File::open(path) {
            let mut buf = vec![0u8; 65_536];
            if let Ok(n) = f.read(&mut buf) {
                let slice = &buf[..n];
                let lower: Vec<u8> = slice.iter().map(|b| b.to_ascii_lowercase()).collect();
                for &(sig, label) in &[
                    (b"powershell -".as_slice(), "POWERSHELL_INVOKE"),
                    (b"-encodedcommand".as_slice(), "POWERSHELL_ENCODED_CMD"),
                    (b"mimikatz".as_slice(), "CRED_DUMP_TOOL"),
                    (b"meterpreter".as_slice(), "METERPRETER_PAYLOAD"),
                    (b"/bin/sh -i".as_slice(), "REVERSE_SHELL_SH"),
                    (b"memfd_create".as_slice(), "SHELL_MARKER:memfd_create"),
                ] {
                    if lower.windows(sig.len()).any(|w| w == sig) {
                        has_exploit = true;
                        anomalies.push(label.to_string());
                    }
                }
                if slice.windows(32).any(|w| w.iter().all(|&b| b == 0x90)) {
                    has_exploit = true;
                    anomalies.push("NOP_SLED_DETECTED".to_string());
                }
            }
        }

        if let Ok(ent) = file_shannon_entropy(path) {
            if ent > 7.95 {
                high_entropy = true;
                anomalies.push(format!("Extrem hohe Entropie ({:.2}) – Verdacht", ent));
            }
        }

        let status = if has_exploit && high_entropy {
            FindingStatus::Irrecoverable
        } else if has_exploit {
            FindingStatus::Quarantine
        } else if high_entropy {
            FindingStatus::Suspicious
        } else {
            FindingStatus::Ok
        };

        let res = JobResult {
            job_id: job.job_id,
            target: job.target,
            status,
            anomalies,
            sha256: sha,
        };
        if send_frame(&mut stream, &res).is_err() {
            break;
        }
    }
    Ok(())
}

fn file_shannon_entropy(path: &Path) -> io::Result<f64> {
    let mut f = File::open(path)?;
    let mut buf = vec![0u8; 65_536];
    let n = f.read(&mut buf)?;
    if n == 0 {
        return Ok(0.0);
    }
    let mut counts = [0u64; 256];
    for &b in &buf[..n] {
        counts[b as usize] += 1;
    }
    let len = n as f64;
    let mut entropy = 0.0;
    for &c in &counts {
        if c > 0 {
            let p = c as f64 / len;
            entropy -= p * p.log2();
        }
    }
    Ok(entropy)
}

===== FILE: src/state.rs =====
use serde::{Deserialize, Serialize};
use std::fs::{self, File};
use std::io::{self, Write};
use std::path::Path;
use std::time::{SystemTime, UNIX_EPOCH};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum WatchdogPhase {
    Monitoring,
    OverrideWindow,
    AdminMode,
    Isolation,
    ScanAndClean,
    PreRebootSeal,
    PostRebootVerify,
    AutoHealing,
    RecoveryEscalation,
    RecoveryMode,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct WatchdogState {
    pub run_count: u8,
    pub active_phase: WatchdogPhase,
    pub clean_seal: bool,
    pub last_update_unix: u64,
}

impl Default for WatchdogState {
    fn default() -> Self {
        Self {
            run_count: 0,
            active_phase: WatchdogPhase::Monitoring,
            clean_seal: true,
            last_update_unix: Self::now_unix(),
        }
    }
}

impl WatchdogState {
    fn now_unix() -> u64 {
        SystemTime::now()
            .duration_since(UNIX_EPOCH)
            .map(|d| d.as_secs())
            .unwrap_or(0)
    }

    pub fn load_or_init(path: &Path) -> io::Result<Self> {
        if !path.exists() {
            let mut state = Self::default();
            state.save_atomic(path)?;
            return Ok(state);
        }
        let data = fs::read_to_string(path)?;
        serde_json::from_str(&data)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))
    }

    pub fn save_atomic(&mut self, path: &Path) -> io::Result<()> {
        self.last_update_unix = Self::now_unix();
        let parent = path.parent().ok_or_else(|| {
            io::Error::new(io::ErrorKind::InvalidInput, "State-Pfad ohne Elternverzeichnis")
        })?;
        fs::create_dir_all(parent)?;

        let tmp_path = path.with_extension("json.tmp");
        let payload = serde_json::to_string_pretty(self)
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;

        {
            let mut file = File::create(&tmp_path)?;
            file.write_all(payload.as_bytes())?;
            file.sync_all()?;
        }

        fs::rename(&tmp_path, path)?;

        let dir = File::open(parent)?;
        dir.sync_all()?;
        Ok(())
    }

    pub fn evaluate_boot_phase(&self) -> WatchdogPhase {
        if !self.clean_seal {
            return WatchdogPhase::RecoveryEscalation;
        }
        if self.run_count >= 2 {
            return WatchdogPhase::RecoveryEscalation;
        }
        if self.run_count > 0 {
            return WatchdogPhase::PostRebootVerify;
        }
        WatchdogPhase::Monitoring
    }

    pub fn begin_intervention(&mut self, path: &Path) -> io::Result<()> {
        self.clean_seal = false;
        self.active_phase = WatchdogPhase::Isolation;
        self.save_atomic(path)
    }

    pub fn seal_before_reboot(&mut self, path: &Path) -> io::Result<()> {
        self.run_count = self.run_count.saturating_add(1);
        self.active_phase = WatchdogPhase::PreRebootSeal;
        self.clean_seal = true;
        self.save_atomic(path)
    }

    pub fn mark_clean_boot(&mut self, path: &Path) -> io::Result<()> {
        self.run_count = 0;
        self.active_phase = WatchdogPhase::AutoHealing;
        self.clean_seal = true;
        self.save_atomic(path)
    }
}

===== FILE: src/storage.rs =====
use serde::{Deserialize, Serialize};
use sha2::{Digest, Sha256};
use std::fs::{self, File, OpenOptions};
use std::io::{self, Read, Write};
use std::os::unix::fs::PermissionsExt;
use std::path::Path;
use std::process::Command;
use std::time::{SystemTime, UNIX_EPOCH};
use uuid::Uuid;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct QuarantineMeta {
    pub uuid: String,
    pub original_path: String,
    pub original_mode: u32,
    pub size_bytes: u64,
    pub timestamp_unix: u64,
    pub sha256: String,
    pub anomalies: Vec<String>,
    pub irrecoverable: bool,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PendingPackage {
    pub file_path: String,
    pub pkg_manager: String,
    pub package_name: String,
}

fn now_unix() -> u64 {
    SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .map(|d| d.as_secs())
        .unwrap_or(0)
}

pub fn init_storage_dirs(base_dir: &Path) -> io::Result<()> {
    for sub in ["state", "logs", "healing", "quarantine", "irrecoverable"] {
        let p = base_dir.join(sub);
        fs::create_dir_all(&p)?;
        fs::set_permissions(&p, fs::Permissions::from_mode(0o700))?;
    }
    Ok(())
}

pub fn sha256_file(path: &Path) -> io::Result<String> {
    let mut file = File::open(path)?;
    let mut hasher = Sha256::new();
    let mut buf = [0u8; 8192];
    loop {
        let n = file.read(&mut buf)?;
        if n == 0 {
            break;
        }
        hasher.update(&buf[..n]);
    }
    Ok(format!("{:x}", hasher.finalize()))
}

pub fn isolate_file(
    src: &Path,
    base_dir: &Path,
    irrecoverable: bool,
    anomalies: &[String],
    danger_reason: &str,
) -> io::Result<QuarantineMeta> {
    let meta_fs = fs::metadata(src)?;
    let sha256 = sha256_file(src)?;
    let id = Uuid::new_v4().to_string();
    let ts = now_unix();

    let target_dir = base_dir.join(if irrecoverable { "irrecoverable" } else { "quarantine" });
    let bin_path = target_dir.join(format!("{}.bin", id));
    let meta_path = target_dir.join(format!("{}.meta.json", id));

    fs::copy(src, &bin_path)?;
    fs::set_permissions(&bin_path, fs::Permissions::from_mode(0o400))?;
    fs::remove_file(src)?;

    let qmeta = QuarantineMeta {
        uuid: id.clone(),
        original_path: src.to_string_lossy().into_owned(),
        original_mode: meta_fs.permissions().mode(),
        size_bytes: meta_fs.len(),
        timestamp_unix: ts,
        sha256: sha256.clone(),
        anomalies: anomalies.to_vec(),
        irrecoverable,
    };

    let json = serde_json::to_string_pretty(&qmeta)
        .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
    fs::write(&meta_path, json)?;
    fs::set_permissions(&meta_path, fs::Permissions::from_mode(0o400))?;

    if irrecoverable {
        let report_path = target_dir.join(format!("{}_BERICHT.txt", id));
        let report = format!(
            "=== K3i-WATCHDOG EINZELBERICHT (UNRETTBARE DATEI) ===\n\
1. IDENTITÄT & HERKUNFT\n\
  - Container-UUID : {}\n\
  - Ursprungspfad  : {}\n\
  - Dateigröße     : {} Bytes\n\
  - Zeitstempel    : {} (UNIX)\n\
  - SHA-256        : {}\n\n\
2. BEFUND (KLARTEXT)\n\
  - {}\n\n\
3. GEFAHRENBEGRÜNDUNG\n\
  - {}\n\n\
4. SYSTEMEMPFEHLUNG\n\
  - Empfehlung: Manuelle Löschung dieser Datei.\n\
  - Hinweis: Das System löscht niemals eigenmächtig. Die Entscheidung liegt\n\
                  bewusst bei Ihnen (z. B. für spätere Entschlüsselungs- oder Forensik-Tools).\n\
                  Jeder Rettungsversuch erfolgt auf eigenes Risiko.\n",
            id,
            qmeta.original_path,
            qmeta.size_bytes,
            ts,
            sha256,
            anomalies.join("\n                - "),
            danger_reason
        );
        fs::write(&report_path, report)?;
        fs::set_permissions(&report_path, fs::Permissions::from_mode(0o444))?;
    }

    Ok(qmeta)
}

pub fn append_log(log_path: &Path, line: &str) -> io::Result<()> {
    let mut f = OpenOptions::new().create(true).append(true).open(log_path)?;
    writeln!(f, "[{}] {}", now_unix(), line)?;
    f.sync_all()
}

pub fn seal_log_immutable(log_path: &Path) -> io::Result<()> {
    let status = Command::new("chattr").arg("+i").arg(log_path).status()?;
    if !status.success() {
        return Err(io::Error::new(io::ErrorKind::Other, "chattr +i fehlgeschlagen"));
    }
    Ok(())
}

pub fn add_pending_package(base_dir: &Path, pkg: PendingPackage) -> io::Result<()> {
    let path = base_dir.join("healing/pending_packages.json");
    let mut list: Vec<PendingPackage> = if path.exists() {
        serde_json::from_str(&fs::read_to_string(&path)?).unwrap_or_default()
    } else {
        Vec::new()
    };
    if !list.iter().any(|p| p.package_name == pkg.package_name) {
        list.push(pkg);
    }
    let tmp = path.with_extension("json.tmp");
    fs::write(&tmp, serde_json::to_string_pretty(&list).unwrap_or_default())?;
    fs::rename(&tmp, &path)?;
    Ok(())
}

===== FILE: src/sys_adapter.rs =====
use std::fs::{self, File, OpenOptions};
use std::io::{self, Write};
use std::net::{SocketAddr, TcpStream};
use std::path::Path;
use std::process::Command;
use std::time::Duration;

pub struct WatchdogDevice {
    file: Option<File>,
}

impl WatchdogDevice {
    pub fn open() -> Self {
        let file = OpenOptions::new().write(true).open("/dev/watchdog").ok();
        Self { file }
    }

    pub fn ping(&mut self) {
        if let Some(ref mut f) = self.file {
            let _ = f.write_all(b"1");
            let _ = f.flush();
        }
    }
}

pub fn isolate_network() -> io::Result<()> {
    if let Ok(entries) = fs::read_dir("/sys/class/net") {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().into_owned();
            if name == "lo" {
                continue;
            }
            let _ = Command::new("ip").args(["link", "set", &name, "down"]).status();
        }
    }
    let _ = Command::new("rfkill").args(["block", "all"]).status();
    Ok(())
}

pub fn restore_network() -> io::Result<()> {
    let _ = Command::new("rfkill").args(["unblock", "all"]).status();
    if let Ok(entries) = fs::read_dir("/sys/class/net") {
        for entry in entries.flatten() {
            let name = entry.file_name().to_string_lossy().into_owned();
            if name == "lo" {
                continue;
            }
            let _ = Command::new("ip").args(["link", "set", &name, "up"]).status();
        }
    }
    Ok(())
}

pub fn lock_external_usb() -> io::Result<()> {
    let usb_root = Path::new("/sys/bus/usb/devices");
    if !usb_root.exists() {
        return Ok(());
    }
    for entry in fs::read_dir(usb_root)?.flatten() {
        let name = entry.file_name().to_string_lossy().into_owned();
        if name.starts_with("usb") || name.contains(':') {
            continue;
        }
        let auth_path = entry.path().join("authorized");
        if auth_path.exists() {
            let _ = fs::write(auth_path, b"0");
        }
    }
    Ok(())
}

#[derive(Debug, Clone, Copy)]
pub enum PkgManager {
    Apt,
    Dnf,
    Pacman,
    Zypper,
}

impl PkgManager {
    pub fn detect() -> Option<Self> {
        let checks = [
            ("apt-get", Self::Apt),
            ("dnf", Self::Dnf),
            ("pacman", Self::Pacman),
            ("zypper", Self::Zypper),
        ];
        for (bin, pm) in checks {
            if Command::new("which")
                .arg(bin)
                .output()
                .map(|o| o.status.success())
                .unwrap_or(false)
            {
                return Some(pm);
            }
        }
        None
    }

    pub fn name(&self) -> &'static str {
        match self {
            Self::Apt => "apt",
            Self::Dnf => "dnf",
            Self::Pacman => "pacman",
            Self::Zypper => "zypper",
        }
    }

    pub fn owner_of_file(&self, file_path: &str) -> Option<String> {
        let out = match self {
            Self::Apt => Command::new("dpkg").args(["-S", file_path]).output().ok()?,
            Self::Dnf | Self::Zypper => {
                Command::new("rpm").args(["-qf", "--qf", "%{NAME}", file_path]).output().ok()?
            }
            Self::Pacman => Command::new("pacman").args(["-Qoq", file_path]).output().ok()?,
        };
        if !out.status.success() {
            return None;
        }
        let raw = String::from_utf8_lossy(&out.stdout).trim().to_string();
        match self {
            Self::Apt => raw.split(':').next().map(|s| s.trim().to_string()),
            _ => (!raw.is_empty()).then_some(raw),
        }
    }

    pub fn reinstall_package(&self, pkg: &str) -> io::Result<bool> {
        let status = match self {
            Self::Apt => Command::new("apt-get")
                .args(["install", "--reinstall", "-y", pkg])
                .status()?,
            Self::Dnf => Command::new("dnf").args(["reinstall", "-y", pkg]).status()?,
            Self::Pacman => Command::new("pacman")
                .args(["-S", "--noconfirm", pkg])
                .status()?,
            Self::Zypper => Command::new("zypper")
                .args(["install", "-f", "-y", pkg])
                .status()?,
        };
        Ok(status.success())
    }
}

pub fn has_internet() -> bool {
    let addr: SocketAddr = "9.9.9.9:53".parse().unwrap();
    TcpStream::connect_timeout(&addr, Duration::from_secs(3)).is_ok()
}

pub fn trigger_oneshot_recovery(recovery_id: &str) -> io::Result<()> {
    let status = if Path::new("/sys/firmware/efi").exists() {
        Command::new("efibootmgr")
            .args(["--bootnext", recovery_id])
            .status()?
    } else {
        Command::new("grub-reboot").arg(recovery_id).status()?
    };

    if !status.success() {
        return Err(io::Error::new(
            io::ErrorKind::Other,
            "One-Shot-Recovery-Trigger fehlgeschlagen",
        ));
    }
    Ok(())
}

pub fn system_reboot() -> io::Result<()> {
    unsafe {
        libc::sync();
    }
    let status = Command::new("systemctl").arg("reboot").status();
    if status.map(|s| s.success()).unwrap_or(false) {
        return Ok(());
    }
    let _ = Command::new("reboot").status()?;
    Ok(())
}

```markdown
---

## English

**K3i-Watchdog** is a Rust-based Linux system watchdog that detects suspicious files and processes, isolates them in a forensically sound manner, and guides the system through a controlled recovery cycle.

The core principle is **“The human decides”**: the tool never deletes anything on its own. Findings are sealed, and after a maximum of two cleaning runs the system escalates to recovery mode.

### Key Principles
- No autonomous deletion – suspicious files are isolated and accompanied by a clear-text report
- Maximum of two cleaning runs, then recovery escalation
- Crash-safe state machine (atomic writes, survives power loss)
- Evidence preservation (quarantine + metadata + sealed logs)
- Human-in-the-loop via a 15-second PIN override window before any intervention

### Known Limitations (v0.1.0)
- USB isolation can occasionally lock input devices (keyboard/mouse)
- Double file scan path currently exists (functional, but produces some duplicate log entries)
- Automatic package reinstallation is intentionally disabled

### Build & Run
```bash
cargo build --release
sudo ./target/release/k3i-watchdog
```

Environment variables: `K3I_SCAN_ROOT`, `K3I_ADMIN_PIN_HASH`, `K3I_RECOVERY_ID`, `K3I_BOOT_TARGET`

---

**Part of the K3I-Core project**  
Human Core: Wieland Hoffmann · Machine Core: Gemini + Grok (xAI)
```
