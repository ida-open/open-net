# Review-Report zur Spezifikation LH-FA-13 (zweites Nachreview) — 2026-12-23

**Review-Art:** Plan-Review der Spezifikationsfortschreibung gegen Lastenheft, externen Vertrag und Konventionen

**Gegenstand:** `spec/specification.md` als Ganzes am Stand `82c8bd4`; Schwerpunkt `90d07bf..82c8bd4`
(`LH-FA-13.a` Schritte 3 bis 8, `LH-FA-13.b` Schritt 1 und „Entzüge während der Sperre“, `SPEC-001`, `-002`, `-004`,
`-010`, `-011`, `-013` bis `-016`)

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
- `spec/lastenheft.md`: `LH-FA-02`, `-04` bis `-13`, `LH-QA-02`, `LH-RB-02`, `LH-RB-04`; `AGENTS.md` §3 und §5;
  `harness/conventions.md`.
- Externer Vertrag am zitierten Stand open-iam `1f2fe8d6b`: SPEC-674 bis SPEC-682, dazu SPEC-119, -139, -428 und die
  Quelldatei des Typs `ErrorCode` in `blf-api`. Mit (BLF) sind unten diese Abschnitte gemeint.
- Adapter-Lastenhefte: `open-net-k8s` `9618f4d`, `open-net-nftables` `2d99c63`, `open-net-ovn` `66e7ded`,
  `open-net-ovs` `bcb8e0b`, `open-net-srlinux` `e43ca97`.
- Vorgänger: `docs/reviews/2026-12-19-specification-lh-fa-13.md` (F-1 bis F-16),
  `docs/reviews/2026-12-23-specification-lh-fa-13-nachreview.md` (F-17 bis F-28).

---

## Status der offenen Findings

| ID | War | Status | Beleg am Stand `82c8bd4` |
|---|---|---|---|
| F-6 | MEDIUM | behoben | `LH-FA-13.a` Schritt 7 berechnet auch den Konfigurations-Prüfwert neu; `environmentKeys` nennt Voraussetzungen mit ihrem Zustand. Neu daneben: Alter der Lesung (F-40), Weg der Konfiguration (F-37). |
| F-10 | MEDIUM | behoben | `LH-FA-13.b` Schritt 1: Verlangt der Adapter eine höhere `blf-provisioning-api`, scheitert der Build; ein eigener Versionswechsel des Frameworks geht voraus. |
| F-11 | MEDIUM | behoben | Nachweis der Schreibverantwortung: Schritte 3 und 5, `WriteResponsibility`, `SPEC-013`. Mehrteilige Bereiche: Absatz „Verwaltungsbereich“; dessen Verhältnis zu den Adaptern siehe F-41. |
| F-17 | HIGH | behoben | `ReleaseCheck` antwortet nur noch fachlich; der Umgebungswächter entscheidet je Operation. Die neue Lösung hat eigene Lücken (F-29, F-30). |
| F-18 | MEDIUM | teilweise | Schritt 8 nennt den Ausgang, `SPEC-004` setzt beide freigegebenen Werte auch bei der Bestätigung. Offen: Übergang `CHANGED` nach `UNREADABLE` (F-33), Erkennen der aufgehaltenen Aufträge (F-36), erneute Freigabe (F-44). |
| F-19 | MEDIUM | behoben | `SPEC-015`: Der Prozess liest vor seiner ersten erweiternden Operation; ein gespeichertes `CURRENT` genügt nicht. Mehrere Instanzen im laufenden Betrieb siehe F-34. |
| F-20 | MEDIUM | offen, extern | Bewusst unverändert, Antwort von open-iam steht aus. Die BLF-Abschnitte sind auf open-iam `main` (`f796b7657`) unverändert. |
| F-21 | MEDIUM | offen, extern | wie F-20 |
| F-22 | MEDIUM | offen, extern | wie F-20 |
| F-23 | MEDIUM | behoben | Eigene `EnvironmentSession` mit `probeSecrets`; die `TargetSession` erhält die Umgebungsabfrage nie. Rest: F-46. |
| F-24 | MEDIUM | behoben | Nur Schutzmaßnahmen tragen zusätzlich `PROTECTIVE_MEASURE_BLOCKED`. Rest: F-45. |
| F-25 | MEDIUM | behoben | `Restriction` ist typisiert, die Vergleichsregel steht in `SPEC-001`. |
| F-26 | LOW | behoben | „Entzüge während der Sperre“ verweist auf Schritt 6; `SPEC-011` nennt „Keine Freigabe, keine Erweiterung“. |
| F-27 | INFO | unverändert | Lesart je Ressource; Bestätigung liegt beim Validator. |
| F-28 | INFO | weiter gültig | open-iam `main` steht bei `f796b7657`; SPEC-119, SPEC-428 und SPEC-674 bis SPEC-682 sind zeichengleich mit `1f2fe8d6b`. |

