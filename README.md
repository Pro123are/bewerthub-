# BewertHub – Firmenbewertungsplattform

Eine vollständige, browserbasierte Bewertungsplattform für Firmen – ohne Backend, ohne Datenbank. Alles läuft direkt im Browser.

## Live-Demo

Einfach `index.html` im Browser öffnen – fertig.

Oder über GitHub Pages hosten (kostenlos):
1. Repository auf GitHub erstellen
2. `index.html` hochladen
3. Unter **Settings → Pages → Branch: main** aktivieren
4. Deine Seite ist unter `https://DEIN-USERNAME.github.io/REPO-NAME` erreichbar

---

## Features

### Für Besucher
- Alle Firmen durchsuchen und Bewertungen lesen
- Statistiken: Gesamtanzahl Firmen, Bewertungen, Mitglieder

### Für registrierte Benutzer
- Konto erstellen (Name, E-Mail, Passwort)
- Neue Firmen eintragen (Name, Branche, Beschreibung, Website)
- Bewertungen schreiben (1–5 Sterne, Kategorie, Freitext)
- Bewertungen anderer liken oder disliken
- Kommentare unter Bewertungen schreiben (mit optionaler Sternebewertung)

### Admin-Bereich
| Zugangsdaten | Wert |
|---|---|
| Benutzername | `Admin64` |
| Passwort | `Noah-DB-23!` |

**Dashboard**
- Live-Statistiken (Benutzer, gesperrte Konten, Firmen, Bewertungen)
- Aktivitätsprotokoll (letzte 30 Aktionen)

**Benutzerverwaltung**
- Benutzer sperren / entsperren
- Benutzer löschen (inkl. aller Bewertungen)

**Bewertungsmoderation**
- Alle Bewertungen einsehen
- Filtern nach: Alle / 1–2 Sterne / Meist geliked / Neueste
- Unangemessene Bewertungen löschen

**Firmenverwaltung**
- Alle eingetragenen Firmen verwalten
- Firmen löschen (inkl. aller zugehörigen Bewertungen)

---

## Technologie

| | |
|---|---|
| Frontend | Reines HTML5 + CSS3 + Vanilla JavaScript |
| Backend | Keines – läuft komplett im Browser |
| Datenbank | `localStorage` (Daten bleiben im Browser gespeichert) |
| Abhängigkeiten | Keine – keine npm, keine Frameworks |
| Dateigröße | ~35 KB (eine einzige HTML-Datei) |

---

## Installation

### Option 1 – Direkt öffnen
```
index.html herunterladen → Doppelklick → fertig
```

### Option 2 – GitHub Pages (empfohlen)
```bash
git init
git add .
git commit -m "Initial commit: BewertHub"
git branch -M main
git remote add origin https://github.com/DEIN-USERNAME/bewerthub.git
git push -u origin main
```
Dann unter **Settings → Pages** aktivieren.

### Option 3 – Lokaler Server
```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

---

## Datenspeicherung

Alle Daten (Benutzer, Firmen, Bewertungen) werden im `localStorage` des Browsers gespeichert unter dem Schlüssel `bewerthub_v4`.

> **Hinweis:** Daten sind nur im jeweiligen Browser gespeichert. Für eine echte Multi-User-Plattform wäre ein Backend (z. B. Supabase, Firebase) nötig.

---

## Admin-Zugangsdaten ändern

In `index.html` die Zeilen suchen und anpassen:

```javascript
const ADMIN_USER = 'Admin64';
const ADMIN_PW   = 'Noah-DB-23!';
```

---

## Lizenz

MIT – frei verwendbar, veränderbar und weitergebbar.
