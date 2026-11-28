## 0. Einordnung & Abgrenzung zu 3D XPoint (Intel Optane)

`latticeglass-ssd` ist konzeptionell ein spezialisierter Re-Launch der **3D-Crosspoint-Speicherarchitektur** (Chalkogenid-Phase-Change-Memory + OTS-Selektor), wie sie Intel und Micron unter dem Namen **Optane** (2015–2022, ca. 7 Mrd. USD Investment) entwickelt haben. Optane scheiterte wirtschaftlich nicht an der Speicherphysik, sondern an der Marktpositionierung: zu teuer pro GB gegenüber 3D-NAND und zu langsam als direkter Ersatz für DRAM.

Dieses Repository ist als eigenständiges, fachfremdes Forschungs- und Konzeptionsprojekt angelegt – bewusst außerhalb der sonstigen Arbeitsgebiete –, um die Architektur als offene Anregung zu dokumentieren und durch öffentliche Offenlegung als **Prior Art** gegen einseitige Patentblockaden abzusichern.

### Worin sich LatticeGlass bewusst unterscheidet
* **CXL-First-Architektur (`CXL.mem` / `CXL.cache`)** statt reiner Block-Storage-Positionierung (Nutzung der CXL-2.0/3.0-Infrastruktur für byte-adressierbaren Persistent Memory, KI-Kontextspeicher und In-Memory-Datenbanken).
* **Hybrides BMG/Kupfer-Gehäuse** (eisenbasiertes amorphes Metall / Bulk Metallic Glass als hochsteife, korrosionsbeständige Außenhülle kombiniert mit einem Kupfer-Inlay für Wärmespreizung und HF-/EMI-Abschirmung).
* **Optionale photonische Kopplungsebene** (`Si3N4`-Wellenleiter & WDM-Auslese) als langfristige Forschungsoption für optische Kurzstrecken-Interconnects.
* **Offene Veröffentlichung als Prior Art** auf GitHub ohne Anspruch auf ein fertiges Serienprodukt.

### Worin sich LatticeGlass nicht unterscheidet
* Es gelten exakt dieselben thermodynamischen, materialwissenschaftlichen und wirtschaftlichen Grenzen: kritische Abkühlraten beim amorphen Einfrieren, Widerstandsdrift der amorphen Phase, *Thermal Crosstalk* bei engen Zellabständen sowie hohe Wafer-NRE-Kosten bei geringen Stückzahlen.
* Alle technischen und wirtschaftlichen Kennzahlen in diesem Dokument sind **Forschungs- und Entwicklungszielwerte**, keine serienmäßig validierten Messwerte.

---

## 1. Gesamtsystem-Architektur (6-Ebenen-Aufbau)

* **1a. Host (Block) – PCIe Gen5 / Gen6 PHY:** NVMe 2.x Standard-Protokoll | Klassischer Block-Speicher für OS, Workstations & Server ohne GC-Mikroruckler | Status: Machbar (COTS-Standard).
* **1b. Host (Memory) – CXL 2.0 / 3.0 PHY:** `CXL.mem` & `CXL.cache` (DAX) | Byte-adressierbarer Persistent RAM ohne Block-Layer-Overhead | Status: Spezifiziert (Ökosystem vorhanden, PCM-Produkte fehlen).
* **2. Steuerlogik – LatticeGlass Multi-Core SoC:** ASIC / CMOS-under-Array, LDPC-ECC, BIST | Pulsformung (SET/RESET), paralleles Bank-Forming (BIST), Drift-Kompensation, Wear-Leveling | Status: Machbar (hoher Firmware-/ECC-Aufwand).
* **3. Speicherkern – 3D-Crosspoint-Gitter (4–16 Layer):** Dotierte Chalkogenid-PCM (z. B. N/Sc-GST) + OTS-Selektor | Atomare Gitterordnung: Kristallin = `1` (niederohmig), Amorph = `0` (hochohmig); OTS blockiert Sneak Paths | Status: Kritisch: 4 Layer = Optane-Niveau; 16 Layer = unbewiesener Prozess.
* **4. Thermische Schicht – Mikrothermische Entkopplung & Spreizung:** Niedrig-k-Isolator (`SiO2`/`Si3N4`) + Cu-Inlay + Hochleistungs-TIM | Sichert Abkühlrate >= 10^8 K/s (Ziel) für amorphes Einfrieren; begrenzt *Thermal Crosstalk* | Status: Offener Risikopunkt (Kern-Validierung in M2).
* **5. Struktur & Kühlung – Hybrides BMG/Kupfer-Gehäuse:** Außenhülle: Fe-BMG (Tg > 380 °C); Innen: Cu-Inlay | Außen: verzugsfreie Mechanik, Korrosionsschutz; Innen: Wärmespreizung & HF/EMI-Schirmung | Status: Machbar (<= 2–8 mm Wandstärke; +/- 50 µm Struktur, engere Passflächen).
* **6. Erweiterung (Opt.) – Photonische Kopplungsebene:** `Si3N4`-Wellenleiter, Ringresonatoren, WDM | Optisches Auslesen/Schalten über Brechungsindex- und Transmissionsänderung | Status: Reine Forschungsoption (nicht im Basis-BOM enthalten).

