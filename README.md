# Job-Cockpit

Deine eigene Bewerbungs-App in Claude. Sie sucht passende Stellen auf Indeed, bewertet jede Stelle gegen deinen Lebenslauf, fragt dich nach dem, was fehlt, und schreibt pro Stelle einen eigenen Lebenslauf und ein eigenes Anschreiben. Auf Klick gehen die Anzeige und der Ordner mit deinen fertigen Dateien gleichzeitig auf. Abschicken tust du selbst, deshalb bist du für Indeed ein ganz normaler Bewerber.

![Übersicht](docs/screenshots/01-uebersicht.png)

*Alle Screenshots zeigen Beispieldaten einer erfundenen Person.*

## Auf einen Blick

1. Claude-Desktop-App installieren und anmelden
2. Indeed in Claude verbinden (Gmail optional)
3. Neuen Chat öffnen, Lebenslauf anhängen, **Prompt 1** schicken
4. Die Karte „Job-Cockpit“ anklicken und alles erlauben
5. „Als App installieren“ klicken
6. Wenn die Stellen bewertet sind: im selben Chat **Prompt 2** schicken
7. In der Pipeline auf „Bewerben“ klicken, Dateien hochladen, abschicken

Ein Prompt baut dir die komplette App. Alles Weitere sagst du im selben Chat. Rechne für die Einrichtung mit 10 Minuten, danach sucht und bewertet die App von selbst.

## Was du brauchst

| | |
|---|---|
| **Claude mit bezahltem Plan** (Pro oder Max) | Die App nutzt Claude für Bewertungen, Lebenslauf und Anschreiben. |
| **Die Claude-Desktop-App** für Mac oder Windows | Mach alles darin. Im Browser bleibt die Suche manchmal hängen, und Ordner mit deinen Unterlagen gehen nur in der Desktop-App. |
| **Ein Indeed-Konto** (kostenlos) | Damit sucht die App die Stellen. Du kannst es beim Verbinden anlegen. |
| **Gmail** (optional) | Damit findet die App Antworten der Firmen und schlägt den neuen Status vor. |
| **Dein Lebenslauf als PDF** | Hast du keinen, baut Claude ihn mit dir im Chat auf. |

Die Chrome-Erweiterung brauchst du **nicht**. Die App öffnet die Anzeige auf Indeed, dort bewirbst du dich selbst.

## Schritt 1: Claude-Desktop-App installieren

Überspring den Schritt, wenn du die App schon hast.

1. Öffne https://claude.com/download und lad die Version für deinen Computer herunter.
2. Mac: Öffne die heruntergeladene Datei und zieh **Claude** in den Ordner **Programme**. Windows: Doppelklick auf die Datei und der Installation folgen.
3. Starte **Claude** und melde dich mit deinem Claude-Konto an.

## Schritt 2: Indeed verbinden (Pflicht)

1. Öffne diesen Link: https://claude.ai/directory/78cb9092-b837-4439-845d-fdccd5723e7f
   Er geht im Browser auf. Das ist in Ordnung: Was du dort verbindest, gilt für dein ganzes Claude-Konto, also auch in der Desktop-App.
2. Melde dich dort mit demselben Claude-Konto an, falls Claude danach fragt.
3. Klick auf **„Verbinden“** (englisch „Connect“).
4. Es öffnet sich Indeed. Melde dich an oder leg ein kostenloses Konto an.
5. Bestätige, dass Claude auf Indeed zugreifen darf.
6. Zurück in Claude steht bei Indeed jetzt **„Verbunden“**.

Klappt der Link nicht: In der Claude-App links unten auf deinen Namen klicken → **„Einstellungen“** → **„Connectors“** → **„Connectors durchsuchen“** → nach **Indeed** suchen → **„Verbinden“**.

## Schritt 3: Gmail verbinden (optional)

1. Öffne diesen Link: https://claude.ai/directory/2701e52f-b826-4aaf-8b25-11f2a97c98b0
2. Klick auf **„Verbinden“**.
3. Wähl dein Google-Konto und klick auf **„Zulassen“**.

Die App liest nur Mails von Firmen, bei denen du dich beworben hast. Sie schreibt und verschickt nichts.

## Schritt 4: Prompt 1 schicken

1. Öffne die Claude-Desktop-App und wähl oben den Bereich **„Chat“**.
2. Klick links oben auf **„Neuer Chat“**.
3. Klick unten im Eingabefeld auf **„+“** → **„Dateien hochladen“** und wähl deinen Lebenslauf als PDF.
4. Kopier den Prompt unten ins Eingabefeld.
5. Ersetz `[Region]` durch die Länder oder Städte, in denen du suchst, zum Beispiel „Deutschland, Österreich und der Schweiz“ oder „Hamburg und Berlin“.
6. Drück Enter.

