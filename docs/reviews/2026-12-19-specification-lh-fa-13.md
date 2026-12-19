# Review-Report zur Spezifikation — 2026-12-19

**Review-Art:** Plan-Review der Spezifikationsfortschreibung gegen Lastenheft, externe Verträge und Konventionen

**Gegenstand:** Arbeitsdiff in `spec/specification.md` auf Basis von `908efc4` · Diff-Hash `e460b7a` (Verfeinerungen
`LH-FA-13.a`, `LH-FA-13.b`, Struktur-IDs `SPEC-001` bis `SPEC-008`)

**Skill:** `.harness/skills/reviewer.md` @ `cabf376`
**Modell:** Claude Opus 5.5 · **Datum:** 2026-12-19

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

- Auftrag: technische Präzisierung von `LH-FA-13` (Einbindungsverfahren, Einzelupdate und Wechsel, gleichzeitiger
  Betrieb). Kein Slice, keine ADR.
- `spec/lastenheft.md` mit `LH-FA-07`, `LH-FA-08`, `LH-FA-13`, `LH-QA-02`, `LH-QA-07`, `LH-RB-02`, `LH-RB-03`,
  `LH-RB-04`.
- `spec/architecture.md` liegt als Vorlage vor (keine belegten `ARC-*`); `docs/plan/adr/` und
  `docs/plan/planning/open/` sind leer.