F-1 bis F-5, F-7 bis F-9 und F-12 bis F-14 waren im Vorgänger behoben; das Delta öffnet keinen davon wieder. F-15 und
F-16 bleiben Fragen an Validator und Planner.

## Findings

Das Output-Schema steht in `.harness/skills/reviewer.md`. Die Zählung setzt den Vorgänger-Report fort.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-29 | HIGH | Die Unveränderlichkeit gilt für NET, nicht für das Ziel. Weitet jemand eine verwaltete Regel extern aus (Port 443 auf alle), korrigiert `RESTORE` dieselbe Ressource per `UPDATE` eines gewährenden Felds; bei `CHANGED` ist das `REJECTED`, bei `UNREADABLE` `RETRYABLE`. Die Verengung wird aufgehalten und die zu breite Regel bleibt offen. Das gilt auch, wenn die BLF den Auftrag als `RESTRICTING` führt („Entfernen eines Feldwerts“, SPEC-677 Nr. 1 a) (BLF)), denn der Wächter sieht nur die Operation. | `LH-FA-09` (unerwartet breite Regeln), `LH-FA-06`, `LH-FA-07` | `spec/specification.md` · „wird nie mit einer Erweiterung zusammen aufgehalten“ (`SPEC-015`) | nein | Sperre an Größe gebunden, die Entzug und Erweiterung nicht trennt |
| F-30 | HIGH | `DELETE` gilt immer als einschränkend. In Kubernetes ist ein Pod nur isoliert, solange ihn eine NetworkPolicy auswählt (`open-net-k8s:LH-FA-08`). Szenario: Die einzige Policy eines Pods soll von Port 443 auf 8443 wechseln, die Umgebung ist `CHANGED`. `DELETE` läuft durch, `CREATE` wird abgewiesen, und der Pod nimmt bis zur Bestätigung jeden Verkehr an. Bei `CURRENT` besteht dieselbe Lücke zwischen beiden Aufträgen. | `LH-FA-06` (nicht ohne unautorisierte Erweiterung durchführbar), `LH-FA-07`, `LH-RB-04` | `spec/specification.md` · „Änderung ist das Entfernen der bisherigen und das Anlegen einer neuen Ressource“ | nein | Operation ohne Rücksicht auf Zielsemantik als einschränkend eingestuft |
| F-31 | MEDIUM | Entfernen und Anlegen betreffen zwei Ressourcen; die BLF ordnet Aufträge nur je Ressource (SPEC-677 Nr. 1 (BLF)), und NET nennt keine Reihenfolge und keinen Zwischenzustand. Szenario: Von zwei überlappenden Bedarfen entfällt einer, die gemeinsame Regel wird verengt. Bei `CHANGED` wird die alte gelöscht und die neue abgewiesen; der weiter gültige Bedarf verliert seine Wirkung. | `LH-FA-05` (weiterhin benötigte Freigabe bleibt), `LH-FA-06` (sichere Zwischenzustände) | `spec/specification.md` · „Änderung ist das Entfernen der bisherigen und das Anlegen einer neuen Ressource“ | nein | Abhängige Ressourcen ohne Reihenfolge |
| F-32 | MEDIUM | Die Regel macht jede Änderung zu einem `DELETE`, nennt aber dessen BLF-Voraussetzungen nicht: `onLastDemand = REMOVE`, `RemovalRelease` je Ressource, freigegebenes `DELETE`, Vollständigkeitsbeleg, Eigentum (SPEC-675 Nr. 2 b) (BLF)). Auch dass der `externalKey` die gewährenden Werte tragen muss, fehlt; sonst bleibt es dieselbe Ressource. Szenario: Port 22 wird durch 443 ersetzt oder läuft nachts ab. Ohne `releaseRemoval` entsteht kein Löschauftrag (`REMOVAL_NOT_AUTHORIZED`), 443 kommt hinzu, 22 bleibt offen. | `LH-FA-04` (Ablauf), `LH-FA-05` (letzter Bedarf), `LH-FA-06` | `spec/specification.md` · „So ist jeder Entzug eine Operation der ersten Zeile“ | nein | Voraussetzung des externen Vertrags nicht übernommen |
| F-33 | MEDIUM | Schritt 7 setzt bei jeder nicht lesbaren Umgebung `UNREADABLE`, auch aus `CHANGED`; Schritt 8 beendet `UNREADABLE` ohne Bestätigung. Szenario: `CHANGED`, danach ein Lesefehler, danach wieder die freigegebene Umgebung: Der Zustand wird `CURRENT`, obwohl `CHANGED` „nur“ nach Eignungsprüfung und Bestätigung enden darf. | `LH-FA-07` (gesperrt bis zur erneuten Freigabe), `LH-RB-04` | `spec/specification.md` · „`UNREADABLE` endet, sobald eine Lesung wieder die freigegebene“ | nein | Zustandsautomat mit Umgehung der Bestätigung |
| F-34 | MEDIUM | Offen ist, ob der Wächter je Operation den gespeicherten Zustand oder die eigene letzte Lesung nutzt; `NetBindingRecord` hat weder Revision noch Lesezeitpunkt. Szenario: Instanz A stellt `CHANGED` fest, Instanz B hat beim Start `CURRENT` gelesen und schreibt weiter Erweiterungen, oder eine ältere, langsamere Lesung von B überschreibt `CHANGED`. Ebenso überschreibt eine Bestätigung oder Freigabe eine inzwischen neuere Abweichung mit `CURRENT`. | `LH-RB-04`, `LH-FA-07`, `LH-QA-03` | `spec/specification.md` · „Hat der Prozess die Zielumgebung der Bindung seit seinem Start noch nicht gelesen“ | nein | Sicherheitssperre ohne Reihenfolge und ohne Durchsetzungsgarantie |
| F-35 | MEDIUM | Die Umgebungslesung läuft innerhalb von `apply`, also nach den BLF-Prüfungen von Freigabe, Bindungsrevision und Lease, und hat keine Zeitgrenze. Die BLF bemisst die Restlaufzeit der Lease auf Verbindungs- und Anfrage-Timeout (SPEC-119 Nr. 3 (BLF)). Szenario: Nach dem Start dauert die Lesung Minuten; Widerruf oder Bindungssperre fallen in diese Zeit, und danach geht das `CREATE` noch ins Ziel. | `LH-FA-06` (Prüfung vor jedem Schreibaufruf), `LH-QA-03` | `spec/specification.md` · „liest er sie vor der Entscheidung“ (`SPEC-015`) | nein | Verzögerung zwischen Schutzprüfung und Schreibaufruf |
| F-36 | MEDIUM | `REJECTED` und `RETRYABLE` tragen `ErrorCode`; das ist in `blf-api` eine geschlossene Aufzählung ohne `TARGET_ENVIRONMENT_CHANGED` und `TARGET_ENVIRONMENT_UNREADABLE`. Nach erschöpften Wiederholungen ist die Ursache zudem `RETRIES_EXHAUSTED`, und `WriteOperation` nennt keinen Auftrag. Szenario: NET kann in Schritt 8 die vom Wächter aufgehaltenen Aufträge nicht von anderen in `QUARANTINED` unterscheiden; sie bleiben liegen, oder ein aus anderem Grund gestoppter wird wieder aufgenommen. | `LH-FA-10` (Ursache sichtbar), `LH-RB-02` | `spec/specification.md` · „`REJECTED` trägt `TARGET_ENVIRONMENT_CHANGED`“ | ja — Kompilieren gegen `blf-api`, sobald Code besteht | Fähigkeit im externen Vertrag vorausgesetzt, dort nicht vorhanden |
| F-37 | MEDIUM | Ketten und Hooks sollen in der „Bindungskonfiguration“ stehen; für sie gibt es kein Schema, keinen Ort und keinen Weg zum Adapter. Weder `TargetBinding` und `TargetSession` (BLF) noch `EnvironmentSession` tragen sie, der Bindungsnachweis führt nur den Prüfwert. Szenario: Der Adapter arbeitet mit einer eigenen, abweichenden Konfiguration; NET berechnet den unveränderten Prüfwert und meldet `CURRENT`. | `LH-FA-13` (Freigabe bindet Konfiguration), `LH-RB-04` | `spec/specification.md` · „Die abhängigen Teile stehen in der Bindungskonfiguration“ | nein | Gebundene Größe ohne Ort und Übergabeweg |
| F-38 | MEDIUM | Eine geänderte Bindungskonfiguration wird über Schritt 8 durch eine einzelne berechtigte Person wirksam; die erste Freigabe derselben Angaben verlangt zwei. Szenario: Jemand ergänzt den Hook `forward` und bestätigt die eigene Änderung selbst; der verwaltete Umfang wächst ohne Vier-Augen-Prinzip und ohne erneute Prüfung der Schreibverantwortung. | `LH-FA-08` (Freigabe von Bindungsänderungen), `LH-FA-04` (Funktionstrennung), `LH-FA-13` | `spec/specification.md` · „auditierte Bestätigung durch eine berechtigte“ | nein | Änderung umgeht den Freigabeweg |
| F-39 | MEDIUM | Schritt 6 prüft einen Bedarf nur gegen `restrictions`, nicht gegen die übrigen Profilwerte und nicht gegen die nachgewiesenen Fähigkeiten der Bindung. Szenario: Der Adapter deklariert `IPV6`, die Bindung verlangt nur `ADDRESS_FAMILY_IPV4`. Ein IPv6-Bedarf wird aufgezeichnet und geschrieben, obwohl für IPv6 kein Nachweis vorliegt. | `LH-RB-04` (nicht nachgewiesene Fähigkeiten), `LH-FA-13` (Boundary), `LH-FA-02` | `spec/specification.md` · „prüft es ihn gegen die Einschränkungen des Netzwerkprofils“ | nein | Nachweis geprüft, Nutzung nicht daran gebunden |
| F-40 | MEDIUM | Für den Abstand zweier Lesungen gibt es keine Obergrenze, und der Bindungsnachweis hält keinen Lesezeitpunkt. Szenario: Driftlauf nachts, CNI-Tausch am Morgen; den ganzen Tag gehen Erweiterungen durch, und die Isolationsaussage gilt als aktuell, ohne dass ihr Alter erkennbar ist. Die benannte Grenze lässt damit zu, was `LH-RB-04` vor weiteren erlaubenden Schreiboperationen ausschließt. | `LH-RB-04`, `LH-FA-09` (Alter sichtbar) | `spec/specification.md` · „bleibt bis zur nächsten Lesung unerkannt“ | nein | Grenze ohne Schranke und Anzeige |
| F-41 | MEDIUM | „Eine Bindung je Teil“ widerspricht `open-net-k8s`: Dort umfasst eine Bindung einen Cluster mit mehreren Namespaces (§1, LH-FA-02, LH-RB-04). Für Ports und Anwendungsorte bei OVS, OVN und SR Linux ist offen, ob sie unabhängig oder abhängig sind. Szenario: Der Adapter setzt den Cluster als `container`; jede zweite Bindung dieses Clusters endet mit `BINDING_OVERLAP`. | `LH-FA-08`, `LH-FA-13` | `spec/specification.md` · „hat jeder Teil eine eigene Bindung“ | nein | Widerspruch zu den Adapter-Lastenheften |
| F-42 | MEDIUM | Nicht lesbare Voraussetzungen schließen eine Fähigkeit aus, auch wenn sie nachgewiesen ist. Ob ein CNI Policies durchsetzt, gibt die Kubernetes-API nicht allgemein an; `open-net-k8s:LH-FA-08` verlangt dafür einen Nachweis, keine Lesbarkeit. Szenario: Der k8s-Adapter darf `DEFAULT_DENY_IN_SCOPE` nie deklarieren, die Isolationszusage ist trotz bestandener Tests unerreichbar. Zudem kennt LH-RB-04 dort nur eine Identität mit Rechten allein auf NetworkPolicies; fehlt der Zugriff auf `cni`, ist die Umgebung `UNREADABLE` und auch eine Bindung ohne Isolationsbedarf nicht freigebbar. | `LH-FA-07`, `LH-FA-13`, `LH-RB-04` | `spec/specification.md` · „eine darauf beruhende Fähigkeit deklariert er nicht“ | nein | Widerspruch zu den Adapter-Lastenheften |
| F-43 | MEDIUM | Die offenen Punkte F-20 bis F-22 sind im Text nicht als solche erkennbar: `LH-FA-13.b` Schritt 3 beschreibt die Zusammenstellung als vorhanden, die Einleitung schließt „einen anderen Adapter“ ohne Vorbehalt ein, die Fehlermodi nennen nur die bisherige Adapterversion, §6 nennt nur die fehlende Veröffentlichung. Szenario: Ein Slice setzt Schritt 3 um und baut mangels Port einen eigenen Zugriff auf BLF-Tabellen. | `LH-FA-12` (fehlende BLF-Zusagen als externe Abhängigkeit), `LH-RB-02` | `spec/specification.md` · „aus dem Bestand der BLF zusammen“; §6 `SPEC-012` | nein | Externe Abhängigkeit nicht ausgewiesen |
| F-44 | LOW | Nach `SPEC-004` setzt auch eine Freigabe `CURRENT`, während `CHANGED` nach Schritt 8 „nur“ durch Bestätigung endet. Für Aufträge, die der Wächter vor einem Adapterwechsel aufhielt, gilt nach der erneuten Freigabe weder Schritt 8 (nur Bestätigung) noch `LH-FA-13.b` Schritt 6 (nur Versionssperre). | Maintainability (innere Widerspruchsfreiheit) | `spec/specification.md` · „Eine Freigabe setzt `CURRENT`“ | nein | Sperre ohne vollständigen Ausgang |
| F-45 | LOW | „Beide Codes auswerten“ reicht nicht: Besteht neben der Versionssperre eine manuelle Sperre oder eine Überschneidung, meldet die BLF den Entzug mit `BINDING_NOT_ACTIVE` (SPEC-677 Nr. 2 a), `PRV-CT-35` (BLF)). | `LH-FA-10`, Maintainability | `spec/specification.md` · „muss deshalb beide Codes auswerten“ | nein | Fremdes Zitat enger als die Quelle |
| F-46 | LOW | `SPEC-016` vergleicht `probeSecrets` mit dem Verweis auf die Schreibzugangsdaten; weder `TargetBinding` noch `NetBindingRecord` führt diesen, und seine Herkunft ist nicht genannt. | `LH-QA-02` | `spec/specification.md` · „bei gleichem Verweis weist NET die Vorlage mit“ | nein | Prüfregel ohne benannte Eingabe |

