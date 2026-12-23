# Spezifikation — Open NET

**Bezug zum Lastenheft:** Diese Spezifikation präzisiert die in
`spec/lastenheft.md` formulierten Anforderungen (`LH-*`-IDs). Bei
Konflikt gewinnt das Lastenheft — präzisieren ja, erweitern nie.

**Rolle:** Technik-Stratum — fortschreibbar ohne Change Request; eine ADR darf
sie schärfen, das Lastenheft nicht. Regeln: Baseline-Regelwerk
`modul-03-spec.md` §Ziel-Form: Spezifikation.

**Fremde Kennungen** wie `open-iam:SPEC-675` folgen `harness/conventions.md` §Fremde Kennungen; ihr Stand steht in
`SPEC-012`.

---

## 1. Algorithmen und Datenflüsse

<!--
Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.
-->

### LH-FA-13.a — Einbindung eines Zielsystemadapters

Das Verfahren, mit dem ein Consumer einen extern entwickelten Adapter einbindet und eine Zielbindung bis zur
Freigabe führt und in Betrieb hält. Es ist für jeden Adapter dasselbe; produktspezifisch sind nur Netzwerkprofil,
Zielumgebung und Nachweise.

**Vertragsschnitt:** Ein Adapter besteht aus drei Teilen:

- dem **Connector** nach dem fachdomänenneutralen Vertrag `TargetConnector` mit `ConnectorDescriptor`
  (`open-iam:SPEC-678`); Auftrag, Lease, Schreibsperre, Verifikation, Bestand und Wiederaufnahme liegen in der
  BLF-Provisionierung;
- dem **Netzwerkprofil** (`SPEC-001`), das die Netzwerksemantik ergänzt, die der `ConnectorDescriptor` nicht trägt;
- der **Umgebungsabfrage** (`SPEC-002`), die die Zielumgebung einer Bindung lesend ermittelt.

Zielbindung, Verwaltungsbereich, Ressourcenadresse und Überschneidungsprüfung sind die der BLF
(`open-iam:SPEC-675`); NET definiert keine eigenen.

**Eingabe:** die Adapterbibliothek im Klassenpfad des Consumers, die Bindungsangaben (BLF-`TargetBinding` und
`SPEC-004`) und die Eignungsnachweise. **Ausgabe:** je Zielbindung der BLF-Zustand `ACTIVE` oder eine Abweisung mit
Fehler-Code (§4). **Schritte:**

1. **Einbindung.** Der Consumer übergibt Connector, Netzwerkprofil und Umgebungsabfrage beim Zusammensetzen der
   Installation ausdrücklich an die NET-Komposition. Das Framework entdeckt Adapter nicht selbständig, etwa über
   Klassenpfad-Scan oder Service-Loader. Je `targetKind` ist genau ein Adapter eingebunden; er bedient alle Bindungen
   dieses Zieltyps.
2. **Profilprüfung.** NET prüft das Netzwerkprofil, bevor es den Connector an die BLF-Komposition weitergibt. Beide
   Bedingungen müssen gelten:
   - `netContractVersion` hat dieselbe Major-Version wie der NET-Portvertrag der Installation und keine höhere
     Minor-Version;
   - die laufende NET-Version liegt im Bereich `netCompatibility`.

   Fehlt das Profil oder gilt eine Bedingung nicht, gibt NET den Connector nicht an die BLF weiter. Für diesen
   `targetKind` gibt es dann in der BLF keinen Connector:
   - Ohne `ACTIVE` Bindung dieses Zieltyps startet die Installation. Keine Bindung des Zieltyps kann freigegeben
     werden, andere eingebundene Adapter bleiben nutzbar.
   - Mit einer `ACTIVE` Bindung dieses Zieltyps scheitert die Initialisierung der Installation mit
     `PORT_NOT_CONFIGURED` (`open-iam:SPEC-675` Nr. 3 b)); kein Adapter schreibt.
3. **Bindung vorlegen.** NET legt die Bindung über `proposeBinding` (`open-iam:SPEC-675` Nr. 5) mit der Fachdomäne
   `net` vor und führt zu ihr den Bindungsnachweis (`SPEC-004`). Eine vorgelegte Bindung schreibt nicht.
