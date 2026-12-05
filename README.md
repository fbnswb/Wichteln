# Familien-Wichteln 🎄

Eine kleine Wichtel-App (Secret Santa) als einzelne HTML-Datei. Kein Server, keine Anmeldung, keine Daten werden gespeichert.

## Funktionen

- Teilnehmer eintragen (mindestens 3) und optional Ausschlussregeln festlegen (z. B. Ehepartner ziehen sich nicht).
- Budget und Datum der Bescherung angeben.
- **Vor Ort:** Alle ziehen nacheinander auf einem Gerät.
- **Aus der Ferne:** Für jede Person eine fertige WhatsApp/SMS-Nachricht mit persönlichem Geheim-Link kopieren. Der Versender sieht dabei niemanden im Klartext.

## Nutzen

Am einfachsten über GitHub Pages: Repository → Settings → Pages → „Deploy from a branch“, Branch `main`, Ordner `/ (root)`. Danach läuft die App unter `https://fbnswb.github.io/Wichteln/`.

Lokal geht es auch: `index.html` im Browser öffnen. Dann enthalten die Nachrichten statt eines Links einen Code, den man unten auf der Seite unter „Hier einlösen“ eingibt.

## Gut zu wissen

- Die Auslosung ist fair: Jede erlaubte Zuordnung ist gleich wahrscheinlich (Fisher-Yates mit `crypto.getRandomValues`).
- Die Geheim-Links sind **verschleiert, nicht verschlüsselt**. Man sieht den Namen nicht versehentlich, aber wer den Quellcode liest, könnte einen fremden Link bewusst entschlüsseln.
- Tailwind wird per CDN geladen. Das reicht für den Familiengebrauch, ist aber nicht für große Produktivseiten gedacht.