```
Richte mir das Job-Cockpit ein und folge dafür genau dieser Anleitung:
https://raw.githubusercontent.com/Marl0n98/job-cockpit/main/skills/job-cockpit/SKILL.md

Bau mir die App in meinem Konto aus
https://raw.githubusercontent.com/Marl0n98/job-cockpit/main/skills/job-cockpit/app/index.html
mit genau den Rechten aus
https://raw.githubusercontent.com/Marl0n98/job-cockpit/main/skills/job-cockpit/app/capabilities.json

Dann lies meinen Lebenslauf im Anhang, frag mich nach allem, was fehlt, und such mir alle Jobs in [Region], die zu meinem Lebenslauf passen.
```

Claude holt sich jetzt die Anleitung und die App, liest deinen Lebenslauf und baut dir dein eigenes Job-Cockpit. Das dauert ein bis drei Minuten.

- Fehlt im Lebenslauf etwas Wichtiges (Name, Wohnort, Telefon, E-Mail), fragt Claude im Chat danach. Antworte einfach.
- Hast du schon ein Job-Cockpit, fragt Claude, ob er dort weitermachen oder ein neues anlegen soll.
- Alles andere, was fehlt (Zahlen, Tools, LinkedIn), landet als Frage in der App. Die Suche startet trotzdem.

## Schritt 5: App öffnen und erlauben

1. Klick in Claudes Antwort auf die Karte **„Job-Cockpit“**. Die App geht neben dem Chat auf.
2. Es erscheint das Fenster **„Dieses Artefakt nutzt Konnektoren“**. Klick auf **„Nutzung von Claude erlauben“**.
3. Fragt die App danach genauso nach **Indeed** oder **Gmail**, jeweils **erlauben**.
4. Die App sucht jetzt auf Indeed. Unter den Suchbegriffen siehst du, was sie gerade macht, zum Beispiel „Lade Anzeigen: 16 von 109“. Danach bewertet sie jede Stelle. Das dauert ein paar Minuten bis eine halbe Stunde, je nachdem wie viele Stellen sie findet. **Lass die App so lange offen.**

Steht dort „Indeed bremst kurz“, ist alles in Ordnung. Die App wartet von selbst und macht dann weiter.

Wofür die Rechte sind: Indeed und Gmail lesen (Stellen suchen, Antworten der Firmen finden), Claude fragen (Bewertungen, Lebenslauf, Anschreiben), Speicher (deine Daten in deinem Konto), Ordner auf dem Computer (fertige Unterlagen ablegen), Mikrofon (Antworten diktieren). Alles bleibt in deinem Konto.

## Schritt 6: Als eigene App installieren

1. Klick in der App unten links auf **„Als App installieren“**.
2. Bestätige mit **„Installieren“**.
3. Das Job-Cockpit liegt jetzt als eigenes Programm im Dock (Mac) oder im Startmenü (Windows) und kann Ordner mit deinen Unterlagen anlegen.

## Schritt 7: Fragen beantworten

Klick in der App links auf **„Fragen an dich“**. Dort stehen die Lücken aus allen Stellen, gleiche Fragen nur einmal. Antworte per Text oder klick aufs Mikrofon und sprich. Je mehr du beantwortest, desto besser werden Match, Lebenslauf und Anschreiben.

Du kannst auch im Chat antworten. Claude gibt die Antworten an die App weiter.

## Schritt 8: Prompt 2 schicken

Wenn die Stellen bewertet sind (bei jeder Stelle steht ein Match in Prozent), geh zurück in **denselben Chat** und schreib:

```
Mach mir die Unterlagen für die 20 besten Jobs.
```

Statt 20 geht jede Zahl von 1 bis 30. Das Job-Cockpit muss dabei offen sein. Die App schreibt pro Stelle einen eigenen Lebenslauf und ein Anschreiben und legt sie unter **Dokumente › Job-Cockpit** ab, je Stelle ein Ordner.

## Schritt 9: Bewerben

1. Klick in der App links auf **„Pipeline“**.
2. Klick bei einer Stelle auf **„Bewerben“**. Die Anzeige auf Indeed und der Ordner mit deinem Lebenslauf und Anschreiben gehen gleichzeitig auf.
3. Lad die beiden Dateien bei Indeed hoch und schick die Bewerbung ab.
4. Nächste Stelle.

## Das Job-Cockpit später wieder öffnen

**Wenn du es installiert hast (Schritt 6):**
- Mac: Klick im Dock auf **Job-Cockpit**. Liegt es dort nicht, drück **Cmd + Leertaste**, tipp „Job-Cockpit“ und drück Enter.
- Windows: Startmenü öffnen, „Job-Cockpit“ tippen, Enter.

