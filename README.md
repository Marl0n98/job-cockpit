# Job-Cockpit

Deine eigene Bewerbungs-App in Claude. Sie sucht passende Stellen auf Indeed, bewertet jede Stelle gegen deinen Lebenslauf, fragt dich nach dem, was fehlt, und schreibt pro Stelle einen eigenen Lebenslauf und ein eigenes Anschreiben. Auf Klick gehen die Anzeige und der Ordner mit deinen fertigen Dateien gleichzeitig auf. Abschicken tust du selbst, deshalb bist du für Indeed ein ganz normaler Bewerber.

![Übersicht](docs/screenshots/01-uebersicht.png)

*Alle Screenshots zeigen Beispieldaten einer erfundenen Person.*

**So läuft es ab:** Du verbindest einmal Indeed (und wenn du willst Gmail), schickst einen Prompt mit deinem Lebenslauf, und Claude baut dir daraus die komplette App. Alles Weitere sagst du im selben Chat.

## Was du brauchst

| | |
|---|---|
| **Claude mit bezahltem Plan** (Pro oder Max) | Die App nutzt Claude für Bewertungen, Lebenslauf und Anschreiben. |
| **Die Claude-Desktop-App** für Mac oder Windows: https://claude.com/download | Nur dort kann die App Ordner mit deinen Unterlagen auf deinem Computer anlegen. Im Browser auf claude.ai geht alles andere auch, die PDFs lädst du dann einzeln herunter. |
| **Ein Indeed-Konto** (kostenlos) | Damit sucht die App die Stellen. Du kannst es beim Verbinden anlegen. |
| **Gmail** (optional) | Damit findet die App Antworten der Firmen und schlägt den neuen Status vor. |
| **Dein Lebenslauf als PDF** | Hast du keinen, baut Claude ihn mit dir im Chat auf. |

Die Chrome-Erweiterung brauchst du **nicht**. Die App öffnet die Anzeige auf Indeed, dort bewirbst du dich selbst.

## Schritt 1: Indeed verbinden (Pflicht)

1. Melde dich in Claude an (Desktop-App oder claude.ai).
2. Öffne diesen Link: https://claude.ai/directory/78cb9092-b837-4439-845d-fdccd5723e7f
3. Klick auf **„Verbinden“** (englisch „Connect“).
4. Es öffnet sich Indeed. Melde dich an oder leg ein kostenloses Konto an.
5. Bestätige, dass Claude auf Indeed zugreifen darf.
6. Zurück in Claude steht bei Indeed jetzt **„Verbunden“**.

Klappt der Link nicht: In Claude links unten auf deinen Namen klicken → **„Einstellungen“** → **„Connectors“** → **„Connectors durchsuchen“** → nach **Indeed** suchen → **„Verbinden“**.

## Schritt 2: Gmail verbinden (optional)

1. Öffne diesen Link: https://claude.ai/directory/2701e52f-b826-4aaf-8b25-11f2a97c98b0
2. Klick auf **„Verbinden“**.
3. Wähl dein Google-Konto und klick auf **„Zulassen“**.

Die App liest nur Mails von Firmen, bei denen du dich beworben hast. Sie schreibt und verschickt nichts.

## Schritt 3: Prompt 1 schicken

1. Öffne die Claude-Desktop-App und klick links oben auf **„Neuer Chat“**.
2. Klick unten im Eingabefeld auf **„+“** → **„Dateien hochladen“** und wähl deinen Lebenslauf als PDF.
3. Kopier den Prompt unten ins Eingabefeld.
4. Ersetz `[Region]` durch die Länder oder Städte, in denen du suchst, zum Beispiel „Deutschland, Österreich und der Schweiz“ oder „Hamburg und Berlin“.
5. Drück Enter.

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
- Hast du schon ein Job-Cockpit, fragt Claude, ob er dort weitermachen soll.
- Alles andere, was fehlt (Zahlen, Tools, LinkedIn), landet als Frage in der App. Die Suche startet trotzdem.

## Schritt 4: App öffnen und erlauben

1. Klick in Claudes Antwort auf die Karte **„Job-Cockpit“**. Die App geht rechts neben dem Chat auf.
2. Es erscheint das Fenster **„Dieses Artefakt nutzt Konnektoren“**. Klick auf **„Nutzung von Claude erlauben“**.
3. Danach fragt die App genauso nach **Indeed** und, falls verbunden, nach **Gmail**. Jeweils **erlauben**.
4. Die App sucht jetzt auf Indeed und bewertet jede Stelle. Das dauert ein paar Minuten. **Lass die App so lange offen.**

Wofür die Rechte sind: Indeed und Gmail lesen (Stellen suchen, Antworten der Firmen finden), Claude fragen (Bewertungen, Lebenslauf, Anschreiben), Speicher (deine Daten in deinem Konto), Ordner auf dem Computer (fertige Unterlagen ablegen), Mikrofon (Antworten diktieren). Alles bleibt in deinem Konto.

## Schritt 5: Als eigene App installieren (Desktop-App)

1. Klick in der App unten links auf **„Als App installieren“**.
2. Bestätige mit **„Installieren“**.
3. Das Job-Cockpit liegt jetzt als eigenes Programm im Dock (Mac) oder im Startmenü (Windows) und kann Ordner mit deinen Unterlagen anlegen.

Den Knopf gibt es nur in der Claude-Desktop-App, nicht im Browser.

## Schritt 6: Fragen beantworten

Klick in der App links auf **„Fragen an dich“**. Dort stehen die Lücken aus allen Stellen, gleiche Fragen nur einmal. Antworte per Text oder klick aufs Mikrofon und sprich. Je mehr du beantwortest, desto besser werden Match, Lebenslauf und Anschreiben.

Du kannst auch im Chat antworten. Claude gibt die Antworten an die App weiter.

## Schritt 7: Prompt 2 schicken

Wenn die Stellen bewertet sind, schreib **im selben Chat**:

```
Mach mir die Unterlagen für die 20 besten Jobs.
```

Statt 20 geht jede Zahl von 1 bis 30. Die App schreibt pro Stelle einen eigenen Lebenslauf und ein Anschreiben und legt sie unter **Dokumente › Job-Cockpit** ab, je Stelle ein Ordner. Die App muss dafür offen sein.

## Schritt 8: Bewerben

1. Klick in der App links auf **„Pipeline“**.
2. Klick bei einer Stelle auf **„Bewerben“**. Die Anzeige auf Indeed und der Ordner mit deinem Lebenslauf und Anschreiben gehen gleichzeitig auf.
3. Lad die beiden Dateien bei Indeed hoch und schick die Bewerbung ab.
4. Nächste Stelle.

## Wenn etwas klemmt

| Problem | Lösung |
|---|---|
| Claude sagt, er kann keine App bauen | Prüf, ob du in einem normalen Chat bist (nicht in einem Projekt mit eingeschränkten Werkzeugen) und einen bezahlten Plan hast. Dann den Prompt noch einmal schicken. |
| Die App sagt „Indeed ist nicht verbunden“ | Schritt 1 wiederholen, dann in der App unter „Stellen“ auf „Suchen“ klicken. |
| Du hast eine Erlaubnis abgelehnt | Oben rechts in der App auf das Menü klicken → **„Berechtigungen“** → wieder einschalten. |
| Die Suche startet nicht | Die App muss offen sein. Klick in Claudes Antwort auf die Karte „Job-Cockpit“. |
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

Du kannst `skills/job-cockpit` auch als Skill in Claude hochladen (Einstellungen → Skills). Dann reichen später kurze Sätze wie „Öffne mein Job-Cockpit“.

## Lizenz

MIT
