# ADR-Index — Open NET

| ID | Titel | Status | Bezug |
|---|---|---|---|
| [0001](0001-modulschnitt-nach-nutzern.md) | Modulschnitt nach Nutzern mit einem gemeinsamen Kern | Accepted (2026-12-23) | `LH-FA-12`, `LH-FA-13`, `LH-QA-04`, `LH-RB-01`, `LH-RB-02` |
| [0002](0002-keine-uebernahme-von-fremdbestand.md) | Keine Übernahme von Fremdbestand | Accepted (2026-12-23) | `LH-FA-08`, `LH-FA-11`, `LH-FA-12` |
| [0003](0003-verengungen-ausserhalb-des-restore-bereichs.md) | Verengungen außerhalb des Restore-Bereichs festhalten | Superseded by [ADR-0004](0004-verengungen-in-der-ablage-der-blf.md) (2026-12-25) | `LH-FA-11`, `LH-FA-01`, `LH-FA-03`, `LH-FA-04`, `LH-FA-12`, `LH-QA-09` |
| [0004](0004-verengungen-in-der-ablage-der-blf.md) | Verengungen in der Ablage der BLF festhalten; ersetzt [ADR-0003](0003-verengungen-ausserhalb-des-restore-bereichs.md) | Accepted (2026-12-25) | `LH-FA-11`, `LH-FA-01`, `LH-FA-03`, `LH-FA-04`, `LH-FA-12`, `LH-QA-09` |

## Konventionen

- ADRs sind nach `Accepted` **immutable** (siehe Baseline-Regelwerk `modul-04-adrs.md`).
- Schärfungen entstehen als neue ADR mit `Supersedes ADR-NNNN`.
- Bei `Accepted`: diesen Index aktualisieren (Status, Datum).
- Jede ADR deklariert im `**Schärft:**`-Feld *aufwärts*, welche Spec-Stelle
  sie verbindlich macht (Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)) —
  als Kennung (`SPEC-*`, `ARC-*`, `<PREFIX>-FA-*.<Buchstabe>`), ersatzweise als
  Abschnitt, wo die Sektion keine Kennungen vergibt.
  Prozess-ADRs ohne Spec-Stratum tragen `—`; die ADR eines Gates, dessen
  Werkzeug festlegt, was es prüft, schärft dessen Spec-Stelle.
