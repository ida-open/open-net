# Review-Report zur Spezifikation LH-FA-13 (Nachreview) — 2026-12-23

**Review-Art:** Plan-Review der Spezifikationsfortschreibung gegen Lastenheft, externen Vertrag und Konventionen

**Gegenstand:** `main...90d07bf`, Dateien `spec/specification.md` und `harness/conventions.md`; Schwerpunkt
`c0b0879..90d07bf` (`LH-FA-13.a`, `LH-FA-13.b`, `SPEC-001`, `-002`, `-004`, `-005`, `-006`, `-009`, `-012`)

**Skill:** `.harness/skills/reviewer.md` @ `cabf376`
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-23

> **Zitier-Form** *(dieser Block bleibt stehen — er ist Norm, kein
> Ausfüll-Hinweis; die `<Platzhalter>` darin sind Formbeispiele)*. Dieser
> Report friert ein; was er zitiert, bewegt sich
> weiter. Deshalb: **Kennung, nicht Adresse** — `slice-<Kennung>` statt seines
> Lifecycle-Pfads, `make <target>` statt eines Links auf die Sensor-Datei, eine
> Baseline-Stelle als **Tag + Pfad in Inline-Code** statt als Link
> (`v<X.Y.Z>` · `regelwerk/<datei>.md` §<Abschnitt>). Der vendored Baum trägt
> genau einen Tag; der Sprung löscht den alten, und ein Link darauf färbt beim
> nächsten Bump ein Artefakt rot, das niemand mehr anfassen darf. Ein `pfad`-Feld
> auf den **geprüften Gegenstand** ist davon nicht betroffen — es zitiert den
> Stand des Laufs und darf ihn festhalten (`v<X.Y.Z>` ·
> `regelwerk/grundlagen-harness-dateien.md` §harness/README.md als
> Einstiegspunkt — diese Zeile ist selbst ein Beispiel der Form).

**Eingangs-Kontext**

- Kein Slice, keine ADR in diesem Repo; `docs/plan/adr/` und `docs/plan/planning/open/` sind leer.
- `spec/lastenheft.md`: `LH-FA-04`, `-06` bis `-09`, `-11` bis `-13`, `LH-QA-02`, `LH-QA-05`, `LH-QA-07`, `LH-RB-02`,
  `LH-RB-04`.
- `AGENTS.md` §3 und §5, `harness/conventions.md`.
- Externer Vertrag am zitierten Stand open-iam `1f2fe8d6b`: `open-iam:SPEC-674` bis `open-iam:SPEC-682`, dazu
  `open-iam:SPEC-119`, `-141`, `-428` und die open-iam-ADR 0154. Mit (BLF) sind unten diese Abschnitte gemeint.
- Vorgänger: `docs/reviews/2026-12-19-specification-lh-fa-13.md` (F-1 bis F-16).

---

## Status der Findings F-1 bis F-16

