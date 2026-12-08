---
titel: "Systembeschreibung: Bewässerung Aussenbereich 1"
dokumenttyp: "Systembeschreibung"
bereich: "Aussenbereich 1"
systemstand: "2026-10-12"
steuerung: "Festes Zeitprogramm 06:00 und 18:00 Uhr, je 10 Minuten"
bestandteile: ["W1", "V1", "D1", "C1"]
quelle: "Ausgangslage – Systembeschreibung des Gartencenters, Aussenbereich 1 (Dokumentstand 2026-10-12)"
sprache: "de-CH"
---

# Systembeschreibung: Bewässerung Aussenbereich 1

> **Dokumentierter Stand:** 12. Oktober 2026 – festes Zeitprogramm ohne Wetter- oder Sensordaten.

## Inhalt

- [Auf einen Blick](#auf-einen-blick)
- [1 Zweck und Grenze](#1-zweck-und-grenze)
- [2 Bestandteile](#2-bestandteile)
  - [Beteiligte Personen](#beteiligte-personen)
- [3 Wasserweg](#3-wasserweg)
- [4 Steuerung](#4-steuerung)
  - [4.1 Automatisches Zeitprogramm](#41-automatisches-zeitprogramm)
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
| Wann wird bewässert? | Automatisch täglich um 06:00 und 18:00 Uhr, je 10 Minuten | [Abschnitt 4.1](#41-automatisches-zeitprogramm) |
| Wer kann eingreifen? | Eine verantwortliche Person über die Handtaste am Steuergerät | [Abschnitt 4.2](#42-handbetrieb) |
| Was wird aufgezeichnet? | Ventilbefehle im Geräteprotokoll von Controller 1 (C1), Beobachtungen im Betriebsjournal auf Papier | [Abschnitt 5](#5-aufzeichnungen) |
| Was fehlt? | Wetterdaten, Bodenfeuchte, Lufttemperatur, Wassermenge und eine Rückmeldung über den Wasseraustritt | [Abschnitt 6](#6-grenzen-der-vorhandenen-daten) |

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
| C1 | Controller 1 mit Steuergerät | Zeitprogramm, Handtaste und Geräteprotokoll |

### Beteiligte Personen

| Rolle | Aufgabe im Zusammenhang mit der Bewässerung |
| :--- | :--- |
| Verkaufsteam | Achtet auf die Versorgung der Pflanzen. Am frühen Morgen und gegen Abend regelmässig vor Ort, während des Tages nicht durchgehend. |
| Verantwortliche Person | Darf mit der Handtaste zusätzliche Läufe beginnen und beenden; hält Anlass und Beobachtung im Betriebsjournal fest. |
| Leitung | Möchte unnötigen Wasserverbrauch und über längere Zeit nasse Töpfe vermeiden. |

## 3 Wasserweg

Für alle Läufe, automatisch wie manuell, gilt derselbe Weg:

```text
Wasseranschluss 1 (W1)  →  Ventil 1 (V1)  →  Düsengruppe 1 (D1)  →  Substrat in Wurzelnähe
```

Die Düsen sprühen auf das Substrat nahe den Wurzeln. Sie sind so angeordnet, dass die Blätter nicht gezielt benetzt werden.

**Steuerbefehl ist nicht gleich Wasser:** C1 sendet nur Öffnungs- und Schliessbefehle an V1. Das lässt sich nur durch eine Beobachtung vor Ort bestätigen (siehe [5 Aufzeichnungen](#5-aufzeichnungen)).

## 4 Steuerung

### 4.1 Automatisches Zeitprogramm

C1 enthält ein festes Zeitprogramm mit zwei Läufen pro Tag:

| Lauf | Befehl «Öffnen» an V1 | Befehl «Schliessen» an V1 | Dauer |
| :--- | :---: | :---: | :---: |
| Morgenlauf | 06:00 Uhr | 06:10 Uhr | 10 min |
| Abendlauf | 18:00 Uhr | 18:10 Uhr | 10 min |

Die Termine sind starr: C1 verarbeitet **weder Wetterdaten noch Messwerte der Bodenfeuchte oder Lufttemperatur**. Ein Lauf findet deshalb auch statt, wenn es kurz vorher geregnet hat, und zwischen den Terminen wird nicht automatisch nachbewässert, wenn die Töpfe trocken werden. Zusätzliche Läufe sind nur im [Handbetrieb](#42-handbetrieb) möglich.

### 4.2 Handbetrieb

Eine verantwortliche Person kann zusätzlich zum Zeitprogramm bewässern:

1. Lauf über die Handtaste am Steuergerät **beginnen**.
2. Lauf über die Handtaste **beenden**.
3. **Anlass und Beobachtung** im papiergebundenen [Betriebsjournal](#5-aufzeichnungen) festhalten.

Ein manueller Lauf **verschiebt die nächsten geplanten Termine nicht**. 

## 5 Aufzeichnungen

Es gibt zwei getrennte Aufzeichnungen mit unterschiedlichem Inhalt:

| | Geräteprotokoll von C1 | Betriebsjournal |
| :--- | :--- | :--- |
| Form | Elektronisch, automatisch geführt | Papier, handschriftlich |
| Inhalt | Pro Befehl an V1: Datum, Uhrzeit, Betriebsart (automatisch oder manuell) | Beobachtungen an Pflanzen, z. B. nasse Topfoberflächen, trockene Erde, hängende Blätter; bei Handbetrieb der Anlass |
| Belegt | Dass C1 einen Befehl gesendet hat | Was eine Person an einzelnen geprüften Töpfen gesehen hat |
| Belegt nicht | Wassermenge, Austritt an den Düsen, Zustand der Pflanzen | Den Zustand aller Pflanzen im Aussenbereich 1 |

Tatsächliche Auszüge aus dem Geräteprotokoll werden in den Vorfallberichten unter `berichte/` wiedergegeben, sobald solche Berichte vorliegen (siehe [Weiterführende Dokumente](#weiterführende-dokumente)). Was sich aus beiden Aufzeichnungen nicht ableiten lässt, fasst [Abschnitt 6](#6-grenzen-der-vorhandenen-daten) zusammen.

## 6 Grenzen der vorhandenen Daten

Mit dem Stand vom 12. Oktober 2026 lassen sich folgende Fragen **nicht** sicher beantworten:

- **Wie viel Wasser wurde abgegeben?** Es gibt keine Mengenmessung.
- **Ist an jeder Düse Wasser ausgetreten?** Das Protokoll enthält keine Rückmeldung; nur eine Beobachtung vor Ort zeigt es.
- **Wie geht es allen Pflanzen?** Journalnotizen beruhen auf einzelnen geprüften Töpfen und lassen ohne weitere Untersuchung keine Aussage über den ganzen Bereich zu.
- **Brauchen die Pflanzen gerade Wasser?** C1 erkennt den Bedarf einzelner Pflanzen nicht.
- **Warum hat sich eine Pflanze verändert?** C1 kann keine Ursache für sichtbare Veränderungen feststellen.

Die Ausgangslage beschreibt ausserdem nicht, wie viele Düsen D1 umfasst und was geschieht, wenn ein manueller Lauf zu einem automatischen Termin noch andauert.

## Weiterführende Dokumente

- Vorfallberichte mit Auszügen aus dem Geräteprotokoll, Ordner `berichte/`:
  - [Vorfall 01 – Bewässerung nach Regen](berichte/vorfall-01.md) (20. Oktober 2026)
- Architekturentscheide zu Änderungen der Steuerung: Ordner `entscheidungen/` (noch keine Einträge)

## Quelle

Ausgangslage – Systembeschreibung des Gartencenters, Aussenbereich 1, Dokumentstand 12. Oktober 2026.
