# Konzept und Implementierung des Wächters unter Linux

**Architects:** Wieland Hoffmann, Gemini, Gemini Google, Grok AI  
**Status:** Aktiver Entwicklungsstand / freigegebener Erkennungs-Kern (Raw-Socket & Grobfilter)

## 1. Aktuelle Architektur (Erkennung & Live-Lauscher)

- **Live-Erfassung (`waechter_lauscher.py`):** Lauscht über Raw-Sockets (`Ethernet -> IPv4 -> TCP/UDP`) auf der konfigurierten Netzwerkschnittstelle (z. B. `eno2`) und übergibt die relevanten Paketdaten (`src_ip`, `dst_ip`, `dst_port`, `proto`, `payload`, `iface`) an `pruefe_event`. Treffer werden ausgegeben und geloggt, ohne den laufenden Betrieb zu unterbrechen.
- **Vorfilter und Payload-Kopplung (`waechter_kern1_grobfilter.py`):** Häufiger Alltagsverkehr (`22`, `53`, `80`, `443`, `8080`) ist aus der Alarm-Portliste entfernt. Ports `445`, `1900` (SSDP/UPnP) und `6667` sind an Payload-Treffer gekoppelt, um harmloses Netzwerkkrausen zu filtern. Eine Sperrzeit (`15 s`) und ein Thread-Lock verhindern doppeltes Fluten des Logs.
- **Logging & zwei Betriebssysteme:** Auf dem Rechner sind zwei Betriebssysteme im Einsatz, und die doppelten Log-Ausgaben / -Pfade (`waechter_alarm.log` auf dem jeweiligen Desktop/Schreibtisch sowie die doppelten Log-Strukturen im Code) sind bewusst so beibehalten. So lässt sich beim Wechsel zwischen den beiden Betriebssystemen auf dem Rechner jeweils weiter auf die Logs zugreifen, ohne dass etwas geglättet oder abgeschnitten wird.

## 2. Anpassung für weitere Betriebssysteme und Rechner

- **Schnittstelle (`IFACE`):** An die Netzwerkkarte des jeweiligen Systems anpassen (z. B. `eno2`).
- **Log-Pfad:** Nutzt die Home-/Desktop-Erkennung bzw. den jeweils vorgesehenen Zielpfad auf dem jeweiligen Betriebssystem.
- **IP-Ranges:** Bei Bedarf im Lauscher ergänzen.

---

# Concept and Implementation of the Watchdog under Linux

**Architects:** Wieland Hoffmann, Gemini, Gemini Google, Grok AI  
**Status:** Active development state / approved detection core (Raw Socket & Coarse Filter)

## 1. Current Architecture (Detection & Live Listener)

- **Live Capture (`waechter_lauscher.py`):** Captures traffic via raw sockets (`Ethernet -> IPv4 -> TCP/UDP`) on the configured network interface (e.g., `eno2`) and passes `src_ip`, `dst_ip`, `dst_port`, `proto`, `payload`, and `iface` to `pruefe_event`. Alerts are printed and logged without interrupting operation.
- **Pre-Filter & Payload Coupling (`waechter_kern1_grobfilter.py`):** Routine ports (`22`, `53`, `80`, `443`, `8080`) are excluded from the alert port list. Ports `445`, `1900` (SSDP/UPnP), and `6667` are tied to payload matches to suppress benign network noise. A cooldown (`15 s`) and thread lock prevent log flooding.
- **Logging & Two Operating Systems:** Two operating systems are run on the machine, and the duplicate log outputs / paths (`waechter_alarm.log` on the respective desktop/Schreibtisch as well as the duplicate logging structures in the code) are intentionally kept as they are. This ensures logs remain readable when switching between the two operating systems on the machine without smoothing or removing anything.

## 2. Adaptation for Additional Operating Systems and Hosts

- **Interface (`IFACE`):** Set to match the target machine's network adapter (e.g., `eno2`).
- **Log Path:** Uses home/desktop detection or the configured target path on each operating system.
- **IP Ranges:** Can be added in the listener if needed.

#!/usr/bin/env python3
"""
waechter_kern1_grobfilter.py
Kern/Thread 1: Schneller Grobfilter fuer offensichtliches Malware-Rauschen
(Ransomware-Verbreitung/SMB/RDP-Scans, Loader/C2-Ports, typische Payload-Signaturen)
mit direktem Alarm in waechter_alarm.log auf dem Desktop.
"""

