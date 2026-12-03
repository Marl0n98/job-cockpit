# Job-Cockpit

Deine eigene Bewerbungs-App in Claude. Sie sucht passende Stellen auf Indeed, bewertet jede Stelle gegen deinen Lebenslauf, fragt dich nach dem, was fehlt, und schreibt pro Stelle einen eigenen Lebenslauf und ein eigenes Anschreiben. Auf Klick gehen die Anzeige und der Ordner mit deinen fertigen Dateien gleichzeitig auf. Abschicken tust du selbst, deshalb bist du für Indeed ein ganz normaler Bewerber.

![Übersicht](docs/screenshots/01-uebersicht.png)

*Alle Screenshots zeigen Beispieldaten einer erfundenen Person.*

## Was du brauchst

- Claude (ein bezahlter Plan, weil die App Claude für die Bewertungen nutzt)
- In Claude unter Einstellungen → Connectors: **Indeed** verbunden. **Gmail** optional, damit die App Antworten der Firmen zuordnet.
- Für Ordner auf deinem Computer: die Claude-Desktop-App. Im Browser geht alles außer den Ordnern, dort lädst du die PDFs herunter.

## Einrichten in einer Minute

1. Indeed in Claude verbinden: links auf Connectors, nach **Indeed** suchen, hinzufügen, einloggen.
2. Neuen Chat öffnen, deinen Lebenslauf als PDF anhängen und **Prompt 1** schicken.
3. Claude baut dir die App, liest deinen Lebenslauf und fragt nach, was fehlt.
4. In der App unten links auf **„Als App installieren“** klicken. Dann liegt das Job-Cockpit im Dock.

### Prompt 1: einrichten und suchen

```
Richte mir das Job-Cockpit ein und folge dafür genau dieser Anleitung:
https://raw.githubusercontent.com/Marl0n98/job-cockpit/main/skills/job-cockpit/SKILL.md

Bau mir die App in meinem Konto aus
https://raw.githubusercontent.com/Marl0n98/job-cockpit/main/skills/job-cockpit/app/index.html
mit genau den Rechten aus
https://raw.githubusercontent.com/Marl0n98/job-cockpit/main/skills/job-cockpit/app/capabilities.json

Dann lies meinen Lebenslauf im Anhang, frag mich nach allem, was fehlt, und such mir alle Jobs in [Region], die zu meinem Lebenslauf passen.
```

Für `[Region]` schreibst du Länder oder Städte, zum Beispiel „Deutschland, Österreich und der Schweiz“ oder „Hamburg und Berlin“.

### Prompt 2: Unterlagen erstellen

Wenn die Stellen bewertet sind und du ein paar Fragen beantwortet hast:

```
Mach mir die Unterlagen für die 20 besten Jobs.
```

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
    SKILL.md            Anleitung für Claude: App bauen und aus dem Chat steuern
    app/index.html      die App
    app/capabilities.json  Rechte, die die App braucht
  anschreiben-generator/
    SKILL.md            Regeln für Anschreiben
docs/screenshots/       Bilder für diese Seite
```

Du kannst `skills/job-cockpit` auch als Skill in Claude hochladen (Einstellungen → Skills), dann reichen später kurze Sätze wie „Öffne mein Job-Cockpit“.

## Lizenz

MIT