4. **Eignungsprüfung.** NET liest die Zielumgebung über die Umgebungsabfrage und prüft jede verlangte Fähigkeit nach
   `SPEC-003`. Ein Nachweis zählt nur, wenn er auf die eingebundene `connectorId` und `connectorVersion`, die eben
   gelesene Zielumgebung und den Konfigurations-Prüfwert der Bindung lautet. Für die Garantien des
   `ConnectorDescriptor` gilt die gleiche Regel nach `open-iam:SPEC-678` Nr. 2; die Nachweise dazu übergibt der
   Consumer der BLF-Komposition.
5. **Freigabe.** Erst nach bestandener Eignungsprüfung ruft NET `approveBinding` im Sicherheitskontext der
   freigebenden Person auf. Die BLF prüft dabei die Überschneidung (`BINDING_OVERLAP`), das Vier-Augen-Prinzip und die
   eingebundene Connector-Identität und -Version (`open-iam:SPEC-675` Nr. 5 b)); diese beiden führt allein die
   BLF-Bindung. NET hält im Bindungsnachweis die freigegebene Zielumgebung fest.
6. **Betrieb.** Aufträge adressieren Zielressourcen über `ResourceRef` (`open-iam:SPEC-675` Nr. 2). Gleiche
   `externalKey` in verschiedenen Bindungen ohne gemeinsame `coordinationRef` bezeichnen verschiedene Ressourcen; bei
   gemeinsamer `coordinationRef` trägt der Koordinationsnachweis nach LH-FA-08 die Zuordnung.
7. **Neubewertung der Zielumgebung.** NET liest die Zielumgebung beim Start und bei jedem Bestands- und Driftlauf der
   Bindung (LH-FA-09) erneut. Weicht sie von der freigegebenen ab oder ist sie nicht lesbar, gilt:
   - Die Isolationsaussage der Bindung ist nicht mehr aktuell (LH-FA-07).
   - NET zeichnet für die Bindung keine erweiternde Sollversion mehr auf. Für eine bereits aufgezeichnete
     erweiternde Sollversion meldet `ReleaseCheck` (`open-iam:SPEC-674` Nr. 3) `WITHDRAWN`. Erweiternd ist eine
     Sollversion, die gegenüber der vorigen einen Auftrag der Art `EXTENDING` ergibt (`open-iam:SPEC-677` Nr. 1).
   - Einschränkende Aufträge, also Entzug und Entfernen, laufen weiter.

   Aufgehoben wird der Zustand durch eine erneute Eignungsprüfung nach Schritt 4 mit der gelesenen Umgebung und eine
   auditierte Bestätigung durch eine berechtigte Person. Die BLF-Bindung bleibt dabei `ACTIVE`.

**Mehrere Adapter und Instanzen:** Eine Installation bindet Adapter verschiedener `targetKind` nebeneinander ein. Ein
Adapter bedient mehrere Zielsysteminstanzen über je eigene Bindungen.

**Fehlermodi:** Abweisungen in Schritt 2, 4 und 7 tragen die Codes aus §4, Abweisungen in Schritt 5 die der BLF. Eine
verlangte Fähigkeit wird nicht durch eine andere Ausprägung ersetzt.

**Grenze:** Der Verwaltungsbereich ist der BLF-`BindingScope` mit einem `container` je Bindung. Wie ein Adapter
mehrteilige Bereiche abbildet, etwa mehrere Namespaces oder eine Tabelle mit Hooks, legt dieser Abschnitt nicht fest.
Zwei Zugangspunkte desselben Ziels erkennt die BLF nur anhand der Zuordnung, die der Betreiber in der Komposition
angibt; ist die Abgrenzung nicht sicher bestimmbar, verweigert sie die Freigabe (`open-iam:SPEC-675` Nr. 3 a)).

### LH-FA-13.b — Aktualisierung und Wechsel eines Adapters

Das Verfahren gilt für eine neue Version des eingebundenen Adapters, für die Rückkehr zu einer früheren Version und
für einen anderen Adapter desselben `targetKind`. Die Sperre und die Prüfung vor jedem Schreibaufruf liegen in der
BLF; NET prüft die Eignung und führt durch die erneute Freigabe.

**Eingabe:** eine Komposition, in der sich `connectorId` oder `connectorVersion` des Adapters eines `targetKind`
geändert hat, und Eignungsnachweise für diese Umsetzung. **Ausgabe:** je betroffener Bindung der BLF-Zustand `ACTIVE`
mit der neuen Umsetzung oder eine fortbestehende Versionssperre. **Schritte:**