from __future__ import annotations

import datetime
import json
import threading
import time
from pathlib import Path
from typing import Any, Dict, Optional, Tuple


def _ermittle_alarm_pfad() -> Path:
    home = Path.home()
    for kandidat in (
        home / "Schreibtisch" / "waechter_alarm.log",
        home / "Desktop" / "waechter_alarm.log",
    ):
        if kandidat.parent.exists():
            return kandidat
    return home / "waechter_alarm.log"


ALARM_DATEI: Path = _ermittle_alarm_pfad()

# Gezielte Scan-/Lateral-Movement-/Exploit-/C2-Ports ohne normale Alltagsports
GROB_PORTS: Dict[int, str] = {
    21: "FTP_BRUTE_SCAN",
    23: "TELNET_BRUTE_SCAN",
    25: "SMTP_SPAM_SCAN",
    69: "TFTP_BOOT_SCAN",
    110: "POP3_BRUTE_SCAN",
    135: "MSRPC_LATERAL_SCAN",
    137: "NETBIOS_NS_SCAN",
    138: "NETBIOS_DGM_SCAN",
    139: "SMB_LATERAL_SCAN",
    143: "IMAP_BRUTE_SCAN",
    161: "SNMP_SCAN",
    162: "SNMP_TRAP_SCAN",
    389: "LDAP_SCAN",
    445: "SMB_RANSOM_LATERAL",
    465: "SMTPS_SPAM_SCAN",
    512: "REXEC_SCAN",
    513: "RLOGIN_SCAN",
    514: "RSH_SCAN",
    587: "SMTP_SUBMISSION_SCAN",
    636: "LDAPS_SCAN",
    993: "IMAPS_BRUTE_SCAN",
    995: "POP3S_BRUTE_SCAN",
    1080: "SOCKS_PROXY_SCAN",
    1433: "MSSQL_BRUTE_SCAN",
    1434: "MSSQL_BROWSER_SCAN",
    1521: "ORACLE_BRUTE_SCAN",
    1723: "PPTP_SCAN",
    1900: "UPNP_SSDP_SCAN",
    2049: "NFS_SCAN",
    2323: "TELNET_ALT_SCAN",
    2375: "DOCKER_API_UNAUTH",
    2376: "DOCKER_TLS_SCAN",
    3128: "SQUID_PROXY_SCAN",
    3306: "MYSQL_BRUTE_SCAN",
    3389: "RDP_BRUTE_RANSOM_SCAN",
    4444: "METASPLOIT_SHELL_PORT",
    4899: "RADMIN_SCAN",
    5000: "UPNP_SCAN",
    5432: "POSTGRES_BRUTE_SCAN",
    5555: "ADB_EXPLOIT_PORT",
    5800: "VNC_HTTP_SCAN",
    5900: "VNC_SCAN",
    5985: "WINRM_HTTP_LATERAL",
    5986: "WINRM_HTTPS_LATERAL",
    6000: "X11_SCAN",
    6379: "REDIS_UNAUTH_SCAN",
    6443: "KUBE_API_SCAN",
    6667: "IRC_C2_PORT",
    6697: "IRC_TLS_C2_PORT",
    7080: "EMOTET_LOADER_C2_PORT",
    8000: "HTTP_ALT_C2_PORT",
    8443: "ALT_HTTPS_C2_PORT",
    8888: "HTTP_ALT_LOADER_PORT",
    9000: "SONAR_ELASTIC_SCAN",
    9200: "ELASTICSEARCH_UNAUTH",
    11211: "MEMCACHED_UNAUTH",
    27017: "MONGODB_UNAUTH_SCAN",
    27018: "MONGODB_ALT_SCAN",
}

# Grobe Byte-/Text-Signaturen (vorab in Kleinschreibung, schnell ohne Regex/Deep-Scan)
GROB_SIGNATUREN: Tuple[Tuple[bytes, str], ...] = (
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
)

# Mindestabstand (Sekunden) fuer identische Alarme, damit Scans waechter_alarm.log nicht fluten
SPERRZEIT_SEKUNDEN: float = 15.0