## Antworten auf die gestellten Fragen

1. **Umgebungswächter und BLF-Vertrag:** im Grundsatz vereinbar. Ein vorgeschalteter `TargetConnector` ist zulässig,
   Identität und Version bleiben die des Adapters. Nicht vereinbar sind die Codes (F-36); die Lesung in `apply` liegt
   hinter den Schutzprüfungen (F-35).
   - `REJECTED` führt nach `QUARANTINED`, `RETRYABLE` ohne Zielwirkung nach `RETRYABLE`. Die BLF zählt den Versuch vor
     `apply`, also auch, wenn der Wächter aufhält. Bei 8 Versuchen und dem BLF-Backoff ist `UNREADABLE` nach etwa vier
     Minuten erschöpft; danach braucht jeder Auftrag eine Entscheidung. `SPEC-015` sagt das zutreffend.
   - Mehrteiliger Auftrag: Eine schon ausgeführte Operation bleibt als Teilwirkung erfasst; kein falscher Erfolg.
   - Reihenfolge: Der einschränkende Auftrag derselben Ressource läuft zuerst und wird für sich verifiziert. Ein
     aufgehaltener älterer Auftrag hält eine neuere Sollversion nicht auf. Über zwei Ressourcen gilt das nicht (F-31).
   - Drift-`RESTORE`: Neuanlage wird richtig aufgehalten, eine Verengung fälschlich auch (F-29). Jeder Driftlauf unter
     `CHANGED` kann einen weiteren Auftrag in `QUARANTINED` erzeugen.
   - `RESUME`: setzt die Zähler zurück und beginnt mit Lesen; vereinbar. Überholte Aufträge sind zu Recht ausgenommen.
   - Restore-Sperre: Erweiternde Aufträge sind `HELD` und erreichen den Wächter erst nach der Freigabe; vereinbar.
   - Unbekannter Ausgang: Der Wächter liefert nie `UNKNOWN` und reicht das des Connectors durch. Klärt ein Connector
     ihn durch Wiederholung mit demselben Schlüssel, hält der Wächter diese auf; die Schreibsperre der Ressource
     besteht so lange fort und hält nach BLF-Regel auch einen Entzug auf.
   - Abweichung ohne Sicherheitsfolge: Ein `CREATE` ohne `presenceGrants` ist in der BLF neutral, hier aufgehalten.
