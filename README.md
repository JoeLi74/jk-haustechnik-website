# Website Klapproth Haustechnik GmbH

Schlichte, statische Website aus reinem HTML und CSS. Kein Framework, kein Build-Schritt,
keine Datenbank: Dateien bearbeiten, auf GitHub speichern, fertig. Veröffentlicht wird
automatisch über **GitHub Pages**.

## Aufbau

| Datei / Ordner        | Inhalt                                                        |
|-----------------------|---------------------------------------------------------------|
| `index.html`          | Startseite (Visitenkarte)                                     |
| `impressum.html`      | Impressum (Pflichtseite)                                      |
| `datenschutz.html`    | Datenschutzerklärung (Pflichtseite)                           |
| `themen/`             | Vorbereitete Themenseiten, **noch nicht aktiv** (siehe unten) |
| `css/style.css`       | Gestaltung: Farben, Schrift, Abstände                         |
| `img/logo.svg`        | Logo als Vektorgrafik (gestochen scharf in jeder Größe)       |
| `img/favicon.svg`     | „jk“-Zeichen als Browser-Symbol                               |
| `img/logo.png`        | Logo als PNG (Original aus dem CI-Material)                   |
| `fonts/`              | Schrift Open Sans, lokal eingebunden (Lizenz: SIL OFL)        |
| `robots.txt`          | Hält Suchmaschinen von den Entwurfsseiten fern                |
| `CNAME`               | Eigene Domain für GitHub Pages (`www.jk-haustechnik.de`)      |
| `.github/workflows/pages.yml` | Veröffentlicht die Website automatisch              |
| `.github/dependabot.yml` | Schlägt Updates für die Veröffentlichung vor             |

## Corporate Design

- **Blau:** RGB 22 / 65 / 148 = `#164194` · CMYK 100/80/0/0 · Pantone 287 C · RAL 5002 Ultramarinblau
- **Silber:** heller Hintergrund `#e6e7ee` (Logodarstellung „auf Silber“)
- **Schrift:** Open Sans (wie auf Visitenkarte/Anzeige). Sie wird vom eigenen Server geladen,
  nicht von Google. Das ist datenschutzrechtlich wichtig.
- Die Farben stehen zentral oben in `css/style.css` unter `:root`.

## Vor der Veröffentlichung

Alle Stellen, die noch fehlen, sind gelb markiert (`class="platzhalter"`). Suchen nach
`platzhalter` in `impressum.html` und `datenschutz.html` und die Angaben eintragen, danach
die `<span class="platzhalter">…</span>`-Hülle entfernen.

## Inhalte ändern

Einfach die HTML-Datei in einem Texteditor öffnen (z. B. Visual Studio Code oder Notepad++),
Text ändern, speichern, auf GitHub übernehmen (oder direkt auf github.com über das
Stift-Symbol bearbeiten und *Commit changes* klicken). Telefonnummer und E-Mail stehen auf jeder Seite im Klartext
und können per Suchen/Ersetzen geändert werden.

## Themenseiten aktivieren

Vorbereitet sind Heizung, Wärmepumpe, Badezimmer, Lüftung und Photovoltaik in `themen/`.
Sie sind nirgends verlinkt und für Suchmaschinen gesperrt. Zum Aktivieren:

1. In der Themenseite den Text schreiben und den gelben Platzhalter entfernen.
2. In der Themenseite die Zeile `<meta name="robots" content="noindex, nofollow">` löschen.
3. In `index.html`, `impressum.html` und `datenschutz.html` den auskommentierten Block
   `NAVIGATION (noch nicht aktiv)` freischalten, also `<!--` und `-->` drumherum entfernen.
   Nicht gewünschte Themen einfach aus der Liste löschen.
   In `index.html` dann auch `class="startseite"` am `<body>` behalten, die Karte bleibt mittig.
4. In `robots.txt` die Zeile `Disallow: /themen/` löschen.

Eine neue Themenseite anlegen: eine vorhandene Datei in `themen/` kopieren, umbenennen
(nur Kleinbuchstaben, keine Umlaute, z. B. `solarthermie.html`), Titel und Text anpassen
und in allen Navigationen ergänzen.

## Sicherheit

- Jede Seite enthält im `<head>` eine **Content-Security-Policy**. Sie erlaubt nur eigene Dateien
  (CSS, Bilder, Schrift) und blockiert Skripte, Formulare und Inhalte fremder Server.
  Deshalb wirken auch `style="…"`-Angaben im HTML nicht: Gestaltung immer in `css/style.css`.
  Wer später z. B. eine Karte oder ein Formular einbaut, muss diese Zeile auf der Seite anpassen
  (und die Datenschutzerklärung).
- Die GitHub Actions sind auf feste Versionen gesetzt. **Dependabot** schlägt monatlich Updates
  als Pull Request vor.

## Lokal ansehen

`index.html` per Doppelklick im Browser öffnen.

## Veröffentlichen über GitHub Pages

Jede Änderung auf dem Branch `main` wird automatisch veröffentlicht, meist innerhalb von
ein bis zwei Minuten. Den Verlauf siehst du im Reiter **Actions** unter
„Website veröffentlichen“. Dort kannst du über **Run workflow** auch von Hand neu veröffentlichen.
Veröffentlicht werden nur die Website-Dateien; `README.md` und `.github/` bleiben auf GitHub.

Die E-Mails (info@jk-haustechnik.de) laufen weiter über DomainFactory. Nur die Website liegt bei GitHub.

**Einmalig einrichten**

1. Repository öffentlich machen (bei einem kostenlosen GitHub-Konto nötig):
   *Settings > General > ganz unten „Danger Zone“ > Change visibility > Make public*.
2. *Settings > Pages > Build and deployment > Source*: **GitHub Actions** wählen.
3. *Settings > Pages > Custom domain*: `www.jk-haustechnik.de` eintragen, *Save*.
4. DNS bei DomainFactory (Kundenmenü > Domains > jk-haustechnik.de > DNS-Einstellungen):

   | Name / Host | Typ   | Wert                  |
   |-------------|-------|-----------------------|
   | `www`       | CNAME | `joeli74.github.io.`  |
   | `@` (leer)  | A     | `185.199.108.153`     |
   | `@` (leer)  | A     | `185.199.109.153`     |
   | `@` (leer)  | A     | `185.199.110.153`     |
   | `@` (leer)  | A     | `185.199.111.153`     |

   Vorhandene andere A-Einträge (und AAAA-Einträge) für `@` und `www` entfernen.
   **MX-Einträge und alles rund um E-Mail nicht anfassen.**
5. Wenn GitHub unter *Settings > Pages* „DNS check successful“ zeigt (kann einige Stunden
   dauern): Haken bei **Enforce HTTPS** setzen.

Wenn die Domain einmal wechselt, in `CNAME` und unter *Settings > Pages > Custom domain* ändern.
