# Federschrift auf iPad & iPhone

iPads können keine APKs installieren. Federschrift läuft dort als **Web-App**: einmal online stellen,
dann können alle sie über Safari auf den Home-Bildschirm legen – mit eigenem Icon, im Vollbild und auch offline.

## 1. Kostenlos online stellen (einmalig, mit GitHub)
1. Auf github.com ein neues **öffentliches** Repository anlegen, z. B. `federschrift`.
2. „Add file → Upload files“ und **alle Dateien aus diesem Ordner** hochladen (index.html, sw.js, manifest.webmanifest, die Icons).
3. Im Repository: **Settings → Pages** → bei „Branch“ `main` und `/ (root)` wählen → **Save**.
4. Nach 1–2 Minuten steht oben der Link, z. B. `https://DEINNAME.github.io/federschrift/`.
5. Diesen Link an deine Freunde schicken.

## 2. Auf dem iPad installieren (macht jeder Freund selbst)
1. Link in **Safari** öffnen.
2. Auf **Teilen** (Quadrat mit Pfeil) tippen → **„Zum Home-Bildschirm“** → **Hinzufügen**.
3. Federschrift über das neue Icon starten – läuft wie eine normale App, auch ohne Internet.

## Offline benutzen
- **Einmal mit Internet öffnen** (am besten direkt nach dem Hinzufügen zum Home-Bildschirm). Dann erscheint „✓ Federschrift ist jetzt auch offline nutzbar“.
- Danach läuft alles ohne Internet: Schreiben, Handschriften zeichnen, Papier wählen, PDF/Bild exportieren.
- Unter **Einstellungen → Offline** steht, ob die App offline bereit ist.
- Updates kommen automatisch, sobald das iPad wieder online ist („Neue Version ist da → Neu laden“).

## Gut zu wissen
- Mit dem **Apple Pencil** lassen sich die Buchstaben besonders schön zeichnen.
- Jeder hat seine eigenen Handschriften und Dokumente – alles bleibt nur auf dem eigenen Gerät.
  Zum Übertragen: auf dem Startbildschirm das Ordner-Symbol → „Sichern“ / „Laden“.
- **Exportieren:** „Teilen“ öffnet das iPad-Teilen-Menü (Fotos, Dateien, AirDrop, WhatsApp …).
- Updates: Wenn du eine neue `index.html` hochlädst, bekommen alle die neue Version beim nächsten Öffnen mit Internet.
  Erhöhe dann in `sw.js` die Versionsnummer (z. B. `federschrift-v3` → `v4`).
- Wichtig: Die Web-App immer über das Home-Bildschirm-Icon öffnen. Safari und das Icon haben getrennte Speicher.