| ID | War | Status | Beleg am Stand `90d07bf` |
|---|---|---|---|
| F-1 | HIGH | behoben | Verglichen werden `connectorId` und `connectorVersion` (`LH-FA-13.b` Schritt 2, `SPEC-004`). Der Rest (neu gebautes Artefakt gleicher Version) ist als Grenze mit Ausgang benannt: eigene `connectorVersion` je Artefakt, Prüfung im Build nach `LH-QA-02`. |
| F-2 | HIGH | behoben | Die BLF sperrt bei der Initialisierung selbst und prüft vor jedem Schreibaufruf (SPEC-675 Nr. 3 b), SPEC-677 Nr. 2 a)); NET ruft kein `blockBinding` auf. |
| F-3 | HIGH | behoben | Die Klärung liegt nach der Freigabe und wirkt je Ressource (`LH-FA-13.b` Schritt 5, SPEC-677 Nr. 3); die Bindung hat einen Ausgang. |
| F-4 | MEDIUM | behoben | Erneute Vorlage derselben Bindung mit neuem `proposedBy` ist in SPEC-675 Nr. 5 a) und b) geregelt und in Schritt 4 zutreffend übernommen. |
| F-5 | MEDIUM | behoben | `SPEC-004` und `LH-FA-13.a` Schritt 4 beziehen Nachweise übereinstimmend auf die eingebundene Umsetzung. |
| F-6 | MEDIUM | teilweise | Die Zielumgebung wird in `LH-FA-13.a` Schritt 7 erneut gelesen. `configDigest` vergleicht weiterhin kein Schritt nach der Freigabe; `environmentKeys` nennt nur Versionen von Komponenten. Szenario: Die Policy-Durchsetzung des CNI wird bei gleicher Version abgeschaltet oder die Bindungskonfiguration geändert; `environmentCurrent` bleibt `true`, die Isolationsaussage bleibt stehen (`LH-FA-07` Nachreview, `LH-FA-09`, `LH-RB-04`). |
| F-7 | MEDIUM | behoben | Der Connector wird nicht an die BLF gegeben; ohne ihn schreibt keine Bindung (SPEC-675 Nr. 3 b)). Folge siehe F-22. |
| F-8 | MEDIUM | behoben | Schritt 2 nennt für beide Felder die Vergleichsform und verlangt beide Bedingungen. |
| F-9 | MEDIUM | behoben | `SPEC-003` bildet jede Fähigkeit auf einen Profilwert ab. Für `restrictions` siehe F-25. |
| F-10 | MEDIUM | offen | Der undefinierte Begriff ist entfallen, die Frage auch: Kein Satz sagt, was beim Einzelupdate gilt, wenn die neue Adapterversion eine höhere `blf-provisioning-api` verlangt. Szenario: Die Abhängigkeitsauflösung hebt die BLF der Installation an, also ein Framework-Versionswechsel, den „Boundary (Einzelupdate)“ ausschließt. |
| F-11 | MEDIUM | teilweise | Zugangspunkte: an die Betreiberzuordnung der BLF gebunden (SPEC-675 Nr. 3 a)). Offen: mehrteilige Bereiche (Commit-Text nennt sie offen, ohne Ausgang) und der Betreibernachweis exklusiver oder koordinierter Schreibverantwortung. Szenario: Zwei unabhängige Installationen beanspruchen denselben Bereich; die BLF erkennt fremde Installationen nicht, `LH-FA-13.a` verlangt keinen Nachweis, beide werden freigegeben (`LH-FA-08` Nachreview). |
| F-12 | MEDIUM | behoben | `SPEC-012` nennt den Commit und die Pflicht zum Abgleich vor Übernahme eines neueren Stands. |
| F-13 | LOW | behoben | `harness/conventions.md` §Fremde Kennungen; alle Zitate tragen die Form `open-iam:SPEC-NNN`. |
| F-14 | INFO | behoben | `LH-FA-13.a` Schritt 6 nimmt Bindungen mit gemeinsamer `coordinationRef` aus. |
| F-15 | INFO | nicht Sache des Reviews | Validator-Frage. Die BLF verlangt inzwischen selbst höchstens eine Umsetzung je `(domainId, targetKind)` (SPEC-678 Nr. 1). |
| F-16 | INFO | nicht Sache des Reviews | Planner-Frage; die Abhängigkeit steht unverändert in §6. |

## Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. Die Zählung setzt den Vorgänger-Report fort.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-17 | HIGH | `ReleaseCheck.current` unterscheidet nur `resourceId` und `desiredVersion`, nicht die Auftragsart; `WITHDRAWN` verwirft jeden Auftrag dieser Version (SPEC-677 Nr. 2 c) (BLF)). Eine Sollversion mit Entzug und Erweiterung gilt als „erweiternd“: Entfällt Port 22 und kommt Port 443 hinzu, endet bei abweichender Umgebung auch der Entzug `DISCARDED`, und Port 22 bleibt offen, entgegen „Einschränkende Aufträge … laufen weiter“. Umgekehrt meldet eine zuletzt nur einschränkende Version `RELEASED`; ein Drift-`RESTORE` zu ihr kann eine Regel neu anlegen, also trotz Sperre erweitern. | `LH-FA-07`, `LH-FA-06`, `LH-RB-04` | `spec/specification.md` · „erweiternde Sollversion meldet `ReleaseCheck`“ (LH-FA-13.a Schritt 7) | nein | Sperre an Größe gebunden, die Entzug und Erweiterung nicht trennt |
| F-18 | MEDIUM | Der Ausgang aus der Umgebungssperre ist unvollständig. `WITHDRAWN` verwirft Aufträge endgültig, und kein Schritt zeichnet den Sollzustand nach der Bestätigung neu auf: Ein kurzer Lesefehler der Umgebung lässt eine genehmigte Verbindung dauerhaft uneingerichtet. Zudem setzt `SPEC-004` `approvedEnvironment` nur „bei jeder Freigabe“; wörtlich bleibt `environmentCurrent` nach der Bestätigung `false`. | `LH-FA-07`, `LH-FA-06`, Maintainability | `spec/specification.md` · „Aufgehoben wird der Zustand durch eine erneute Eignungsprüfung“ | nein | Sperre ohne vollständigen Ausgang |
| F-19 | MEDIUM | „beim Start“ hat keine Reihenfolge zum Worker der BLF, der nach `READY` anläuft (`open-iam:SPEC-428` Nr. 3 h)). Szenario: Während des Stillstands wird das CNI getauscht; der Worker schreibt einen offenen erweiternden Auftrag, solange `environmentCurrent` noch den alten Wert `true` trägt. | `LH-RB-04`, `LH-FA-07` | `spec/specification.md` · „NET liest die Zielumgebung beim Start und bei jedem“ | nein | Sicherheitssperre ohne Reihenfolge und ohne Durchsetzungsgarantie |
| F-20 | MEDIUM | Kein BLF-Port liefert Aufträge, Sperren oder Ressourcen je Bindung: `resource` und `OrderStore.byResource` verlangen die `resourceId`, `held` liefert nur `HELD`. Auch eine Leseoperation für `TargetBinding` fehlt, und `InitializationReport` hat kein Feld für gesperrte Bindungen; NET kennt damit weder Sperre noch aktuelle `version`, die `proposeBinding` in Schritt 4 verlangt. Szenario: Nach dem Neustart fehlt NET die Liste, oder die erneute Vorlage endet mit `OBJECT_VERSION_CONFLICT`. Einen eigenen Ressourcenindex nennt `SPEC-004` nicht. | `LH-FA-13` (Wechsel), `LH-FA-12` | `spec/specification.md` · „aus dem Bestand der BLF zusammen“ (LH-FA-13.b Schritt 3) | nein | Fähigkeit im externen Vertrag vorausgesetzt, dort nicht vorhanden |
| F-21 | MEDIUM | Das Verfahren gilt auch für „einen anderen Adapter desselben `targetKind`“, setzt aber unveränderte `classes` voraus. Verlangt die neue Umsetzung andere Klassen, Felder oder `keyFields`, bleibt nur eine neue Bindung (SPEC-675 Nr. 5 a) (BLF)); sie überschneidet sich mit der alten gesperrten Bindung, endet mit `BINDING_OVERLAP`, und Ressourcen und Eigentumsnachweise hängen an der alten. Ein Ausgang ist nicht genannt. | `LH-FA-13` („Bei Wechsel oder inkompatibler Änderung“) | `spec/specification.md` · „mit unveränderter `bindingId`, unverändertem Ziel, Bereich, Klassen“ | nein | Verfahren ohne Ausgang für zugelassenen Fall |
| F-22 | MEDIUM | Die gescheiterte Profilprüfung eines Adapters verhindert bei `ACTIVE` Bindung den Start der ganzen Installation. Szenario: Ein NET-Update schließt einen Adapter über `netCompatibility` aus; in einer gemeinsamen Komposition stehen auch IAM und alle übrigen Adapter samt Entzügen. Der genannte Ausweg „etwa der bisherigen Version“ hilft nicht, wenn sich NET geändert hat; Rückkehr zur alten NET-Version oder Sperre der Bindung vor dem Wechsel nennt der Text nicht. | `LH-FA-12` (Boundary: Domänen unabhängig nutzbar), `LH-FA-13` | `spec/specification.md` · „scheitert die Initialisierung der Installation mit“ | nein | Teilausfall sperrt die ganze Installation |
| F-23 | MEDIUM | `TargetSession` verlangt `secrets` und `attemptId`; weder `TargetBinding` noch `NetBindingRecord` nennt die `SecretRef`, und einen Versuch gibt es vor der Freigabe nicht. Die BLF gibt Sessions allein an die freigegebene Umsetzung (SPEC-678 Nr. 1 (BLF)). Szenario: NET verwendet die `SecretRef` der Schreibzugangsdaten, weil nichts anderes verlangt ist; nach einem Wechsel erhält sie der noch nicht freigegebene Adapter über die Umgebungsabfrage. | `LH-QA-02` (minimal berechtigte Identitäten), `LH-FA-13` | `spec/specification.md` · „Für die Umgebungsabfrage bildet NET sie selbst“ (`SPEC-002`) | nein | Zugangsdaten vor Freigabe ohne festgelegte Herkunft und Begrenzung |
| F-24 | MEDIUM | Der Satz schreibt der BLF zu, alle einschränkenden Aufträge mit `PROTECTIVE_MEASURE_BLOCKED` zu melden. SPEC-677 Nr. 2 a) und `PRV-CT-35` (BLF) tun das nur für Schutzmaßnahmen (`Demand.protective = true`); ein gewöhnlicher Entzug ist nur als unerledigt mit `CONNECTOR_VERSION_CHANGED` gemeldet. Szenario: Ein Betreiber alarmiert auf den Code und übersieht blockierte gewöhnliche Entzüge. | `LH-FA-10` (Sicherheitsentzug sichtbar), Maintainability | `spec/specification.md` · „unerledigt und zusätzlich mit `PROTECTIVE_MEASURE_BLOCKED`“ | nein | Fremdes Zitat weiter als die Quelle |
| F-25 | MEDIUM | `restrictions` ist freier Text, NET soll danach aber abweisen. Szenario: „keine Portbereiche bei SCTP“ kann NET nicht auswerten; die Vorgabe wird aufgezeichnet und scheitert erst am Connector oder wird dort anders gelesen. | `LH-FA-13` (Einschränkungen, keine Abschwächung) | `spec/specification.md` · „`restrictions` nennt nicht unterstützte Parameterformen“ (`SPEC-001`) | nein | Prüfregel ohne Vergleichsrelation |
| F-26 | LOW | Zwei Stellen sind ungenau. Einschränkende Aufträge schreiben „bis zur Freigabe nicht“, nach Schritt 6 aber in `QUARANTINED` erst nach `RESUME`; `SPEC-011` nennt nur „Keine Erweiterung“, obwohl `UNREADABLE` in Schritt 4 die Freigabe verhindert. | Maintainability (innere Widerspruchsfreiheit) | `spec/specification.md` · „Auch einschränkende Aufträge schreiben bis zur Freigabe nicht“ | nein | Zusammenfassung weicht vom Verfahrensschritt ab |
| F-27 | INFO | Schritt 5 liest „neue Schreibfreigabe“ aus „Boundary (Nachreview)“ je Ressource, nicht je Bindung. `LH-FA-06` („betroffene Umfang gesperrt“) stützt das, und der BLF-Vertrag lässt nichts anderes zu; die Bestätigung der Lesart liegt beim Validator. | `LH-FA-13` | `spec/specification.md` · „keine Schreibfreigabe für eine Ressource mit“ | nein | Lesart eines Abnahmekriteriums |
| F-28 | INFO | open-iam `main` steht bei `2eb01bebb`; die Abschnitte SPEC-674 bis SPEC-682 sind seit `1f2fe8d6b` unverändert. Der Stand-Anker ist aktuell. | `SPEC-012` | `spec/specification.md` · „open-iam `1f2fe8d6b`“ | nein | Externer Vertrag, Stand geprüft |

