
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