2. **Verbleibende Wege:** ja.
   - Erweiterung trotz Abweichung: `DELETE` der letzten auswählenden Policy (F-30), zweite Instanz oder überschriebener
     Zustand (F-34), `CHANGED` über `UNREADABLE` nach `CURRENT` (F-33), Abweichung zwischen zwei Lesungen (F-40),
     Konfiguration außerhalb des Prüfwerts (F-37).
   - Entzug aufgehalten: Verengung per `UPDATE` (F-29), fehlende Löschfreigabe (F-32).
   - Neustart allein ist gedeckt, weil jeder Prozess zuerst liest.
3. **Unveränderliches gewährendes Feld:** so nicht umsetzbar. Je Bedarf mit eigener Ressource und Löschfreigabe wäre
   die Regel mit der BLF vereinbar, und Eigentum entsteht mit `CREATED` neu. Es fehlen aber Löschfreigabe,
   Vollständigkeitsbeleg und Schlüsselbildung (F-32), die Reihenfolge samt Erhalt verbleibender Bedarfe (F-31) und der
   sichere Zwischenzustand (F-30). Externe Änderungen am Feld erfasst die Regel nicht (F-29).
4. **Zustände:** nicht vollständig.
   - Erste Freigabe: widerspruchsfrei; `UNREADABLE` vorher ist ungenau benannt, sperrt aber. Bricht der Prozess
     zwischen `approveBinding` und dem Bindungsnachweis ab, bleibt die Erweiterung gesperrt.
   - Zwischen Eignungsprüfung und Freigabe kann Zeit vergehen; die Freigabe setzt trotzdem `CURRENT` (F-34).
   - Erneute Freigabe: zurückgelassene Aufträge des Wächters ohne Regel (F-44).
   - Geänderte Bindungskonfiguration: führt zu `CHANGED`, aber ohne Ort der Konfiguration (F-37) und mit schwächerem
     Freigabeweg (F-38).
   - `CHANGED` und `UNREADABLE` überlagern sich (F-33).
