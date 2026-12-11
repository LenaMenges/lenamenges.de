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

## Was noch fehlt

1. **E-Mail-Adresse anlegen** (Lena). Eine eigene Adresse nur für die Webseite, nicht die private.
   - Entweder eine Adresse auf der eigenen Domain (z. B. `kontakt@lenamenges.de`). Dafür braucht es
     einen Mail-Anbieter bzw. eine Weiterleitung und MX-Einträge bei INWX.
   - Oder ein neues Konto bei einem Freemail-Anbieter.
2. **Adresse eintragen** in `datenschutz/index.html`. Sie steht dort zweimal als
   `[E-Mail-Adresse]`, im `mailto:`-Link und im sichtbaren Text. Danach den HTML-Kommentar
   „PLATZHALTER“ darüber löschen.
3. **Öffentliches GitHub-Repo** `LenaMenges/lenamenges.de` anlegen und diesen Ordner pushen.
   Es muss öffentlich sein, weil GitHub Pages bei kostenlosen Konten nur dann geht. Es steht
   nichts Geheimes drin.
4. **GitHub Pages einschalten**: Branch `main`, Ordner `/`, Custom Domain `lenamenges.de`.
   GitHub legt dabei eine Datei `CNAME` im Repo an.
5. **DNS bei INWX** (Lena): A-Einträge für die Hauptdomain (`@`, ohne Subdomain) auf
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   (die Parking-IP `185.181.104.242` dafür entfernen). Für `www` einen CNAME auf
   `lenamenges.github.io`. `*.home` und `home` bleiben unverändert.
6. **HTTPS**: Wenn das DNS greift, in den Pages-Einstellungen „Enforce HTTPS“ anhaken
   (das Zertifikat kann ein paar Minuten bis Stunden dauern).
7. **Prüfen**: `https://lenamenges.de` und `https://lenamenges.de/datenschutz` laden von außen
   (z. B. am Handy im Mobilfunknetz). In der Google Cloud Console muss dann nichts mehr
   geändert werden, die Links im Branding stimmen bereits.

Ein Impressum ist nicht nötig, solange die Seite rein privat bleibt (nichts verkauft, keine
journalistischen Inhalte). Kommt später mehr dazu, das noch einmal prüfen.
