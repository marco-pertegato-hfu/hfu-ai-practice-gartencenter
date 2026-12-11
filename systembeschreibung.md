---
titel: "Systembeschreibung: Bewässerung Aussenbereich 1"
dokumenttyp: "Systembeschreibung"
bereich: "Aussenbereich 1"
systemstand: "2026-10-21"
steuerung: "Zeitprogramm 06:00 und 18:00 Uhr, je 10 Minuten, mit Wetterregel nach ADR-001"
bestandteile: ["W1", "V1", "D1", "C1", "M1"]
quelle: ["Ausgangslage (2026-10-12)", "Vorgaben für die Wetterregel (2026-10-21)", "ADR-001"]
sprache: "de-CH"
---

# Systembeschreibung: Bewässerung Aussenbereich 1

> **Dokumentierter Stand:** 21. Oktober 2026 – Zeitprogramm mit Wetterregel nach [ADR-001](entscheidungen/ADR-001.md).

## Inhalt

- [Auf einen Blick](#auf-einen-blick)
- [1 Zweck und Grenze](#1-zweck-und-grenze)
- [2 Bestandteile](#2-bestandteile)
  - [Beteiligte Personen](#beteiligte-personen)
- [3 Wasserweg](#3-wasserweg)
- [4 Steuerung](#4-steuerung)
  - [4.1 Zeitprogramm mit Wetterregel](#41-zeitprogramm-mit-wetterregel)
  - [4.2 Handbetrieb](#42-handbetrieb)
- [5 Aufzeichnungen](#5-aufzeichnungen)
- [6 Grenzen der vorhandenen Daten](#6-grenzen-der-vorhandenen-daten)
- [Weiterführende Dokumente](#weiterführende-dokumente)
- [Quelle](#quelle)

## Auf einen Blick

| Frage | Antwort | Details |
| :--- | :--- | :--- |
| Was wird bewässert? | Etwa 180 Topfpflanzen im Aussenbereich 1, vor allem Stauden und junge Sträucher | [Abschnitt 1](#1-zweck-und-grenze) |
| Wie kommt das Wasser zu den Pflanzen? | Wasseranschluss 1 (W1) → Ventil 1 (V1) → Düsengruppe 1 (D1) | [Abschnitt 3](#3-wasserweg) |
| Wann wird bewässert? | Automatisch um 06:00 und 18:00 Uhr, je 10 Minuten – ausser die Wetterregel lässt den Lauf wegen Regen oder angekündigtem Schauer ausfallen | [Abschnitt 4.1](#41-zeitprogramm-mit-wetterregel) |
| Wer kann eingreifen? | Eine verantwortliche Person über die Handtaste am Steuergerät: zusätzlich bewässern oder einen laufenden Lauf stoppen | [Abschnitt 4.2](#42-handbetrieb) |
| Was wird aufgezeichnet? | Ventilbefehle im Geräteprotokoll von Controller 1 (C1), Beobachtungen im Betriebsjournal auf Papier | [Abschnitt 5](#5-aufzeichnungen) |

## 1 Zweck und Grenze

Die Topfpflanzen stehen im Freien und werden tagsüber zum Verkauf präsentiert. Sie sind Sonne, Wind und Regen ausgesetzt; einzelne Standorte trocknen schneller ab als andere.

Die Bewässerung verfolgt zwei Ziele, die gegeneinander abgewogen werden müssen:

- **Versorgung:** Die Pflanzen sollen bis zum Verkauf ausreichend Wasser erhalten.
- **Sparsamkeit:** Die Leitung möchte unnötigen Wasserverbrauch und über längere Zeit nasse Töpfe vermeiden.

**Grenze des Systems:** Beschrieben wird nur die Bewässerung des Aussenbereichs 1. Andere Verkaufsflächen werden getrennt betreut und gehören nicht dazu.

## 2 Bestandteile

| Kennung | Bestandteil | Rolle im System |
| :---: | :--- | :--- |
| W1 | Wasseranschluss 1 | Quelle des Wassers für den Aussenbereich 1 |
| V1 | Ventil 1, elektrisch schaltbar | Gibt den Wasserweg frei oder sperrt ihn auf Befehl von C1 |
| D1 | Düsengruppe 1 | Mehrere bodennah angeordnete Mikrosprühdüsen |
| C1 | Controller 1 mit Steuergerät | Zeitprogramm mit Wetterregel, Handtaste und Geräteprotokoll |
| M1 | Wetterdienst 1 (seit 21.10.2026) | Meldet C1, ob in der vergangenen Stunde Regen beobachtet wurde und ob für die kommende Stunde ein Schauer vorhergesagt ist |

### Beteiligte Personen

| Rolle | Aufgabe im Zusammenhang mit der Bewässerung |
| :--- | :--- |
| Verkaufsteam | Achtet auf die Versorgung der Pflanzen. Am frühen Morgen und gegen Abend regelmässig vor Ort, während des Tages nicht durchgehend. |
| Verantwortliche Person | Darf mit der Handtaste zusätzliche Läufe beginnen und beenden; hält Anlass und Beobachtung im Betriebsjournal fest. |
| Leitung | Möchte unnötigen Wasserverbrauch und über längere Zeit nasse Töpfe vermeiden. |

## 3 Wasserweg

Für alle Läufe, automatisch wie manuell, gilt derselbe Weg:

```mermaid
flowchart LR
 W[Wasseranschluss]
 V[Ventil]
 D[Düsengruppe]
 P[Planzen]
 W-->V
 V-->D
 D-->P
 
 %% Wasseranschluss 1 (W1)  →  Ventil 1 (V1)  →  Düsengruppe 1 (D1)  →  Substrat in Wurzelnähe
```

Die Düsen sprühen auf das Substrat nahe den Wurzeln. Sie sind so angeordnet, dass die Blätter nicht gezielt benetzt werden.

**Steuerbefehl ist nicht gleich Wasser:** C1 sendet nur Öffnungs- und Schliessbefehle an V1. Das lässt sich nur durch eine Beobachtung vor Ort bestätigen (siehe [5 Aufzeichnungen](#5-aufzeichnungen)).

## 4 Steuerung

### 4.1 Zeitprogramm mit Wetterregel

**Gilt seit 21. Oktober 2026.** Die Termine bleiben 06:00 und 18:00 Uhr, je 10 Minuten. Zu jedem Termin prüft C1 zuerst die Angaben von Wetterdienst 1 (M1):

| Regen in der vergangenen Stunde beobachtet? | Schauer für die kommende Stunde vorhergesagt? | Reaktion von C1 |
| :---: | :---: | :--- |
| ja | egal | Lauf fällt aus |
| egal | ja | Lauf fällt aus |
| nein oder fehlt/ungültig | nein oder fehlt/ungültig | Lauf findet statt |

Ein ausgefallener Lauf wird nicht nachgeholt. Bleibt ein angekündigter Schauer aus, kann eine verantwortliche Person über den [Handbetrieb](#42-handbetrieb) bewässern.

Die Begründung und die verworfene Möglichkeit stehen in [ADR-001](entscheidungen/ADR-001.md).

C1 verarbeitet **weiterhin keine Messwerte der Bodenfeuchte oder Lufttemperatur**. Zwischen den Terminen wird nicht automatisch nachbewässert, wenn die Töpfe trocken werden. Zusätzliche Läufe sind nur im [Handbetrieb](#42-handbetrieb) möglich.

### 4.2 Handbetrieb

Eine verantwortliche Person kann zusätzlich zum Zeitprogramm bewässern:

1. Lauf über die Handtaste am Steuergerät **beginnen**.
2. Lauf über die Handtaste **beenden**.
3. **Anlass und Beobachtung** im papiergebundenen [Betriebsjournal](#5-aufzeichnungen) festhalten.

**Laufenden Lauf stoppen:** Die Handtaste beendet auch einen laufenden automatischen Lauf, zum Beispiel wenn während des Laufs ein Schauer einsetzt (siehe [ADR-001](entscheidungen/ADR-001.md)). Im Geräteprotokoll erscheint der Schliessbefehl dann als manuell. Den Anlass im Betriebsjournal festhalten.

Ein manueller Lauf **verschiebt die nächsten geplanten Termine nicht**. Besonders nach einem wegen Regen ausgefallenen Lauf lohnt sich ein Blick auf die Töpfe.

## 5 Aufzeichnungen

Es gibt zwei getrennte Aufzeichnungen mit unterschiedlichem Inhalt:

| | Geräteprotokoll von C1 | Betriebsjournal |
| :--- | :--- | :--- |
| Form | Elektronisch, automatisch geführt | Papier, handschriftlich |
| Inhalt | Pro Befehl an V1: Datum, Uhrzeit, Betriebsart (automatisch oder manuell) | Beobachtungen an Pflanzen, z. B. nasse Topfoberflächen, trockene Erde, hängende Blätter; bei Handbetrieb der Anlass |
| Belegt | Dass C1 einen Befehl gesendet hat | Was eine Person an einzelnen geprüften Töpfen gesehen hat |
| Belegt nicht | Wassermenge, Austritt an den Düsen, Zustand der Pflanzen | Den Zustand aller Pflanzen im Aussenbereich 1 |

**Wetterregel im Protokoll:** Ein ausgefallener Lauf hinterlässt keinen Eintrag, weil kein Befehl an V1 gesendet wird. Das Geräteprotokoll enthält auch keine Angaben von M1.

Tatsächliche Auszüge aus dem Geräteprotokoll stehen in den Vorfallberichten unter `berichte/` (siehe [Weiterführende Dokumente](#weiterführende-dokumente)). Was sich aus beiden Aufzeichnungen nicht ableiten lässt, fasst [Abschnitt 6](#6-grenzen-der-vorhandenen-daten) zusammen.

## 6 Grenzen der vorhandenen Daten

Mit dem Stand vom 21. Oktober 2026 lassen sich folgende Fragen **nicht** sicher beantworten:

- **Wie viel Wasser wurde abgegeben?** Es gibt keine Mengenmessung.
- **Ist an jeder Düse Wasser ausgetreten?** Das Protokoll enthält keine Rückmeldung; nur eine Beobachtung vor Ort zeigt es.
- **Wie geht es allen Pflanzen?** Journalnotizen beruhen auf einzelnen geprüften Töpfen und lassen ohne weitere Untersuchung keine Aussage über den ganzen Bereich zu.
- **Brauchen die Pflanzen gerade Wasser?** C1 erkennt den Bedarf einzelner Pflanzen nicht.
- **Warum hat sich eine Pflanze verändert?** C1 kann keine Ursache für sichtbare Veränderungen feststellen.
- **Waren die Töpfe nach Regen wirklich feucht genug?** M1 meldet Wetter für die Umgebung, nicht die Feuchtigkeit der Töpfe. Eine Prognose ist keine Beobachtung.
- **Ist ein Lauf ausgefallen?** Das Geräteprotokoll zeigt das nicht.
- **Spart die Wetterregel Wasser oder schützt sie Pflanzen?** Das wurde nicht gemessen.

Die Ausgangslage beschreibt ausserdem nicht, wie viele Düsen D1 umfasst und was geschieht, wenn ein manueller Lauf zu einem automatischen Termin noch andauert.

## Weiterführende Dokumente

- Vorfallberichte mit Auszügen aus dem Geräteprotokoll, Ordner `berichte/`:
  - [Vorfall 01 – Bewässerung nach Regen](berichte/vorfall-01.md) (20. Oktober 2026)
- Architekturentscheide zu Änderungen der Steuerung, Ordner `entscheidungen/`:
  - [ADR-001 – Wetterregel für die geplanten Läufe](entscheidungen/ADR-001.md) (gilt ab 21. Oktober 2026)

## Quelle

- Ausgangslage – Systembeschreibung des Gartencenters, Aussenbereich 1, Dokumentstand 12. Oktober 2026
- Vorgaben für die Wetterregel – Entscheidungsrahmen 01, 21. Oktober 2026
