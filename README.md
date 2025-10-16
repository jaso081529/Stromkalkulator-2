# Stromkalkulation – Web-App

Eine **einfache, offline-fähige** Web-App zur Kalkulation von **Stromverbrauch, Kosten, PV-Einsparungen** und **Tarifvergleich** – ohne externe Abhängigkeiten.

## Features

- Tarif-Eingaben (Arbeitspreis, Grundpreis, brutto/netto-Option)
- Geräte-Liste mit beliebig vielen Geräten (Leistung, Menge, Nutzungsdauer)
- Live-Berechnung von kWh/Monat, Geräte-Kosten, Gesamtkosten
- Optionaler PV-Block (Eigenverbrauch + Einspeisevergütung)
- Zusammenfassung mit Monats- und Jahreswerten
- Tarifvergleich A vs. B für beliebige Zeiträume
- **Export/Import** (JSON) & **CSV-Export** (Geräteliste)
- Lokale Speicherung (localStorage)
- **Drucken als PDF** via Browser („Als PDF speichern“)
- Funktioniert komplett offline (auch via **GitHub Pages**)

## Nutzung lokal

1. ZIP aus dem Chat herunterladen und entpacken.
2. `index.html` doppelklicken – die App läuft im Browser (Chrome, Edge, Firefox, Safari).
3. Optional: Lesezeichen setzen oder „Zum Home-Bildschirm“ auf iOS/Android.

> Tipp: Die App speichert automatisch via **Speichern**-Button im Browser-Speicher (localStorage).

## Deployment auf GitHub Pages

1. Erstelle ein neues **öffentliches Repository** auf GitHub, z. B. `stromkalkulation-app`.
2. Lade die Dateien (`index.html`, `README.md`, `LICENSE`) hoch oder nutze `git`:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Stromkalkulation App"
   git branch -M main
   git remote add origin https://github.com/<DEIN_USERNAME>/stromkalkulation-app.git
   git push -u origin main
   ```
3. Aktiviere **GitHub Pages**:
   - Settings → **Pages** → Source: **Deploy from a branch**
   - Branch: `main`, Folder: `/root` → **Save**
4. Warte ein paar Sekunden, dann ist die App unter der GitHub-Pages-URL erreichbar.

> Änderungen später? Einfach neue Commits pushen – GitHub Pages aktualisiert automatisch.

## Deployment als Node/NGINX (optional, nicht nötig)

Weil die App rein statisch ist, reicht jedes statische Hosting (Netlify, Vercel, Cloudflare Pages, NGINX auf eigenem Server etc.).  
Stelle sicher, dass `index.html` aus dem Web erreichbar ist.

## Daten sichern / übertragen

- **Export JSON**: Button „Daten exportieren (JSON)“ → Datei speichern.  
- **Import JSON**: „JSON importieren“ → Datei auswählen.
- **CSV Export**: Geräte-Liste als CSV (Semikolon-getrennt).

## Hinweise / Grenzen

- Ergebnis-Genauigkeit hängt von deinen Eingaben ab (z. B. realer Nutzungsgrad, Standby).
- Komplexe Tarifmodelle (Staffeln, Zeitvarianten, Preisbremsen) sind hier **nicht** abgebildet.
- „Brutto/Netto“-Schalter ist ein Komfort-Feature; im Zweifel mit den Original-Konditionen gegenprüfen.

## Lizenz

MIT – siehe `LICENSE`.
