# HausPilot Premium Website

## Upload auf GitHub Pages

1. ZIP entpacken.
2. Den Inhalt des Ordners `hauspilot_premium_site` in dein GitHub Repository hochladen.
3. Wichtig: `index.html`, `style.css`, `script.js`, `assets/`, `impressum.html` und `datenschutz.html` müssen direkt im Hauptordner des Repositorys liegen.
4. GitHub → Settings → Pages → Deploy from branch → Branch: `main` → Folder: `/root` → Save.
5. 1–3 Minuten warten und die veröffentlichte URL öffnen.

## Logo

Das neue Logo liegt hier:

- `assets/hauspilot-logo.svg`
- `assets/hauspilot-mark.svg`

Das originale generierte PNG liegt, falls vorhanden, hier:

- `assets/hauspilot-logo-original.png`

## Fotos ersetzen

Servicebilder:

- `assets/img/service-haus-objekt.jpg`
- `assets/img/service-renovierung.jpg`
- `assets/img/service-kuechen-moebel.jpg`
- `assets/img/service-fenster-tueren.jpg`
- `assets/img/service-garten.jpg`
- `assets/img/service-reinigung.jpg`
- `assets/img/service-naturstein.jpg`
- `assets/img/service-projekt.jpg`

Galeriebilder:

- `assets/img/gallery-1.jpg` bis `assets/img/gallery-9.jpg`

Wenn du echte Bilder mit denselben Dateinamen hochlädst, musst du am HTML nichts ändern.

## Kontaktformular

Das Formular öffnet aktuell automatisch eine vorbereitete E-Mail an:

`kontakt@hauspilot.de`

Wenn du eine andere E-Mail willst, ersetze in `script.js` und `index.html` die Adresse.

## WhatsApp

Ersetze in `index.html`:

`https://wa.me/490000000000`

durch deine Nummer im internationalen Format, zum Beispiel:

`https://wa.me/491701234567`

## Rechtliches

`impressum.html` und `datenschutz.html` sind Platzhalter. Vor öffentlicher Werbung echte Daten eintragen und rechtlich prüfen lassen.
