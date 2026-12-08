---
titel: "Bewässerung Aussenbereich 1 – Bedienung"
dokumenttyp: "README"
bereich: "Aussenbereich 1"
dokumentierter_stand: "2026-10-21"
zielgruppe: ["Verkaufsteam", "Verantwortliche Person"]
einstieg: "systembeschreibung.md"
sprache: "de-CH"
---

# Bewässerung Aussenbereich 1 – Bedienung

Diese Anleitung zeigt Mitarbeitenden des Gartencenters, wie die Bewässerungsanlage im Aussenbereich 1 arbeitet und wann und wie sie eingreifen.

**Dokumentierter Stand:** 21. Oktober 2026 – Zeitprogramm mit Wetterregel, ohne Bodenfeuchte- oder Temperatursensoren.

## Die Anlage in Kürze

Das Wasser fliesst vom **Wasseranschluss 1 (W1)** über das **Ventil 1 (V1)** zur **Düsengruppe 1 (D1)**. Die Düsen sprühen bodennah auf die Erde in Wurzelnähe, nicht auf die Blätter. Gesteuert wird alles über das Steuergerät von **Controller 1 (C1)**. Seit dem 21. Oktober 2026 erhält C1 Regenbeobachtung und Schauerprognose vom **Wetterdienst 1 (M1)**.

## Was die Anlage selbst erledigt

Sie müssen nichts tun, damit regulär bewässert wird:

| Lauf | Beginn | Ende |
| :--- | :---: | :---: |
| Morgenlauf | 06:00 Uhr | 06:10 Uhr |
| Abendlauf | 18:00 Uhr | 18:10 Uhr |

**Wetterregel:** Vor jedem Lauf fragt C1 den Wetterdienst ab.

- Regen in der letzten Stunde → **Lauf fällt aus**.
- Schauer für die nächste Stunde angekündigt → **Lauf fällt aus**. Bleibt der Schauer aus, mit der Handtaste bewässern.
- Keine Wetterangaben → **Lauf findet normal statt**.

**Achtung:** Die Anlage kennt den Zustand der Töpfe nicht. Sie bewässert nicht nach, wenn die Erde zwischen den Terminen austrocknet – und ein ausgefallener Lauf erscheint nicht im Geräteprotokoll.

## Was Mitarbeitende tun

### Pflanzen beobachten

Das Verkaufsteam ist am frühen Morgen und gegen Abend vor Ort. Achten Sie dabei auf Auffälligkeiten wie:

- stehendes Wasser oder nasse Topfoberflächen,
- trockene Erde,
- hängende Blätter.

Notieren Sie Auffälligkeiten im **Betriebsjournal** (Papier). Schreiben Sie dazu, welche Töpfe Sie geprüft haben – eine Notiz gilt nur für diese Töpfe, nicht für den ganzen Aussenbereich.

### Zusätzlich bewässern (Handbetrieb)

1. Am Steuergerät von C1 die **Handtaste** drücken – der Lauf beginnt.
2. Nach Möglichkeit vor Ort prüfen, ob an den Düsen Wasser austritt.
3. Mit der **Handtaste** den Lauf wieder beenden.
4. Im **Betriebsjournal** festhalten:

```text
   Anlass:      Warum wurde zusätzlich bewässert?
   Beobachtung: Was wurde an welchen Töpfen oder Düsen gesehen?
   ```

> [!Note]
> 
> Ein manueller Lauf ändert das Zeitprogramm nicht: Der nächste > geplante Lauf um 06:00 oder 18:00 Uhr findet trotzdem statt.

### Lauf stoppen, wenn es regnet

Setzt während eines Laufs ein Schauer ein, können Sie den Lauf stoppen – auch einen automatischen Lauf um 06:00 oder 18:00 Uhr.

1. Am Steuergerät von C1 die **Handtaste** drücken – C1 schliesst das Ventil.
2. Nach Möglichkeit vor Ort prüfen, ob an den Düsen kein Wasser mehr austritt.
3. Im **Betriebsjournal** festhalten, wann und warum Sie den Lauf gestoppt haben.

Der nächste geplante Lauf findet trotzdem statt; die Wetterregel prüft ihn wieder neu.

## Gut zu wissen

- **Ob wirklich Wasser kommt, sieht nur, wer vor Ort ist.** Das Gerät speichert nur, dass es das Ventil geöffnet oder geschlossen hat.
- **Das Geräteprotokoll** von C1 hält jeden Ventilbefehl mit Datum, Uhrzeit und Betriebsart (automatisch oder manuell) fest, aber keine Wassermenge.
- **Einen geplanten Lauf auslassen:** Das erledigt die Wetterregel automatisch. Einen Lauf, der noch nicht begonnen hat, können Sie nicht von Hand auslassen. Einen laufenden Lauf stoppen Sie mit der Handtaste.
- **Nach einem ausgefallenen Lauf** die Töpfe ansehen und bei trockener Erde mit der Handtaste bewässern.

## Weitere Informationen

- [Systembeschreibung](systembeschreibung.md) – alle technischen Angaben, Aufzeichnungen und Grenzen der Daten; von dort gelangen Sie zu Berichten und Entscheiden.
- [ADR-001 – Wetterregel](entscheidungen/ADR-001.md) – warum die Wetterregel so gewählt wurde.
