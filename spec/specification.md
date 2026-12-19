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
   `targetKind` gibt es dann in der BLF keinen Connector, und keine seiner Bindungen schreibt. Andere eingebundene
   Adapter bleiben nutzbar.
3. **Bindung vorlegen.** NET legt die Bindung über `proposeBinding` (`open-iam:SPEC-675` Nr. 5) mit der Fachdomäne
   `net` vor und führt zu ihr den Bindungsnachweis (`SPEC-004`). Eine vorgelegte Bindung schreibt nicht.
4. **Eignungsprüfung.** NET liest die Zielumgebung über die Umgebungsabfrage und prüft jede verlangte Fähigkeit nach
   `SPEC-003`. Ein Nachweis zählt nur, wenn er auf die eingebundene Adapterversion, die eben gelesene Zielumgebung und
   den Konfigurations-Prüfwert der Bindung lautet. Für die Garantien des `ConnectorDescriptor` gilt die gleiche Regel
   nach `open-iam:SPEC-678` Nr. 2.
5. **Freigabe.** Erst nach bestandener Eignungsprüfung ruft NET `approveBinding` auf; die BLF prüft dabei die
   Überschneidung (`BINDING_OVERLAP`) und das Vier-Augen-Prinzip. NET hält im Bindungsnachweis die freigegebene
   Adapterversion und Zielumgebung fest.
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
mehrteilige Bereiche abbildet, etwa mehrere Namespaces oder eine Tabelle mit Hooks, und wie zwei Zugangspunkte
desselben Ziels als Überschneidung erkannt werden, legt dieser Abschnitt nicht fest.

### LH-FA-13.b — Aktualisierung und Wechsel eines Adapters

**Vorläufig:** Dieser Abschnitt wird an die Prüfung der Connector-Version angepasst, sobald der BLF-Vertrag
(`SPEC-012`) sie festlegt. Bis dahin ist er nicht Grundlage einer Umsetzung.

**Eingabe:** eine neue Version des eingebundenen Adapters eines `targetKind` oder ein anderer Adapter für diesen
Zieltyp. **Ausgabe:** die betroffenen Bindungen wieder `ACTIVE` oder `BLOCKED` mit Fehler-Code. **Schritte:**

1. Die neue Version ersetzt die bisherige beim Neustart der Installation und durchläuft die Profilprüfung aus
   LH-FA-13.a, Schritt 2.
2. Beim Start vergleicht NET je Bindung die eingebundene Adapterversion mit der freigegebenen im Bindungsnachweis
   (`SPEC-004`). Weicht sie ab, setzt NET die Bindung über `blockBinding` auf `BLOCKED` (`ADAPTER_VERSION_CHANGED`).
   Bindungen anderer Zieltypen bleiben `ACTIVE`.
3. Je gesperrter Bindung werden offene Aufträge, Schreibsperren und unbekannte Ausgänge mit den Mechanismen der BLF
   geklärt (`open-iam:SPEC-677` Nr. 3 und 5), ebenso Ressourcenidentitäten und Eigentumsnachweise.
4. Die Bindung durchläuft Eignungsprüfung und Freigabe aus LH-FA-13.a, Schritte 4 und 5, für die eingebundene Version.
   Nachweise der vorigen Version zählen nicht.

**Fehlermodi:** Scheitert Schritt 1, gilt LH-FA-13.a, Schritt 2. Scheitern Schritt 3 oder 4, bleibt nur die betroffene
Bindung `BLOCKED`.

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
Freigabe. Was der `ConnectorDescriptor` trägt, wiederholt es nicht.

```text
NetworkTargetProfile {
  targetKind: Text, adapterVersion: Text, netContractVersion: Text, netCompatibility: Text,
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

`TargetSession` ist die der BLF (`open-iam:SPEC-678` Nr. 1). `READ.values` enthält genau die Schlüssel aus
`environmentKeys`; fehlt einer oder kommt einer hinzu, gilt das Ergebnis als `UNREADABLE`.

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
  approvedAdapterVersion: Text?, approvedEnvironment: Map<Text, Text>?, environmentCurrent: Boolean,
  evidence: List<Evidence>
}
Evidence { capability: Capability, adapterVersion: Text, targetEnvironment: Map<Text, Text>, configDigest: Text,
           source: Text }
```

- `Capability` ist ein Wert aus `SPEC-003`.
- `configDigest` ist der Prüfwert der Bindungskonfiguration ohne Zugangsdaten.
- `approvedAdapterVersion` und `approvedEnvironment` setzt NET bei der Freigabe; vor der ersten Freigabe fehlen sie.
- `environmentCurrent` ist `false`, solange die gelesene Zielumgebung von `approvedEnvironment` abweicht oder nicht
  lesbar ist (LH-FA-13.a, Schritt 7).
- Ein `Evidence`-Eintrag zählt bei einer Eignungsprüfung nur, wenn `adapterVersion` gleich der eingebundenen
  Adapterversion, `targetEnvironment` gleich der eben gelesenen Zielumgebung und `configDigest` gleich dem der Bindung
  ist. `source` nennt den Testlauf oder das Nachweisdokument.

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
lässt andere Zieltypen und Bindungen unverändert.

| ID | Code | Bedingung | Aktion |
| --- | --- | --- | --- |
| `SPEC-005` | `NET_PROFILE_MISSING` | Adapter ohne Netzwerkprofil | Nicht an BLF übergeben |
| `SPEC-006` | `NET_CONTRACT_INCOMPATIBLE` | Profilprüfung (LH-FA-13.a, Schritt 2) scheitert | Nicht an BLF übergeben |
| `SPEC-007` | `CAPABILITY_NOT_DECLARED` | Profilwert erfüllt Fähigkeit nicht (`SPEC-003`) | Keine Freigabe |
| `SPEC-008` | `CAPABILITY_NOT_EVIDENCED` | Kein passender `Evidence`-Eintrag | Keine Freigabe |
| `SPEC-009` | `ADAPTER_VERSION_CHANGED` | Eingebundene Version weicht von der freigegebenen ab | Bindung `BLOCKED` |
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
| `SPEC-012` | `blf-provisioning-api` | open-iam `b2e6a5467` | `open-iam:SPEC-674` bis `open-iam:SPEC-682` |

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
