**Autoren:** Mit echter Teamarbeit zusammengestellt von **Gemini** (Google), **Grok** (xAI) und dem **biologischen Kern Wieland Hoffmann**

## 1. Kurzbeschreibung des Veto-Mechanismus

Der Wächter trennt Erkennung, Paket-Drop und physische Trennung der Netzwerkschnittstelle:

- **Erkennungskern 1 (`waechter_kern1_grobfilter.py` + `waechter_lauscher.py`):** Erfasst Verkehr über `AF_PACKET`-Raw-Sockets (Ethernet → IPv4 → TCP/UDP) auf der konfigurierten Schnittstelle (z. B. `enp5s0` oder `eno2`) und prüft Ports sowie Byte-/Text-Signaturen. Alltagsports (`22`, `53`, `80`, `443`, `8080`) sind ausgeschlossen; `445`, `1900` (SSDP/UPnP) und `6667` sind an Payload-Treffer gekoppelt. Ein Thread-Lock und eine Sperrzeit (`15 s`) verhindern Log-Fluten.
- **Erkennungskern 2 (`waechter_kern2_anomalie.py`):** Ergänzt verhaltens- und merkmalbasierte Prüfungen (Shannon-Entropie, EWMA/Z-Score-Baselines, C2-Beaconing mit LRU-Begrenzung, DNS-Tunneling, TCP/IP-Anomalien, Port-Fan-out sowie `/proc`-Korrelation auf `memfd:`, `/tmp/`, `/var/tmp/` oder `/dev/shm/`) mit isolierten Zuständen pro Interface und `SIGTERM`-Behandlung.
- **Veto- und Trennpfad:** Bei einem Veto wird die Schnittstelle in der `nftables`-Tabelle `netdev waechter_veto` (`veto_flag`, Typ `ifname : verdict`) per `AF_NETLINK` (`NFT_MSG_NEWELEM`) verworfen und direkt per `ioctl` (`SIOCSIFFLAGS`, `IFF_UP` löschen) heruntergefahren (`DOWN`). Im Standardbetrieb von Kern 2 ist der Auto-Kill deaktiviert (`WAECHTER_AUTO_KILL=0` / Dry-Run), bis Schwellenwerte für die Umgebung kalibriert sind.
- **Dual-OS- / Log-Pfade:** Beim Wechsel zwischen zwei Betriebssystemen auf dem Rechner bleiben die doppelten Log-Ausgaben und Pfade (`waechter_alarm.log` unter `~/Schreibtisch` bzw. `~/Desktop` sowie `waechter_malware.log`) bewusst erhalten, damit Protokolle ohne Abschneiden weiter nutzbar sind.

---

## 2. Optimierungskette mit Latenzen

Für die Auslösung des Hardware-/Interface-Vetos wurde der Steuerpfad schrittweise beschleunigt:

1. **`modprobe` (Kernel-Modul-Laden):** Höchste Latenz durch Modul-Setup/Abhängigkeiten im Kernel-Space; ungeeignet für zeitkritische Sofort-Vetos im laufenden Betrieb.
2. **`ioctl` (`SIOCSIFFLAGS`):** Direkter Systemaufruf auf einem Socket-Deskriptor ohne Subprozess-Overhead; schaltet das Interface physisch `DOWN` (in Kern 2 als direkter Kernel-Aufruf umgesetzt).
3. **`nft`-CLI (`nft add element ...`):** Spürbarer Overhead durch Prozessstart, Parser und Netlink-Serialisierung in der CLI gegenüber einem direkten Netlink-Aufruf.
4. **`AF_NETLINK` (`NFT_MSG_NEWELEM` in `veto_flag` + `ioctl` `SIOCSIFFLAGS`):** Schnellster und reproduzierbarster Pfad ohne CLI-Subprozess; setzt den `nftables`-Verdict direkt im Kernel und trennt das Interface unmittelbar danach.

---

## 3. Messprotokoll

### Veto-Messläufe (`pop-os`, Schnittstelle `enp5s0`, `0000:05:00.0`)