1. **Austausch.** Der Betreiber beendet alle Instanzen der Installation und startet sie mit der neuen Komposition
   (`open-iam:SPEC-675` Nr. 3 c)). Der Adapter durchläuft die Profilprüfung aus LH-FA-13.a, Schritt 2.
2. **Versionssperre.** Bei der Initialisierung sperrt die BLF jede `ACTIVE` Bindung, deren freigegebene `connectorId`
   oder `connectorVersion` von der eingebundenen abweicht, mit `BLOCKED` und `CONNECTOR_VERSION_CHANGED`
   (`open-iam:SPEC-675` Nr. 3 b)). NET ruft dafür kein `blockBinding` auf: Das wäre eine manuelle Sperre, die nur über
   `BINDING_REOPEN` endet. Bindungen anderer Zieltypen bleiben `ACTIVE`.
3. **Bestandsaufnahme vor der Freigabe.** NET stellt je gesperrter Bindung die offenen Aufträge, Schreibsperren und
   unbekannten Ausgänge sowie die Ressourcen und Eigentumsnachweise aus dem Bestand der BLF zusammen und legt sie den
   Personen aus Schritt 4 vor. Dabei wird nichts aufgehoben und nicht ins Ziel geschrieben.
4. **Erneute Vorlage und Freigabe.** Eine berechtigte Person legt dieselbe Bindung über `proposeBinding` erneut vor,
   mit unveränderter `bindingId`, unverändertem Ziel, Bereich, Klassen und `coordinationRef`. Danach folgen
   Eignungsprüfung und Freigabe aus LH-FA-13.a, Schritte 4 und 5, durch eine andere Person. Nachweise der vorigen
   Umsetzung zählen nicht. Ressourcen, Aufträge, Eigentumsnachweise und Schreibsperren bleiben der Bindung zugeordnet
   (`open-iam:SPEC-675` Nr. 5).
5. **Klärung unbekannter Ausgänge.** Die Freigabe der Bindung ist keine Schreibfreigabe für eine Ressource mit
   Schreibsperre. Deren Sperre endet erst unter der wieder `ACTIVE` Bindung, wenn die Nachweise der früheren und der
   neuen Umsetzung die sichere Fortsetzung gemeinsam tragen (`open-iam:SPEC-677` Nr. 3). Fehlt ein solcher Nachweis,
   bleibt die Ressource gesperrt; die übrigen Ressourcen der Bindung sind davon nicht betroffen.
6. **Fortsetzung.** Vor dem ersten Schreibaufruf gleicht die BLF jede Ressource mit der neuen Umsetzung ab
   (`open-iam:SPEC-675` Nr. 5 b)). Aufträge, die wegen der Versionssperre `QUARANTINED` sind, laufen erst nach einer
   berechtigten Entscheidung `RESUME` weiter (`open-iam:SPEC-677` Nr. 5).

**Entzüge während der Sperre:** Auch einschränkende Aufträge schreiben bis zur Freigabe nicht. Die BLF meldet sie als
unerledigt und zusätzlich mit `PROTECTIVE_MEASURE_BLOCKED` (`open-iam:SPEC-677` Nr. 2 a)).

**Fehlermodi:** Scheitert Schritt 1, gilt LH-FA-13.a, Schritt 2: Solange eine Bindung des Zieltyps `ACTIVE` ist,
startet die Installation erst mit einem kompatiblen Adapter, etwa der bisherigen Version. Scheitert Schritt 4, bleibt
die Versionssperre der betroffenen Bindung bestehen. Besteht daneben ein anderer Sperrgrund, etwa eine manuelle Sperre
oder `BINDING_OVERLAP`, muss auch er behoben sein, bevor die BLF freigibt.

**Grenze:** Verglichen werden die Texte von `connectorId` und `connectorVersion`, nicht das Artefakt. Ein neu gebautes
Artefakt mit unveränderter Version löst keine Sperre aus. Ein Adapterprojekt vergibt deshalb für jedes veröffentlichte
Artefakt eine eigene `connectorVersion`, etwa über die Build-Metadaten; Herkunft und Integrität des Artefakts prüft der
Build des Consumers.

---

## 2. Datenstrukturen und Schemas

<!-- 
Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).
-->

Die Schemas nennen Felder und Typen in der Notation der BLF-Spezifikation, keine Serialisierung.

### SPEC-001 — Netzwerkprofil eines Adapters

