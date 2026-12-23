# ADR-0001: Modulschnitt nach Nutzern mit einem gemeinsamen Kern

**Status:** Accepted

**Datum:** 2026-12-23

**Autor:** Claude (Architect)

**Bezug:** [`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--einbettung-und-fachdomänenübergreifende-nutzung),
[`LH-FA-13`](../../../spec/lastenheft.md#lh-fa-13--produktunabhängige-zielsystemintegration),
[`LH-QA-04`](../../../spec/lastenheft.md#lh-qa-04--architektur-und-unabhängigkeit),
[`LH-RB-01`](../../../spec/lastenheft.md#lh-rb-01--plattform-und-einbettung),
[`LH-RB-02`](../../../spec/lastenheft.md#lh-rb-02--externe-provisionierungsfähigkeit)

**Schärft:** [`ARC-001`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-002`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-007`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-008`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-010`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-011`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-013`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-014`](../../../spec/architecture.md#1-komponenten-übersicht),
[`architecture.md` §2](../../../spec/architecture.md#2-schichten-und-constraints)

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

[`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--einbettung-und-fachdomänenübergreifende-nutzung) überlässt die
Modulzerlegung der Architektur. Vorgegeben sind:

- keine Abhängigkeit von IAM, keine Modulzyklen, kein Zielclient im fachlichen Kern
  ([`LH-QA-04`](../../../spec/lastenheft.md#lh-qa-04--architektur-und-unabhängigkeit));
- Adapter entstehen in fremden Repositories und werden einzeln aktualisiert
  ([`LH-FA-13`](../../../spec/lastenheft.md#lh-fa-13--produktunabhängige-zielsystemintegration));
- es gibt keine zweite Auftragsmaschine neben der BLF-Provisionierung
  ([`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--einbettung-und-fachdomänenübergreifende-nutzung),
  [`LH-RB-02`](../../../spec/lastenheft.md#lh-rb-02--externe-provisionierungsfähigkeit));
- Open NET läuft im Prozess der Anwendung
  ([`LH-RB-01`](../../../spec/lastenheft.md#lh-rb-01--plattform-und-einbettung)).

Zu entscheiden ist, woran sich der Schnitt orientiert, wer die Bausteine verbindet und wo der Kern die
BLF-Provisionierung aufruft.

Zum Vergleich: Open IAM trennt seine Fachlogik in vier Module (`open-iam:SPEC-110`): Identität, Zugriff, Governance und
Provisionierung. Eine Anwendung kann dort Identitäten verwalten, ohne etwas zu provisionieren.

Annahmen, mit denen die Entscheidung steht und fällt:

- Wer Open NET einsetzt, braucht die ganze Kette von der Freigabe bis zum Sollzustand. Einen Nutzer für einen Teil des
  Kerns nennt das Lastenheft nicht.
- Netzwerkobjekte brauchen kein eigenes Typmodul. Das ist offen, weil open-iam externen Fachdomänen noch keine
  geschützten Datensätze zusagt ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)).

## Entscheidung

Wir wählen **fünf Module und einen Versionskatalog, geschnitten nach Nutzern, mit einem einzigen Modul für die
Fachlogik**.

1. `open-net-adapter-api` ist alles, was ein Adapter von Open NET braucht. `open-net-api` ist der Vertrag für die
   Anwendung, `open-net-testing` das Testkit für Adapterprojekte, `open-net-core` die Umsetzung. `open-net-bom` nennt
   die zusammengehörigen Versionen.
2. `open-net-domain` hat keinen eigenen Nutzer. Es ist ein eigenes Modul, damit der Build das Netzwerkmodell frei von
   Kern und BLF-Provisionierung hält.
3. Die Fachkomponenten liegen gemeinsam in `open-net-core`. Ihre Grenzen gelten innerhalb des Moduls nach
   [`architecture.md` §2](../../../spec/architecture.md#2-schichten-und-constraints).
4. Die Anwendung bildet die Komposition. Open NET liefert Bausteine und keine fertige Installation.
5. Allein [`ARC-008`](../../../spec/architecture.md#1-komponenten-übersicht) ruft die Ports der BLF-Provisionierung auf
   und beantwortet ihre Rückfragen. [`ARC-007`](../../../spec/architecture.md#1-komponenten-übersicht) nutzt nur ihre
   Datentypen. [`ARC-011`](../../../spec/architecture.md#1-komponenten-übersicht) prüft und übergibt die Connectoren und
   nennt die verlangten Ports.

## Verglichene Alternativen

Regeln dieser Sektion: **mindestens drei Optionen mit Pro/Contra** — „nichts
tun" ist eine davon. Eine ADR ohne Alternativen ist ein Postulat, kein
Entscheidungsprotokoll, und im Review nicht verteidigbar (Baseline-Regelwerk
`modul-04-adrs.md` §Ziel-Form: ADR (MADR)).

| Option | Pro | Contra |
|---|---|---|
| A — Nichts tun: kein Schnitt, ein einziges Modul | Kein Aufwand für Versionen und Kanten; später teilbar | Ein Adapter hinge am ganzen Kern, und jede Änderung am Kern beträfe jedes Adapterprojekt; das widerspricht der unabhängigen Entwicklung nach [`LH-FA-13`](../../../spec/lastenheft.md#lh-fa-13--produktunabhängige-zielsystemintegration) |
| B — Mehrere Fachmodule wie bei Open IAM | Der Build erzwingt die Grenzen zwischen Governance, Ableitung und Anbindung | Kein Nutzer für einen Teil; mehr Artefakte und öffentliche Verträge zwischen ihnen, die danach stabil bleiben müssen |
| C — Wie gewählt, dazu ein eigenes Modul für die Anbindung an die BLF-Provisionierung | Der Build erzwingt die wichtigste innere Grenze | [`ARC-007`](../../../spec/architecture.md#1-komponenten-übersicht) und [`ARC-011`](../../../spec/architecture.md#1-komponenten-übersicht) brauchen `blf-provisioning-api` ebenfalls; der Kern verlöre die Abhängigkeit also nicht, und die Rückrichtungen würden zu Verträgen zwischen Modulen |
| D — Wie gewählt, aber mit fertiger Installation von Open NET | Schneller Einstieg für die Anwendung | Open NET wählte Datenbank, Adapter und Betriebsform mit; eine gemeinsame Installation mit Open IAM bräuchte dennoch eine eigene Komposition |
| **E — Schnitt nach Nutzern, ein Kern, Komposition bei der Anwendung (gewählt)** | Jeder Nutzer hängt nur von dem ab, was er braucht; innere Grenzen lassen sich ohne Bruch für Nutzer verschieben | Der Build erzwingt die Grenzen im Kern nicht |

## Konsequenzen

- Positiv: Ein Adapter hängt von zwei Verträgen ab, `blf-provisioning-api` und `open-net-adapter-api`, und nicht vom
  Kern.
- Positiv: Ändert open-iam das Verhalten der Provisionierungsports, betrifft das im Kern vor allem
  [`ARC-008`](../../../spec/architecture.md#1-komponenten-übersicht).
- Positiv: Der Kern lässt sich später teilen, ohne `open-net-api` und `open-net-adapter-api` zu ändern.
- Negativ: Bis es einen Architekturtest gibt, hält nur das Review die Grenzen im Kern.
- Negativ: `open-net-api` hängt von `open-net-adapter-api` ab. Ein Bruch im Adaptervertrag kann deshalb auch die
  Anwendung treffen.
- Negativ: Die Anwendung verbindet BLF, Open NET, Adapter und Persistenz selbst.
- Folgepflicht: Mit dem ersten Code entstehen der Architekturtest nach dem nächsten Abschnitt und sein Eintrag im
  Gate-Index.

## Fitness Function (falls maschinell prüfbar)

Es gibt noch keinen Code und kein Target für Architekturregeln. Die Tabelle nennt die Regeln, die mit dem ersten Code
ein Target bekommen.

| Tooling | Regel | Make-Target |
|---|---|---|
| Prüfung der Modulabhängigkeiten im Build | Nur die Kanten der Modultabelle in [`architecture.md` §2](../../../spec/architecture.md#2-schichten-und-constraints); keine Zyklen, keine IAM-Module, kein Zielclient im Kern | noch keines, Folgepflicht |
| Architekturtest (Werkzeug offen) | Innerhalb von `open-net-core` nur die Kanten der Schichttabelle in [`architecture.md` §2](../../../spec/architecture.md#2-schichten-und-constraints) | noch keines, Folgepflicht |
| Architekturtest (Werkzeug offen) | Aufrufe und Umsetzungen der Ports aus `blf-provisioning-api` nur in [`ARC-008`](../../../spec/architecture.md#1-komponenten-übersicht), ausgenommen die Übergabe der Connectoren durch [`ARC-011`](../../../spec/architecture.md#1-komponenten-übersicht) | noch keines, Folgepflicht |

## Re-Evaluierungs-Trigger

Regeln dieser Sektion: **jede ADR trägt einen Trigger** — eine beobachtbare
Bedingung — oder ausdrücklich *permanent*. Ohne Trigger gilt die Entscheidung
unbefristet weiter, auch wenn ihre Voraussetzung weg ist (Baseline-Regelwerk
`modul-04-adrs.md` §Kernidee (Modul 4)).

Eine dieser Bedingungen genügt:

- Eine Anwendung oder ein anderes Projekt braucht einen Teil des Kerns ohne den Rest.
- open-iam sagt externen Fachdomänen Datensätze oder eigene Typen zu
  ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)), und Netzwerkobjekte brauchen dafür ein eigenes
  Typmodul.
- `open-net-domain` hält nach der ersten Umsetzung keine Grenze, die ein Paket im API-Modul nicht ebenso hielte.

## Geschichte

| Datum | Ereignis | Verweis |
|---|---|---|
| 2026-12-23 | Proposed | — |
| 2026-12-23 | Accepted | — |

Nach `Accepted` wird diese Datei **nicht mehr inhaltlich überschrieben**.
Spätere Korrekturen oder Schärfungen entstehen als neue ADR mit
`Supersedes ADR-NNNN` (Baseline-Regelwerk `modul-04-adrs.md`
§Hard Rule für Accepted-ADRs).
