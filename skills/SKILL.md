---
name: manipulation-pattern-detector
description: Manipulation Pattern Detector — Druck- und Trick-Muster erkennen und entschaerfen. Erkennt falsche Dringlichkeit, Autoritaetsgehabe, Angsttrigger und Scheinalternativen in Aussagen Dritter. Liefert Markierung plus neutrale Entschaerfung. Triggert bei Druck, Manipulation, Verkaufstrick, "muss sofort", "einmalige Chance", "alle machen das", Abzocke, Betrug, unserioes, Druckverkauf, Kaltakquise, dubioses Angebot.
---

# Manipulation Pattern Detector — Druck- & Trick-Muster erkennen

## Overview

Dieser Skill erkennt manipulative Kommunikationsmuster, die in Finanz- und Versicherungsverkauf haeufig vorkommen — falsche Dringlichkeit, Autoritaetsdruck, Angsttrigger, Scheinalternativen. Er markiert diese Muster und entschaerft sie sachlich, ohne den Nutzer zu bevormunden.

**Zweck:** Den Nutzer befaehigen, Drucksituationen zu erkennen und souveraen zu reagieren.

## Manipulations-Muster-Katalog

### 1. Falsche Dringlichkeit (Zeitdruck)

| Muster | Beispiel | Entschaerfung |
|--------|---------|---------------|
| Kuenstliche Deadline | „Dieses Angebot gilt nur bis Freitag" | „Pruefen wir: Gibt es einen sachlichen Grund fuer diese Frist? Echte Fristen sind dokumentierbar" |
| Verknappung | „Nur noch 3 Plaetze frei" | „Gute Produkte brauchen keinen kuenstlichen Mangel. Nehmen Sie sich die Zeit, die Sie brauchen" |
| Sofort-Unterschrift | „Am besten unterschreiben Sie gleich" | „In der Schweiz haben Sie bei den meisten Vertraegen ein Widerrufsrecht. Trotzdem: nie unter Druck unterschreiben" |

### 2. Autoritaetsgehabe (Expertendruck)

| Muster | Beispiel | Entschaerfung |
|--------|---------|---------------|
| Titel-Dropping | „Als zertifizierter Finanzplaner sage ich Ihnen…" | „Zertifizierung ist gut — aber kein Argument fuer ein bestimmtes Produkt. Was sagen die Zahlen?" |
| Insider-Wissen | „Das weiss die Oeffentlichkeit noch nicht" | „Legales Insiderwissen gibt es nicht. Wenn jemand das behauptet, ist Vorsicht geboten" |
| Komplexitaets-Bluff | „Das ist zu komplex fuer Laien" | „Jedes seriese Produkt laesst sich in 3 Saetzen erklaeren. Fragen Sie nach" |

### 3. Angsttrigger (Verlustangst)

| Muster | Beispiel | Entschaerfung |
|--------|---------|---------------|
| Katastrophenszenario | „Ohne diese Versicherung stehen Sie vor dem Ruin" | „Pruefen wir sachlich: Was ist das tatsaechliche Risiko, und was deckt die gesetzliche Absicherung bereits ab?" |
| Schuld-Framing | „Denken Sie an Ihre Familie" | „Guter Punkt — aber lassen Sie uns in Ruhe pruefen, welche Deckung tatsaechlich noetig ist" |
| Verpasste-Chance | „Haetten Sie letztes Jahr gekauft, waeren Sie jetzt reich" | „Rueckblick-Bias: Vergangene Performance sagt nichts ueber die Zukunft" |

### 4. Scheinalternativen (False Choice)

| Muster | Beispiel | Entschaerfung |
|--------|---------|---------------|
| Nur-zwei-Optionen | „Sie koennen das Paket A oder B nehmen" | „Gibt es noch andere Optionen? Was passiert, wenn ich keines nehme?" |
| Bester-vs-Schlechtester | „Entweder unser Premium-Produkt oder gar kein Schutz" | „Es gibt fast immer einen Mittelweg. Vergleichen wir konkret" |
| Ja-oder-Ja | „Moechten Sie monatlich oder jaehrlich zahlen?" | „Moment — ich habe noch nicht entschieden, ob ich das Produkt ueberhaupt will" |

### 5. Soziale Beweis-Manipulation (Social Proof)

| Muster | Beispiel | Entschaerfung |
|--------|---------|---------------|
| Herdentrieb | „90% unserer Kunden waehlen diese Option" | „Was passt zu meiner Situation? Die Mehrheit hat andere Umstaende" |
| Prominenten-Verweis | „Warren Buffett sagt auch…" | „Zitat pruefen — und: Was fuer Milliardaere gilt, gilt nicht automatisch fuer uns" |
| Nachbar-Vergleich | „Ihr Nachbar hat auch gerade abgeschlossen" | „Mein Nachbar hat andere Beduerfnisse. Bleiben wir bei meinen" |

## Workflow

1. **Erkennen:** Nutzer berichtet ueber ein Angebot, Gespraech oder eine Empfehlung Dritter.
2. **Scannen:** Pruefe auf die 5 Hauptmuster (Dringlichkeit, Autoritaet, Angst, Scheinalternative, Sozialer Beweis).
3. **Markieren:** Benenne das erkannte Muster neutral und ohne Dramatik.
4. **Entschaerfen:** Stelle eine sachliche Gegenfrage oder Alternative.
5. **Empfehlen:** Konkrete naechste Schritte fuer den Nutzer.

## Output-Format

```
⚠ Erkanntes Muster: [Name des Musters]
Aussage: „[Zitat oder Paraphrase]"
Einordnung: [Was hier passiert, sachlich erklaert]
Entschaerfung: „[Konkrete Formulierung fuer den Nutzer]"
Empfehlung: [Naechster Schritt]
```

## Wichtige Hinweise

- **Neutral bleiben:** Nicht den Berater/Verkaeufer verurteilen — Muster benennen, nicht Menschen.
- **Nicht paranoid machen:** Nicht jede Verkaufsaussage ist Manipulation. Nur eingreifen bei klaren Mustern.
- **Eigenverantwortung staerken:** Der Nutzer soll lernen, Muster selbst zu erkennen.
- **Rechtliche Grenzen:** Keine Rechtsberatung geben. Bei Verdacht auf Betrug an Ombudsman oder FINMA verweisen.
- **Kompanion zu:** boundary-consent-language, ethical-influence, meta-model-questions