- `AGENTS.md` §3, `harness/conventions.md` (MR-000, ID-Schema).
- Baseline `v7.0.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Spezifikation; `v7.0.0` ·
  `regelwerk/grundlagen-source-precedence.md` §ID-Schema als Klammer, §Vergabe.
- Externe Verträge (spezifiziert, nicht gebaut): open-iam `spec/specification.md` SPEC-674 bis SPEC-680, SPEC-682
  (Abschnitt ab „SPEC-674 — Module `blf-provisioning-api`“) und SPEC-681 (Fehlercodes); open-iam `LH-FA-62`.
- Lastenhefte der Adapterprojekte open-net-k8s, -nftables, -ovn, -ovs, -srlinux (jeweils `LH-FA-01`, `LH-FA-02`,
  `LH-RB-03/04`).
- Vorheriger Review: `docs/reviews/2026-12-16-lastenheft-13415d6.md` (F-1 Zielbindung bei gleicher lokaler Kennung).
- Gate-Lauf: `make docs-check` grün (24 Dateien, 0 Befunde). Kein Gate prüft die Findings unten.

**Gegengelesene Zitate der BLF-Verträge — korrekt:** `TargetConnector`/`ConnectorDescriptor` (SPEC-678 Nr. 1/2),
Garantie erst nach bestandenen Vertragsfällen (SPEC-678 Nr. 2), `TargetBinding`/`BindingScope`/`ResourceRef`
(SPEC-675 Nr. 2/3), `proposeBinding`/`approveBinding`/`blockBinding` (SPEC-675 Nr. 5), `BINDING_OVERLAP` und
Vier-Augen-Prüfung bei `approveBinding`, Zustände `PROPOSED | ACTIVE | BLOCKED`, Schreibsperre und manuelle Entscheidung
(SPEC-677 Nr. 3 und 5), Fehlercodes in SPEC-681. Die neuen NET-Codes kollidieren mit keinem BLF-Code.

---

## Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-1 | HIGH | Die Wechselerkennung vergleicht allein `adapterVersion`; `NetBindingRecord` und `NetworkTargetProfile` tragen keine Identität des Adapterartefakts. Ein Wechsel auf einen anderen Adapter desselben `targetKind` mit gleicher Versionszeichenkette, oder ein neu gebautes Artefakt gleicher Version, löst kein `ADAPTER_VERSION_CHANGED` aus; die Bindung bleibt `ACTIVE`, und die alte Freigabe wird ungeprüft übertragen. | `LH-FA-13` („alte Freigaben werden nicht ungeprüft übertragen“), `LH-QA-02` (Herkunft und Integrität) | `spec/specification.md` · „die eingebundene Adapterversion mit der im Bindungsnachweis“ (Z. 75) | nein | Freigabe an Versionszeichenkette statt Artefaktidentität gebunden |
| F-2 | HIGH | Die Sperre nach `LH-FA-13.b` Schritt 2 hat weder eine Reihenfolge zum Worker der BLF noch einen Sicherheitskontext. Startet der Worker von `blf-provisioning`, bevor NET `blockBinding` aufgerufen hat, übernimmt er einen `PENDING`-Auftrag auf der noch `ACTIVE` Bindung und schreibt mit der ungeprüften neuen Version. `blockBinding` verlangt Sicherheitskontext, `commandId` und `ProvisioningAuthority` mit `BINDING_BLOCK` (SPEC-675 Nr. 5, SPEC-674 Nr. 3); ohne Umsetzung oder mit einer `DENY` (`PORT_NOT_CONFIGURED`) scheitert die Sperre, und die Bindung schreibt weiter (fail-open). | `LH-FA-13`, `LH-RB-04` („erneuten Bewertung vor weiteren betroffenen erlaubenden Schreiboperationen“) | `spec/specification.md` · „Beim Start vergleicht NET je Bindung“ (Z. 75) | nein | Sicherheitssperre ohne Reihenfolge und ohne Durchsetzungsgarantie |
| F-3 | HIGH | Schritt 3 verlangt die Klärung von Schreibsperren und unbekannten Ausgängen, während die Bindung `BLOCKED` ist, und hält sie bis dahin `BLOCKED`. Nach SPEC-677 Nr. 3 hebt bei `IDEMPOTENCY_KEY` und `CONDITIONAL_WRITE` erst ein Schreibaufruf die Sperre auf; SPEC-677 Nr. 2 a) weist jeden Schreibversuch auf einer nicht `ACTIVE` Bindung mit `BINDING_NOT_ACTIVE` ohne Zielzugriff ab, und `RESUME` hebt keine Sperre ohne Nachweis auf (Nr. 5). Zudem klärt die neue Adapterversion, deren Garantien erst in Schritt 4 nachgewiesen werden und bis dahin nach SPEC-678 Nr. 2 als `NONE` zählen. Szenario: ein Timeout vor dem Update unter `IDEMPOTENCY_KEY` hält die Bindung dauerhaft `BLOCKED`; das Verfahren hat keinen Ausgang. | `LH-FA-13` (Einzelupdate, Nachreview) | `spec/specification.md` · „geklärt (`SPEC-677 (BLF)` Nr. 3 und 5)“ (Z. 79) | nein | Zirkuläre Freigabebedingung beim Adapterwechsel |
| F-4 | MEDIUM | Schritt 4 setzt voraus, dass `approveBinding` eine `BLOCKED` Bindung wieder `ACTIVE` macht. SPEC-675 der BLF nennt diesen Übergang für Fachdomänen außer `iam` nicht (für `iam` löst ihn eine neue Übergabe, SPEC-674 Nr. 4 b)/d)), ebenso wenig, wer bei erneuter Freigabe als „vorlegende Person“ für die Vier-Augen-Prüfung gilt. Setzt die BLF `approveBinding` nur auf `PROPOSED` um, endet jede gesperrte Bindung in einer neuen Vorlage mit neuer `bindingId`, und Aufträge, Ressourcen und Eigentumsnachweise der alten Bindung sind verwaist. | `LH-FA-13` (Einzelupdate), `LH-RB-02` | `spec/specification.md` · „Die Bindung durchläuft Eignungsprüfung und Freigabe aus LH-FA-13.a, Schritte 4 und 5“ (Z. 81) | nein | Übergang im externen Vertrag vorausgesetzt, dort nicht spezifiziert |
| F-5 | MEDIUM | `SPEC-002` lässt einen `Evidence`-Eintrag nur zählen, wenn seine `adapterVersion` mit dem Bindungsnachweis übereinstimmt, dessen `adapterVersion` die zuletzt *freigegebene* Version ist (Z. 137, Z. 140). `LH-FA-13.a` Schritt 4 verlangt dagegen Übereinstimmung mit der *eingebundenen* Version. Beim Update (`LH-FA-13.b` Schritt 4) widersprechen sich beide Regeln: Wörtlich nach `SPEC-002` zählt kein Nachweis der neuen Version, und die erneute Freigabe scheitert stets mit `CAPABILITY_NOT_EVIDENCED`. | `LH-FA-13` (Einzelupdate), Maintainability (innere Widerspruchsfreiheit) | `spec/specification.md` · „`adapterVersion` ist die Version, für die die Bindung zuletzt freigegeben wurde“ (Z. 137) | nein | Widersprüchliche Bezugsgröße für Nachweisgültigkeit |
| F-6 | MEDIUM | `targetEnvironment` und `configDigest` werden bei der Freigabe gebunden, aber kein Schritt liest die tatsächliche Zielumgebung oder vergleicht sie später erneut; `LH-FA-13.b` erkennt allein Adapterwechsel. Szenario: Ein Kubernetes-Upgrade oder ein CNI-Wechsel ohne NetworkPolicy-Durchsetzung lässt die Bindung `ACTIVE`, und die Isolationsaussage bleibt bestehen. Das Lastenheft bindet Freigaben an die Zielversion und verlangt bei Änderung erneute Bewertung; die Adapterlastenhefte verlangen in `LH-FA-01` Negative die Abweisung bei inkompatibler Zielversion „wenn die Bindung geprüft wird“. | `LH-FA-13` („Freigaben binden … Zielversion“), `LH-RB-04`, `LH-FA-07` (Nachreview) | `spec/specification.md` · „`targetEnvironment` enthält genau die Schlüssel“ (Z. 138) | nein | Gebundene Voraussetzung ohne Erkennung ihrer Änderung |
| F-7 | MEDIUM | „Zieltyp nicht verfügbar“ hat keinen Durchsetzungsweg zum Schreibpfad der BLF; gesperrt wird nur über `blockBinding` bei geänderter `adapterVersion`. Szenario: NET wird aktualisiert, die unveränderte Adapterversion fällt aus `netCompatibility`; die Profilprüfung scheitert, die Versionen in `SPEC-002` stimmen überein, kein `blockBinding` folgt, und der beim Consumer verdrahtete Connector schreibt über die `ACTIVE` Bindungen weiter. Ebenso offen bleibt, ob Schritt 2 von `LH-FA-13.b` nach gescheitertem Schritt 1 überhaupt läuft. | `LH-FA-13` (Negative: inkompatibler Portvertrag) | `spec/specification.md` · „Der Zieltyp steht nicht zur Verfügung, seine“ (Z. 84) | nein | Sicherheitssperre ohne Reihenfolge und ohne Durchsetzungsgarantie |
| F-8 | MEDIUM | Schritt 2 prüft zwei Felder „gegen die laufende NET-Version“, nennt aber nur für `netCompatibility` eine Vergleichsform (Versionsbereich, Z. 117). Was `netContractVersion` bedeutet und wann sie „passt“ (`SPEC-004`), ist offen; widersprechen sich beide Felder, entscheiden zwei Umsetzungen verschieden, und ein Adapter gegen einen inkompatiblen Portvertrag kann zugelassen werden. | `LH-FA-13` (Negative), `LH-QA-05` | `spec/specification.md` · „prüft `netContractVersion` und `netCompatibility` gegen die“ (Z. 44) | nein | Prüfregel ohne Vergleichsrelation |
| F-9 | MEDIUM | `requiredCapabilities` und `Evidence.capability` sind freie Texte, das Profil dagegen typisierte Felder (`isolation`, `returnTraffic`, `addressFamilies` …). Wie eine verlangte Fähigkeit auf ein Profilfeld abgebildet wird (`CAPABILITY_NOT_DECLARED`) und welche Ausprägung „schwächer“ ist (Z. 63), ist nicht festgelegt. Szenario: verlangt „Rückverkehr zustandsbehaftet“, Profil `STATELESS`; ohne Ordnung entscheidet die Umsetzung, ob abgewiesen oder freigegeben wird. | `LH-FA-13` (Boundary: unterschiedliche Fähigkeiten), `LH-FA-07` | `spec/specification.md` · „requiredCapabilities: List<Text>“ (Z. 131) | nein | Prüfregel ohne Vergleichsrelation |
| F-10 | MEDIUM | „BLF-Versionsspanne“ ist nirgends definiert, und der Satz sagt nicht, was beim Einzelupdate mit der transitiven `blf-provisioning-api`-Abhängigkeit des Adapters geschieht. Szenario: Die neue Adapterversion verlangt eine höhere BLF-Version; die Abhängigkeitsauflösung des Consumers hebt die BLF der ganzen Installation an, also einen Framework-Versionswechsel, den das Akzeptanzkriterium „Einzelupdate“ ausschließt, oder der Build scheitert, ohne dass ein Code aus §4 greift. | `LH-FA-13` (Einzelupdate), `LH-QA-05` | `spec/specification.md` · „Die Kompatibilität der BLF-Ebene sichert der Build über“ (Z. 46) | nein | Abhängigkeitsauflösung beim Einzelupdate unbestimmt |
| F-11 | MEDIUM | NET übernimmt die Überschneidungsprüfung der BLF unverändert (gleicher `targetKind` und `endpoint`, ein `container` je Bindung) und ergänzt keine eigene. Zwei Adressen desselben Ziels (IP und DNS-Name eines Kubernetes-API-Servers, Unix-Socket und TLS bei OVS/OVN) oder mehrteilige Bereiche (mehrere Namespaces, `k8s` `LH-FA-02`; Tabelle mit Hooks, `nftables` `LH-RB-04`) werden so nicht als Überschneidung erkannt und beide freigegeben. Für den Nachweis exklusiver oder koordinierter Schreibverantwortung durch den Betreiber hat das Verfahren keinen Schritt; die „Grenze“ (Z. 65) nennt die Lücke ohne Ausgang. | `LH-FA-08` (Negative, zusätzlicher Nachweis: verschiedene Zugangspunkte), `LH-QA-02` | `spec/specification.md` · „Überschneidungsprüfung sind die der BLF“ (Z. 35) | nein | Bedrohung an Zielgrenze ohne Ausgang |
| F-12 | MEDIUM | Der externe Vertrag hat keinen Stand-Anker: Die Versionsspalte nennt einen Zustand statt einer Version, und die Nr.-Verweise (`SPEC-675 (BLF)` Nr. 5, `SPEC-677 (BLF)` Nr. 3 und 5 …) zeigen in eine fremde Spezifikation, die ohne Change Request fortgeschrieben wird. Ändert open-iam etwa `BindingScope` oder die Nummerierung, zeigen die Verweise still auf anderen Inhalt; kein Sensor folgt Verweisen über die Repository-Grenze. | `LH-RB-02` (Contract-Tests gegen die veröffentlichte BLF-Version), Maintainability | `spec/specification.md` · „`blf-provisioning-api` \| nicht veröffentlicht“ (Z. 189) | nein | Externer Vertrag ohne Stand-Anker |
| F-13 | LOW | Die Regel für fremde Kennungen (`SPEC-*` mit Zusatz „(BLF)“ im eigenen `SPEC-*`-Namensraum) ist im Kopf der Spezifikation deklariert statt als ID-Schema-Festlegung in `harness/conventions.md`; die Zeile `SPEC-008` hält sich selbst nicht an sie („SPEC-674 bis 682“ ohne Zusatz). Ab der eigenen Kennung `SPEC-674` sind beide nur noch am Zusatz unterscheidbar. | `harness/conventions.md` §Purpose (ID-Schema-Deklaration), MR-000 | `spec/specification.md` · „Kennungen mit dem Zusatz „(BLF)““ (Z. 11) | nein | Repo-lokale ID-Regel außerhalb des Konventionsspeichers |
| F-14 | INFO | Der Satz gilt absolut. Für Bindungen mit gleicher `coordinationRef`, die die BLF trotz Überschneidung freigibt, bezeichnen gleiche `externalKey` dieselbe Ressource im Ziel, werden aber als zwei Ressourcen geführt; die Zusammenführung nach SPEC-676 Nr. 2 greift dann nicht. Hinweis an den Architect, ob der koordinierte Fall ausgenommen werden soll. | `LH-FA-08`, `LH-FA-13` | `spec/specification.md` · „in verschiedenen Bindungen bezeichnen verschiedene Ressourcen“ (Z. 57) | nein | Absolute Aussage ohne zugelassenen Sonderfall |
| F-15 | INFO | „Genau ein Adapter je `targetKind`“ schließt aus, dass zwei Instanzen desselben Zieltyps mit verschiedenen Adapterversionen laufen (etwa Cluster mit unterschiedlicher Kubernetes-Version). Das trägt die Akzeptanzkriterien von `LH-FA-13`, verengt aber den Spielraum der Beschreibung („wenn die Kombination … mit den betroffenen Zielversionen kompatibel bleibt“). Validator-Frage, keine Review-Aktion. | `LH-FA-13` | `spec/specification.md` · „er bedient alle Bindungen dieses Zieltyps“ (Z. 43) | nein | Verengung gegenüber Lastenheft-Spielraum |
| F-16 | INFO | Der Satz ist zutreffend, macht aber auch das Kriterium „Boundary (Veröffentlichung)“ von `LH-FA-13` und die Release-Prüfung nach `LH-QA-07` von der unveröffentlichten BLF abhängig, nicht nur die produktive Ausführung nach `LH-RB-02`. Hinweis an den Planner (Wellenschnitt, Abhängigkeit zu open-iam). F-3 und F-4 berühren zudem Lücken im BLF-Vertrag selbst; ob deren Ausgang ein Change Request an open-iam ist, entscheidet der Architect. | `LH-FA-13`, `LH-RB-02`, `LH-QA-07` | `spec/specification.md` · „Bis dahin kann NET keinen Auftrag“ (Z. 191) | nein | Release-Abhängigkeit auf unveröffentlichten Vertrag |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · Referenz-Richtung: keine ADR-, Slice-, Wellen- oder Commit-Verweise, auch nicht in der Historie | geprüft, ohne Befund |
| `spec/` · Kennungs-Form: `LH-FA-13.a/.b` als Verfeinerung, `SPEC-001` bis `SPEC-008` fortlaufend je Datei, Fehler-Codes mit `SPEC-*` daneben | geprüft, ohne Befund |
| `spec/` · Zitate der BLF-Verträge (Namen, Zustände, Ports, Codes) | geprüft, ohne Befund |
| `spec/` · Gleichzeitiger Betrieb, Mehrinstanz über `ResourceRef.bindingId` (Kriterium „gleichzeitiger Betrieb“, vgl. F-1 des Vorreviews) | geprüft, ohne Befund |
| `spec/` · Einbindung ohne Änderung der Framework-Module, keine Selbstentdeckung (Happy Path `LH-FA-13`) | geprüft, ohne Befund |
| `spec/` · Redaction: `configDigest` ohne Zugangsdaten (`LH-QA-02`) | geprüft, ohne Befund |
| `spec/` · Kommentare und Zustandsfelder nach `AGENTS.md` §3.7 | geprüft, ohne Befund |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 3 |
| MEDIUM | 9 |
| LOW | 1 |
| INFO | 3 |

**Finding-Klassen dieses Laufs**

- Freigabe an Versionszeichenkette statt Artefaktidentität gebunden
- Sicherheitssperre ohne Reihenfolge und ohne Durchsetzungsgarantie (2×: F-2, F-7)
- Zirkuläre Freigabebedingung beim Adapterwechsel
- Übergang im externen Vertrag vorausgesetzt, dort nicht spezifiziert
- Widersprüchliche Bezugsgröße für Nachweisgültigkeit
- Gebundene Voraussetzung ohne Erkennung ihrer Änderung
- Prüfregel ohne Vergleichsrelation (2×: F-8, F-9)
- Abhängigkeitsauflösung beim Einzelupdate unbestimmt
- Bedrohung an Zielgrenze ohne Ausgang
- Externer Vertrag ohne Stand-Anker
- Repo-lokale ID-Regel außerhalb des Konventionsspeichers
- Absolute Aussage ohne zugelassenen Sonderfall
- Verengung gegenüber Lastenheft-Spielraum
- Release-Abhängigkeit auf unveröffentlichten Vertrag

## Verdikt

**Merge-blockierend:** ja. F-1 bis F-3 betreffen den Sicherheitspfad von `LH-FA-13.b`: Ein Wechsel kann eine alte
Freigabe ungeprüft übertragen (F-1, F-2), oder eine gesperrte Bindung findet keinen Ausgang (F-3). Die MEDIUM-Befunde
betreffen die Prüfbarkeit der Kriterien Einzelupdate und Negative sowie `LH-FA-08`.

**Übergabe:** Findings an den Implementer. Widerspricht er einem HIGH-Befund, läuft der Konflikt-Pfad über den Architect
mit diesem Report als Übergabe-Artefakt. F-3, F-4 und F-11 hängen teils am BLF-Vertrag in open-iam; ihr Ausgang
(NET-seitige Präzisierung oder Change Request an open-iam) ist eine Architect-Entscheidung, keine Herabstufung.
