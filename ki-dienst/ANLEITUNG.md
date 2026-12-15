# KI-Dienst für eigene Fragenkataloge einrichten

Damit Spieler im Menü unter „📚 Eigene Fragen“ Lernstoff hochladen können und eine KI daraus Quizfragen macht, braucht das Spiel einen kleinen Vermittlungsdienst. Er läuft kostenlos bei Cloudflare und nutzt das kostenlose Kontingent von Google Gemini. Der Schlüssel bleibt dabei geheim und steht nie im Spiel.

Dauer: etwa 15 Minuten. Kosten: keine, solange du bei Google **keine Zahlungsmethode** hinterlegst.

## Teil 1: Gemini-Schlüssel holen (Google)

1. Öffne https://aistudio.google.com und melde dich mit einem Google-Konto an.
2. Klicke auf **„Get API key“** und dann auf **„Create API key“**.
3. Kopiere den Schlüssel (eine lange Zeichenkette) und bewahre ihn kurz auf. Gib ihn niemandem und schick ihn auch nicht in den Chat.
4. **Wichtig:** Richte bei Google **kein Abrechnungskonto (Billing)** ein. Ohne Zahlungsmethode kann nichts kosten. Ist das Gratis-Kontingent aufgebraucht, sagt das Spiel einfach „für heute aufgebraucht“.

## Teil 2: Dienst bei Cloudflare anlegen

1. Erstelle ein kostenloses Konto auf https://dash.cloudflare.com/sign-up und bestätige deine E-Mail.
2. Gehe links zu **„Compute (Workers)“** bzw. **„Workers & Pages“** und klicke auf **„Create“**.
3. Wähle **„Start with Hello World!“**. Gib als Namen `vier-gewinnt-ki` ein und klicke auf **„Deploy“**.
4. Klicke auf **„Edit code“**. Lösche links den ganzen Beispielcode.
5. Öffne die Datei `worker.js` aus diesem Ordner:
   https://github.com/aspetsberger/vier-gewinnt/blob/main/ki-dienst/worker.js
   Klicke dort oben rechts auf das Kopier-Symbol („Copy raw file“) und füge alles im Cloudflare-Editor ein.
6. Klicke oben rechts auf **„Deploy“**.

## Teil 3: Schlüssel im Dienst hinterlegen

1. Geh zurück zur Übersicht deines Workers `vier-gewinnt-ki` und öffne **„Settings“** → **„Variables and Secrets“**.
2. Klicke auf **„Add“**:
   - Typ: **Secret**
   - Name: `GEMINI_KEY`
   - Wert: dein Gemini-Schlüssel aus Teil 1
3. Speichere mit **„Deploy“**.

## Teil 4: Adresse an Claude schicken

Ganz oben in der Übersicht deines Workers steht seine Adresse, etwa so:

`https://vier-gewinnt-ki.DEINNAME.workers.dev`

Öffne sie einmal im Browser. Erscheint `{"ok":true,...}`, läuft der Dienst. Schick mir diese Adresse (nur die Adresse, nicht den Schlüssel), dann trage ich sie im Spiel ein.

## Später anpassen (optional)

Unter „Variables and Secrets“ kannst du als **Text**-Variable einstellen:

| Name | Wofür | Standard |
|---|---|---|
| `GEMINI_MODEL` | Modell, das zuerst versucht wird (mehrere mit Komma). Ist es überlastet, weicht der Dienst automatisch auf andere kostenlose Flash-Modelle aus. | `gemini-flash-lite-latest` |
| `PER_HOUR` | Anfragen pro Gerät und Stunde | `6` |
| `ALLOWED_ORIGINS` | welche Seiten den Dienst nutzen dürfen (mit Komma getrennt) | `https://aspetsberger.github.io` |

Ändert sich deine Spiel-Adresse (zum Beispiel durch eine eigene Domain), trag die neue Adresse bei `ALLOWED_ORIGINS` ein.

## Gut zu wissen

- Im kostenlosen Angebot darf Google eingeschickte Texte zur Verbesserung seiner Dienste verwenden. Spieler sollten also keine privaten oder vertraulichen Unterlagen hochladen.
- Fertige Fragenlisten im Format `Frage | richtig | falsch | falsch | falsch` (eine Frage pro Zeile) übernimmt das Spiel auch ohne KI.

## Den Dienst aktualisieren

Wenn sich `worker.js` hier im Repository ändert, läuft bei Cloudflare noch die alte Fassung, bis du sie ersetzt:

1. Cloudflare-Dashboard → **Workers & Pages** → `vier-gewinnt-ki` → **„Edit code“**.
2. Links den ganzen Code löschen.
3. Die neue `worker.js` öffnen (https://github.com/aspetsberger/vier-gewinnt/blob/main/ki-dienst/worker.js), mit dem Kopier-Symbol kopieren und einfügen.
4. **„Deploy“** klicken. Der Schlüssel `GEMINI_KEY` bleibt erhalten.
