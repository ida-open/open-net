# ADR-0002: Keine Übernahme von Fremdbestand

**Status:** Accepted

**Datum:** 2026-12-23

**Autor:** Claude (Architect)

**Bezug:** [`LH-FA-08`](../../../spec/lastenheft.md#lh-fa-08--zielbindung-und-fremdbestand),
[`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--wiederherstellung),
[`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--einbettung-und-fachdomänenübergreifende-nutzung),
[ADR-0001](0001-modulschnitt-nach-nutzern.md)

**Schärft:** [`LH-FA-08.a`](../../../spec/specification.md#lh-fa-08a--umgang-mit-fremdbestand)

**Regeln:** Baseline-Regelwerk `modul-04-adrs.md`
§Ziel-Form: ADR (MADR).

> **IDs als Markdown-Link** (klickbar zur Quelle, Baseline-Regelwerk `grundlagen-referenz-richtung.md`
> §Referenz-Richtung (SDP)).
> Der `<anker>` ist der GitHub-Heading-Slug der Ziel-Überschrift. Der
> Der Referenz-Richtungs-Gate prüft heute nur Token-Richtung, **nicht** die
> Anker-Auflösung — ein umbenannter Abschnitt rottet den Link still. Die
> anker-validierende Reifestufe löst Links auf und prüft die Anker-Existenz
> am Zielknoten.

---

## Kontext

[`LH-FA-08`](../../../spec/lastenheft.md#lh-fa-08--zielbindung-und-fremdbestand) lässt Fremdbestand unverändert und
stellt für eine Übernahme zwei Bedingungen: eindeutige Zuordnung und ausdrückliche Freigabe. Diese ADR liest das als
Bedingung für den Fall, dass übernommen wird, und nicht als Pflicht, eine Übernahme anzubieten. Dazu passt das
Akzeptanzkriterium: Eine fremde Regel wird gemeldet, nicht übernommen.

Die BLF-Provisionierung kennt eine Übernahme (`adopt`). Von einer Fachdomäne verlangt sie dafür mehr als einen Aufruf
(`open-iam:SPEC-675` Nr. 5 c)):

- einen unveränderlichen Freigabedatensatz mit Vorschau aller Wirkungen, geführt von der Fachdomäne;
- eine eigene Umsetzung des Ports, die jeden Aufruf mit dieser Freigabe vergleicht;
- einen eigenen `OrderStore`-Adapter, der jeden Auftrag vor der Aufnahme gegen die Freigabe prüft.

Einen Auftragsspeicher führt Open NET sonst nicht
([`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--einbettung-und-fachdomänenübergreifende-nutzung)). Eigene Datensätze
sagt open-iam externen Fachdomänen noch nicht zu ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)).

## Entscheidung

Wir wählen **keine Übernahme: Open NET meldet Fremdbestand und verwaltet nur Ressourcen, die es selbst angelegt hat**.

1. Open NET ruft `adopt` nicht auf, und `ProvisioningAuthority` verweigert `ADOPT` für die Fachdomäne `net`.
2. Soll eine bestehende fremde Regel künftig verwaltet werden, wird die Kommunikation beantragt und genehmigt. Open NET
   legt dafür eine eigene Regel an. Die alte entfernt der Betreiber im Ziel.

## Verglichene Alternativen

Regeln dieser Sektion: **mindestens drei Optionen mit Pro/Contra** — „nichts
tun" ist eine davon. Eine ADR ohne Alternativen ist ein Postulat, kein
Entscheidungsprotokoll, und im Review nicht verteidigbar (Baseline-Regelwerk
`modul-04-adrs.md` §Ziel-Form: ADR (MADR)).

| Option | Pro | Contra |
|---|---|---|
| A — Nichts tun: die Frage offenlassen | Kein Aufwand; ohne eigene Umsetzung verweigert die BLF `ADOPT` ohnehin | Eine Umsetzung kann `adopt` später direkt durchreichen; eine fremde Regel würde dann ohne gebundene Freigabe geändert |
| B — Übernahme nach dem Verfahren der BLF | Bestehende Regeln kommen ohne Neuanlage in die Verwaltung | Freigabedatensatz, eigene Umsetzung des Ports und eigener `OrderStore`-Adapter für einen Fall, den das Lastenheft nicht verlangt; braucht [`SPEC-026`](../../../spec/specification.md#6-externe-verträge) |
| C — Aus Fremdbestand einen Antrag vorschlagen | Weniger Handarbeit bei der Einführung; fremde Regeln bleiben unberührt | Eine Zielregel sagt nicht, welcher Endpunkt oder Workload gemeint ist; eine solche Rückabbildung gibt es nicht. Lässt sich später ergänzen, ohne diese Entscheidung zu ändern |
| **D — Melden, nicht übernehmen (gewählt)** | Kein Weg, auf dem Open NET eine fremde Regel ändert; Aufträge bleiben allein bei der BLF | Handarbeit bei der Einführung in einem Ziel mit Bestand |

## Konsequenzen

- Positiv: Open NET braucht für Fremdbestand weder einen Freigabedatensatz noch einen Auftragsspeicher.
- Negativ: Bis der Betreiber die alte Regel entfernt, wirken beide. Ein Entzug in Open NET schließt den Zugriff so lange
  nicht; Open NET kann die fremde Regel nur melden.
- Negativ: Hat eine fremde Regel dieselbe Kennung wie die verlangte eigene, lässt die BLF sie unverändert. Die Freigabe
  bleibt dann sichtbar ohne Umsetzung.
- Negativ: Nach einem Restore auf einen Stand vor der Anlage kann eine eigene Regel als fremd gelten, wenn das Ziel
  keine Eigentumsmarker trägt (`open-iam:SPEC-675` Nr. 4). Open NET kann sie dann nicht mehr entfernen, auch wenn die
  Freigabe endet. Der Betreiber entfernt sie nach der Meldung im Ziel.
- Folgepflicht: Mit der Umsetzung entstehen die Prüfungen nach dem nächsten Abschnitt. Die Betriebsanleitung beschreibt
  das Ablösen bestehender Regeln und den Fall nach einem Restore.

## Fitness Function (falls maschinell prüfbar)

Es gibt noch keinen Code und kein Target dafür.

| Tooling | Regel | Make-Target |
|---|---|---|
| Architekturtest (Werkzeug offen) | Kein Aufruf von `adopt` in den Modulen von Open NET | noch keines, Folgepflicht |
| Test von [`ARC-008`](../../../spec/architecture.md#1-komponenten-übersicht) | `ProvisioningAuthority` antwortet auf `ADOPT` für jede Person mit `DENY` | noch keines, Folgepflicht |
| Test am simulierten Ziel | Eine fremde Regel ist nach Bestandslauf und Auftrag unverändert und wird gemeldet | noch keines, Folgepflicht |

## Re-Evaluierungs-Trigger

Regeln dieser Sektion: **jede ADR trägt einen Trigger** — eine beobachtbare
Bedingung — oder ausdrücklich *permanent*. Ohne Trigger gilt die Entscheidung
unbefristet weiter, auch wenn ihre Voraussetzung weg ist (Baseline-Regelwerk
`modul-04-adrs.md` §Kernidee (Modul 4)).

Eine dieser Bedingungen genügt:

- Das Lastenheft verlangt eine Übernahme ausdrücklich.
- Ein Betreiber kann Open NET nicht einführen, weil sich der Bestand eines Ziels nicht durch neue Regeln ablösen lässt.
- Die BLF bietet eine Übernahme an, für die eine Fachdomäne keinen eigenen `OrderStore`-Adapter braucht.

## Geschichte

| Datum | Ereignis | Verweis |
|---|---|---|
| 2026-12-23 | Proposed | — |
| 2026-12-23 | Accepted | — |

Nach `Accepted` wird diese Datei **nicht mehr inhaltlich überschrieben**.
Spätere Korrekturen oder Schärfungen entstehen als neue ADR mit
`Supersedes ADR-NNNN` (Baseline-Regelwerk `modul-04-adrs.md`
§Hard Rule für Accepted-ADRs).
