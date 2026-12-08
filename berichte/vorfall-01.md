---
titel: "Vorfall 01 – Bewässerung nach Regen"
dokumenttyp: "Vorfallbericht"
bereich: "Aussenbereich 1"
vorfall_datum: "2026-10-20"
systemstand: "2026-10-12 (festes Zeitprogramm)"
quelle: "Regenvorfall – Vorfallnotiz 01: Bewässerung nach Regen, 20. Oktober 2026"
sprache: "de-CH"
---

# Vorfall 01 – Bewässerung nach Regen

> **Kurz:** Am 20. Oktober 2026 lief der automatische Abendlauf um 18:00 Uhr, obwohl es kurz vorher geregnet hatte. Das Zeitprogramm hat damit wie beschrieben funktioniert. Ob zu viel Wasser gegeben wurde oder Pflanzen Schaden nahmen, ist nicht untersucht.

## Inhalt

- [Ablauf](#ablauf)
- [1 Beobachtungen der Mitarbeiterin](#1-beobachtungen-der-mitarbeiterin)
- [2 Geräteprotokoll von C1](#2-geräteprotokoll-von-c1)
- [3 Schlussfolgerung](#3-schlussfolgerung)
- [4 Offene Fragen](#4-offene-fragen)
- [Quelle](#quelle)

## Ablauf

| Zeit | Ereignis | Herkunft |
| :--- | :--- | :--- |
| 20.10., ca. 17:25–17:45 | Regen im Aussenbereich | Beobachtung |
| 20.10., 17:55 | Wasser steht auf mehreren Topfoberflächen | Beobachtung |
| 20.10., vor 18:00 (Zeit nicht notiert) | Privater Wetterbildschirm kündigt Schauer für die nächste Stunde an | Anzeige, nicht mit C1 verbunden |
| 20.10., 18:00 | Befehl `V1=OEFFNEN` (automatisch) | Geräteprotokoll |
| 20.10., 18:03 | Wasser sprüht an Düsen von D1 in Wurzelnähe | Beobachtung |
| 20.10., 18:10 | Befehl `V1=SCHLIESSEN` (automatisch) | Geräteprotokoll |
| 21.10., Morgen | Einige geprüfte Töpfe noch auffällig nass | Beobachtung |

## 1 Beobachtungen der Mitarbeiterin

Was die Mitarbeiterin gesehen und notiert hat:

- **Regen** von etwa 17:25 bis 17:45 Uhr. Eine Regenmenge wurde nicht gemessen.
- **Stehendes Wasser** auf mehreren Topfoberflächen um 17:55 Uhr.
- **Wasser an den Düsen** von D1 um 18:03 Uhr – der Lauf hat also tatsächlich Wasser abgegeben, zumindest an den beobachteten Düsen.
- **Nasse Töpfe** am folgenden Morgen, bei einigen der geprüften Töpfe.

Ihre **Einschätzung** dazu:

- Vor dem Lauf hielt sie ihn wegen Regen und Prognose für unnötig.
- Danach notierte sie: «Wir haben wahrscheinlich zu viel gegossen. Das kostet Wasser und kann den Pflanzen schaden.»

Das ist eine Vermutung, keine Messung.

## 2 Geräteprotokoll von C1

Später aus Controller 1 (C1) gelesener Auszug, unverändert:

```text
2026-10-20 18:00  AUTOMATISCH  V1=OEFFNEN
2026-10-20 18:10  AUTOMATISCH  V1=SCHLIESSEN
```

| Der Auszug belegt | Der Auszug belegt nicht |
| :--- | :--- |
| C1 hat um 18:00 Uhr den Öffnungs- und um 18:10 Uhr den Schliessbefehl an V1 gesendet. | Wie viel Wasser geflossen ist |
| Beide Befehle kamen aus dem automatischen Zeitprogramm. | Ob an jeder Düse Wasser ausgetreten ist |
| | Wetter oder Feuchtigkeit der Töpfe |

## 3 Schlussfolgerung

**Nachgewiesen:**

- Der Abendlauf fand nach dem Regen planmässig statt (Protokoll), und an beobachteten Düsen trat Wasser aus (Beobachtung um 18:03 Uhr).
- C1 hat sich verhalten wie in der [Systembeschreibung](../systembeschreibung.md) beschrieben: Das Zeitprogramm berücksichtigt kein Wetter. Es lag also keine Störung vor, sondern eine Grenze des Systems.

**Nur vermutet:**

- Dass zu viel Wasser gegeben wurde – die Wassermenge wurde nicht ermittelt.
- Dass Pflanzen Schaden nehmen könnten – ein Schaden wurde nicht untersucht.
- Dass die nassen Töpfe am Morgen vom Abendlauf kommen – sie können auch vom Regen oder einem weiteren Schauer stammen.

**Folgerung:** Das Zeitprogramm kann auf Regen nicht reagieren. Ob es das künftig soll, ist eine Entscheidung der Leitung und wird gegebenenfalls im Ordner `entscheidungen/` begründet.

## 4 Offene Fragen

- Wie viel Regen fiel, und wie viel Wasser gab der Lauf ab?
- Trat der angekündigte weitere Schauer tatsächlich ein?
- Wie viele und welche Töpfe wurden am Morgen geprüft?
- Haben Pflanzen tatsächlich Schaden genommen?

## Quelle

Regenvorfall – Vorfallnotiz 01: Bewässerung nach Regen, 20. Oktober 2026, Aussenbereich 1.