class GrobFilterKern1:
    def __init__(
        self,
        alarm_pfad: Optional[Path] = None,
        sperrzeit: float = SPERRZEIT_SEKUNDEN,
    ) -> None:
        self.alarm_pfad = Path(alarm_pfad) if alarm_pfad else ALARM_DATEI
        self.sperrzeit = float(sperrzeit)
        self._lock = threading.Lock()
        self._letzte_alarme: Dict[str, float] = {}
        self.treffer_gesamt: int = 0
        self.alarme_geschrieben: int = 0

        self.alarm_pfad.parent.mkdir(parents=True, exist_ok=True)
        if not self.alarm_pfad.exists():
            self.alarm_pfad.touch()

    def _normalisiere_event(self, event: Any) -> Dict[str, Any]:
        """Wandelt verschiedene Uebergabeformate in ein einheitliches Dictionary um."""
        if isinstance(event, dict):
            payload = event.get("payload", b"")
            if isinstance(payload, str):
                payload_bytes = payload.encode("utf-8", errors="ignore")
            elif isinstance(payload, (bytes, bytearray)):
                payload_bytes = bytes(payload)
            else:
                payload_bytes = str(payload).encode("utf-8", errors="ignore")

            port_raw = event.get("dst_port", event.get("port", 0))
            try:
                dst_port = int(port_raw) if port_raw is not None else 0
            except (ValueError, TypeError):
                dst_port = 0

            return {
                "src_ip": str(event.get("src_ip", event.get("src", "-"))),
                "dst_ip": str(event.get("dst_ip", event.get("dst", "-"))),
                "dst_port": dst_port,
                "proto": str(event.get("proto", "-")).upper(),
                "iface": str(event.get("iface", "-")),
                "payload": payload_bytes,
                "raw_text": str(event.get("raw", "")),
            }

        if isinstance(event, (bytes, bytearray)):
            return {
                "src_ip": "-",
                "dst_ip": "-",
                "dst_port": 0,
                "proto": "RAW",
                "iface": "-",
                "payload": bytes(event),
                "raw_text": "",
            }

        if isinstance(event, str):
            return {
                "src_ip": "-",
                "dst_ip": "-",
                "dst_port": 0,
                "proto": "LOG",
                "iface": "-",
                "payload": event.encode("utf-8", errors="ignore"),
                "raw_text": event,
            }

        if isinstance(event, (tuple, list)):
            src_ip = str(event[0]) if len(event) > 0 else "-"
            dst_ip = str(event[1]) if len(event) > 1 else "-"
            try:
                dst_port = int(event[2]) if len(event) > 2 and event[2] is not None else 0
            except (ValueError, TypeError):
                dst_port = 0
            proto = str(event[3]).upper() if len(event) > 3 else "-"
            payload_raw = event[4] if len(event) > 4 else b""
            payload_bytes = (
                payload_raw.encode("utf-8", errors="ignore")
                if isinstance(payload_raw, str)
                else bytes(payload_raw)
                if isinstance(payload_raw, (bytes, bytearray))
                else b""
            )
            return {
                "src_ip": src_ip,
                "dst_ip": dst_ip,
                "dst_port": dst_port,
                "proto": proto,
                "iface": "-",
                "payload": payload_bytes,
                "raw_text": "",
            }

        return {
            "src_ip": "-",
            "dst_ip": "-",
            "dst_port": 0,
            "proto": "-",
            "iface": "-",
            "payload": str(event).encode("utf-8", errors="ignore"),
            "raw_text": str(event),
        }

    def pruefe_event(self, event: Any) -> Optional[Dict[str, Any]]:
        """
        Prueft ein Event auf grobe Malware-/Scan-Muster.
        Gibt bei Treffer ein Alarm-Dictionary zurueck und schreibt in waechter_alarm.log,
        sonst None.
        """
        daten = self._normalisiere_event(event)
        gruende = []

        dst_port = daten["dst_port"]
        payload = daten["payload"]
        payload_hits = []
        if payload:
            payload_lower = payload.lower()
            for sig, label in GROB_SIGNATUREN:
                if sig in payload_lower:
                    payload_hits.append(label)

        if dst_port in GROB_PORTS:
            if dst_port in (445, 1900, 6667):
                if payload_hits:
                    gruende.append(f"{GROB_PORTS[dst_port]}:{dst_port}")
            else:
                gruende.append(f"{GROB_PORTS[dst_port]}:{dst_port}")

        gruende.extend(payload_hits)

        if not gruende:
            return None

        self.treffer_gesamt += 1
        grund_str = ",".join(gruende)
        schluessel = f"{daten['src_ip']}->{daten['dst_ip']}:{dst_port}|{grund_str}"

        jetzt = time.monotonic()
        with self._lock:
            letzter = self._letzte_alarme.get(schluessel, 0.0)
            if (jetzt - letzter) < self.sperrzeit:
                return None
            self._letzte_alarme[schluessel] = jetzt

            zeitstempel = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            eintrag = {
                "ts": zeitstempel,
                "kern": "KERN1_GROBFILTER",
                "grund": grund_str,
                "src_ip": daten["src_ip"],
                "dst_ip": daten["dst_ip"],
                "dst_port": dst_port,
                "proto": daten["proto"],
                "iface": daten["iface"],
            }
            zeile = (
                f"[{zeitstempel}] [KERN1] [{grund_str}] "
                f"{daten['src_ip']} -> {daten['dst_ip']}:{dst_port} ({daten['proto']})\n"
            )
            try:
                with self.alarm_pfad.open("a", encoding="utf-8") as fh:
                    fh.write(zeile)
                self.alarme_geschrieben += 1
            except OSError:
                pass

        return eintrag

    def status_json(self) -> str:
        return json.dumps(
            {
                "alarm_pfad": str(self.alarm_pfad),
                "treffer_gesamt": self.treffer_gesamt,
                "alarme_geschrieben": self.alarme_geschrieben,
            }
        )