**Wenn nicht:**
1. Öffne die Claude-Desktop-App, Bereich **„Chat“**.
2. Drück **Cmd + K** (Windows: **Strg + K**) und tipp den Namen des Chats, in dem du Prompt 1 geschickt hast. Claude benennt ihn meist „Job-Cockpit einrichten“.
3. Öffne den Chat und klick in Claudes **neuester** Antwort auf die Karte **„Job-Cockpit“**.

Neue Aufträge gibst du immer in diesem Chat, zum Beispiel „Such noch in München“ oder „Mach mir die Unterlagen für die nächsten 10 Jobs“. Das Job-Cockpit muss dabei offen sein.

## Wenn etwas klemmt

| Problem | Lösung |
|---|---|
| Claude sagt, er kann keine App bauen | Prüf, ob du in einem normalen Chat bist (nicht in einem Projekt) und einen bezahlten Plan hast. Dann den Prompt noch einmal schicken. |
| Die App sagt „Indeed ist nicht verbunden“ | Schritt 2 wiederholen, dann in der App unter „Stellen“ auf **„Bei Indeed suchen“** klicken. |
| Du hast eine Erlaubnis abgelehnt | Oben über der App auf den Titel **„Job-Cockpit“** klicken → **„Berechtigungen“** → wieder einschalten. |
| Die Suche startet nicht | Das Job-Cockpit muss offen sein. Klick in Claudes Antwort auf die Karte „Job-Cockpit“, dann unter „Stellen“ auf **„Bei Indeed suchen“**. |
| Die Suche hängt bei „Suche ähnliche Begriffe …“ | Das passiert im Browser. Öffne denselben Chat in der Claude-Desktop-App (siehe „Später wieder öffnen“) und klick dort unter „Stellen“ auf **„Bei Indeed suchen“**. |
| Unten links steht eine alte Versionsnummer | Du hast eine ältere Kopie offen. Öffne die Karte „Job-Cockpit“ aus Claudes neuester Antwort. |
| „Als App installieren“ fehlt | Du bist im Browser. Öffne denselben Chat in der Claude-Desktop-App. |
| Nutzungslimit erreicht | Später weitermachen. Die App merkt sich, welche Stellen schon bewertet sind. |

## Was die App kann

| Bereich | Was passiert |
|---|---|
| **Übersicht** | Alle Stellen nach Match sortiert, offene Fragen, nächste Schritte |
| **Stellen** | Suche auf Indeed mit bis zu 15 Begriffen in bis zu 12 Ländern oder Städten. Tippfehler werden korrigiert, ähnliche Begriffe automatisch mitgesucht. |
| **Stellenseite** | Match in Prozent, was die Firma wirklich will und was dir fehlt, Keywords der Anzeige |
| **Fragen an dich** | Fehlt etwas, fragt die App. Gleiche Fragen aus mehreren Stellen beantwortest du nur einmal, per Text oder Sprache. |
| **Pipeline** | Tabelle und Board mit allen Bewerbungen. „Bewerben“ öffnet die Anzeige und den Ordner mit Lebenslauf und Anschreiben. |
| **Lebenslauf** | Dein Haupt-Lebenslauf, mit Hinweisen auf Fehler und Lücken |
| **E-Mails** | Sucht in Gmail Antworten der Firmen, bei denen du dich beworben hast, und schlägt den neuen Status vor |

| | |
|---|---|
| ![Stellenseite](docs/screenshots/03-stelle-match.png) | ![Fragen an dich](docs/screenshots/04-fragen-an-dich.png) |
| ![Pipeline](docs/screenshots/06-pipeline.png) | ![Board](docs/screenshots/07-board.png) |

## Deine Daten

- Alles liegt in deinem eigenen Claude-Konto. Die Daten in der App sieht nur du.
- Claude-Anfragen der App laufen über dein Konto und zählen zu deinem Nutzungslimit.
- Die App erfindet nichts: Lebenslauf und Anschreiben entstehen nur aus deinem Lebenslauf und deinen Antworten.
- Die App schickt nie selbst eine Bewerbung ab.

## Aufbau

```
skills/
  job-cockpit/
    SKILL.md               Anleitung für Claude: App bauen und aus dem Chat steuern
    app/index.html         die App
    app/capabilities.json  Rechte, die die App braucht
  anschreiben-generator/
    SKILL.md               Regeln für Anschreiben
docs/screenshots/          Bilder für diese Seite
```

Du kannst `skills/job-cockpit` auch als Skill in Claude hochladen (Einstellungen → Skills). Dann reichen später kurze Sätze wie „Such mir Jobs in Hamburg“ in jedem neuen Chat.

## Lizenz

MIT
