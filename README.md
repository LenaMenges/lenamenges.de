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
`<img src="/bild.svg" …>` auf `src="/foto.jpg"` ändern, dazu den `alt`-Text (kurze Beschreibung
des Bildes) und `width`/`height` (Pixelmaße des Fotos) anpassen. Große Fotos vorher auf etwa
1600 px Breite verkleinern. Die Seite passt das Bild selbst an die Bildschirmgröße an.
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
5. **DNS bei INWX** (Lena): A-Einträge für die Hauptdomain (`@`, ohne Subdomain) auf
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   (die Parking-IP `185.181.104.242` dafür entfernen). Für `www` den bisherigen Eintrag durch
   einen CNAME auf `lenamenges.github.io` ersetzen. `*.home` und `home` bleiben unverändert.
   Empfohlen: die Domain unter https://github.com/settings/pages verifizieren („Add a domain“;
   GitHub nennt einen TXT-Eintrag, der ebenfalls bei INWX eingetragen wird). Dann kann niemand
   sonst die Domain für eine eigene GitHub-Pages-Seite verwenden.
6. **HTTPS**: Wenn das DNS greift, in den Pages-Einstellungen „Enforce HTTPS“ anhaken
   (das Zertifikat kann ein paar Minuten bis Stunden dauern).
7. **Prüfen**: `https://lenamenges.de` und `https://lenamenges.de/datenschutz` laden von außen
   (z. B. am Handy im Mobilfunknetz). In der Google Cloud Console muss dann nichts mehr
   geändert werden, die Links im Branding stimmen bereits.

Ein Impressum ist nicht nötig, solange die Seite rein privat bleibt (nichts verkauft, keine
journalistischen Inhalte). Kommt später mehr dazu, das noch einmal prüfen.
