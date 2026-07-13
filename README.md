# AliyaElegance Studio V1.2

Private PWA für iPhone/Smartphone und Desktop.

## V1.1 Funktionen
- Produktbild/Foto pro Artikel
- Bestand, verkauft, Status, Kategorie, Notizen
- Einkaufspreis, Verkaufspreis, Gebühren
- Gewinn pro Stück, Lagerwert EK, potenzieller Gewinn, realisierter Gewinn
- Low-Stock-Warnung pro Artikel
- Verkaufsjournal: Jeder Klick auf `+ Verkauft` schreibt einen Verkauf in das Journal
- Monatsübersicht mit verkauften Stück, Umsatz und Gewinn
- CSV Export für Artikel + Verkäufe
- Excel Export als `.xls` mit 3 Tabellenblättern: Artikel, Verkäufe, Monatsübersicht
- JSON Backup und Import
- Offlinefähige PWA-Struktur

## Datenhaltung
Die Daten werden lokal im Browser per IndexedDB gespeichert. Das kostet nichts und benötigt keinen laufenden Laptop/Server. Bitte regelmäßig Backup/Excel/CSV Export machen.

## iPhone Installation
1. Dateien statisch hosten, z. B. GitHub Pages / Netlify / Cloudflare Pages.
2. Link in Safari öffnen.
3. Teilen-Symbol antippen.
4. `Zum Home-Bildschirm` auswählen.
5. AliyaElegance Studio startet danach wie eine App.

## Hinweis zum Excel Export
Der Excel Export ist eine Excel-kompatible `.xls` Datei im XML-Spreadsheet-Format. Excel kann die Datei öffnen und anzeigen.


## V1.2 Branding
- AliyaElegance Name bereits überall gesetzt
- Logo im Header integriert
- PWA-Icons aus dem AliyaElegance Logo erzeugt
- Exportdateien heißen AliyaElegance_CSV, AliyaElegance_Excel und AliyaElegance_Backup
- Farbwelt auf Rosé/Creme/Champagner-Gold angepasst