5. **Adapter-Lastenhefte:**
   - `open-net-k8s`: Widerspruch bei mehreren Namespaces je Bindung (F-41), beim Nachweis der CNI-Durchsetzung und bei
     der einen Identität (F-42).
   - `open-net-nftables`: eine Tabelle als `container` passt. Der Adapter soll Ketten und Hook-Bindungen aber selbst
     einrichten (LH-FA-07 dort); bei NET sind sie Konfiguration, deren Weg zum Adapter fehlt (F-37).
   - `open-net-ovn`, `open-net-ovs`, `open-net-srlinux`: kein offener Widerspruch, aber die Einordnung mehrerer
     Anwendungsorte ist unklar (F-41). OVN erreicht nur die Northbound-Datenbank; ob die Durchsetzung dort lesbar ist,
     legt das Lastenheft nicht fest (F-42).
   - Alle fünf erwarten bei einem „Wechsel des Verwaltungsbereichs im Ziel“, dass die Zuordnung erhalten bleibt
     (LH-FA-02 dort). Ist damit ein anderer Bereich gemeint, verlangt die BLF eine neue Bindung.

**Mergefähigkeit mit F-20, F-21 und F-22 als offener Abhängigkeit:** Diese drei allein stünden einem Merge nicht
entgegen, wenn der Text sie ausweist. Bis zur Veröffentlichung der BLF führt NET keinen Auftrag aus (§6), der Schaden
kann vorher also nicht eintreten. Heute fehlt im Text (F-43):