### Physikalische Speicherzustände & Schaltlogik

* **Logische `1` (SET):** Geordnetes Kristallgitter | Puls: moderater Heizpuls (Tc < T < Tm), ca. 30–100 ns | Widerstand: niederohmig (ca. 1–10 kOhm) | Hinweis: N/Sc/C-Dotierung stabilisiert Kristallisation & erhöht Datenerhalt.
* **Logische `0` (RESET):** Amorph / glasartig (ungeordnet) | Puls: kurzer Schmelzpuls (T > Tm, 10–20 ns) + Quench-Abkühlung | Widerstand: hochohmig (ca. 1–10 MOhm; Faktor 100–1.000x) | Hinweis: Abkühlrate >= 10^8 K/s nötig; Widerstandsdrift via Referenz-Zellen & ECC.
* **Lesen (READ):** Zustand bleibt unverändert | Puls: Niedrigenergie-Puls unterhalb OTS-Schwellspannung & Tc | Signal: Widerstandsmessung (Array < 150 ns) | Hinweis: Kein destruktives Auslesen; optional optische Transmissionsmessung.

---

## 2. 6-Stufen-Herstellungsprozess (End-to-End)

* **Stufe 1 – Legierungssynthese & Master Alloy:** Vakuum-Induktionsschmelzen & Schutzgas-Synthese | Dotierte GST-Legierung; Fe-BMG (Serie) / Zr-BMG (Prototyp) | Ziel: PCM-Reinheit > 99,999 %; BMG-Tg > 380 °C | Risiko: Kristallisationskeime -> Schutzgas-Atmosphäre & zertifizierte Targets.
* **Stufe 2 – Wafer-Fertigung & 3D-Crosspoint:** PVD/Sputtern, ALD, Lithografie, RIE-Ätzen, CMP | CMOS-under-Array, W/TiN-Leitungen, OTS-Selektor, PCM, `SiO2`/`Si3N4` | Ziel: 4–8 Layer (Baseline) bis 16 Layer; homogene OTS-Schwellspannung | Risiko: *Thermal Crosstalk* & Ätzschäden -> Niedrig-k-Isolation & konservative Dichte.
* **Stufe 3 – Hybride BMG-Gehäusefertigung:** Thixotropes Spritzgießen (Fe-BMG) + Einlegen Cu-Inlay | Fe-BMG-Granulat + sauerstofffreies Kupfer (OFHC) | Ziel: +/- 50 µm Wandtoleranz (2 mm); feinbearbeitete Kontaktflächen | Risiko: Ferromagnetismus von Fe-BMG -> Cu-Inlay schirmt HF-Leitungen (PCIe/CXL) ab.
* **Stufe 4 – Forming & Zell-Kalibrierung:** Automatisierte Test- & BIST-Pulssequenzen | Speicher-Dies + Calibration-Map in Controller-SRAM/Flash | Ziel: Gleichmäßige SET/RESET-Fenster & Drift-Tabellen | Risiko: Hohe Testzeitkosten -> Paralleles Bank-Forming direkt über Controller-BIST.
* **Stufe 5 – Packaging, Bonding & Thermik:** Flip-Chip- / Hybrid-Bonding, TIM-Auftrag, Gehäusemontage | High-Speed-PCB (PCIe 5/6 / CXL), Cu-Inlay, Phase-Change-TIM, Fe-BMG | Ziel: Niederinduktive Leitungen; minimaler Kontaktwärmewiderstand | Risiko: Lokale Hotspots -> Getrennte thermische Pfade für Controller und PCM-Dies.
* **Stufe 6 – Endprüfung, Burn-In & Freigabe:** Klimakammer- & Dauerlasttest (-40 °C bis +85 °C) | Fertiges M.2-, EDSFF- oder CXL-AIC-Modul | Ziel: BER sicher innerhalb LDPC-ECC-Korrekturfenster | Risiko: Frühausfälle unter Dauerlast -> Gestaffeltes Burn-In-Screening.

