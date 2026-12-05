# Website Klapproth Haustechnik GmbH

Schlichte, statische Website aus reinem HTML und CSS. Kein Framework, kein Build-Schritt,
keine Datenbank: Dateien bearbeiten, auf den Webspace hochladen, fertig.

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
Text ändern, speichern, hochladen. Telefonnummer und E-Mail stehen auf jeder Seite im Klartext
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

## Lokal ansehen

`index.html` per Doppelklick im Browser öffnen.

## Veröffentlichen über cPanel „Git Version Control“ (Standard)

DomainFactory holt sich den Code selbst von GitHub. Was veröffentlicht wird, steht in
`.cpanel.yml` (nur die Website-Dateien, nach `public_html`).

**Einmalig einrichten**

1. cPanel > *Sicherheit > SSH-Zugriff > SSH-Schlüssel verwalten > Neuen Schlüssel generieren*.
   Name `id_rsa` lassen, Typ RSA 4096, **kein** Passwort. Danach den Schlüssel unter
   *Öffentliche Schlüssel* autorisieren und mit *Anzeigen/Herunterladen* den öffentlichen
   Schlüssel (beginnt mit `ssh-rsa`) kopieren.
2. GitHub > Repository > *Settings > Deploy keys > Add deploy key*: Titel „DomainFactory“,
   Schlüssel einfügen, *Allow write access* **nicht** ankreuzen.
3. cPanel > *Dateien > Git™ Version Control > Erstellen*:
   - *Klonen eines Repositorys*: an
   - Klon-URL: `git@github.com:JoeLi74/jk-haustechnik-website.git`
   - Repository-Pfad: z. B. `repositories/jk-haustechnik-website` (**nicht** `public_html`)
   - Name: `jk-haustechnik-website`
4. Repository *Verwalten > Pull or Deploy > Deploy HEAD Commit*.

**Nach jeder Änderung**

cPanel > *Git™ Version Control > Verwalten > Pull or Deploy*:
erst *Update from Remote*, dann *Deploy HEAD Commit*.

## Alternative: Hochladen per FTPS (GitHub Actions)

Derzeit nur von Hand startbar (*Actions > Run workflow*). Der Workflow lädt die Website per
FTPS zu DomainFactory hoch (`.github/workflows/deploy.yml`). Für automatisches Hochladen bei
jedem Push dort die Zeilen unter `push:` wieder einkommentieren. Hochgeladen werden nur geänderte Dateien; `README.md` und
`.github/` bleiben auf GitHub. Den Verlauf siehst du im Reiter **Actions**, dort kannst du
den Upload über **Run workflow** auch von Hand starten.

Einmalig einzurichten unter **Settings > Secrets and variables > Actions > New repository secret**:

| Secret           | Inhalt                                                          |
|------------------|-----------------------------------------------------------------|
| `FTP_SERVER`     | FTP-Server aus dem DomainFactory-Kundenmenü bzw. cPanel         |
| `FTP_USERNAME`   | FTP-Benutzername                                                |
| `FTP_PASSWORD`   | FTP-Passwort                                                    |
| `FTP_SERVER_DIR` | optional, Zielordner mit `/` am Ende, Standard `./public_html/` |

Solange die Secrets fehlen, wird der Upload übersprungen.