- in §6 die Angabe, dass drei Fähigkeiten im zitierten Stand fehlen, bei open-iam angefragt sind und was davon abhängt;
- in `LH-FA-13.b` Schritt 3, dass Auflistung je Bindung und Lesen der Bindung heute kein Port liefert (F-20);
- in der Einleitung oder den Grenzen von `LH-FA-13.b`, dass ein Wechsel mit geänderten Klassen keinen Weg hat (F-21);
- in den Fehlermodi, dass die gescheiterte Profilprüfung die ganze Installation betrifft, auch andere Domänen, und nach
  einem NET-Update die bisherige Adapterversion nicht hilft (F-22).

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| `spec/` · alle neuen und geänderten `open-iam:`-Zitate, Nummer und Unterpunkt am Stand `1f2fe8d6b` | geprüft, Nummern und Inhalt stimmen; zu eng nur die Folgerung in F-45 |
| `spec/` · unveränderte `open-iam:`-Zitate | geprüft, ohne Befund |
| `spec/` · `ReleaseCheck` allein fachlich, `RESUME` mit `ORDER_DECISION` | geprüft, ohne Befund |
| `spec/` · `LH-FA-13.b` Schritte 1, 2, 5 und 6 | geprüft, ohne Befund |
| `spec/` · Nachweis der Schreibverantwortung gegen `LH-FA-08` | geprüft, ohne Befund |
| `spec/` · Vergabe `SPEC-013` bis `SPEC-016`, keine ADR-, Slice- oder Wellen-Verweise, Historie | geprüft, ohne Befund |
| `docs/reviews/` · Vorgänger-Report im Delta unverändert abgelegt | geprüft, ohne Befund |