---

## 3. Leistungsdaten & Systemvergleich (v3 – Bereinigt)

Die unrealistische Angabe „bis zu 1.000x geringere Leselatenz als NAND“ wurde gestrichen. Zudem wird strikt zwischen der **Array-/CXL.mem-Latenz** (ohne Block-Protokoll-Overhead) und der **NVMe-Systemlatenz** unterschieden.

* **Speicherprinzip:** NAND: Elektronenladung in Isolationsfallen | LatticeGlass: Atomare Gitterordnung (kristallin vs. amorph) | DDR5: Ladung in Kondensatoren | Kein Tunneloxid-Verschleiß; Widerstandsdrift wird per ECC/Kalibrierung kompensiert.
* **Datenerhalt (Retention):** NAND: Nicht-flüchtig (ca. 1–10 Jahre) | LatticeGlass: Nicht-flüchtig (> 10 Jahre bei <= 85 °C) | DDR5: Flüchtig (Millisekunden) | Abhängig von Aktivierungsenergie der dotierten PCM-Schicht.
* **Leselatenz (NVMe-Pfad):** NAND: 50–100 µs | LatticeGlass: 1–5 µs (Systemziel) | DDR5: — | Faktor 10–50x schneller als NAND (Optane-P5800X-Größenordnung).
* **Leselatenz (CXL.mem / Array):** NAND: — | LatticeGlass: 150–400 ns (On-Die / CXL-Ziel) | DDR5: 10–15 ns (intern) | Ohne Block-Layer-Overhead, aber durch CXL-Controller & Switch begrenzt.
* **Schreiblatenz (typisch):** NAND: 100–500 µs (inkl. Block-Verwaltung) | LatticeGlass: 100–500 ns (In-Place-Overwrite) | DDR5: 10–15 ns | Kein vorheriges Block-Löschen nötig; Quench-Kühlung bestimmt Mindestzeit.
* **Sequenzieller Durchsatz:** NAND: 12–14,5 GB/s (PCIe 5.0 x4) | LatticeGlass: 14 GB/s (PCIe 5) bis 28+ GB/s (PCIe 6 / CXL) | DDR5: 50–100+ GB/s | Durch Host-Bus-Breite und parallele Speicherkanäle begrenzt.
* **Random 4K IOPS:** NAND: 1,5–2,5 Mio. IOPS | LatticeGlass: 2–5 Mio. IOPS (Zielwert) | DDR5: CPU-Bus-limitiert | Kein Einbruch durch Garbage Collection unter Dauer-Random-Write.
* **Schreib- / Löschlogik:** NAND: Blockweises Löschen vor Neubeschreiben | LatticeGlass: In-Place-Overwrite (zellgenau) | DDR5: Direktes Überschreiben | Eliminiert Write-Amplification durch internes Block-Kopieren.
* **Zyklenfestigkeit (Endurance):** NAND: 600–3.000 Zyklen (TLC) | LatticeGlass: 10^5–10^6 Schaltzyklen (Ziel) | DDR5: > 10^15 Zyklen | 2–3 Größenordnungen über NAND, aber klar unter DRAM.
* **Kapazität pro Modul:** NAND: 1–8 TB (M.2) / bis 64 TB (U.2) | LatticeGlass: 1 TB (Baseline 4–8 Layer) / 2–4 TB (Multi-Die EDSFF) | DDR5: 16–256 GB pro DIMM | Bei 4–8 Layern liegt ein einzelnes Die bei ca. 128–256 GB (wie Optane).
* **Betriebstemperatur:** NAND: 0 °C bis +70 °C | LatticeGlass: -40 °C bis +85 °C | DDR5: 0 °C bis +85 °C | Fe-BMG (Tg > 380 °C) + Cu-Inlay bietet hohe mechanische & thermische Reserve.