Beide Läufe nutzten denselben Pfad (`AF_NETLINK` `NFT_MSG_NEWELEM` in `veto_flag` + `ioctl` `SIOCSIFFLAGS`) mit `METASPLOIT_SHELL_PORT:4444,SIMULATED_MALWARE_TEST` (`UDP` Port `4444`):

| Lauf | Zeitstempel | Host / Interface | Grund / Signatur | Veto-Ergebnis | Latenz (`ns`) | Latenz (`ps`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Lauf 1 | `2026-12-09 14:26:33.260` | `pop-os` / `enp5s0` | `METASPLOIT_SHELL_PORT:4444,SIMULATED_MALWARE_TEST` | `netlink_nft_drop+ioctl_down:enp5s0 (Veto zuerst)` | `65.347 ns` | `65.347.000 ps` |
| Lauf 2 | `2026-12-09 15:00:04.644` | `pop-os` / `enp5s0` | `METASPLOIT_SHELL_PORT:4444,SIMULATED_MALWARE_TEST` | `netlink_nft_drop+ioctl_down:enp5s0 (Veto zuerst)` | `68.728 ns` | `68.728.000 ps` |

- **Mittelwert:** ca. `67.037,5 ns` (~`67 µs` in der Auswertung / ~`0,067 ms`; im Bereich ~`0,065–0,069 ms` pro Auslösung).
- **Hinweis zum Netzwerkpfad:** Ein externer Testversuch über ein separates Netz und den Router (`192.168.178.1`) auf die öffentliche IP `89.12.163.77` (Port `4444`) wurde ohne Port-Weiterleitung am Router verworfen; der Veto-Pfad wurde direkt auf `pop-os` (`enp5s0`) verifiziert.

### Wiederherstellung und Funktionsprüfung

Nach dem Veto-Test wurde `enp5s0` (`0000:05:00.0`) über `/home/cloud/Desktop/karte_wiederherstellen.sh` wiederhergestellt:

- **Schnittstelle:** `enp5s0` wieder `UP` (`00:a0:c9:26:1f:18`).
- **IPv4 & Routing:** `192.168.178.29/24` aktiv, `default via 192.168.178.1` und `192.168.178.0/24` gesetzt.
- **Erreichbarkeit:** Gateway `192.168.178.1` mit `0 %` Paketverlust (`2` gesendet, `2` empfangen, ca. `0,729 ms` Mittelwert); öffentliche IPv4 `89.12.163.77` bestätigt.

---

## 4. Relevante Code-/Skript-Pfade und Persistenz

- **Grobfilter (Kern 1):** `/home/cloud/Desktop/hpc_quellcodes/waechter_kern1_grobfilter.py` (inkl. `GROB_PORTS`, `GROB_SIGNATUREN`, `GrobFilterKern1.pruefe_event`, `_ermittle_alarm_pfad` und `SPERRZEIT_SEKUNDEN = 15.0`)
- **Live-Lauscher (Kern 1):** `waechter_lauscher.py` (konfigurierbare Schnittstelle wie `eno2` oder `enp5s0`, Übergabe an `pruefe_event`)
- **Anomalie-Detektor (Kern 2):** `waechter_kern2_anomalie.py` (konfigurierbar über `WAECHTER_INTERFACES`, `WAECHTER_AUTO_KILL`, `WAECHTER_KILL_SCORE`, `WAECHTER_ALERT_SCORE`, `WAECHTER_FANOUT_THRESHOLD`, `WAECHTER_ENTROPY_MAX_BYTES`, `WAECHTER_STATUS_INTERVAL`)
- **Wiederherstellungsskript:** `/home/cloud/Desktop/karte_wiederherstellen.sh`
- **Beweisprotokoll & Alarm-Logs:** `/home/cloud/Desktop/waechter_veto_beweis/waechter_veto_beweis.md`, `/home/cloud/Desktop/waechter_malware.log`, `~/Schreibtisch/waechter_alarm.log` bzw. `~/Desktop/waechter_alarm.log`
- **Systemd-Persistenz:** `waechter-veto.service` (sowie parallel `waechter-kern2.service` mit Root-Rechten für `AF_PACKET` / `ioctl`)