STANDARD_KERN1 = GrobFilterKern1()


def pruefe_event(event: Any) -> Optional[Dict[str, Any]]:
    """Direkte Einstiegsfunktion fuer waechter_lauscher.py."""
    return STANDARD_KERN1.pruefe_event(event)


#!/usr/bin/env python3
"""
waechter_kern1_grobfilter.py
Kern/Thread 1: Schneller Grobfilter fuer offensichtliches Malware-Rauschen
(Ransomware-Verbreitung/SMB/RDP-Scans, Loader/C2-Ports, typische Payload-Signaturen)
mit direktem Alarm in waechter_alarm.log auf dem Desktop.
"""

from __future__ import annotations

import datetime
import json
import threading
import time
from pathlib import Path
from typing import Any, Dict, Optional, Tuple


def _ermittle_alarm_pfad() -> Path:
    home = Path.home()
    for kandidat in (
        home / "Schreibtisch" / "waechter_alarm.log",
        home / "Desktop" / "waechter_alarm.log",
    ):
        if kandidat.parent.exists():
            return kandidat
    return home / "waechter_alarm.log"


ALARM_DATEI: Path = _ermittle_alarm_pfad()

# Gezielte Scan-/Lateral-Movement-/Exploit-/C2-Ports ohne normale Alltagsports
GROB_PORTS: Dict[int, str] = {
    21: "FTP_BRUTE_SCAN",
    23: "TELNET_BRUTE_SCAN",
    25: "SMTP_SPAM_SCAN",
    69: "TFTP_BOOT_SCAN",
    110: "POP3_BRUTE_SCAN",
    135: "MSRPC_LATERAL_SCAN",
    137: "NETBIOS_NS_SCAN",
    138: "NETBIOS_DGM_SCAN",
    139: "SMB_LATERAL_SCAN",
    143: "IMAP_BRUTE_SCAN",
    161: "SNMP_SCAN",
    162: "SNMP_TRAP_SCAN",
    389: "LDAP_SCAN",
    445: "SMB_RANSOM_LATERAL",
    465: "SMTPS_SPAM_SCAN",
    512: "REXEC_SCAN",
    513: "RLOGIN_SCAN",
    514: "RSH_SCAN",
    587: "SMTP_SUBMISSION_SCAN",
    636: "LDAPS_SCAN",
    993: "IMAPS_BRUTE_SCAN",
    995: "POP3S_BRUTE_SCAN",
    1080: "SOCKS_PROXY_SCAN",
    1433: "MSSQL_BRUTE_SCAN",
    1434: "MSSQL_BROWSER_SCAN",
    1521: "ORACLE_BRUTE_SCAN",
    1723: "PPTP_SCAN",
    1900: "UPNP_SSDP_SCAN",
    2049: "NFS_SCAN",
    2323: "TELNET_ALT_SCAN",
    2375: "DOCKER_API_UNAUTH",
    2376: "DOCKER_TLS_SCAN",
    3128: "SQUID_PROXY_SCAN",
    3306: "MYSQL_BRUTE_SCAN",
    3389: "RDP_BRUTE_RANSOM_SCAN",
    4444: "METASPLOIT_SHELL_PORT",
    4899: "RADMIN_SCAN",
    5000: "UPNP_SCAN",
    5432: "POSTGRES_BRUTE_SCAN",
    5555: "ADB_EXPLOIT_PORT",
    5800: "VNC_HTTP_SCAN",
    5900: "VNC_SCAN",
    5985: "WINRM_HTTP_LATERAL",
    5986: "WINRM_HTTPS_LATERAL",
    6000: "X11_SCAN",
    6379: "REDIS_UNAUTH_SCAN",
    6443: "KUBE_API_SCAN",
    6667: "IRC_C2_PORT",
    6697: "IRC_TLS_C2_PORT",
    7080: "EMOTET_LOADER_C2_PORT",
    8000: "HTTP_ALT_C2_PORT",
    8443: "ALT_HTTPS_C2_PORT",
    8888: "HTTP_ALT_LOADER_PORT",
    9000: "SONAR_ELASTIC_SCAN",
    9200: "ELASTICSEARCH_UNAUTH",
    11211: "MEMCACHED_UNAUTH",
    27017: "MONGODB_UNAUTH_SCAN",
    27018: "MONGODB_ALT_SCAN",
}

