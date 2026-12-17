# Karteikarten

Eine Lern-App für Karteikarten im Stil von Anki, gemacht fürs iPad, die im Browser läuft und sich wie eine App auf den Home-Bildschirm legen lässt.

- **Karten aus Vorlesungsunterlagen:** PDF, Fotos von Folien oder Text hochladen. Claude schlägt Frage-Antwort-Karten vor, du prüfst sie und übernimmst sie.
  - **Kostenlos über den Claude-Chat:** In der App „Prompt kopieren“, im Claude-Chat mit den Unterlagen einfügen, Antwort zurück in die App kopieren. Kein API-Schlüssel nötig.
  - **Direkt in der App:** mit eigenem API-Schlüssel, abgerechnet nach Verbrauch.
- **Verteilte Wiederholung:** Zufällige Reihenfolge, schwierige Karten kommen früher und öfter (SM-2-Verfahren mit „Nochmal / Schwer / Gut / Leicht“).
- **Fächer:** Ein Fach gezielt, mehrere gemischt oder alles querbeet lernen.
- **Offline:** Lernen funktioniert ohne Internet. Nur das Erstellen mit Claude braucht eine Verbindung.

## Einrichtung

1. **GitHub Pages einschalten:** Im Repository unter *Settings → Pages* bei *Source* „Deploy from a branch“ wählen, Branch `main`, Ordner `/ (root)`, speichern. Nach ein bis zwei Minuten ist die App unter `https://<benutzername>.github.io/<repository>/` erreichbar.
2. **Aufs iPad:** Die Adresse in Safari öffnen, auf *Teilen → Zum Home-Bildschirm* tippen.
3. **API-Schlüssel (optional, nur für die Erstellung direkt in der App):** In der [Anthropic Console](https://console.anthropic.com/settings/keys) einen Schlüssel anlegen und Guthaben aufladen. In der App unter *Einstellungen* eintragen. Abgerechnet wird nach Verbrauch, getrennt von einem Claude-Abo.

## Wo die Daten liegen

Karten und Lernstand liegen nur im Browser-Speicher des Geräts (IndexedDB), nicht auf GitHub und nicht auf einem Server. Der API-Schlüssel bleibt ebenfalls auf dem Gerät und wird nur an `api.anthropic.com` gesendet.

- Mach ab und zu unter *Einstellungen → Sichern* eine Sicherung, z. B. in iCloud Drive.
- Wenn du Safari-Websitedaten löschst, sind die Karten weg. Dann hilft nur die Sicherung.
- Eine Sicherung aus der Claude-Version der App kannst du unter *Einstellungen → Sicherung als Text einfügen* übernehmen.

## Technik

Eine einzelne `index.html` ohne Build-Schritt. Im Ordner `vendor/` liegen das [Anthropic TypeScript SDK](https://github.com/anthropics/anthropic-sdk-typescript) 1.15.0 (als Browser-Bundle) und [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174. `sw.js` sorgt für den Offline-Betrieb.