Liefert der Adapter neben seinem `ConnectorDescriptor`. Das Profil ist Selbstauskunft und begründet allein keine
Freigabe. Identität und Version des Adapters stehen allein im `ConnectorDescriptor` (`connectorId`,
`connectorVersion`); `targetKind` ordnet beide einander zu.

```text
NetworkTargetProfile {
  targetKind: Text, netContractVersion: Text, netCompatibility: Text,
  ruleClasses: List<Text>, addressFamilies: Set<IPV4 | IPV6>, ruleCombination: Set<ADDITIVE | PRIORITY>,
  priorityRange: IntRange?, portRanges: Boolean, isolation: NONE | DEFAULT_DENY_IN_SCOPE,
  returnTraffic: STATEFUL | STATELESS | UNSUPPORTED,
  existingConnections: TERMINATED | NOT_TERMINATED | TARGET_DEPENDENT,
  environmentKeys: List<Text>, restrictions: List<Text>
}
```

- `targetKind` ist derselbe Wert wie im `ConnectorDescriptor`, etwa `k8s` oder `nftables`.
- `netContractVersion` hat die Form `Major.Minor` und nennt den NET-Portvertrag, gegen den der Adapter gebaut ist.
- `netCompatibility` ist ein Versionsbereich der NET-Bibliothek, etwa `>=1.2.0 <2.0.0`.
- `existingConnections` weist das Verhalten des Ziels beim Entzug aus und ist keine Zusage; `TARGET_DEPENDENT` heißt,
  dass das Verhalten von Zielkonfiguration oder Umgebung abhängt und je Bindung nachgewiesen wird.
- `environmentKeys` nennt die Komponenten der Zielumgebung, deren Version ein Nachweis binden muss, etwa `kernel` und
  `nftables` oder `kubernetes` und `cni`.
- `restrictions` nennt nicht unterstützte Parameterformen, die NET abweist statt abzuschwächen.

### SPEC-002 — Umgebungsabfrage

Liefert der Adapter. Sie liest allein und schreibt nie ins Ziel.

```text
NetworkEnvironmentProbe {
  environment(session: TargetSession): EnvironmentResult
}
EnvironmentResult = READ { values: Map<Text, Text> } | UNREADABLE { code: ErrorCode }
```

`TargetSession` ist die der BLF (`open-iam:SPEC-678` Nr. 1). Für die Umgebungsabfrage bildet NET sie selbst, auch für
eine noch nicht freigegebene Bindung, und übergibt sie nur an die Umgebungsabfrage, nicht an den Connector.
`READ.values` enthält genau die Schlüssel aus `environmentKeys`; fehlt einer oder kommt einer hinzu, gilt das Ergebnis
als `UNREADABLE`.

### SPEC-003 — Verlangte Fähigkeiten

Eine Bindung verlangt Fähigkeiten aus dieser Liste. Jede ist nur mit dem genannten Profilwert erfüllt; eine andere
Ausprägung desselben Felds erfüllt sie nicht und ersetzt sie nicht.

| Fähigkeit | Erfüllt, wenn im Profil |
| --- | --- |
| `ISOLATION_DEFAULT_DENY` | `isolation = DEFAULT_DENY_IN_SCOPE` |
| `ADDRESS_FAMILY_IPV4` | `IPV4` in `addressFamilies` |
| `ADDRESS_FAMILY_IPV6` | `IPV6` in `addressFamilies` |
| `COMBINATION_ADDITIVE` | `ADDITIVE` in `ruleCombination` |
| `COMBINATION_PRIORITY` | `PRIORITY` in `ruleCombination` und `priorityRange` gesetzt |
| `PORT_RANGES` | `portRanges = true` |
| `RETURN_TRAFFIC_STATEFUL` | `returnTraffic = STATEFUL` |
| `CONNECTION_TERMINATION` | `existingConnections = TERMINATED` oder `TARGET_DEPENDENT` |

Ist der Profilwert nicht erfüllt, ist das `CAPABILITY_NOT_DECLARED`. Ist er erfüllt, fehlt aber ein passender
Nachweis nach `SPEC-004`, ist das `CAPABILITY_NOT_EVIDENCED`.

### SPEC-004 — Bindungsnachweis

Führt NET je BLF-Bindung; die Bindung selbst ist das BLF-`TargetBinding`.