### Systemanbindungs-Profile
* **Modus A – High-Speed NVMe-SSD (M.2 2280 / U.2):** PCIe Gen5/Gen6 x4, NVMe 2.x; Einsatz als extrem latenzarmes System- und Datenbanklaufwerk ohne Garbage-Collection-Mikroruckler.
* **Modus B – CXL Persistent Memory (AIC / EDSFF E1.S / E3.S):** CXL 2.0/3.0 (`CXL.mem` & `CXL.cache`), DAX-fähig (Direct Access); Einsatz für große KI-Kontextfenster, In-Memory-Datenbanken und RAM-Pool-Erweiterung.
* **Modus C – Dual-Namespace Hybrid (EDSFF E3.S):** Gleichzeitige Bereitstellung eines byte-adressierbaren `CXL.mem`-Pools und eines klassischen NVMe-Volumes auf demselben Modul.

---

## 4. Kosten- & Stücklistenkalkulation (BOM v3) – 1-TB-Referenzmodul

Da 4–8 Layer realistisch ca. 128–256 GB pro Speicher-Die ergeben, basiert die Stückliste auf einem **1-TB-Referenzmodul** (4–8 Dies im Multi-Die-Stack; ein 4-TB-Modul erfordert die vierfache Die-Menge im EDSFF/AIC-Formfaktor). Ein MPW-Shuttle (450.000 €) deckt nur den CMOS-Controller ab; ein eigener Chalkogenid-PCM/OTS-Prozess erfordert dedizierte Anlagen (**2,0–5,0 Mio. € NRE**, Kalkulationsmittelwert: **3,5 Mio. €**).

### Modell-Parameter (1-TB-Referenzmodul)
* **Referenzkapazität:** 1.024 GB (1 TB; 4–8 Layer Multi-Die-Package, z. B. 8 Dies à 128 GB)
* **NRE CMOS-Controller (MPW-Shuttle & Masken):** 450.000 €
* **NRE PCM/OTS-Prozess & Anlagen-Setup:** 3.500.000 € (Spanne: 2,0–5,0 Mio. €)
* **Amortisationsvolumen Großserie:** 100.000 Stück
* **Ziel-Verkaufsmarge (Faktor auf Stückkosten):** 1,85x

