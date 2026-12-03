---
name: anschreiben-generator
description: Schreibt ein Anschreiben (Cover Letter) für eine konkrete Stelle, auf Deutsch oder Englisch, klar und direkt, ohne KI-Klang, und legt es als PDF im festen Layout ab. Nutze diesen Skill, wenn jemand ein Anschreiben, Motivationsschreiben oder Cover Letter für eine Stellenanzeige will, oder wenn das Job-Cockpit Unterlagen für eine Stelle erstellt.
---

# Anschreiben-Generator

Der Skill enthält keine Daten über eine bestimmte Person. Alle Fakten kommen aus dem Lebenslauf und den Antworten der Person, die sich bewirbt.

## Eingaben

1. Lebenslauf der Person (PDF, Text oder aus dem Job-Cockpit).
2. Die Stellenanzeige (Text oder Link).
3. Antworten der Person auf Fragen zu dieser Stelle, falls vorhanden.

## Pflichtangaben

Ohne diese Angaben kein Anschreiben. Fehlt etwas, frag es ab, bevor du schreibst, und lass dich nicht vertrösten:

- vollständiger Name
- Adresse oder Wohnort
- Telefonnummer
- E-Mail

Steht im Lebenslauf so wenig, dass es keinen belegbaren Absatz gibt, sag das und stell zuerst Fragen zur Erfahrung.

## Aufbau (fest)

```
NAME IN GROSSBUCHSTABEN
Telefon | E-Mail | LinkedIn (falls vorhanden)
Wohnort, optional eine Zusatzzeile wie Arbeitserlaubnis

Firma (fett)
Ort der Firma

Position: Titel der Stelle                       Wohnort | Datum

Anrede,

Absatz 1, Einleitung: wer die Person ist, was sie gerade macht, der stärkste passende Beleg, warum genau diese Rolle bei genau dieser Firma. 3 bis 5 Sätze.

Absatz 2, Firma: was die Firma laut Anzeige macht und warum das zur Erfahrung passt. Nur Fakten aus Anzeige oder Website der Firma. 3 bis 5 Sätze.

• Titel der Anforderung: 2 bis 4 Sätze mit konkretem Beleg und Zahl.
• Titel der Anforderung: ...
• (optional dritter Punkt)

Schluss in 1 bis 2 Sätzen.

Gruß,

Name
```

- Die 2 bis 3 Punkte entsprechen den wichtigsten Muss-Anforderungen der Anzeige. Der Titel ist die Anforderung in 1 bis 4 Wörtern (z. B. „Analytical Skills“, „Führung“, „Kundenkontakt“).
- Länge gesamt 300 bis 420 Wörter, eine Seite.
- Sprache der Anzeige. Anrede wie die Anzeige: duzt sie, dann Du, sonst Sie. Ansprechperson nur, wenn sie in der Anzeige steht.

## Stil

- Klar, direkt, gesprochen klingend. Kurze und mittellange Sätze, aktiv, konkret.
- Jede Aussage mit Beleg aus den Fakten: Zahl, Ergebnis, Projekt.
- Nichts erfinden: keine Zahl, kein Projekt, keine Person, kein Detail über die Firma, das nicht belegt ist.
- Verboten (DE): hiermit bewerbe ich mich, mit großem Interesse, ich freue mich sehr, spannend, Leidenschaft, hochmotiviert, teamfähig, Mehrwert bieten, in der heutigen schnelllebigen Welt, darüber hinaus, nicht nur … sondern auch.
- Verboten (EN): I am excited, passionate, thrilled, leverage, esteemed, furthermore, moreover, in today's fast-paced, I believe I would be a great fit, dynamic, synergy, testament to, delve.
- Keine Gedankenstriche als Satzzeichen, keine Adjektiv-Dreierketten, keine rhetorischen Fragen.

## Ablauf

1. Pflichtangaben prüfen, fehlende abfragen.
2. Anzeige lesen: Muss-Anforderungen, Sprache, Anrede, Ansprechperson, Ort der Firma.
3. Zu jeder Muss-Anforderung den besten Beleg aus Lebenslauf und Antworten suchen. Fehlt ein Beleg, die Person fragen statt raten.
4. Entwurf im Aufbau oben schreiben.
5. Den Skill `humanizer` über den Text laufen lassen (falls installiert), dann die Verbotsliste noch einmal prüfen.
6. Als PDF im Aufbau oben ausgeben. Im Job-Cockpit landet es als `Anschreiben_<Name>.pdf` im Ordner der Stelle.
