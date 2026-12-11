# lenamenges.de

Statische Webseite für `https://lenamenges.de`: ein Bild auf der Startseite und die
Datenschutzerklärung unter `/datenschutz`. Kein Build, keine Abhängigkeiten.

Hintergrund: Google verlangt die Seite für die OAuth-App **„Homelab Backup“** (Backup nach
Google Drive). Dort sind als Branding schon eingetragen: Startseite `https://lenamenges.de`,
Datenschutz `https://lenamenges.de/datenschutz`, autorisierte Domain `lenamenges.de`.

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite mit Bild und Link „Datenschutz“ |
| `bild.svg` | gezeichnetes Bild (auch Favicon); gegen ein eigenes Foto austauschbar |
| `datenschutz/index.html` | Datenschutzerklärung |
| `style.css` | gemeinsames Aussehen, hell/dunkel automatisch |

Lokal ansehen: `python -m http.server 8765 --directory website` (im Ordner `repos`),
dann http://localhost:8765.

## Bild austauschen

Eigenes Bild (z. B. `foto.jpg`) in diesen Ordner legen und in `index.html` die Zeile mit
`<img src="/bild.svg" …>` (oben im `<header class="hero">`) auf `src="/foto.jpg"` ändern, dazu den `alt`-Text (kurze Beschreibung
des Bildes) und `width`/`height` (Pixelmaße des Fotos) anpassen. Große Fotos vorher auf etwa
1600 px Breite verkleinern. Das Bild wird als Karte im Format 3:2 gezeigt (höchstens 640 px
breit). Hat das Foto ein anderes Format, in `style.css` bei `--h` das Verhältnis anpassen
(z. B. `* 3 / 4` für 4:3). Beim Scrollen fährt die Karte nach oben und bleibt dort ganz stehen,
der Text scrollt darunter.
Nach CSS-Änderungen in beiden HTML-Dateien die Zahl in `style.css?v=…` erhöhen, sonst zeigen
Browser noch die alte Datei.
Committen und pushen, nach ein bis zwei Minuten ist es online.

Fotos von anderen Personen oder fremde Bilder nur mit deren Erlaubnis bzw. passender Lizenz.

## Was noch fehlt

1. ~~E-Mail-Adresse anlegen~~ – erledigt 2026-12-11: eigenes Gmail-Konto nur für die Webseite.
2. ~~Adresse in `datenschutz/index.html` eintragen~~ – erledigt.
3. ~~Öffentliches GitHub-Repo `LenaMenges/lenamenges.de`~~ – erledigt 2026-12-11. Öffentlich,
   weil GitHub Pages bei kostenlosen Konten nur so geht. Commits laufen unter
   „Lena Menges“ mit der GitHub-noreply-Adresse (lokale Git-Konfiguration dieses Repos).
4. ~~GitHub Pages einschalten~~ – erledigt: Branch `main`, Ordner `/`, Custom Domain
   `lenamenges.de` (Datei `CNAME`).
5. ~~DNS bei INWX~~ – erledigt 2026-12-11: Hauptdomain A → `185.199.108.153`, `.109`, `.110`,
   `.111` (GitHub Pages), `www` CNAME → `lenamenges.github.io`, Parking-Wildcard `*` gelöscht.
   `*.home`/`home` (Heimserver, nur im WLAN), NS, SOA und der TXT `google-site-verification`
   (Search Console) bleiben.
6. ~~HTTPS~~ – erledigt: Zertifikat von GitHub (verlängert sich selbst), „Enforce HTTPS“ an,
   `http://` und `www` leiten auf `https://lenamenges.de` um.
7. ~~Prüfen~~ – erledigt: Startseite und `/datenschutz/` laden per HTTPS.
8. ~~Domain bei GitHub verifizieren~~ – erledigt 2026-12-11 (TXT-Eintrag
   `_github-pages-challenge-…` bei INWX, **nicht löschen**). Damit kann niemand sonst
   `lenamenges.de` für eine eigene GitHub-Pages-Seite verwenden.

Ein Impressum ist nicht nötig, solange die Seite rein privat bleibt (nichts verkauft, keine
journalistischen Inhalte). Kommt später mehr dazu, das noch einmal prüfen.