### Kostenaufstellung nach Fertigungsstufe
* **1a. NRE CMOS-Controller (MPW-Shuttle):** Prototyp: 450.000 € | Pilot (1.000 Stk.): 120,00 € | Großserie (100.000+ Stk.): 4,50 € | Hinweis: Prototyp = Gesamt-MPW; Serie = volle Umlage auf 100.000 Stk.
* **1b. NRE PCM/OTS-Prozess & Tooling:** Prototyp: 3.500.000 € | Pilot (1.000 Stk.): — (F&E-Invest) | Großserie (100.000+ Stk.): 35,00 € | Hinweis: Mittelwert aus 2–5 Mio. €; in Pilotserie nicht voll umlegbar (sonst +3.500 €/Stk.).
* **2. 3D-Crosspoint-Speicher-Dies (1 TB):** Prototyp: 25.000 € | Pilot (1.000 Stk.): 240,00 € | Großserie (100.000+ Stk.): 95,00 € | Hinweis: 4–8 Dies à 128–256 GB; erfordert stabilen Wafer-Yield (> 75 %).
* **3. Controller-SoC & High-Speed-PCB:** Prototyp: 18.000 € | Pilot (1.000 Stk.): 48,00 € | Großserie (100.000+ Stk.): 20,00 € | Hinweis: PCIe Gen5/6 + CXL-PHY + mehrlagige HF-Platine.
* **4. Hybrides Gehäuse (Fe-BMG + Cu-Inlay):** Prototyp: 35.000 € | Pilot (1.000 Stk.): 26,00 € | Großserie (100.000+ Stk.): 9,00 € | Hinweis: Prototyp: Werkzeug/Zr-BMG; Serie: Spritzguss Fe-BMG + eingepresstes Cu-Inlay.
* **5. Packaging, Bonding & Thermik-TIM:** Prototyp: 12.000 € | Pilot (1.000 Stk.): 18,00 € | Großserie (100.000+ Stk.): 6,00 € | Hinweis: Niederinduktives Multi-Die-Bonding & Phase-Change-TIM.
* **6. Forming, Kalibrierung & Endtest:** Prototyp: 10.000 € | Pilot (1.000 Stk.): 22,00 € | Großserie (100.000+ Stk.): 7,00 € | Hinweis: Paralleles Bank-Forming über Controller-BIST senkt Prüfzeit.
* **Summe Herstellkosten (COGS):** Prototyp: 4.050.000 € (inkl. Voll-NRE) | Pilot (1.000 Stk.): 474,00 € (ohne Prozess-NRE) | Großserie (100.000+ Stk.): 176,50 € (inkl. NRE-Umlage) | Hinweis: Ohne Prozess-NRE-Umlage liegt die reine BOM in Großserie bei 141,50 €/Stk.
* **Stückkosten pro Gigabyte (EUR / GB):** Pilot (1.000 Stk.): 0,463 €/GB | Großserie (100.000+ Stk.): 0,172 €/GB (0,138 €/GB exkl. NRE) | Hinweis: Enterprise-NAND ca. 0,06–0,10 €/GB; DDR5 ca. 2,50–4,00 €/GB.
* **Kalkulierter Ziel-UVP (Faktor 1,85x):** Pilot (1.000 Stk.): 876,90 € | Großserie (100.000+ Stk.): 326,53 € | Hinweis: Positioniert sich preislich zwischen Enterprise-NVMe-SSD und DDR5-RAM.

### Wirtschaftliches Fazit
* Ohne eigene Fab-Infrastruktur (2–5 Mio. € Prozess-NRE) ist das Projekt nicht darstellbar – außer durch Lizenzierung oder Nutzung bestehender Foundry-PCM-Prozesse.
* Bei 176,50 € Herstellkosten für 1 TB (ca. 0,17 €/GB) in Großserie ist LatticeGlass teurer als NAND, aber deutlich günstiger als DDR5-RAM – was die wirtschaftliche Nische für CXL-Persistent-Memory adressiert.

---

## 5. Priorisierte Experiment-Matrix & Abbruchkriterien (Stage-Gate)

Bevor größere Budgets in Wafer-Masken fließen, müssen vier physikalische und fertigungstechnische Gate-Experimente bestanden werden:

* **Prio 1 – Thermisches Quench-Experiment (Einzelzelle):** Ziel: Nachweis einer lokalen Abkühlrate >= 10^8 K/s beim RESET-Puls an dotierter GST-Zelle ohne Nachbarzell-Kristallisation | Abbruchkriterium (Kill-Switch): Gemessene Abkühlrate < 10^7 K/s oder unkontrolliertes *Thermal Crosstalk* im Nachbar-Pitch.
* **Prio 2 – 4-Layer-Crosspoint-Testchip (MPW/Lab):** Ziel: Stabiles SET/RESET-Widerstandsverhältnis > 100x über mindestens 10^5 Zyklen; funktionierende OTS-Selektion | Abbruchkriterium (Kill-Switch): Widerstandsverhältnis fällt < 10x nach < 100 Zyklen oder OTS-Leckstrom verursacht Sneak-Path-Fehler.
* **Prio 3 – Hybrides Fe-BMG / Cu-Inlay-Gehäuseteil:** Ziel: Spritzguss-Wandstärke 2 mm mit <= +/- 50 µm Struktur-Toleranz; keine HF-Signalstörung durch Cu-Inlay-Schirmung | Abbruchkriterium (Kill-Switch): Verzug/Toleranz > +/- 200 µm oder messbare EMI-Einkopplung auf PCIe-Gen5-Testleitungen.
* **Prio 4 – Wafer-Yield- & Kosten-Sensitivitätsmodell:** Ziel: Integration realer Optane-/PCM-Yield-Kurven aus Fachliteratur in das BOM-Modell (`sim/cost_yield_model.py`) | Abbruchkriterium (Kill-Switch): Break-Even-Stückkosten liegen selbst bei 80 % Yield über 0,50 €/GB (kein Markt-Case gegen CXL-DRAM).

