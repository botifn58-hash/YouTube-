# YouTube Comment Assistant

Eine lokal startbare Web-Anwendung zum Beobachten von YouTube-Kanälen, Vorbereiten von Kommentaren und Veröffentlichen nach ausdrücklicher Bestätigung. Sie verwendet HTML/CSS/JavaScript, Node.js/Express, Google OAuth 2.0 und YouTube Data API v3.

## Funktionen

- Google-OAuth-Anmeldung mit deinem Google-/YouTube-Konto.
- Kanäle suchen, der persönlichen Beobachtungsliste hinzufügen und wieder entfernen.
- Neueste 20 Uploads je Kanal einschließlich Videos und Shorts anzeigen.
- Uploads alle fünf Minuten prüfen und neue Uploads als Hinweise anzeigen.
- Kommentare bearbeiten, bis zu 50 Vorlagen speichern/einfügen/löschen und den Verlauf einsehen.
- Keine automatische Veröffentlichung. Der Kommentar wird erst nach Auswahl, Klick und Bestätigungsdialog gesendet.

## Voraussetzungen

- Node.js 18 oder neuer und npm.
- Google-Konto mit YouTube-Kanal.
- Google-Cloud-Projekt mit YouTube Data API v3 und OAuth-Client-ID.

## Lokal starten

```bash
git clone https://github.com/botifn58-hash/YouTube-.git
cd YouTube-
npm install
cp .env.example .env
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Trage die Ausgabe in `SESSION_SECRET` und die OAuth-Daten in `.env` ein. `.env` wird durch `.gitignore` ausgeschlossen.

Google konfigurieren:

1. YouTube Data API v3 aktivieren.
2. OAuth-Zustimmungsbildschirm erstellen und dein Konto als Testnutzer hinzufügen.
3. OAuth-Client Typ **Webanwendung** erstellen.
4. Weiterleitungs-URI `http://localhost:3000/auth/google/callback` eintragen.
5. Scopes `youtube.readonly` und `youtube.force-ssl` anfordern/zulassen.

Dann:

```bash
npm run check
npm start
```

Öffne `http://localhost:3000`.

## Google OAuth

Trage in `.env` ein:

```env
GOOGLE_CLIENT_ID=deine-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=dein-client-secret
SESSION_SECRET=langer-zufallswert
BASE_URL=http://localhost:3000
GOOGLE_CALLBACK_URL=http://localhost:3000/auth/google/callback
NODE_ENV=development
```

Der OAuth-Callback muss in Google Cloud exakt übereinstimmen. Das Backend speichert Tokens in der Server-Sitzung. GitHub Pages ist kein Backend und kann keine OAuth-Tokens oder YouTube-Kommentare sicher verarbeiten.

## GitHub speichern

```bash
git status
git add index.html style.css script.js server.js package.json .env.example .gitignore README.md
git commit -m "Build YouTube Comment Assistant"
git push origin main
```

Committe niemals `.env`, OAuth-Geheimnisse oder Sitzungstokens.

## Sicherheit

- Kein Passwort wird gespeichert.
- OAuth-Geheimnis und Tokens werden nicht ans Frontend ausgeliefert.
- Kommentare werden nur durch Klick und bestätigten Dialog veröffentlicht.
- Sitzungen verwenden `HttpOnly`, `SameSite=Lax` und in Produktion `Secure`.
- Der Express-MemoryStore ist nur für lokale Entwicklung geeignet. Für Produktion einen persistenten Store und verschlüsselte Token-Speicherung verwenden.

## Fehler

- `redirect_uri_mismatch`: Callback in Google und `.env` exakt angleichen.
- `access_denied`: Testnutzer oder Berechtigungen prüfen.
- `quotaExceeded`: YouTube-API-Kontingent prüfen.
- `401/403`: Anmeldung erneuern und OAuth-Berechtigungen bestätigen.
