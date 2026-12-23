# Architektur — Open NET

**Status:** Aktiv. **Letzte Änderung:** 2026-12-23.
<!-- 
**Rolle:** Sicht-Stratum — *keine* eigenen Anforderungen, derivativ. Regeln:
Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Architektur-Sicht.
-->

<!-- 
**Hard Rule:** Diese Datei enthält *keine* Wellen, Slices, Commit-Hashes
oder Closure-Daten, **keine ADR-Bezüge** — die Sicht steht im
Stabilitäts-Rang über der ADR — und **keine Historie**: `Letzte Änderung`
oben ist ein Frische-Marker, kein Protokoll. Die zeitliche Schicht lebt in
`docs/plan/planning/in-progress/roadmap.md` und den späteren Closure-Notizen.
Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Architektur-Sicht.
-->

Open NET ist eine Bibliothek, die im Prozess der einbettenden Anwendung läuft (LH-RB-01). Sie führt die fachliche Seite:
Netzwerkobjekte, Freigaben, Regeln, Sollzustand und die Eignung der Ziele. Aufträge, Schreibsperren, Abgleich mit dem
Ziel und Wiederaufnahme führt die BLF-Provisionierung (LH-FA-12). Den Zugriff auf ein Zielsystem hat allein ein extern
entwickelter Adapter (LH-FA-13).

---

## 1. Komponenten-Übersicht

<!-- 
Regeln dieser Sektion: **Hier werden die `ARC-*` für Komponenten vergeben** —
eine Zeile je Kasten des Diagramms, damit es *eine* Stelle gibt. Die Kennung
ist eine Adresse, damit ein Slice sagen kann, welche Komponente er
berührt; sie ist **keine** Anforderung. Gezählt wird fortlaufend je Datei —
§3 setzt die Reihe fort, statt neu zu beginnen (Baseline-Regelwerk
`grundlagen-source-precedence.md` §ID-Schema als Klammer, §Vergabe).
-->

Ein Pfeil heißt „hängt ab von“. Der Übersicht halber fehlen die Kanten zum Netzwerkmodell, das alle fachlichen
Komponenten nutzen, und die der Einbindung, die alle Bausteine des Kerns kennt.

```mermaid
flowchart TB
    subgraph api["open-net-api"]
        PORTS["ARC-010 Anwendungsports"]
    end
    subgraph domain["open-net-domain"]
        MODEL["ARC-002 Netzwerkmodell"]
    end
    subgraph core["open-net-core"]
        COMP["ARC-011 Einbindung"]
        TIME["ARC-012 Zeitgesteuerte Arbeit"]
        OPS["ARC-009 Betriebssicht"]
        LINK["ARC-008 Provisionierungsanbindung"]
        DESIRED["ARC-006 Sollzustand"]
        BIND["ARC-007 Zielbindung und Eignung"]
        GOV["ARC-005 Governance"]
        RULES["ARC-004 Regeln und Abbildungen"]
        OBJ["ARC-003 Objekte und Zuordnungen"]
    end
    subgraph adapterapi["open-net-adapter-api"]
        CONTRACT["ARC-001 Adaptervertrag"]
    end
    subgraph testing["open-net-testing"]
        KIT["ARC-013 Testkit"]
        SIM["ARC-014 Simuliertes Netzwerkziel"]
    end

    PORTS --> MODEL
    PORTS --> CONTRACT
    TIME --> OPS
    TIME --> LINK
    TIME --> GOV
    TIME --> OBJ
    TIME --> BIND
    OPS --> LINK
    OPS --> GOV
    OPS --> DESIRED
    OPS --> BIND
    LINK --> DESIRED
    LINK --> BIND
    DESIRED --> BIND
    DESIRED --> GOV
    DESIRED --> RULES
    DESIRED --> OBJ
    BIND --> CONTRACT
    KIT --> CONTRACT
    SIM --> CONTRACT
```