---

## 6. Projekt-Roadmap & GitHub-Repository-Struktur (`latticeglass-ssd`)

### Meilensteinplan

* **M1 – Spezifikation v3:** Ehrliche Einordnung, 1-TB-Baseline, NRE-Split & Hybrid-BMG-Konzept | Abhängigkeiten: Konsens Review-Runde 1–3 | Status: Erreicht (diese Version).
* **M2 – Thermik-Validierung:** Experimenteller Nachweis der Quench-Rate (>= 10^8 K/s) & Thermal-Crosstalk-Simulation | Abhängigkeiten: M1 | Status: Offen.
* **M3 – 4-Layer-Prototyp:** Erster funktionaler 4-Layer-Crosspoint-Testchip (GST + OTS) | Abhängigkeiten: M2 bestanden | Status: Offen.
* **M4 – Hybrid-BMG-Gehäuse:** Spritzguss-Muster (Fe-BMG + Cu-Inlay) inkl. 3D-Toleranz- und HF/EMI-Messung | Abhängigkeiten: M1 | Status: Offen.
* **M5 – Yield-Kostenmodell:** Vollständiges Python-Kostenmodell mit Literatur-Yield-Kurven & CXL-TCO-Vergleich | Abhängigkeiten: M2, M3 | Status: Offen.

### Repository-Struktur

```text
latticeglass-ssd/
├── README.md                        # Gesamtspezifikation v3, Einordnung & Schnellübersicht
├── LICENSE                          # CERN-OHL-P v2 (Hardware) / CC-BY 4.0 (Dokumentation)
├── REVIEW_LOG.md                    # Protokoll der wechselseitigen Prüfungen (Nutzer <-> Grok <-> Gemini)
├── ROADMAP.md                       # Meilensteine M1–M5 & Stage-Gate-Abbruchkriterien
├── docs/
│   ├── 01-system-architecture.md    # 6-Ebenen-Architektur, 4–16 Layer & CXL/NVMe-Trennung
│   ├── 02-manufacturing-process.md  # 6-Stufen-Prozesskette inkl. Fe-BMG + Cu-Inlay
│   ├── 03-host-interfaces.md        # NVMe 2.x vs. CXL 2.0/3.0 (CXL.mem / CXL.cache)
│   ├── 04-photonics-extension.md    # Optionale Si3N4-Photonik-Kopplung (Forschungsoption)
│   ├── 05-thermal-and-materials.md  # Quench-Rate >= 10^8 K/s, Drift & Hybrid-Gehäuse
│   └── 06-cost-and-bom-model.md     # 1-TB-BOM, NRE-Split (450k MPW + 3,5M Prozess) & UVP
├── hardware/
│   ├── spec-m2-2280.yaml            # Steckbrief Workstation/Desktop (1 TB NVMe)
│   └── spec-cxl-edsff.yaml          # Steckbrief Server/KI (1–4 TB Multi-Die CXL/EDSFF)
└── sim/
    ├── pulse_thermal_model.py       # Simulation SET/RESET-Puls & Quench-Abkühlung
    └── cost_yield_model.py          # Sensitivitätsanalyse Wafer-Yield vs. NRE-Amortisation

---

## Autoren & Offenlegung (Prior Art)

* **Konzept, Initiierung & Projektleitung:** Wieland Hoffmann (`@Skforge2026`)
* **Technische Ausarbeitung, Systemmodellierung & Review:** Konsolidiert im iterativen Wechselspiel zwischen **Wieland Hoffmann**, **Grok (xAI)** und **Gemini (Google)**
* **Veröffentlichungszweck:** Offene Spezifikation & Forschungsanregung (Prior Art) | Stand: November 2026 (Version v3)
* **Lizenzhinweis:** Dokumentation freigegeben unter **CC-BY 4.0**; Hardware- und Architekturkonzepte offen gelegt unter **CERN-OHL-P v2** zur freien Nutzung durch Forschung und Industrie.
