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

    ================================================================================
WÄCHTER – TEIL 2: KERN 2 (ANOMALIE-, EXPLOIT- & VERHALTENS-DETEKTOR)
Autoren: Grok, Gemini und Wieland Hoffmann
================================================================================

Sachliche Einordnung und Funktionsweise
--------------------------------------------------------------------------------
Während Kern 1 auf klassische Signaturen, bekannte Ports und Muster setzt,
arbeitet Kern 2 auf der Netzwerk- und Prozess-Ebene verhaltens- und
merkmalbasiert (AF_PACKET-Rohsockets, Shannon-Entropie, EWMA/Z-Score-Baselines,
Timing-/Beacon-Analyse, Protokoll- und Fragmentierungsprüfungen sowie
/proc-Korrelation auf verdächtige Ausführungsziele wie memfd: oder /tmp/).
Optional steht ein direkter Kernel-ioctl-Kill-Switch (SIOCSIFFLAGS, IFF_UP)
zur Verfügung; im Testbetrieb läuft er standardmäßig im Dry-Run-Modus
(WAECHTER_AUTO_KILL=0).

Konfiguration und eigene Kalibrierung
--------------------------------------------------------------------------------
Ein verhaltensbasierter Detektor lässt sich nicht universell ohne eigene
Anpassung betreiben. Je nach Netzwerkaufbau, IPv4/IPv6-Nutzung, Hintergrund-
last, Diensten oder Anwendungen (z. B. P2P-/Multiplayer-Traffic) müssen
Schnittstellen, Schwellenwerte und Bewertungen auf die eigene Umgebung
abgestimmt werden. In diesem Stand sind u. a. folgende Parameter über
Umgebungsvariablen anpassbar:
- WAECHTER_INTERFACES (z. B. "enp5s0,eno2")
- WAECHTER_AUTO_KILL ("0" für Dry-Run / Beobachtung, "1" für aktiven Eingriff)
- WAECHTER_KILL_SCORE (Standard: 85.0)
- WAECHTER_ALERT_SCORE (Standard: 45.0)
- WAECHTER_FANOUT_THRESHOLD (Standard: 35)
- WAECHTER_ENTROPY_MAX_BYTES (Standard: 1024)
- WAECHTER_STATUS_INTERVAL (Standard: 60 bzw. 300 in systemd)

Hinweise zum Betrieb
--------------------------------------------------------------------------------
- Kern 2 benötigt Root-Rechte (AF_PACKET / ioctl) und läuft parallel zu Kern 1
  als eigener systemd-Dienst (waechter-kern2.service).
- Alle Schwellen und Gewichtungen sind empirische Ausgangswerte aus dem
  Testbetrieb und sollten vor einem scharfen Eingriff (AUTO_KILL=1) im
  eigenen Netz gegen Fehlalarme geprüft werden.
- Die IPv6-Fragmentierungsprüfung ist in dieser Fassung noch nicht ausgebaut
  (mf_flag=False, frag_off=0) und bleibt als Ausbaupunkt vorgemerkt.

Ausblick auf Teil 3
--------------------------------------------------------------------------------
In Teil 3 folgt die weitere Vertiefung und Validierung – unter anderem gegen
simulierte Hardware-/Malware-Szenarien sowie weitere architekturelle Schritte
der Wächter-Reihe.

--------------------------------------------------------------------------------
QUELLCODE: waechter_kern2_anomalie.py
--------------------------------------------------------------------------------