| ID | Komponente | Rolle |
| --- | --- | --- |
| `ARC-001` | Adaptervertrag | Was ein Adapter zusätzlich zum BLF-Connector liefert oder nutzt: Netzwerkprofil (`SPEC-001`), Umgebungsabfrage (`SPEC-002`), Fähigkeiten (`SPEC-003`), Quelle der Bindungskonfiguration (`SPEC-018`) |
| `ARC-002` | Netzwerkmodell | Typen und Prüfungen für Endpunkte, Workloads, Dienste, Zonen, Kommunikationsparameter und Berechtigungen (LH-FA-01, LH-FA-02); ohne Ein- und Ausgabe |
| `ARC-003` | Objekte und Zuordnungen | Führt Netzwerkobjekte und die versionierten Zuordnungen von Adressen und Selektoren mit Herkunft und Gültigkeit (LH-FA-01) |
| `ARC-004` | Regeln und Abbildungen | Führt die deklarativen Kundenregeln, Prioritäten und Zielabbildungen, prüft sie vor der Aktivierung und stellt Konflikte und Erweiterungen fest (LH-FA-03, LH-QA-01) |
| `ARC-005` | Governance | Antrag, Genehmigung, Befristung, Widerruf und Rezertifizierung von Berechtigungen, mit Funktionstrennung (LH-FA-04) |
| `ARC-006` | Sollzustand | Leitet aus gültigen Freigaben die Bedarfe je Zielressource ab, prüft sie gegen Bindung und Netzwerkprofil, erkennt unsichere Zwischenzustände (LH-FA-05, LH-FA-06) |
| `ARC-007` | Zielbindung und Eignung | Führt Bindungsnachweis (`SPEC-004`) und Bindungskonfiguration, prüft Eignung und Schreibverantwortung, liest und bewertet die Zielumgebung (LH-FA-07, LH-FA-08, LH-FA-13) |
| `ARC-008` | Provisionierungsanbindung | Einzige Stelle, die mit der BLF-Provisionierung spricht: erfasst Bedarfe, legt Bindungen vor, stößt Bestandsläufe an und beantwortet die Rückfragen der BLF zu Freigabe, Berechtigung und Drift (LH-FA-09, LH-FA-12) |
| `ARC-009` | Betriebssicht | Bildet den Gesamtstatus einer Berechtigung (LH-FA-05), zeigt Aufträge, Abweichungen, verbleibende Exposition und Alter der Beobachtungen, nimmt Betriebsentscheidungen entgegen und eskaliert (LH-FA-10, LH-QA-06) |
| `ARC-010` | Anwendungsports | Öffentliche Schnittstellen, über die die Anwendung Open NET aufruft |
| `ARC-011` | Einbindung | Stellt der Anwendung die Bausteine von Open NET für ihre Komposition bereit, nimmt dabei die Adapter entgegen, prüft ihre Netzwerkprofile und gibt nur passende Connectoren für die BLF heraus (LH-FA-13.a, Schritte 1 und 2) |
| `ARC-012` | Zeitgesteuerte Arbeit | Stößt an, was ohne Aufruf der Anwendung fällig wird: Ablauf und Rezertifizierung, Gültigkeit von Zuordnungen, Umgebungslesungen, Bestandsläufe, erneute Eskalation |
| `ARC-013` | Testkit | Contract-Tests, mit denen ein Adapterprojekt seine Umsetzung unabhängig prüft (LH-FA-13, LH-QA-07) |
| `ARC-014` | Simuliertes Netzwerkziel | Steuerbares Ziel mit Adapter für die Nachweise des Frameworks ohne Produktadapter (LH-QA-07) |

## 2. Schichten und Constraints