# Grobe Byte-/Text-Signaturen (vorab in Kleinschreibung, schnell ohne Regex/Deep-Scan)
GROB_SIGNATUREN: Tuple[Tuple[bytes, str], ...] = (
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
)

# Mindestabstand (Sekunden) fuer identische Alarme, damit Scans waechter_alarm.log nicht fluten
SPERRZEIT_SEKUNDEN: float = 15.0


class GrobFilterKern1:
    def __init__(
        self,
        alarm_pfad: Optional[Path] = None,
        sperrzeit: float = SPERRZEIT_SEKUNDEN,
    ) -> None:
        self.alarm_pfad = Path(alarm_pfad) if alarm_pfad else ALARM_DATEI
        self.sperrzeit = float(sperrzeit)
        self._lock = threading.Lock()
        self._letzte_alarme: Dict[str, float] = {}
        self.treffer_gesamt: int = 0
        self.alarme_geschrieben: int = 0

        self.alarm_pfad.parent.mkdir(parents=True, exist_ok=True)
        if not self.alarm_pfad.exists():
            self.alarm_pfad.touch()

    def _normalisiere_event(self, event: Any) -> Dict[str, Any]:
        """Wandelt verschiedene Uebergabeformate in ein einheitliches Dictionary um."""
        if isinstance(event, dict):
            payload = event.get("payload", b"")
            if isinstance(payload, str):
                payload_bytes = payload.encode("utf-8", errors="ignore")
            elif isinstance(payload, (bytes, bytearray)):
                payload_bytes = bytes(payload)
            else:
                payload_bytes = str(payload).encode("utf-8", errors="ignore")

            port_raw = event.get("dst_port", event.get("port", 0))
            try:
                dst_port = int(port_raw) if port_raw is not None else 0
            except (ValueError, TypeError):
                dst_port = 0

            return {
                "src_ip": str(event.get("src_ip", event.get("src", "-"))),
                "dst_ip": str(event.get("dst_ip", event.get("dst", "-"))),
                "dst_port": dst_port,
                "proto": str(event.get("proto", "-")).upper(),
                "iface": str(event.get("iface", "-")),
                "payload": payload_bytes,
                "raw_text": str(event.get("raw", "")),
            }

        if isinstance(event, (bytes, bytearray)):
            return {
                "src_ip": "-",
                "dst_ip": "-",
                "dst_port": 0,
                "proto": "RAW",
                "iface": "-",
                "payload": bytes(event),
                "raw_text": "",
            }

        if isinstance(event, str):
            return {
                "src_ip": "-",
                "dst_ip": "-",
                "dst_port": 0,
                "proto": "LOG",
                "iface": "-",
                "payload": event.encode("utf-8", errors="ignore"),
                "raw_text": event,
            }

        if isinstance(event, (tuple, list)):
            src_ip = str(event[0]) if len(event) > 0 else "-"
            dst_ip = str(event[1]) if len(event) > 1 else "-"
            try:
                dst_port = int(event[2]) if len(event) > 2 and event[2] is not None else 0
            except (ValueError, TypeError):
                dst_port = 0
            proto = str(event[3]).upper() if len(event) > 3 else "-"
            payload_raw = event[4] if len(event) > 4 else b""
            payload_bytes = (
                payload_raw.encode("utf-8", errors="ignore")
                if isinstance(payload_raw, str)
                else bytes(payload_raw)
                if isinstance(payload_raw, (bytes, bytearray))
                else b""
            )
            return {
                "src_ip": src_ip,
                "dst_ip": dst_ip,
                "dst_port": dst_port,
                "proto": proto,
                "iface": "-",
                "payload": payload_bytes,
                "raw_text": "",
            }

        return {
            "src_ip": "-",
            "dst_ip": "-",
            "dst_port": 0,
            "proto": "-",
            "iface": "-",
            "payload": str(event).encode("utf-8", errors="ignore"),
            "raw_text": str(event),
        }

    def pruefe_event(self, event: Any) -> Optional[Dict[str, Any]]:
        """
        Prueft ein Event auf grobe Malware-/Scan-Muster.
        Gibt bei Treffer ein Alarm-Dictionary zurueck und schreibt in waechter_alarm.log,
        sonst None.
        """
        daten = self._normalisiere_event(event)
        gruende = []

        dst_port = daten["dst_port"]
        payload = daten["payload"]
        payload_hits = []
        if payload:
            payload_lower = payload.lower()
            for sig, label in GROB_SIGNATUREN:
                if sig in payload_lower:
                    payload_hits.append(label)

        if dst_port in GROB_PORTS:
            if dst_port in (445, 1900, 6667):
                if payload_hits:
                    gruende.append(f"{GROB_PORTS[dst_port]}:{dst_port}")
            else:
                gruende.append(f"{GROB_PORTS[dst_port]}:{dst_port}")

        gruende.extend(payload_hits)

        if not gruende:
            return None

        self.treffer_gesamt += 1
        grund_str = ",".join(gruende)
        schluessel = f"{daten['src_ip']}->{daten['dst_ip']}:{dst_port}|{grund_str}"

        jetzt = time.monotonic()
        with self._lock:
            letzter = self._letzte_alarme.get(schluessel, 0.0)
            if (jetzt - letzter) < self.sperrzeit:
                return None
            self._letzte_alarme[schluessel] = jetzt

            zeitstempel = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            eintrag = {
                "ts": zeitstempel,
                "kern": "KERN1_GROBFILTER",
                "grund": grund_str,
                "src_ip": daten["src_ip"],
                "dst_ip": daten["dst_ip"],
                "dst_port": dst_port,
                "proto": daten["proto"],
                "iface": daten["iface"],
            }
            zeile = (
                f"[{zeitstempel}] [KERN1] [{grund_str}] "
                f"{daten['src_ip']} -> {daten['dst_ip']}:{dst_port} ({daten['proto']})\n"
            )
            try:
                with self.alarm_pfad.open("a", encoding="utf-8") as fh:
                    fh.write(zeile)
                self.alarme_geschrieben += 1
            except OSError:
                pass

        return eintrag

    def status_json(self) -> str:
        return json.dumps(
            {
                "alarm_pfad": str(self.alarm_pfad),
                "treffer_gesamt": self.treffer_gesamt,
                "alarme_geschrieben": self.alarme_geschrieben,
            }
        )


STANDARD_KERN1 = GrobFilterKern1()


def pruefe_event(event: Any) -> Optional[Dict[str, Any]]:
    """Direkte Einstiegsfunktion fuer waechter_lauscher.py."""
    return STANDARD_KERN1.pruefe_event(event)