#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
WAECHTER - KERN 2: Hochgeschwindigkeits-Anomalie-, Exploit- & Malware-Detektor
Architektur:
- Nicht-IP-basiert (Verhalten, Entropie, Timing, Protokoll-Anomalien, Fileless-Korrelation)
- Zero-Dependency (reine Python-Standardbibliothek + Linux AF_PACKET / ioctl / procfs)
- Sub-2ms-Notabschaltung via direktem Kernel-ioctl (SIOCSIFFLAGS) statt Subprozess
- Isolierte Zustände pro Interface (lock-freier Fast-Path) + begrenzter RAM (LRU)
- IPv4 + IPv6, begrenzte Entropie-Berechnung, konfigurierbare Schwellen, SIGTERM-fest
"""

import os
import sys
import time
import math
import fcntl
import signal
import socket
import struct
import threading
import ipaddress
import collections
from pathlib import Path
from typing import Dict, List, Tuple, Optional, Deque, Set

# ==============================================================================
# KONFIGURATION (über Umgebungsvariablen überschreibbar)
# ==============================================================================
INTERFACES = tuple(
    iface.strip()
    for iface in os.environ.get("WAECHTER_INTERFACES", "enp5s0,eno2").split(",")
    if iface.strip()
)
LOGFILE = Path(os.environ.get("HOME", "/home/cloud")) / "Desktop" / "waechter_malware.log"

AUTO_KILL_INTERFACE = os.environ.get("WAECHTER_AUTO_KILL", "0") == "1"
KILL_SCORE_THRESHOLD = float(os.environ.get("WAECHTER_KILL_SCORE", "85.0"))
ALERT_SCORE_THRESHOLD = float(os.environ.get("WAECHTER_ALERT_SCORE", "45.0"))
FANOUT_THRESHOLD = int(os.environ.get("WAECHTER_FANOUT_THRESHOLD", "35"))
ENTROPY_MAX_BYTES = int(os.environ.get("WAECHTER_ENTROPY_MAX_BYTES", "1024"))
STATUS_INTERVAL = int(os.environ.get("WAECHTER_STATUS_INTERVAL", "60"))

SIOCGIFFLAGS = 0x8913
SIOCSIFFLAGS = 0x8914
IFF_UP = 0x1


# ==============================================================================
# 1. SUB-MILLISEKUNDEN KILL-SWITCH
# ==============================================================================
class FastKillSwitch:
    @staticmethod
    def sever_interface(iface: str) -> Tuple[bool, float]:
        t0 = time.perf_counter()
        sock = None
        try:
            sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            ifreq = struct.pack("16sH14s", iface.encode("utf-8"), 0, b"")
            res = fcntl.ioctl(sock.fileno(), SIOCGIFFLAGS, ifreq)
            flags = struct.unpack("16sH14s", res)[1]
            flags &= ~IFF_UP
            ifreq_down = struct.pack("16sH14s", iface.encode("utf-8"), flags, b"")
            fcntl.ioctl(sock.fileno(), SIOCSIFFLAGS, ifreq_down)
            elapsed_ms = (time.perf_counter() - t0) * 1000.0
            return True, elapsed_ms
        except Exception:
            elapsed_ms = (time.perf_counter() - t0) * 1000.0
            return False, elapsed_ms
        finally:
            if sock is not None:
                sock.close()


# ==============================================================================
# 2. ENTROPIE-ENGINE (begrenzt auf ENTROPY_MAX_BYTES)
# ==============================================================================
class EntropyAnalyzer:
    @staticmethod
    def shannon_entropy(data: bytes) -> float:
        if not data:
            return 0.0
        data = data[:ENTROPY_MAX_BYTES]
        length = len(data)
        counts = collections.Counter(data)
        entropy = 0.0
        for count in counts.values():
            p = count / length
            entropy -= p * math.log2(p)
        return entropy

    @staticmethod
    def detect_binary_or_shellcode(payload: bytes) -> List[Tuple[str, float]]:
        findings: List[Tuple[str, float]] = []
        if len(payload) < 16:
            return findings

        if b"\x7fELF" in payload[:64]:
            findings.append(("ELF_BINARY_IN_STREAM", 50.0))
        if b"MZ\x90\x00" in payload[:64]:
            findings.append(("PE_BINARY_IN_STREAM", 45.0))

        if b"\x90" * 16 in payload:
            findings.append(("NOP_SLED_DETECTED", 55.0))

        shell_markers = (b"/bin/sh", b"/bin/bash", b"cmd.exe", b"powershell", b"memfd_create")
        for marker in shell_markers:
            if marker in payload:
                findings.append((f"SHELL_MARKER:{marker.decode(errors='ignore')}", 40.0))

        return findings


# ==============================================================================
# 3. ADAPTIVE BASELINE (EWMA + Z-SCORE)
# ==============================================================================
class AdaptiveBaseline:
    def __init__(self, alpha: float = 0.05, warmup_samples: int = 30):
        self.alpha = alpha
        self.warmup_samples = warmup_samples
        self.samples = 0
        self.mean = 0.0
        self.var = 1.0

    def update_and_score(self, value: float) -> float:
        self.samples += 1
        if self.samples == 1:
            self.mean = value
            self.var = 1.0
            return 0.0

        diff = value - self.mean
        self.mean += self.alpha * diff
        self.var = (1.0 - self.alpha) * (self.var + self.alpha * diff * diff)
        std = math.sqrt(max(self.var, 1e-6))

        if self.samples < self.warmup_samples:
            return 0.0

        return abs(value - self.mean) / std


# ==============================================================================
# 4. C2-BEACONING-DETEKTOR (SPEICHERBEGRENZT PER LRU + FILTER + COOLDOWN)
# ==============================================================================
class BeaconDetector:
    WEB_PORTS = {80, 443, 8443}

    def __init__(self, window_size: int = 12, max_flows: int = 2000, cooldown: float = 60.0):
        self.window_size = window_size
        self.max_flows = max_flows
        self.cooldown = cooldown
        self.timestamps: "collections.OrderedDict[Tuple[str, int, int], Deque[float]]" = collections.OrderedDict()
        self.last_alert: Dict[Tuple[str, int, int], float] = {}

    @staticmethod
    def _classify_ip(ip_str: str) -> Tuple[bool, bool]:
        try:
            ip_obj = ipaddress.ip_address(ip_str)
        except ValueError:
            return True, False
        if (
            ip_obj.is_multicast
            or ip_obj.is_link_local
            or ip_obj.is_loopback
            or ip_str == "255.255.255.255"
            or (ip_obj.version == 4 and ip_str.endswith(".255"))
        ):
            return True, False
        return False, ip_obj.is_private

    def record_and_analyze(self, dst_ip: str, dst_port: int, proto: int, now: float) -> Optional[Tuple[str, float]]:
        ignore, _ = self._classify_ip(dst_ip)
        if ignore:
            return None

        key = (dst_ip, dst_port, proto)
        dq = self.timestamps.get(key)
        if dq is None:
            dq = collections.deque(maxlen=self.window_size)
            self.timestamps[key] = dq
            if len(self.timestamps) > self.max_flows:
                old_key, _ = self.timestamps.popitem(last=False)
                self.last_alert.pop(old_key, None)
        else:
            self.timestamps.move_to_end(key)

        if dq and (now - dq[-1]) < 0.2:
            return None

        dq.append(now)
        if len(dq) < 8:
            return None

        iats = [dq[i] - dq[i - 1] for i in range(1, len(dq))]
        mean_iat = sum(iats) / len(iats)
        if mean_iat < 1.0 or mean_iat > 300.0:
            return None

        variance = sum((x - mean_iat) ** 2 for x in iats) / len(iats)
        std_iat = math.sqrt(variance)
        cv = std_iat / mean_iat

        if cv < 0.12 and (now - self.last_alert.get(key, 0.0)) >= self.cooldown:
            self.last_alert[key] = now
            return (f"C2_BEACONING(iat={mean_iat:.2f}s,cv={cv:.3f})", 30.0)
        return None

    def cleanup_idle(self, now: float, max_age: float = 60.0) -> None:
        to_remove = [k for k, dq in self.timestamps.items() if dq and (now - dq[-1]) > max_age]
        for k in to_remove:
            self.timestamps.pop(k, None)
            self.last_alert.pop(k, None)


# ==============================================================================
# 5. DNS-TUNNELING-DETEKTOR
# ==============================================================================
class DnsAnomalyDetector:
    @staticmethod
    def inspect_dns_payload(payload: bytes) -> Optional[Tuple[str, float]]:
        if len(payload) < 16:
            return None
        qname_raw = payload[12:]
        labels: List[bytes] = []
        idx = 0
        while idx < len(qname_raw):
            length = qname_raw[idx]
            if length == 0:
                break
            if length > 63 or idx + 1 + length > len(qname_raw):
                return ("DNS_MALFORMED_LABEL", 35.0)
            labels.append(qname_raw[idx + 1 : idx + 1 + length])
            idx += 1 + length

        if not labels:
            return None

        full_domain = b".".join(labels)
        longest_label = max(len(lbl) for lbl in labels)
        ent = EntropyAnalyzer.shannon_entropy(labels[0])

        if longest_label >= 45 and ent > 3.8:
            return (f"DNS_TUNNELING_HIGH_ENTROPY(len={longest_label},ent={ent:.2f})", 60.0)
        if len(full_domain) > 120:
            return (f"DNS_EXCESSIVE_LENGTH(len={len(full_domain)})", 40.0)
        return None


# ==============================================================================
# 6. PROTOKOLL-, EXPLOIT- & FAN-OUT-DETEKTOR (LRU + ANTI-LOG-FLUT)
# ==============================================================================
class ProtocolExploitDetector:
    def __init__(self, max_ttl_entries: int = 1000, max_fanout_entries: int = 1000):
        self.peer_ttl: "collections.OrderedDict[str, int]" = collections.OrderedDict()
        self.fanout_ports: "collections.OrderedDict[str, Tuple[Set[int], float, bool]]" = collections.OrderedDict()
        self.MAX_TTL_ENTRIES = max_ttl_entries
        self.MAX_FANOUT_ENTRIES = max_fanout_entries

    def inspect_ip_tcp(
        self,
        src_ip: str,
        dst_ip: str,
        ttl: int,
        frag_off: int,
        mf_flag: bool,
        tcp_flags: int,
        dst_port: int,
        payload: bytes,
        now: float,
    ) -> List[Tuple[str, float]]:
        findings: List[Tuple[str, float]] = []

        fin = bool(tcp_flags & 0x01)
        syn = bool(tcp_flags & 0x02)
        rst = bool(tcp_flags & 0x04)
        psh = bool(tcp_flags & 0x08)
        urg = bool(tcp_flags & 0x20)

        if tcp_flags == 0:
            findings.append(("TCP_NULL_SCAN", 45.0))
        elif fin and psh and urg:
            findings.append(("TCP_XMAS_SCAN", 50.0))
        elif syn and fin:
            findings.append(("TCP_SYN_FIN_ILLEGAL", 65.0))
        elif syn and rst:
            findings.append(("TCP_SYN_RST_ILLEGAL", 55.0))

        if mf_flag and len(payload) < 24:
            findings.append(("IP_TINY_FRAGMENT_EVASION", 50.0))
        if 0 < frag_off < 8:
            findings.append(("IP_OVERLAP_FRAGMENT_EXPLOIT", 65.0))

        prev_ttl = self.peer_ttl.get(src_ip)
        if prev_ttl is not None and abs(prev_ttl - ttl) >= 12:
            findings.append((f"TTL_SHIFT_SPOOF({prev_ttl}->{ttl})", 20.0))
        self.peer_ttl[src_ip] = ttl
        self.peer_ttl.move_to_end(src_ip)
        if len(self.peer_ttl) > self.MAX_TTL_ENTRIES:
            self.peer_ttl.popitem(last=False)

        tls_ports = {443, 8443, 993, 995, 465, 22, 51820}
        if len(payload) >= 128 and dst_port not in tls_ports:
            ent = EntropyAnalyzer.shannon_entropy(payload)
            if ent > 7.55:
                findings.append((f"HIGH_ENTROPY_NON_TLS(port={dst_port},ent={ent:.2f})", 35.0))

        entry = self.fanout_ports.get(src_ip)
        if entry is None or (now - entry[1]) > 5.0:
            ports: Set[int] = {dst_port}
            ts = now
            alerted = False
        else:
            ports, ts, alerted = entry
            ports.add(dst_port)

        if len(ports) > FANOUT_THRESHOLD and not alerted:
            findings.append((f"PORT_FANOUT_BURST(ports={len(ports)}/5s)", 50.0))
            alerted = True

        self.fanout_ports[src_ip] = (ports, ts, alerted)
        self.fanout_ports.move_to_end(src_ip)
        if len(self.fanout_ports) > self.MAX_FANOUT_ENTRIES:
            self.fanout_ports.popitem(last=False)

        return findings

    def cleanup_idle(self, now: float, max_age: float = 60.0) -> None:
        to_remove = [k for k, v in self.fanout_ports.items() if (now - v[1]) > max_age]
        for k in to_remove:
            self.fanout_ports.pop(k, None)


# ==============================================================================
# 7. FILELESS-PROZESS-KORRELATION
# ==============================================================================
class ProcessCorrelator:
    SUSPICIOUS_PREFIXES = ("/tmp/", "/var/tmp/", "/dev/shm/", "memfd:")

    @classmethod
    def scan_fileless_processes(cls) -> List[Tuple[str, float]]:
        findings: List[Tuple[str, float]] = []
        try:
            for pid in os.listdir("/proc"):
                if not pid.isdigit():
                    continue
                exe_link = f"/proc/{pid}/exe"
                try:
                    target = os.readlink(exe_link)
                except OSError:
                    continue

                if target.startswith(cls.SUSPICIOUS_PREFIXES) or "(deleted)" in target:
                    if "memfd:" in target:
                        findings.append((f"FILELESS_MEMFD_PROC(pid={pid},exe={target})", 75.0))
                    elif target.startswith(("/tmp/", "/dev/shm/")):
                        findings.append((f"TEMP_EXEC_PROC(pid={pid},exe={target})", 60.0))
        except Exception:
            pass
        return findings


# ==============================================================================
# 8. ISOLIERTER INTERFACE-KONTEXT
# ==============================================================================
class InterfaceContext:
    def __init__(self, iface: str):
        self.iface = iface
        self.beacon_detector = BeaconDetector()
        self.proto_detector = ProtocolExploitDetector()
        self.pps_baseline = AdaptiveBaseline(alpha=0.05, warmup_samples=20)
        self.bps_baseline = AdaptiveBaseline(alpha=0.05, warmup_samples=20)
        self.sec_packets = 0
        self.sec_bytes = 0
        self.last_stat_ts = time.time()
        self.last_cleanup = time.time()
        self.total_packets = 0
        self.total_alerts = 0


# ==============================================================================
# 9. KERN 2 HAUPT-ENGINE
# ==============================================================================
class WaechterKern2:
    def __init__(self, interfaces: Tuple[str, ...] = INTERFACES):
        self.interfaces = interfaces
        self.log_lock = threading.Lock()
        self.running = True
        self.contexts: Dict[str, InterfaceContext] = {}

    def log(self, level: str, iface: str, msg: str) -> None:
        ts = time.strftime("%Y-%m-%d %H:%M:%S")
        line = f"[{ts}] [KERN2:{level}] [{iface}] {msg}\n"
        with self.log_lock:
            try:
                LOGFILE.parent.mkdir(parents=True, exist_ok=True)
                with LOGFILE.open("a", encoding="utf-8") as fh:
                    fh.write(line)
            except Exception:
                pass

    def _parse_ipv4(self, raw_frame: bytes, l3_offset: int):
        ip_header = raw_frame[l3_offset : l3_offset + 20]
        iph = struct.unpack("!BBHHHBBH4s4s", ip_header)
        ihl = (iph[0] & 0x0F) * 4
        if ihl < 20 or len(raw_frame) < l3_offset + ihl:
            return None
        ttl = iph[5]
        proto = iph[6]
        src_ip = socket.inet_ntoa(iph[8])
        dst_ip = socket.inet_ntoa(iph[9])
        flags_frag = iph[4]
        mf_flag = bool(flags_frag & 0x2000)
        frag_off = flags_frag & 0x1FFF
        return ihl, ttl, proto, src_ip, dst_ip, mf_flag, frag_off

    def _parse_ipv6(self, raw_frame: bytes, l3_offset: int):
        if len(raw_frame) < l3_offset + 40:
            return None
        ip6h = struct.unpack("!IHBB16s16s", raw_frame[l3_offset : l3_offset + 40])
        next_hdr = ip6h[2]
        hop_limit = ip6h[3]
        src_ip = socket.inet_ntop(socket.AF_INET6, ip6h[4])
        dst_ip = socket.inet_ntop(socket.AF_INET6, ip6h[5])
        return 40, hop_limit, next_hdr, src_ip, dst_ip, False, 0

    def evaluate_packet(self, ctx: InterfaceContext, raw_frame: bytes) -> None:
        if len(raw_frame) < 34:
            return

        now = time.time()
        ctx.sec_packets += 1
        ctx.sec_bytes += len(raw_frame)
        ctx.total_packets += 1

        eth_proto = struct.unpack("!H", raw_frame[12:14])[0]
        if eth_proto == 0x0800:
            parsed = self._parse_ipv4(raw_frame, 14)
        elif eth_proto == 0x86DD:
            parsed = self._parse_ipv6(raw_frame, 14)
        else:
            return

        if not parsed:
            return

        ihl, ttl, proto, src_ip, dst_ip, mf_flag, frag_off = parsed
        l4_offset = 14 + ihl
        findings: List[Tuple[str, float]] = []

        if proto == 6 and len(raw_frame) >= l4_offset + 20:
            tcp_hdr = struct.unpack("!HHLLBBHHH", raw_frame[l4_offset : l4_offset + 20])
            dst_port = tcp_hdr[1]
            data_offset = (tcp_hdr[4] >> 4) * 4
            if data_offset < 20 or len(raw_frame) < l4_offset + data_offset:
                return
            tcp_flags = tcp_hdr[5]
            payload = raw_frame[l4_offset + data_offset :]

            findings.extend(
                ctx.proto_detector.inspect_ip_tcp(
                    src_ip, dst_ip, ttl, frag_off, mf_flag, tcp_flags, dst_port, payload, now
                )
            )
            findings.extend(EntropyAnalyzer.detect_binary_or_shellcode(payload))

            beacon = ctx.beacon_detector.record_and_analyze(dst_ip, dst_port, proto, now)
            if beacon:
                findings.append(beacon)

        elif proto == 17 and len(raw_frame) >= l4_offset + 8:
            src_port, dst_port, _, _ = struct.unpack("!HHHH", raw_frame[l4_offset : l4_offset + 8])
            payload = raw_frame[l4_offset + 8 :]

            if dst_port == 53 or src_port == 53:
                dns_hit = DnsAnomalyDetector.inspect_dns_payload(payload)
                if dns_hit:
                    findings.append(dns_hit)

            beacon = ctx.beacon_detector.record_and_analyze(dst_ip, dst_port, proto, now)
            if beacon:
                findings.append(beacon)

        if now - ctx.last_stat_ts >= 1.0:
            z_pps = ctx.pps_baseline.update_and_score(float(ctx.sec_packets))
            z_bps = ctx.bps_baseline.update_and_score(float(ctx.sec_bytes))
            if z_pps > 4.5 or z_bps > 4.5:
                findings.append((f"TRAFFIC_SPIKE_ZSCORE(z_pps={z_pps:.1f},z_bps={z_bps:.1f})", 35.0))
            ctx.sec_packets = 0
            ctx.sec_bytes = 0
            ctx.last_stat_ts = now

        if now - ctx.last_cleanup >= 60.0:
            ctx.beacon_detector.cleanup_idle(now)
            ctx.proto_detector.cleanup_idle(now)
            ctx.last_cleanup = now

        if not findings:
            return

        total_score = sum(score for _, score in findings)
        tags = ",".join(tag for tag, _ in findings)

        if total_score >= KILL_SCORE_THRESHOLD:
            ctx.total_alerts += 1
            proc_hits = ProcessCorrelator.scan_fileless_processes()
            if proc_hits:
                tags += "," + ",".join(t for t, _ in proc_hits)

            if AUTO_KILL_INTERFACE:
                ok, ms = FastKillSwitch.sever_interface(ctx.iface)
                self.log(
                    "KRITISCH_KILL",
                    ctx.iface,
                    f"SCORE={total_score:.1f} [{tags}] {src_ip}->{dst_ip} | KILL={ok} ({ms:.3f}ms)",
                )
            else:
                self.log(
                    "KRITISCH_ALARM",
                    ctx.iface,
                    f"SCORE={total_score:.1f} [{tags}] {src_ip}->{dst_ip} (KillSwitch=DRY_RUN)",
                )
        elif total_score >= ALERT_SCORE_THRESHOLD:
            ctx.total_alerts += 1
            self.log("ANOMALIE", ctx.iface, f"SCORE={total_score:.1f} [{tags}] {src_ip}->{dst_ip}")

    def sniff_interface(self, iface: str) -> None:
        ctx = InterfaceContext(iface)
        self.contexts[iface] = ctx
        sock = None
        try:
            sock = socket.socket(socket.AF_PACKET, socket.SOCK_RAW, socket.ntohs(0x0003))
            sock.bind((iface, 0))
            sock.settimeout(1.0)
            self.log("START", iface, "Kern 2 Anomalie-Engine aktiv (AF_PACKET, IPv4+IPv6).")
        except Exception as exc:
            self.log("FEHLER", iface, f"Socket-Bind fehlgeschlagen: {exc}")
            if sock is not None:
                sock.close()
            return

        try:
            while self.running:
                try:
                    raw_frame, _ = sock.recvfrom(65535)
                    self.evaluate_packet(ctx, raw_frame)
                except socket.timeout:
                    continue
                except Exception as exc:
                    self.log("FEHLER", iface, f"Sniff-Loop: {exc}")
                    time.sleep(0.5)
        finally:
            sock.close()

    def status_reporter(self) -> None:
        if STATUS_INTERVAL <= 0:
            return
        while self.running:
            time.sleep(STATUS_INTERVAL)
            if not self.running:
                break
            for iface, ctx in list(self.contexts.items()):
                self.log(
                    "STATUS",
                    iface,
                    f"packets={ctx.total_packets} alerts={ctx.total_alerts} "
                    f"beacon_flows={len(ctx.beacon_detector.timestamps)} "
                    f"fanout_sources={len(ctx.proto_detector.fanout_ports)}",
                )

    def stop(self, *_args) -> None:
        self.running = False

    def start(self) -> None:
        signal.signal(signal.SIGTERM, self.stop)
        signal.signal(signal.SIGINT, self.stop)

        threads: List[threading.Thread] = []
        for iface in self.interfaces:
            if os.path.exists(f"/sys/class/net/{iface}"):
                t = threading.Thread(target=self.sniff_interface, args=(iface,), daemon=True)
                t.start()
                threads.append(t)

        if STATUS_INTERVAL > 0:
            status_thread = threading.Thread(target=self.status_reporter, daemon=True)
            status_thread.start()

        while self.running:
            time.sleep(0.5)


if __name__ == "__main__":
    if os.geteuid() != 0:
        sys.stderr.write("Kern 2 benötigt Root-Rechte (AF_PACKET / ioctl).\n")
        sys.exit(1)
    engine = WaechterKern2(INTERFACES)
    engine.start()
