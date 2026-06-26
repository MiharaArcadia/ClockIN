# ClockIn – Projektkontext für Claude Code

> Diese Datei fasst zusammen, was bisher mit Claude (claude.ai) an diesem Projekt erarbeitet wurde, damit Claude Code nahtlos weiterarbeiten kann. Lies diese Datei zuerst, bevor du Änderungen vorschlägst.

---

## Was ist ClockIn?

Ein kommerzielles Windows-Desktop-SaaS-Produkt (Electron + React) für kleine Gesundheits-/Wellness-Praxen (Heilpraktiker, Ernährungsberater, kleine Therapiepraxen, typischerweise 1-15 Mitarbeiter). Kombiniert zwei Dinge, die bisher kein Wettbewerber zusammen anbietet:

1. **HR/Operations**: Mitarbeiter-Zeiterfassung, Dienstplan, Vertragsverwaltung
2. **Kunden-/Patientenverwaltung**: Therapieverlauf-Visualisierung (Ringdiagramme für Körperwerte), Terminverwaltung, Rechnungsstellung nach §14 UStG, Dokumentenverwaltung

War vorher unter dem Namen "SoBest" – das Rebranding zu "ClockIn" ist abgeschlossen, **keine SoBest-Reste mehr im Code verwenden**.

Zielmarkt: ~150.000 Praxen in Deutschland. Kerndifferenzierung: kein Konkurrent verbindet Mitarbeiterverwaltung + Patientenakte in einem Tool.

---

## Tech-Stack & Architektur

- **Electron + React**, Master/Client-Architektur:
  - **Master**: Eine Installation pro Praxis, läuft mit eingebettetem Express-Server (Port 3737), hält Daten lokal als JSON-Datei
  - **Client**: Pollt Master alle 12 Sekunden, puffert offline
- **Lokal-first**: Keine Cloud-Pflicht für Praxisdaten – nur Lizenzierung/Updates würden zentral laufen (noch nicht gebaut, nur konzipiert)
- Hauptdatei: `master/src/App.js` (~1.700 Zeilen, ein einziges großes React-File mit allen Komponenten)
- Branding-Farben: Blau `#1565C0` / Orange `#f59e0b`
- Tagline: *"Ihr Team. Ihre Patienten. Ein System."*

### Projektstruktur
```
sobest-v5/
├── master/
│   ├── src/App.js          ← Hauptcode, fast alles ist hier drin
│   ├── src/index.js
│   ├── electron/main.js    ← Express-Server, DB-Dateizugriff, IPC-Handler
│   ├── electron/preload.js ← contextBridge, exposed als window.sb
│   └── package.json        ← appId: de.clockin.master, productName: "ClockIn Master"
├── client/
│   ├── src/App.js
│   ├── electron/main.js
│   ├── electron/preload.js
│   └── package.json        ← appId: de.clockin.client, productName: "ClockIn Client"
```

### Build-Befehl (Windows)
```
npm install
npm run dist
```
Das führt aus: `react-scripts build` → kopiert `electron/main.js` + `preload.js` nach `build/` → `electron-builder`

**Kritische Build-Regel**: `author` MUSS auf package.json Top-Level stehen, NIEMALS im `build`-Block (electron-builder bricht sonst).

---

## Aktueller Funktionsumfang (alles implementiert)

### Mitarbeiterverwaltung
- PIN-Login (4-stellig), Rollen: admin/employee/service
- Digitale Stempeluhr mit Live-Anzeige
- Dienstplan: vollständig skalierend (flex:1+overflow:auto), eigene Schichttypen konfigurierbar, Schichttausch mit Genehmigung
- Mitarbeiterverträge (Vertragsart, Wochenstunden, Urlaubstage, Gehalt admin-only, Befristung) – automatische Übernahme in Urlaubskonto/Dienstplan-Kontingent
- Abwesenheitsverwaltung (Urlaub/Krank/Überstundenausgleich/Sonderurlaub)
- Auto-Logout, individuelle Stempel-Toleranzen
- Admin-Broadcast-Nachrichten
- CSV/Excel-Export

### Kunden-/Patientenverwaltung
- **Flexibles Label-System**: Setup-Wizard fragt bei Erstinstallation "Kunden oder Patienten?" ab (`db.settings.akteLabel` = `'kunde'|'patient'|null`), Helper-Funktion `akteLabels()` liefert dynamische Texte überall in der App. Später in Einstellungen änderbar.
- 5-Tab-Akte: Übersicht | Besuche | Termine | Dokumente | Zahlung/RG
- **TherapieRing-Komponente** (Canvas-basiert): Ringdiagramme für Gewicht/Körperfett/Muskelanteil/BMI/Bauchumfang/Körpergröße mit Differenzanzeige + Verlaufschart, Zeitraum-Filter
- Rechnungsmodul §14 UStG: automatische Rechnungsnummern (`RG-2026-001`), MwSt 19/7/0%, PDF/Druckausgabe mit Logo
- Dokumentenverwaltung, Zahlungsverwaltung, Terminverwaltung mit Dashboard-Direktlink

