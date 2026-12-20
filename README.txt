MEIN LESETAGEBUCH – App-Paket
=============================

Inhalt: index.html (die App), manifest.webmanifest, sw.js (Offline-Funktion) und der Ordner icons (Pixelbuch-Symbol).
Alle Dateien und den Ordner "icons" brauchst du, bitte nichts umbenennen.

WICHTIG VORAB – DEINE BISHERIGEN DATEN
Die neue App läuft unter einer anderen Adresse als die Version bei Claude, deshalb startet sie leer.
1. Öffne die alte Version bei Claude, tippe unten auf "Backup / Import" und speichere die Datei (oder kopiere den Text).
2. Öffne die neue App und importiere dort dasselbe Backup.

WEG A: GitHub Pages (kostenlos)
1. Auf github.com ein Konto anlegen (falls noch nicht vorhanden).
2. Neues Repository anlegen, Sichtbarkeit "Public" (im Gratis-Tarif nötig). Wähle einen unauffälligen Namen.
3. "Add file" > "Upload files": alle Dateien UND den Ordner icons hochladen (am Computer einfach per Drag & Drop) und speichern ("Commit").
4. Repository > Settings > Pages: Source = "Deploy from a branch", Branch = "main", Ordner = "/ (root)", speichern.
5. Nach ein paar Minuten steht oben die Adresse: https://DEIN-NAME.github.io/REPOSITORY-NAME/

WEG B: Netlify Drop (meines Wissens ebenfalls kostenlos, ohne Git)
Den entpackten Ordner auf die Seite app.netlify.com/drop ziehen. Du bekommst eine zufällige Adresse.

AUF DEM HANDY INSTALLIEREN
- iPhone: Adresse in Safari öffnen > Teilen-Symbol > "Zum Home-Bildschirm".
- Android: Adresse in Chrome öffnen > Menü (drei Punkte) > "App installieren" bzw. "Zum Startbildschirm hinzufügen".
Danach startet die App über das Pixelbuch-Symbol im Vollbild und funktioniert auch offline.

DATENSCHUTZ
- Im Repository liegt nur der App-Code. Deine Bücher, Bewertungen usw. bleiben im Speicher deines Geräts.
- Die Seite ist öffentlich erreichbar, wer die Adresse kennt, sieht aber nur eine leere App.
- Lade niemals ein Backup deiner Daten ins Repository hoch.
- Die Daten gelten pro Gerät und Browser. Auf mehreren Geräten: per Backup/Import übertragen.
- Löschst du die Browserdaten oder die App, sind die Daten weg. Mach regelmäßig ein Backup.

UPDATES
Wenn du eine neue Version von mir bekommst, lade die Dateien erneut hoch (bestehende überschreiben). Beim nächsten Öffnen kann es einmal nötig sein, die App zweimal zu starten, bis die neue Version aktiv ist.

NEU: BUCH-SCANNER (Android/Chrome)
In der Bücherliste gibt es über dem + einen Scan-Button. Strichcode (ISBN) auf der Rückseite vor die Kamera halten, die App holt Titel, Autor, Seitenzahl, Genre und Cover aus Google Books bzw. Open Library. Alternativ die ISBN von Hand eingeben. Dafür braucht die App Internet und die Erlaubnis für die Kamera.
Danach prüfst du die Angaben und speicherst das Buch.