```text
NetBindingRecord {
  bindingId: Text, targetKind: Text, configDigest: Text, requiredCapabilities: Set<Capability>,
  approvedEnvironment: Map<Text, Text>?, environmentCurrent: Boolean,
  evidence: List<Evidence>
}
Evidence { capability: Capability, connectorId: Text, connectorVersion: Text, targetEnvironment: Map<Text, Text>,
           configDigest: Text, source: Text }
```

- `Capability` ist ein Wert aus `SPEC-003`.
- `configDigest` ist der Prüfwert der Bindungskonfiguration ohne Zugangsdaten.
- `approvedEnvironment` setzt NET bei jeder Freigabe; vor der ersten fehlt es. Die freigegebene `connectorId` und
  `connectorVersion` stehen im BLF-`TargetBinding`.
- `environmentCurrent` ist `false`, solange die gelesene Zielumgebung von `approvedEnvironment` abweicht oder nicht
  lesbar ist (LH-FA-13.a, Schritt 7).
- Ein `Evidence`-Eintrag zählt bei einer Eignungsprüfung nur, wenn `connectorId` und `connectorVersion`
  textgleich mit denen der eingebundenen Umsetzung sind, `targetEnvironment` gleich der eben gelesenen Zielumgebung und
  `configDigest` gleich dem der Bindung ist. `source` nennt den Testlauf oder das Nachweisdokument.

## 3. Defaults und Konstanten
<!-- 
Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.
-->

Noch keine Festlegungen.

## 4. Fehler-Codes und Logging-Felder

<!-- 
Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

Die Codes ergänzen die Fehlercodes der BLF-Provisionierung (`open-iam:SPEC-681`). Jede Abweisung wird auditiert und
lässt andere Zieltypen und Bindungen unverändert; die Ausnahme bei `SPEC-005` und `SPEC-006` mit einer `ACTIVE` Bindung
des Zieltyps steht in LH-FA-13.a, Schritt 2.

| ID | Code | Bedingung | Aktion |
| --- | --- | --- | --- |
| `SPEC-005` | `NET_PROFILE_MISSING` | Adapter ohne Netzwerkprofil | Nicht an BLF übergeben |
| `SPEC-006` | `NET_CONTRACT_INCOMPATIBLE` | Profilprüfung (LH-FA-13.a, Schritt 2) scheitert | Nicht an BLF übergeben |
| `SPEC-007` | `CAPABILITY_NOT_DECLARED` | Profilwert erfüllt Fähigkeit nicht (`SPEC-003`) | Keine Freigabe |
| `SPEC-008` | `CAPABILITY_NOT_EVIDENCED` | Kein passender `Evidence`-Eintrag | Keine Freigabe |
| `SPEC-009` | *zurückgezogen* | Gemeldet als `CONNECTOR_VERSION_CHANGED` der BLF (`open-iam:SPEC-681`) | — |
| `SPEC-010` | `TARGET_ENVIRONMENT_CHANGED` | Zielumgebung weicht von der freigegebenen ab | Keine Erweiterung |
| `SPEC-011` | `TARGET_ENVIRONMENT_UNREADABLE` | Umgebungsabfrage liefert `UNREADABLE` | Keine Erweiterung |

## 5. Metriken und Tracing-Felder

<!-- 
Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).
-->

Noch keine Festlegungen.

## 6. Externe Verträge

| ID | System | Version | Vertrag |
| --- | --- | --- | --- |
| `SPEC-012` | `blf-provisioning-api` | open-iam `1f2fe8d6b` | `open-iam:SPEC-674` bis `open-iam:SPEC-682` |

Der Vertrag ist spezifiziert, aber noch nicht als Artefakt veröffentlicht. Der Stand ist der open-iam-Commit, gegen
den diese Spezifikation geschrieben ist; Nummern und Abschnitte der zitierten Kennungen gelten für diesen Stand. Ein
neuerer Stand wird vor Übernahme gegen alle `open-iam:`-Zitate dieser Datei gehalten. Bis zur Veröffentlichung kann NET
keinen Auftrag über einen Adapter ausführen (LH-RB-02).

## 7. Festlegungen der Harness-Werkzeuge

<!-- 
Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).
-->

Noch keine Festlegungen.

## 8. Historie

<!-- 
Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).
-->

| Datum      | Änderung                                                                        |
| ---------- | ------------------------------------------------------------------------------- |
| 2026-12-19 | Einbindung, Aktualisierung und Wechsel von Adaptern auf der BLF-Provisionierung |
| 2026-12-23 | Adapterwechsel auf die Connector-Version der BLF-Zielbindung gestützt           |