## Antworten auf die gestellten Fragen

1. **Gescheiterte Profilprüfung mit `ACTIVE` Bindung:** vertragstreu. SPEC-675 Nr. 3 b) (BLF) verlangt genau dieses
   Scheitern mit `PORT_NOT_CONFIGURED`. Mit `LH-FA-13` Negative und `LH-FA-12` Negative ist es vereinbar, denn es wird
   nichts geschrieben. Mit `LH-FA-12` Boundary ist es in einer gemeinsamen Komposition nicht ohne Weiteres vereinbar
   (F-22).
2. **BLF-Ports für Schritt 3:** nein, nicht je Bindung. Je bekannter `resourceId` sind Sperre, Eigentum und Aufträge
   lesbar; Auflistung je Bindung und Lesen der Bindung selbst fehlen (F-20).
3. **Abgleich vor erneuter Schreibfreigabe:** ja, bei Lesart je Ressource (F-27). Unbekannte Ausgänge halten die Sperre
   bis zum Nachweis, und die BLF gleicht jede Ressource vor dem ersten Schreibaufruf ab. Schritt 3 selbst trägt dazu
   nur Information bei und ist derzeit nicht ausführbar (F-20); bei geänderten Klassen fehlt der Weg (F-21).
4. **`TargetSession` durch NET:** nicht verboten. Die Beschränkung in SPEC-678 Nr. 1 bindet die Bibliothek und
   betrifft die Weitergabe an den Connector. Vorgesehen ist die Bildung durch NET aber auch nicht; Herkunft von
   `secrets` und `attemptId` ist offen, und der Schutzzweck wird umgangen (F-23).