## Summary

| Kategorie | Neu | Aus den Vorgängern offen oder teilweise |
|---|---|---|
| HIGH | 2 | 0 |
| MEDIUM | 13 | 4 (F-18; extern F-20, F-21, F-22) |
| LOW | 3 | 0 |
| INFO | 0 | 2 (F-27, F-28) |

**Finding-Klassen dieses Laufs:** Sperre an Größe gebunden, die Entzug und Erweiterung nicht trennt · Operation ohne
Rücksicht auf Zielsemantik als einschränkend eingestuft · Abhängige Ressourcen ohne Reihenfolge · Voraussetzung des
externen Vertrags nicht übernommen · Zustandsautomat mit Umgehung der Bestätigung · Sicherheitssperre ohne Reihenfolge
und ohne Durchsetzungsgarantie · Verzögerung zwischen Schutzprüfung und Schreibaufruf · Fähigkeit im externen Vertrag
vorausgesetzt, dort nicht vorhanden · Gebundene Größe ohne Ort und Übergabeweg · Änderung umgeht den Freigabeweg ·
Nachweis geprüft, Nutzung nicht daran gebunden · Grenze ohne Schranke und Anzeige · Widerspruch zu den
Adapter-Lastenheften · Externe Abhängigkeit nicht ausgewiesen · Sperre ohne vollständigen Ausgang · Fremdes Zitat enger
als die Quelle · Prüfregel ohne benannte Eingabe

## Verdikt

**Merge-blockierend:** ja. F-17 ist behoben, aber der Umgebungswächter hält eine Verengung auf (F-29) und lässt ein
`DELETE` durch, das in Kubernetes erweitert (F-30). Dazu kommen die MEDIUM-Befunde. F-20 bis F-22 blockieren nicht
selbst, sondern nur ihre fehlende Ausweisung (F-43).

**Nicht geprüft:** Verhalten eines lauffähigen Umgebungswächters oder der BLF-Bibliothek (kein Code), die Zielprodukte
selbst (Aussagen zu Kubernetes folgen dessen Adapter-Lastenheft; dass die API die CNI-Durchsetzung nicht allgemein
angibt, ist Fachwissen ohne Beleg im Repo) und die Antwort von open-iam auf das Anliegen.

**Übergabe:** Findings an den Implementer. F-36 berührt wie F-20 und F-21 den BLF-Vertrag; F-41 und F-42 berühren
Adapter-Repos. Wo die Lösung liegt, entscheidet der Architect mit diesem Report als Übergabe-Artefakt.