### Lizenzsystem (zuletzt gebaut, Stand dieser Datei)
- **Offline-validierbar, kein Server nötig**: Format `CLOCKIN-<PLAN>-<PAYLOAD8>-<PAYLOAD8>-<CHECK4>`, SHA-256-Prüfsumme via Web Crypto API
- Drei Pläne: **Solo** (29€, nur Kundenakte+Export+Settings), **Praxis** (49€, + Dienstplan/Mitarbeiter, max 3 Clients), **Team** (79€, alles, max 7 Clients)
- `LicenseGate`-Screen vor allem anderen (auch vor Setup-Wizard) – Schlüssel eingeben ODER "Demo-Modus" (alle Module sichtbar, gelber Banner)
- `LicenseExpired`-Screen bei Ablauf: Read-Only-Modus statt Aussperren (Daten bleiben sichtbar, Speichern blockiert mit Toast-Hinweis)
- Sidebar blendet automatisch nicht-erlaubte Module je nach Plan aus (`allowedModules` in `AdminShell`)
- Settings-Tab hat 🔑 Lizenz-Card zum Anzeigen/Ändern des Schlüssels
- `generateLicenseKey(plan, datum, kundenSeed)` Funktion existiert im Code zum Selbst-Generieren von Test-Keys

**Test-Keys (gültig bis 2027-06-15):**
- Solo: `CLOCKIN-S-000C2GWN-TESTKUND-E476`
- Praxis: `CLOCKIN-P-000C2GWN-TESTKUND-997B`
- Team: `CLOCKIN-T-000C2GWN-TESTKUND-AE68`

### Werkseinstellung / Test-User
- `SEED_USERS`: 3 Admins (Maria Schmidt/1111, Thomas Müller/2222, Sabine Wagner/3333) + 9 Mitarbeiter (Jan Becker/1001 bis Felix Bauer/1009)
- `loadAll()` merged fehlende Seed-User per ID in bestehende Daten, ohne PINs/Inhalte zu überschreiben – wichtig bei wiederholten Builds
- Factory-Reset-Button in Settings (rote Card, Doppelbestätigung) → IPC `db-factory-reset` löscht die komplette lokalen DB-Datei (`clockin-master.json` unter `%APPDATA%\ClockIn Master\`), App reloaded danach in den Ursprungszustand

---

## Bekannte Stolperfallen (aus der Entwicklungshistorie)

1. **AppData-Persistenz**: Wenn der Electron-`productName` sich ändert, bleiben alte AppData-Ordner bestehen und können als "Phantom-Testdaten" erscheinen. Lösung war hier: Rebranding SoBest→ClockIn erzwingt neuen, leeren AppData-Pfad. Bei zukünftigen Produktnamen-Änderungen denselben Effekt erwarten.
2. **Template-Literals in JSX-Style-Props mit verschachtelten Klammern** sind eine häufige Babel-Fehlerquelle (z.B. `` width:`${Math.max(...)}px` `` mit unausgeglichenen Klammern im Ausdruck) – im Zweifel auf reine JS-Zahlenwerte statt Template-Strings in `style={{}}` ausweichen.
3. **Seed-Daten-Updates greifen nicht automatisch**: Wenn `SEED_USERS` im Code geändert wird, aber `sb_users` in der lokalen DB schon existiert, greift der alte Stand. `loadAll()` hat deshalb eine Merge-Logik (fehlende IDs ergänzen), aber bei strukturellen Änderungen ggf. Werkseinstellung-Reset nötig.
4. **Klammern-Balance-Checks**: Bei Bearbeitung von `App.js` immer auf Balance von `{}`, `()`und `<Card>`/`</Card>` prüfen – das File ist groß genug, dass manuelle str_replace-Fehler (fehlende Closing-Tags) leicht passieren.

---

## Was noch NICHT gebaut ist (aus der Geschäftsstrategie, siehe `/clockin-strategie/`)

- Zentraler Lizenzserver (aktuell nur offline-validierbar, kein Online-Check/Aktivierungstracking)
- Update-Server für Electron `autoUpdater`
- Backup-Export-Feature ("Backup jetzt erstellen" Button)
- Intelligentes Dashboard mit regelbasierten Hinweisen (z.B. "Rechnung X seit Y Tagen offen")
- Marketing-Website (nur als Strategie/Wireframe dokumentiert, kein Code)
- Automatische Dokumentenanalyse, Patientenakten-Zusammenfassungen (KI-Features, nur konzipiert)

Eine vollständige 15-Teile-Geschäftsstrategie (Marktanalyse, Pricing, Branding, Website, Branchenstrategie, Social Media, SEO, Vertrieb, SaaS-Infrastruktur, KI-Roadmap, Content-Pläne, Monetarisierung, Agenten-Konzept, Roadmap, finale Prioritäten) liegt als Markdown-Dateien vor – falls vorhanden, im Ordner `clockin-strategie/` neben diesem Projekt.

---

## Arbeitsweise, die sich bewährt hat

- Große Features werden in Teilstücken geschrieben und am Ende zusammengefügt (statt eine riesige `str_replace` auf einmal), das reduziert Fehlerquote
- Nach jeder größeren Änderung: Klammern-Balance-Check (Python-Skript, das Strings/Templates/Kommentare herausfiltert, bevor `{`/`}`/`(`/`)` gezählt werden)
- Vor Code-Änderungen kurz klären: was genau soll sich ändern, gibt es Plan-Abhängigkeiten (z.B. "soll Feature X nur im Team-Tarif sichtbar sein?")