5. **`QUARANTINED` und `RESUME`:** ja, die Aussage stimmt (SPEC-677 Nr. 2 a) und Nr. 5, SPEC-119 Nr. 3). `RESUME`
   beginnt mit Lesen und hebt keine Schreibsperre auf. Aufträge, die während der Sperre kein Worker aufnahm, bleiben
   `PENDING` und laufen nach der Freigabe ohne `RESUME`; überholte Aufträge lassen sich nur verwerfen.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · alle `open-iam:`-Zitate, Nummer und Unterpunkt am Stand `1f2fe8d6b` | geprüft, alle Nummern stimmen; inhaltlich abweichend nur F-24 |
| `spec/` · `LH-FA-13.b` Schritte 1, 2, 4 und 6 gegen SPEC-675 Nr. 3 und 5 (BLF) | geprüft, ohne Befund |
| `spec/` · Aussage zu `blockBinding` und `BINDING_REOPEN` | geprüft, ohne Befund |
| `spec/` · `SPEC-009` als *zurückgezogen* markiert, Nummer nicht neu vergeben | geprüft, ohne Befund |
| `spec/` · keine ADR-, Slice- oder Wellen-Verweise; Historie; Kommentare nach `AGENTS.md` §3.7 | geprüft, ohne Befund |
| `harness/conventions.md` · §Fremde Kennungen | geprüft, ohne Befund |

## Summary

| Kategorie | Neu | Aus dem Vorgänger offen oder teilweise |
|---|---|---|
| HIGH | 1 | 0 |
| MEDIUM | 8 | 3 (F-6, F-10, F-11) |
| LOW | 1 | 0 |
| INFO | 2 | 0 |

**Finding-Klassen dieses Laufs:** Sperre an Größe gebunden, die Entzug und Erweiterung nicht trennt · Sperre ohne
vollständigen Ausgang · Sicherheitssperre ohne Reihenfolge und ohne Durchsetzungsgarantie · Fähigkeit im externen
Vertrag vorausgesetzt, dort nicht vorhanden · Verfahren ohne Ausgang für zugelassenen Fall · Teilausfall sperrt die
ganze Installation · Zugangsdaten vor Freigabe ohne festgelegte Herkunft und Begrenzung · Fremdes Zitat weiter als die
Quelle · Prüfregel ohne Vergleichsrelation · Zusammenfassung weicht vom Verfahrensschritt ab · Lesart eines
Abnahmekriteriums · Externer Vertrag, Stand geprüft · Gebundene Voraussetzung ohne Erkennung ihrer Änderung (F-6) ·
Abhängigkeitsauflösung beim Einzelupdate unbestimmt (F-10) · Bedrohung an Zielgrenze ohne Ausgang (F-11)

## Verdikt

**Merge-blockierend:** ja. Die drei HIGH-Befunde des Vorgängers sind behoben. F-17 ist neu und betrifft den
Sicherheitspfad: Die Umgebungssperre kann einen Entzug verwerfen und eine Erweiterung durchlassen. Dazu kommen die
MEDIUM-Befunde.

**Übergabe:** Findings an den Implementer. F-20 und F-21 berühren Lücken im BLF-Vertrag; ob NET sie selbst schließt
oder ein Change Request an open-iam geht, entscheidet der Architect mit diesem Report als Übergabe-Artefakt.