<!-- 
Regeln dieser Sektion: Welche ADR eine Layering-Regel verbindlich macht,
deklariert die ADR aufwärts in ihrem `Schärft:`-Feld — kein ADR-Bezug in dieser
Sicht (Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
--> 

Die Bibliothek besteht aus fünf Modulen und einem Versionskatalog. Der Schnitt folgt den Nutzern: Ein Adapter braucht
nur den Adaptervertrag, eine Anwendung die Anwendungsports und den Kern, ein Adapterprojekt zusätzlich das Testkit.

| Modul | Komponenten | Nutzer | Darf abhängen von | Darf NICHT abhängen von |
| --- | --- | --- | --- | --- |
| `open-net-adapter-api` | `ARC-001` | Adapter | `blf-api`, `blf-provisioning-api` | allen anderen NET-Modulen |
| `open-net-domain` | `ARC-002` | `open-net-api`, `open-net-core` | `blf-api`, `blf-model` | allen anderen NET-Modulen, BLF-Provisionierung |
| `open-net-api` | `ARC-010` | Anwendung | `open-net-domain`, `open-net-adapter-api`, `blf-api`, `blf-provisioning-api` | `open-net-core`, `open-net-testing` |
| `open-net-core` | `ARC-003` bis `ARC-009`, `ARC-011`, `ARC-012` | Anwendung | `open-net-api`, `open-net-domain`, `open-net-adapter-api`, BLF-Kern, `blf-provisioning-api` | konkreten Adaptern, Zielclients, dem Testkit |
| `open-net-testing` | `ARC-013`, `ARC-014` | Adapterprojekt, Tests | `open-net-adapter-api`, `blf-provisioning-api`, `blf-testing` | `open-net-core` |
| `open-net-bom` | — | Anwendung, Adapterprojekt | nennt nur die Versionen der NET-Module | jeder Laufzeitabhängigkeit |

Kein Modul hängt von IAM-Modulen ab, und zwischen Modulen gibt es keine Zyklen (LH-QA-04).

Die **Komposition** bildet die Anwendung: Sie verbindet BLF, Open NET, Adapter, `blf-provisioning` und Persistenz zu
einer Installation. Open NET liefert dafür Bausteine und keine fertige Installation; der Kern kennt von Provisionierung
und Persistenz nur die Ports.

Innerhalb von `open-net-core` gilt:

| Komponente(n) | Schicht | Verantwortlichkeit | Darf nutzen | Darf NICHT nutzen |
| --- | --- | --- | --- | --- |
| `ARC-003`, `ARC-004`, `ARC-005` | Fachbestand | Objekte, Regeln und Freigaben führen | `ARC-002`, BLF-Kern | die übrigen Komponenten, einander |
| `ARC-007` | Eignung | Ziele beurteilen | `ARC-001`, `ARC-002`, BLF-Kern | `ARC-006`, `ARC-008` |
| `ARC-006` | Ableitung | Bedarfe bilden | Fachbestand, `ARC-007`, BLF-Kern | `ARC-008`, BLF-Provisionierung |
| `ARC-008` | Anbindung | BLF-Provisionierung aufrufen und ihr antworten | `ARC-006`, `ARC-007`, `blf-provisioning-api` | Zielsysteme, `ARC-009` |
| `ARC-009` | Betrieb | Zustand zeigen, eskalieren | alle darüber | Zielsysteme, BLF-Provisionierung direkt |
| `ARC-011`, `ARC-012` | Rand | Bausteine bereitstellen, anstoßen | alle darüber | eigene Fachlogik |

**Rückrichtung.** Zwei Abläufe laufen gegen die Abhängigkeit. Sie gehen über eine Schnittstelle, die die aufrufende
Komponente selbst festlegt; `ARC-011` verbindet beide Seiten innerhalb des Kerns:

- Ändert sich eine Freigabe, eine Regel oder eine Zuordnung, meldet der Fachbestand das; `ARC-006` setzt die Meldung um
  und leitet neu ab.
- Entsteht oder entfällt ein Bedarf oder ist eine Bindung vorzulegen, geben `ARC-006` und `ARC-007` das weiter;
  `ARC-008` setzt es gegenüber der BLF um.

**Transaktion.** Fachliche Änderung, abgeleitete Bedarfe und Auftragsabsicht entstehen in einer gemeinsamen Transaktion
(LH-FA-06). Aufrufe an ein Zielsystem, auch die lesende Umgebungsabfrage, liegen außerhalb jeder Transaktion.

## 3. Externe Abhängigkeiten

<!-- 
Regeln dieser Sektion: Auch die Schnittstelle zu einem externen System trägt
eine `ARC-*` — die Kennung benennt den *Berührungspunkt*, nicht das fremde
System (Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

| ID | System | Rolle | Substituierbarkeit |
| --- | --- | --- | --- |
| `ARC-015` | BLF-Kern | Transaktion und Persistenz-Ports, Mandanten- und Sicherheitskontext, Autorisierung, deklarative Regeln, Audit, Initialisierung | Pflicht; Datenbank und weitere Adapter wählt die Anwendung |
| `ARC-016` | BLF-Provisionierung | Bindungsbestand, Aufträge, Sperren, Verifikation, Bestandsaufnahme, Restore-Sperre (`SPEC-012`) | Pflicht für jede Zielausführung (LH-RB-02); kein Ersatz in Open NET |
| `ARC-017` | Zielsystemadapter | Connector für die BLF, dazu Netzwerkprofil und Umgebungsabfrage nach `ARC-001` | Je `targetKind` genau einer; einzeln austauschbar (LH-FA-13.b) |
| `ARC-018` | Zielsystem | Setzt die Netzwerkregeln durch; erreichbar allein über `ARC-017` | Je Bindung frei, soweit die Eignung nachgewiesen ist |
| `ARC-019` | Quelle von Zuordnungen | Liefert Adressen und Selektoren zu Endpunkten mit Herkunft und Gültigkeit | Frei; die Anwendung bindet sie über `ARC-010` an |
| `ARC-020` | Eskalationsweg | Stellt Meldungen an die verantwortliche Betriebsstelle zu | Frei; vom Betreiber konfiguriert |
| `ARC-021` | Nachweise außerhalb des Restore-Bereichs | Freigabe-, Widerrufs- und Eigentumsnachweise, die einen Restore überdauern (LH-FA-11) | Speicherprodukt frei; ohne Nachweis bleibt das Schreiben gesperrt |

Open IAM ist keine Abhängigkeit. Laufen beide in einer Anwendung, teilen sie sich BLF-Kern und BLF-Provisionierung; die
BLF prüft Überschneidungen über alle Fachdomänen hinweg (LH-FA-12).

## 4. Sequenz-Diagramme

### Use-Case: LH-FA-04, LH-FA-06 — Freigabe bis zur verifizierten Umsetzung

```mermaid
sequenceDiagram
    participant App as Anwendung (ARC-010)
    participant Gov as Governance (ARC-005)
    participant Des as Sollzustand (ARC-006)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    participant Con as Connector (ARC-017)
    participant Ops as Betriebssicht (ARC-009)
    App->>Gov: Genehmigung durch zweite Person
    rect rgba(128, 128, 128, 0.15)
        Note over Gov,Blf: eine Transaktion
        Gov->>Des: Freigabe geändert
        Des->>Des: Bedarfe ableiten, gegen Bindung und Profil prüfen
        Des->>Link: Bedarfe
        Link->>Blf: Bedarfe erfassen
        Blf-->>Link: Sollversion und Aufträge
    end
    App-->>App: Status: Umsetzung steht aus
    Blf->>Link: Gilt die Freigabe noch?
    Link-->>Blf: ja
    Blf->>Con: Schreiben
    Blf->>Con: Lesen zur Verifikation
    Con-->>Blf: Zielzustand
    Blf->>Blf: Auftrag verifiziert
    App->>Ops: Status abfragen
    Ops->>Link: Stand je Ressource
    Link-->>Ops: Sollversion, Verifikation, Sperren
    Ops-->>App: verifiziert, wenn alle Ressourcen verifiziert sind
```

Scheitert die Prüfung eines Bedarfs, wird keiner aufgezeichnet, und die Anwendung erhält den Fehler-Code
(LH-FA-13.a, Schritt 6).

### Use-Case: LH-FA-04, LH-FA-05 — Entzug durch Ablauf

```mermaid
sequenceDiagram
    participant Time as Zeitgesteuerte Arbeit (ARC-012)
    participant Gov as Governance (ARC-005)
    participant Des as Sollzustand (ARC-006)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    participant Ops as Betriebssicht (ARC-009)
    Time->>Gov: fällige Freigaben verarbeiten
    Gov->>Des: Freigabe beendet
    Des->>Des: verbleibende Bedarfe bestimmen
    alt Ressource wird weiter gebraucht
        Des->>Link: Bedarf entfällt
        Link->>Blf: Entfall erfassen
    else letzter Bedarf der Ressource
        Des->>Link: Löschvorgabe und Entfall
        Link->>Blf: Löschvorgabe erteilen
        Link->>Blf: Entfall erfassen
    end
    Time->>Ops: offene Entzüge prüfen
    Ops->>Link: Stand der Aufträge
    Link->>Blf: Aufträge lesen
    Ops->>Ops: verbleibende Exposition zeigen, bei Bedarf eskalieren
```

### Use-Case: LH-FA-13 — Adapter einbinden und Bindung freigeben

```mermaid
sequenceDiagram
    participant App as Anwendung und ihre Komposition
    participant Comp as Einbindung (ARC-011)
    participant Bind as Eignung (ARC-007)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    participant Probe as Umgebungsabfrage (ARC-017)
    App->>Comp: Connector, Netzwerkprofil, Umgebungsabfrage
    Comp->>Comp: Profil prüfen
    Comp-->>App: Connector, wenn das Profil passt
    App->>Blf: Connector
    App->>Bind: Bindung mit Nachweisen vorlegen
    Bind->>Link: Vorlage
    Link->>Blf: Bindung vorlegen
    App->>Bind: Freigabe durch zweite Person
    Bind->>Probe: Zielumgebung lesen
    Probe-->>Bind: Werte
    Bind->>Bind: Eignung und Schreibverantwortung prüfen
    Bind->>Link: Freigabe
    Link->>Blf: Bindung freigeben
    Blf-->>Link: ACTIVE oder Abweisung
    Link-->>Bind: Ergebnis
```

Den Ablauf im Einzelnen legt LH-FA-13.a fest. Aktualisierung und Wechsel eines Adapters (LH-FA-13.b) laufen über
dieselben Komponenten: Die BLF sperrt die Bindung, `ARC-007` prüft die neue Umsetzung, und `ARC-008` legt die Bindung
erneut vor.

### Use-Case: LH-FA-07, LH-FA-09 — Neubewertung der Zielumgebung

```mermaid
sequenceDiagram
    participant Time as Zeitgesteuerte Arbeit (ARC-012)
    participant Bind as Eignung (ARC-007)
    participant Probe as Umgebungsabfrage (ARC-017)
    participant Blf as BLF-Provisionierung (ARC-016)
    participant Ops as Betriebssicht (ARC-009)
    Time->>Bind: Lesung fällig
    Bind->>Probe: Zielumgebung lesen
    Probe-->>Bind: Werte oder nicht lesbar
    Bind->>Bind: mit freigegebener Umgebung vergleichen
    alt belegt
        Bind->>Bind: Zeitpunkt der Lesung festhalten
    else nicht belegt
        Bind->>Bind: Isolationsaussage zurücknehmen
        Note over Bind,Blf: Umgebungssperre, erweiternde Aufträge hält die BLF auf (SPEC-023)
    end
    Ops->>Bind: Stand der Bindung
    Bind-->>Ops: Isolationsaussage mit Zeitpunkt der Lesung
```

`ARC-007` stellt nur fest, ob die Umgebung belegt ist. Das Aufhalten und Fortsetzen von Aufträgen liegt in `ARC-016`
(LH-FA-13.a, Schritte 7 und 8).

## 5. Fehlermodelle und Resilienz

Jede Abweisung und jeder Zustandswechsel der Tabelle wird auditiert, ohne Zugangsdaten und ohne ungeschützte
Netzwerkmetadaten (LH-FA-10, LH-QA-02, LH-QA-09). Die Codes stehen in Abschnitt 4 der Spezifikation.

| Fehlerquelle | Behandlung-Schicht | Logging |
| --- | --- | --- |
| Netzwerkprofil fehlt oder passt nicht | `ARC-011` gibt den Connector nicht für die BLF heraus | Code, `targetKind`, Adapterversion |
| Fähigkeit nicht deklariert oder nicht nachgewiesen | `ARC-007` verweigert die Freigabe, `ARC-006` zeichnet den Bedarf nicht auf | Code, Bindung, Fähigkeit |
| Zuordnung mehrdeutig oder abgelaufen | `ARC-003` lässt sie keine Freigabe begründen, `ARC-006` leitet den Entzug ab | Objekt, Herkunft, Gültigkeit |
| Widersprüchliche Regeln | `ARC-004` meldet den Konflikt, `ARC-006` zeichnet keine widersprüchliche Änderung auf | Regelversionen, betroffene Berechtigungen |
| Zielumgebung weicht ab, ist nicht lesbar oder die Lesung ist zu alt | `ARC-007` stellt die Umgebungssperre fest, `ARC-016` hält erweiternde Aufträge auf | Code, Bindung, Zeitpunkt der Lesung |
| Timeout, Teilwirkung oder unbekannter Ausgang | `ARC-016` sperrt und gleicht ab, `ARC-009` weist keinen Gesamterfolg aus | Auftrag, Ressource, Ergebnisart |
| Entzug scheitert dauerhaft | `ARC-009` hält die Exposition offen und eskaliert | Exposition, Ursache, Zustellversuche |
| Zustellung der Eskalation scheitert | `ARC-012` stößt sie erneut an | Zustellversuche |
| Neustart | `ARC-016` setzt Aufträge fort, `ARC-007` liest jede Zielumgebung neu | Beginn und Ergebnis der Lesung |
| Restore | `ARC-016` hält erweiternde Aufträge bis zur Freigabe zurück; Grundlage sind die Nachweise aus `ARC-021` | Restore, Freigabe, freigebende Person |

## 6. Vertrauensgrenzen und Datenflüsse

<!-- 
Regeln dieser Sektion: Eine Vertrauensgrenze liegt dort, wo Daten oder Steuerung
von außen nach innen kreuzen. Sie sitzt an einer Schnittstelle und trägt deren
`ARC-*` aus §1 oder §3 — **keine neuen Kennungen**; ein Datenfluss ohne eigene
Schnittstelle steht bei den `ARC-*` seiner Endpunkte. **Keine Bedrohungen, kein
Minderungsstand**: Ihr Ausgang steht als `LH-*` mit Prüfung, als ADR oder als
Slice in `open/` (Baseline-Regelwerk `modul-04-adrs.md` §Bedrohung, Grenze,
Ausgang; `modul-03-spec.md` §Ziel-Form: Architektur-Sicht).
-->

| Grenze | Außen | Innen | Was kreuzt |
| --- | --- | --- | --- |
| `ARC-010` | Anwendung und die Personen, für die sie handelt | `ARC-003` bis `ARC-009` | Anträge, Entscheidungen und Abfragen mit Mandant und Sicherheitskontext; Kundenregeln als Daten, nie als Code |
| `ARC-011` | Anwendung und Betreiber, die die Komposition bilden | `ARC-007`, `ARC-016` | Auswahl der Adapter, Abgrenzung der Verwaltungsbereiche |
| `ARC-017` | Adapterprojekt | `ARC-007`, `ARC-011` | Netzwerkprofil als Selbstauskunft, gelesene Zielumgebung |
| `ARC-018` | Zielsystem | `ARC-017` | Zielzustand, Fremdbestand und Umgebungswerte nach innen; Vorgaben nach außen |
| `ARC-019` | Quelle von Zuordnungen | `ARC-003` | Adressen und Selektoren mit Herkunft und Gültigkeit |
| `ARC-020` | Betriebsstelle | `ARC-009` | Eskalationen mit minimierten Netzwerkmetadaten nach außen |
| `ARC-021` | Speicher außerhalb des Restore-Bereichs | `ARC-008`, `ARC-016` | Nachweise, die nach einem Restore über das Schreiben entscheiden |

- **Adaptercode ist keine Isolationsgrenze.** Er läuft im selben Prozess und ist vom Betreiber zugelassen (LH-FA-13,
  LH-QA-02). Die Grenze an `ARC-017` betrifft seine Aussagen: Selbstauskunft genügt für keine Freigabe.
- **Nachweise des Betreibers** zu Eignung und Schreibverantwortung kreuzen an `ARC-010`. Open NET prüft, ob sie zu
  Bindung, Version, Umgebung und Konfiguration passen, nicht ihre inhaltliche Richtigkeit.
- **Zugangsdaten** führt Open NET nur als Verweis. Die Umgebungsabfrage nutzt eine eigene Identität, die im Ziel nur
  lesen darf; die Schreibzugangsdaten erhält sie nie (`SPEC-002`, `SPEC-004`).
- **Mandanten** trennt der BLF-Kern bei jedem Zugriff (`ARC-015`).
