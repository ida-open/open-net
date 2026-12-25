# Architektur — Open NET

**Status:** Aktiv. **Letzte Änderung:** 2026-12-25.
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
Komponenten nutzen, die zu den Anwendungsports, die `ARC-003` bis `ARC-009`, `ARC-022` und `ARC-023` nutzen oder
umsetzen, die zu den Auditnachweisen, die `ARC-003` bis `ARC-009` und `ARC-022` schreiben, und die der Einbindung, die
alle Bausteine des Kerns kennt.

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
        NARROW["ARC-022 Verengungsprotokoll"]
        EVID["ARC-023 Auditnachweise"]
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
    TIME --> DESIRED
    OPS --> LINK
    OPS --> GOV
    OPS --> DESIRED
    OPS --> BIND
    LINK --> DESIRED
    LINK --> BIND
    LINK --> GOV
    DESIRED --> BIND
    DESIRED --> GOV
    DESIRED --> RULES
    DESIRED --> OBJ
    BIND --> CONTRACT
    OBJ --> NARROW
    RULES --> NARROW
    GOV --> NARROW
    BIND --> NARROW
    LINK --> NARROW
    DESIRED --> NARROW
    OPS --> NARROW
    TIME --> NARROW
    KIT --> CONTRACT
    SIM --> CONTRACT
```

| ID | Komponente | Rolle |
| --- | --- | --- |
| `ARC-001` | Adaptervertrag | Was ein Adapter zusätzlich zum BLF-Connector liefert oder nutzt: Netzwerkprofil (`SPEC-001`) und dessen Prüfung, die `ARC-011` und `ARC-013` gemeinsam verwenden, Umgebungsabfrage (`SPEC-002`), Fähigkeiten (`SPEC-003`), Quelle der Bindungskonfiguration (`SPEC-018`) |
| `ARC-002` | Netzwerkmodell | Typen und Prüfungen für Endpunkte, Workloads, Dienste, Zonen, Kommunikationsparameter und Berechtigungen (LH-FA-01, LH-FA-02); ohne Ein- und Ausgabe |
| `ARC-003` | Objekte und Zuordnungen | Führt Netzwerkobjekte, ihre versionierten Zuordnungen mit Herkunft und Gültigkeit, die Sperren daran und die zugelassenen Quellen (LH-FA-01) |
| `ARC-004` | Regeln und Abbildungen | Führt die deklarativen Kundenregeln, Prioritäten und Zielabbildungen, prüft sie und stellt Konflikte fest; aktiviert eine Änderung erst, wenn ihre Wirkung auf bestehende Freigaben ermittelt und eine Erweiterung genehmigt ist (LH-FA-03, LH-QA-01) |
| `ARC-005` | Governance | Führt Genehmigungspolitik, Anträge und Freigaben: Antrag, Genehmigung, Befristung, Widerruf, Rezertifizierung und Notfallentzug von Berechtigungen, mit Funktionstrennung; nimmt auch die Genehmigung jeder anderen Erweiterung entgegen (LH-FA-04) |
| `ARC-006` | Sollzustand | Leitet aus gültigen Freigaben mit Zielabbildung und Kundenregeln die Bedarfe je Zielressource ab, wendet Verbote an, bildet Kennungen und vergibt Rangnummern (LH-FA-03.b), prüft, ob die Regeln genau das Verlangte erlauben (LH-FA-07.a); prüft die Bedarfe gegen Bindung und Netzwerkprofil und erkennt unsichere Zwischenzustände; bildet Schutzmaßnahmen, ermittelt vorab die Wirkung geänderter Regeln und stellt den vollständigen Bedarfsbestand für die BLF zusammen; führt die Befunde zu Abweichungen mit ihren Entscheidungen (LH-FA-03, LH-FA-05, LH-FA-06, LH-FA-09) |
| `ARC-007` | Zielbindung und Eignung | Führt Bindungsnachweis (`SPEC-004`) und Bindungskonfiguration, prüft Eignung und Schreibverantwortung, führt, in welchen Klassen der Entzug gesichert ist, liest und bewertet die Zielumgebung, veranlasst Bestandsläufe und führt ihre Aktualität und die Beurteilung fremder Objekte (LH-FA-07, LH-FA-08, LH-FA-09, LH-FA-13) |
| `ARC-008` | Provisionierungsanbindung | Einzige Stelle, die mit der BLF-Provisionierung spricht: erfasst Bedarfe, legt Bindungen vor und gibt sie frei, liest Ressourcen und Aufträge, fragt die Absicherung für die Umgebungsabfrage ab, stößt Bestandsläufe an, erteilt Löschvorgaben, hält Erweiterungen zurück und bestätigt die Umgebung, gibt die Restore-Sperre frei, reicht Entscheidungen über Aufträge weiter und beantwortet die Rückfragen der BLF, ohne einen eigenen Stand dazu zu führen (LH-FA-09, LH-FA-11, LH-FA-12) |
| `ARC-009` | Betriebssicht | Bildet den Gesamtstatus einer Berechtigung (LH-FA-05.b) und die Isolationsaussage einer Bindung (LH-FA-09.c), weist beide und das Ende bestehender Verbindungen getrennt aus (LH-FA-07.a), zeigt Aufträge, Abweichungen, verbleibende Exposition und Alter der Beobachtungen, führt offene Expositionen mit Nachweisen des Betreibers und Risikoentscheidungen, nimmt Betriebsentscheidungen entgegen, misst die Betriebsgrenzen (`SPEC-135`), liefert die Momentwerte der Metriken und eskaliert: bildet Meldungen aus dem Stand der übrigen Komponenten und stellt sie über `ARC-010` zu (LH-FA-10, LH-QA-06, LH-QA-08) |
| `ARC-010` | Anwendungsports | Öffentliche Schnittstellen, über die die Anwendung Open NET aufruft, und solche, die sie selbst umsetzt, etwa den Eskalationsweg (`ARC-020`) |
| `ARC-011` | Einbindung | Stellt der Anwendung die Bausteine von Open NET für ihre Komposition bereit, nimmt dabei die Adapter mit ihren Zeitgrenzen und die Betriebsstellen für `ARC-009` entgegen, prüft ihre Netzwerkprofile, gibt nur passende Connectoren mit unveränderten Zeitgrenzen für die BLF heraus, reicht die Zeitgrenzen an `ARC-007` für die Umgebungsabfrage weiter und stellt die Quelle der Bindungskonfiguration bereit (LH-FA-13.a, Schritte 1 und 2); nimmt an der BLF-Initialisierung teil, nennt dort die Ports, ohne die Open NET nicht betriebsbereit ist, und prüft die Version der BLF und die eigenen Einstellungen samt Betriebsgrenzen; gibt die Umsetzungen für die Rückfragen der BLF heraus (`SPEC-124`, LH-FA-12) |
| `ARC-012` | Zeitgesteuerte Arbeit | Stößt an, was ohne Aufruf der Anwendung fällig wird: Ablauf und Rezertifizierung von Freigaben, Ablauf offener Anträge, ausstehende Ableitungen, wartende Stufen einer Änderung (LH-FA-06.b), Gültigkeit von Zuordnungen, Umgebungslesungen, Bestandsläufe, Aufbau des Bedarfsbestands, ausstehende Löschvorgaben, Prüfung offener Entzüge, Abgleich der Ursachen für das Zurückhalten und danach das Nachholen nicht umgesetzter Freigaben und Anordnungen, nicht abgeschlossene Freigaben von Bindungen, nicht vollzogene Bindungssperren, erneuter Vergleich nicht lesbarer Verengungsprotokolle, belegte Enden von Freigaben nach einem Restore, Feststellung offener Expositionen, Bildung, Zustellung und Wiederholung von Meldungen, Ablauf von Risikoentscheidungen und Entfernen abgelaufener Nachweise; arbeitet erst nach dem Startsignal der BLF-Initialisierung und handelt je Mandant unter einer eigenen, vom BLF-Kern autorisierten technischen Identität (LH-QA-02) |
| `ARC-013` | Testkit | Contract-Tests, mit denen ein Adapterprojekt seine Umsetzung unabhängig prüft und deren Bericht einen Fähigkeitsnachweis stützt (`SPEC-137`, LH-FA-13, LH-QA-07) |
| `ARC-014` | Simuliertes Netzwerkziel | Steuerbares Ziel mit Adapter für die Nachweise des Frameworks ohne Produktadapter; beurteilt erlaubte Kommunikation unabhängig von `ARC-006` (`SPEC-136`, LH-QA-07, LH-QA-08) |
| `ARC-022` | Verengungsprotokoll | Hält jede Verengung fest und übergibt sie dem BLF-Kern für die Ablage außerhalb des Restore-Bereichs, vergleicht Datenhaltung und Ablage nach jeder Initialisierung, führt je Mandant, ob er geprüft ist, und nimmt die Bestätigung entgegen (LH-FA-11) |
| `ARC-023` | Auditnachweise | Schreibt zu jedem auditierten Vorgang einen Nachweis und das Ereignis in die Audit-Kette des BLF-Kerns, bildet die Kennung aus dem Inhalt, vermerkt einmalige Ereignisse, die `ARC-009` zu melden hat (`SPEC-105`), liest beide für berechtigte Personen, prüft sie gegeneinander und entfernt abgelaufene (LH-FA-10, LH-QA-09) |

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
| `open-net-core` | `ARC-003` bis `ARC-009`, `ARC-011`, `ARC-012`, `ARC-022`, `ARC-023` | Anwendung | `open-net-api`, `open-net-domain`, `open-net-adapter-api`, BLF-Kern, `blf-provisioning-api` | konkreten Adaptern, Zielclients, dem Testkit |
| `open-net-testing` | `ARC-013`, `ARC-014` | Adapterprojekt, Tests | `open-net-adapter-api`, `blf-provisioning-api`, `blf-testing` | `open-net-core` |
| `open-net-bom` | — | Anwendung, Adapterprojekt | nennt nur die Versionen der NET-Module | jeder Laufzeitabhängigkeit |

Kein Modul hängt von IAM-Modulen ab, und zwischen Modulen gibt es keine Zyklen (LH-QA-04). Die Tests von `open-net-core`
dürfen `open-net-testing` verwenden, seine Hauptquellen nicht. Alle Module erscheinen gemeinsam unter einer Version
(`SPEC-139`, LH-QA-05).

Die **Komposition** bildet die Anwendung: Sie verbindet BLF, Open NET, Adapter, `blf-provisioning` und Persistenz zu
einer Installation. Open NET liefert dafür Bausteine und keine fertige Installation; der Kern kennt von Provisionierung
und Persistenz nur die Ports.

Eine Schicht ist eine *Gruppierung* über Komponenten, keine eigene Sache.
Die Zeile nennt die `ARC-*` ihrer Komponenten aus §1, und die Constraint gilt für alle genannten.

Innerhalb von `open-net-core` gilt:

| Komponente(n) | Schicht | Verantwortlichkeit | Darf importieren | Darf NICHT importieren |
| --- | --- | --- | --- | --- |
| `ARC-023` | Nachweis | Auditnachweise schreiben und prüfen | `ARC-002`, `ARC-010`, BLF-Kern | alle übrigen Komponenten |
| `ARC-022` | Protokoll | Verengungen festhalten und vergleichen | `ARC-002`, `ARC-010`, `ARC-023`, BLF-Kern | alle übrigen Komponenten |
| `ARC-003`, `ARC-004`, `ARC-005` | Fachbestand | Objekte, Regeln und Freigaben führen | `ARC-002`, `ARC-010`, `ARC-022`, `ARC-023`, BLF-Kern | die übrigen Komponenten, einander |
| `ARC-007` | Eignung | Ziele beurteilen | `ARC-001`, `ARC-002`, `ARC-010`, `ARC-022`, `ARC-023`, BLF-Kern, Datentypen aus `blf-provisioning-api` | `ARC-006`, `ARC-008`, Ports der BLF-Provisionierung |
| `ARC-006` | Ableitung | Bedarfe bilden | Fachbestand, `ARC-001`, `ARC-002`, `ARC-007`, `ARC-010`, `ARC-022`, `ARC-023`, BLF-Kern | `ARC-008`, `blf-provisioning-api` |
| `ARC-008` | Anbindung | BLF-Provisionierung aufrufen und ihr antworten | `ARC-002`, `ARC-005`, `ARC-006`, `ARC-007`, `ARC-010`, `ARC-022`, `ARC-023`, BLF-Kern, `blf-provisioning-api` | Zielsysteme, `ARC-009` |
| `ARC-009` | Betrieb | Zustand zeigen, eskalieren | alle darüber, `ARC-002`, `ARC-010`, BLF-Kern | Zielsysteme, Ports der BLF-Provisionierung |
| `ARC-011`, `ARC-012` | Rand | Bausteine bereitstellen, Profile prüfen, anstoßen | alle darüber, `ARC-001`, `ARC-002`, `ARC-010`, BLF-Kern; `ARC-011` auch `blf-provisioning-api` | Entscheidungen über Freigaben, Bedarfe oder Eignung |

**Rückrichtung.** Einige Abläufe laufen gegen die Abhängigkeit. Sie gehen über eine Schnittstelle, die die aufrufende
Komponente selbst festlegt; `ARC-011` verbindet beide Seiten innerhalb des Kerns:

| Von | An | Was |
| --- | --- | --- |
| `ARC-003`, `ARC-004`, `ARC-005` | `ARC-006` | Freigabe, Regel oder Zuordnung ist geändert; `ARC-006` leitet neu ab |
| `ARC-007` | `ARC-006` | Abgleich einer Bindung ist abgeschlossen, auch nach einem Start; `ARC-006` leitet gültige Freigaben und Anordnungen neu ab, zu denen ein Bedarf nicht aufgezeichnet ist (`SPEC-047`) |
| `ARC-003`, `ARC-004` | `ARC-006` | Vorschau vor der Aktivierung einer Regel oder Quelle und vor der Bestätigung, dass eine Zuordnung endet: Welche Freigaben betrifft die Änderung, und erweitert sie Zugriff? |
| `ARC-005` | `ARC-006` | Prüfung vor Vorlage und Genehmigung: Welchen Umfang und welche Wirkung hat die Berechtigung jetzt, und liegt sie in den Grenzen (LH-FA-02.a, LH-FA-04.b)? |
| `ARC-005` | `ARC-003`, `ARC-004`, `ARC-006`, `ARC-022` | Antrag zu einem Gegenstand, den diese Komponente führt: Inhalt der Vorlage, erneute Prüfung bei der letzten Genehmigung und Wirksamwerden in derselben Transaktion (LH-FA-04.b) |
| `ARC-006` | `ARC-008` | Bedarf entsteht oder entfällt, Schutzmaßnahme und ihr Wechsel auf die ganze Ressource, Löschvorgabe, vollständiger Bedarfsbestand; Beginn und Ende einer ausstehenden Ableitung aus `ARC-003` oder `ARC-005`, die Erweiterungen zurückhält (`SPEC-037`) |
| `ARC-007` | `ARC-008` | Bindung mit den Prüfwerten der Gegenstelle lesen, Prüfobjekte für die Umgebungsabfrage abfragen; Bestandslauf starten; Vorlage, Freigabe, Sperre und Stilllegung einer Bindung, Bestätigung der gelesenen Umgebung, jede Änderung des eigenen Stands, aus der eine Ursache zum Zurückhalten folgt oder endet (`SPEC-037`) |
| `ARC-022` | `ARC-008` | Ergebnis des Vergleichs nach jedem Start und jeder spätere Wechsel des Prüfzustands: Erweiterungen aller Bindungen des Mandanten fortsetzen oder weiter zurückhalten, jeweils nur für diesen Grund (`SPEC-037`) |
| `ARC-022` | `ARC-003`, `ARC-004`, `ARC-005`, `ARC-007` | Enthält der Bestand das Objekt eines unbekannten Eintrags? |
| `ARC-007` | `ARC-009` | Vor einer Stilllegung, einer Ablösung und einer Fassung mit weniger Teilen die offenen Expositionen der Bindung feststellen; bei einer Ablösung sie in derselben Transaktion der neuen Bindung zuordnen (LH-FA-10.a) |

**Betriebsgrenzen.** Den Beginn eines Vorgangs hält die Komponente fest, die ihn in ihrer Transaktion anstößt, den eines
Auftrags `ARC-008` nach der Übergabe. `ARC-009` liest diese Datensätze und vergleicht sie mit den Grenzen; keine
Komponente ruft sie dafür auf (`SPEC-135`).

**Rückfragen der BLF.** `ARC-008` nimmt sie entgegen und fragt bei jeder die Komponente, die den Stand führt:

| Frage | Antwort aus |
| --- | --- |
| Gilt die Freigabe dieser Sollversion noch? | `ARC-006` mit dem aktuellen Stand aus `ARC-005` |
| Darf diese Person die Operation auslösen? | Autorisierung des BLF-Kerns (`ARC-015`) |
| Soll eine Abweichung korrigiert werden? | `ARC-006` aus seinem Bestand; Befund und Antwort schreibt es dabei in der Transaktion, die die BLF übergibt (LH-FA-09.b): mit der Entscheidung einer Person oder mit dem Umgang, den die Fassung der Bindung festlegt (`ARC-007`); sonst wird nur gemeldet, ohne Schreibverantwortung höchstens verengt (LH-FA-09.b, `SPEC-047`) |
| Gibt es beim Start eine Ursache, Erweiterungen einer Bindung zurückzuhalten? | `ARC-008` selbst: immer ja, bis der Vergleich dieses Starts abgeschlossen ist (`SPEC-037`) |
| Darf die Restore-Sperre freigegeben werden? | `ARC-022`, nur für einen geprüften Mandanten (LH-FA-11.a), dazu die Autorisierung des BLF-Kerns (`ARC-015`) |

**Stand der BLF.** Was `ARC-008` in der BLF liest, gibt es an die Komponente weiter, die den Stand führt: nicht
nachgewiesene Operationen und Befunde einer Bindung an `ARC-007`, ebenso das Ergebnis eines Bestandslaufs mit den nicht
geführten Objekten (`SPEC-080`, `SPEC-087`); den Ausgang eines Entzugs, vorgelegte Abweichungen, den Stand jeder
Ressource mit nicht verifiziertem Bedarf oder Schreibsperre und den jeder Ressource nach einem Lauf an `ARC-006`. Dabei
übersetzt es die Typen der BLF in eigene, damit `ARC-006` ohne sie auskommt. `ARC-009` bildet die Isolationsaussage aus
dem, was `ARC-006` und `ARC-007` führen. `ARC-006` fragt vor jedem Bedarf, der etwas anlegt oder hinzufügt, und vor
jeder Entscheidung über eine Abweichung bei `ARC-007`, was ausführbar ist und ob die Schreibverantwortung gilt
(`SPEC-047`), und veranlasst dort nach einer Entscheidung einen Bestandslauf. Es ändert eine Schutzmaßnahme, deren
Entzug am fehlenden Nachweis scheitert (LH-FA-04.a).

**Verengungsprotokoll.** `ARC-003`, `ARC-004`, `ARC-005` und `ARC-007` melden jede Verengung ihres Bestands in deren
Transaktion an `ARC-022`, eine Sperre oder Stilllegung einer Bindung schon davor (LH-FA-11.a). Die Anordnung einer
Schutzmaßnahme führt und meldet `ARC-005`; `ARC-006` bildet daraus nur den Bedarf. Nur `ARC-022` übergibt und liest die
Einträge, über den Arbeitsbereich des BLF-Kerns (`ARC-015`). Dieser überträgt sie nach dem Commit in die Ablage
(`ARC-021`) und entfernt sie mit dem Mandanten.

**Transaktion.** Fachliche Änderung, abgeleitete Bedarfe und Auftragsabsicht entstehen in einer gemeinsamen Transaktion
(LH-FA-06), dazu der Eintrag einer Verengung. Alle eigenen Datensätze führt Open NET über den Arbeitsbereich, den der
BLF-Kern externen Modulen gibt (`SPEC-039`). Scheitert die Ableitung zu einer verengten Zuordnung, schreibt `ARC-003`
die ganze Änderung am Objekt ohne die Bedarfe fest, vermerkt das an den betroffenen Zuordnungen, die bis dahin nichts
begründen, und `ARC-012` stößt die Ableitung erneut an (LH-FA-01.b). Ebenso hält `ARC-005` das Ende oder die Verengung
einer Freigabe allein fest, wenn die Ableitung scheitert (LH-FA-04.c). Die Löschvorgabe an die BLF folgt unmittelbar
danach in einer eigenen Transaktion (LH-FA-05.a). Auch Ursachen zum Zurückhalten folgen dem festgeschriebenen Stand von
Open NET in einer eigenen Transaktion; ein wiederkehrender Abgleich holt Versäumtes nach (`SPEC-037`). Aufrufe an ein
Zielsystem, auch die lesende Umgebungsabfrage, und das Lesen aus `ARC-021` liegen außerhalb jeder Transaktion.

## 3. Externe Abhängigkeiten

<!-- 
Regeln dieser Sektion: Auch die Schnittstelle zu einem externen System trägt
eine `ARC-*` — die Kennung benennt den *Berührungspunkt*, nicht das fremde
System (Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

| ID | System | Rolle | Substituierbarkeit |
| --- | --- | --- | --- |
| `ARC-015` | BLF-Kern | Transaktion und Persistenz-Ports, Mandanten- und Sicherheitskontext, Autorisierung, deklarative Regeln, Audit, Telemetrie, Initialisierung, Arbeitsbereich für eigene Datensätze (`SPEC-039`) | Pflicht; Datenbank und weitere Adapter wählt die Anwendung |
| `ARC-016` | BLF-Provisionierung | Bindungsbestand, Aufträge, Sperren, Zurückhalten von Erweiterungen, Verifikation, Bestandsaufnahme, Restore-Sperre (`SPEC-012`) | Pflicht für jede Zielausführung (LH-RB-02); kein Ersatz in Open NET |
| `ARC-017` | Zielsystemadapter | Connector für die BLF, dazu Netzwerkprofil und Umgebungsabfrage nach `ARC-001` | Je `targetKind` genau einer; einzeln austauschbar (LH-FA-13.b) |
| `ARC-018` | Zielsystem | Setzt die Netzwerkregeln durch; erreichbar allein über `ARC-017` | Je Bindung frei, soweit die Eignung nachgewiesen ist |
| `ARC-019` | Quelle von Zuordnungen | Liefert Adressen, Selektoren, Zugehörigkeiten und Durchsetzungsorte mit Herkunft und Gültigkeit und legt Objekte nach freigegebener Vorgabe an (`SPEC-050`) | Frei; die Anwendung bindet sie über `ARC-010` an |
| `ARC-020` | Eskalationsweg | Stellt Meldungen an die verantwortliche Betriebsstelle zu | Frei; vom Betreiber konfiguriert |
| `ARC-021` | Ablage der BLF außerhalb der Datenhaltung | Bewahrt die Einträge des Verengungsprotokolls außerhalb des Restore-Bereichs auf; Open NET erreicht sie allein über `ARC-015` (LH-FA-11) | Adapter wählt die Anwendung; ohne erreichbare Ablage startet die Installation nicht, ohne lesbares Protokoll bleiben Erweiterungen zurückgehalten |

Open IAM ist keine Abhängigkeit. Laufen beide in einer Anwendung, teilen sie sich BLF-Kern und BLF-Provisionierung; die
BLF prüft Überschneidungen über alle Fachdomänen hinweg (LH-FA-12).

**Vertrag.** Was `ARC-015` und `ARC-016` noch nicht zusagen, steht mit seiner Folge in Abschnitt 6 der Spezifikation
unter „Fehlende Zusagen“. Nichts davon hindert Open NET am Schreiben oder Entziehen. Endpunkte, Workloads, Dienste und
Zonen sind eigene Datensätze von `ARC-003`; ein eigenes Typmodul brauchen sie nicht.

## 4. Sequenz-Diagramme

### Use-Case: LH-FA-04 — Antrag bis zur Genehmigung

```mermaid
sequenceDiagram
    participant App as Anwendung (ARC-010)
    participant Gov as Governance (ARC-005)
    participant Des as Sollzustand (ARC-006)
    participant Blf as Autorisierung (ARC-015)
    App->>Gov: Antrag mit Berechtigung, Zweck und verantwortlicher Stelle
    Gov->>Des: Umfang, Wirkung und Grenzen prüfen
    Des-->>Gov: Umfang und Wirkung
    Gov->>Gov: Anforderung aus der Politik bestimmen
    Gov-->>App: Vorlage
    App->>Gov: Entscheidung einer Person zu dieser Vorlage
    Gov->>Blf: Darf diese Person genehmigen?
    Blf-->>Gov: ja
    Gov->>Gov: Person unabhängig vom Antrag, noch nicht gezählt
    opt letzte nötige Genehmigung
        Gov->>Des: Umfang, Wirkung und Grenzen erneut prüfen
        alt Vorlage passt noch
            Gov->>Gov: Freigabe wirksam, höchstens im vorgelegten Umfang, Antrag geschlossen
        else geltende Version, Anforderung oder Wirkung geändert
            Gov-->>App: neue Vorlage, bisherige Genehmigungen verfallen
        else Berechtigung nicht mehr gültig
            Gov-->>App: Antrag geschlossen, mit Grund
        end
    end
```

Das Verfahren legt LH-FA-04.b fest. Bei einem anderen Gegenstand, etwa einer Regel oder Quelle, fragt `ARC-005`
statt `ARC-006` die Komponente, die ihn führt. Eine Rezertifizierung stößt `ARC-012` an; sie nimmt denselben Weg
und ändert nur die Frist (LH-FA-04.d).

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
        Blf-->>Link: Ressourcen, Aufträge, Konflikte
    end
    App-->>App: Status: Umsetzung steht aus
    Blf->>Link: Gilt die Freigabe noch?
    Link->>Des: Sollversion prüfen
    Des->>Gov: aktueller Stand der Freigabe
    Gov-->>Des: gültig
    Des-->>Link: freigegeben
    Link-->>Blf: freigegeben
    Blf->>Con: Schreiben
    Blf->>Con: Lesen zur Verifikation
    Con-->>Blf: Zielzustand
    Blf->>Blf: Auftrag verifiziert
    App->>Ops: Status abfragen
    Ops->>Link: Stand je Ressource
    Link->>Blf: Ressourcen und Aufträge lesen
    Blf-->>Link: Sollversion, Auftragszustand, Sperren
    Link-->>Ops: Stand je Ressource
    Ops-->>App: verifiziert, wenn alle Ressourcen verifiziert sind
```

Was bei einer gescheiterten Prüfung eines Bedarfs gilt, legt LH-FA-05.a fest. Ein Notfallentzug (LH-FA-04.a) nimmt
denselben Weg: `ARC-005` beendet die Freigabe, `ARC-006` bildet die Schutzmaßnahme. Die Löschvorgabe folgt
unmittelbar nach der Transaktion, wenn die ganze Ressource entfällt. Kann das Löschen Zugriff öffnen, bildet `ARC-006`
stattdessen einen Bedarf ohne erlaubende Inhalte, und es gibt keine Löschvorgabe.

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
    rect rgba(128, 128, 128, 0.15)
        Note over Gov,Blf: eine Transaktion
        Gov->>Gov: Freigabe beenden
        Gov->>Des: Freigabe beendet
        Des->>Link: Bedarf entfällt
        Link->>Blf: Entfall erfassen
    end
    opt Ressourcen ohne verbleibenden Bedarf
        Des->>Link: Löschvorgabe
        Link->>Blf: Löschvorgabe erteilen (eigene Transaktion)
    end
    Time->>Ops: offene Entzüge prüfen
    Ops->>Link: Stand der Aufträge
    Link->>Blf: Aufträge lesen
    Ops->>Ops: verbleibende Exposition zeigen, nicht ausgeführten Entzug melden, bei Bedarf eskalieren
```

Das Verfahren legt LH-FA-05.a fest. Den vollständigen Bedarfsbestand stellt `ARC-006` zusammen, `ARC-008` übergibt ihn,
und `ARC-012` stößt das an.

### Use-Case: LH-FA-01, LH-FA-05 — Geänderte Zuordnung

```mermaid
sequenceDiagram
    participant Src as Quelle (ARC-019)
    participant App as Anwendungsports (ARC-010)
    participant Obj as Zuordnungen (ARC-003)
    participant Nar as Verengungsprotokoll (ARC-022)
    participant Des as Sollzustand (ARC-006)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)

    Src->>App: Lieferung mit Nummer und Zeitpunkt
    App->>Obj: Lieferung im Kontext der Quelle
    Obj->>Obj: Quelle, Reihenfolge und Einträge prüfen
    loop je Objekt, Enden zuerst
        rect rgba(128, 128, 128, 0.15)
            Note over Obj,Blf: eine Transaktion
            Obj->>Obj: Zuordnung ändern, Eindeutigkeit feststellen
            Obj->>Nar: Verengung
            Obj->>Des: Zuordnung geändert
            Des->>Des: betroffene Freigaben neu auflösen und ableiten
            Des->>Link: Bedarfe entstehen oder entfallen
            Link->>Blf: Bedarfe erfassen
        end
    end
    Obj-->>App: angenommen, abgewiesene Einträge oder vollständige Lieferung nötig
    App-->>Src: Ergebnis
```

Das Verfahren legen LH-FA-01.a und LH-FA-01.b fest. Den Ablauf einer Zuordnung stößt `ARC-012` an; er nimmt ab der
Transaktion denselben Weg. Braucht der Entfall eine Löschvorgabe, folgt sie wie beim Entzug durch Ablauf.

### Use-Case: LH-FA-12 — Installation zusammensetzen

```mermaid
sequenceDiagram
    participant App as Anwendung
    participant Emb as Einbindung (ARC-011)
    participant Core as BLF-Kern (ARC-015)
    participant Time as Zeitgesteuerte Arbeit (ARC-012)
    App->>Emb: Adapter, eigene Ports und Einstellungen übergeben
    Emb-->>App: Bausteine und Umsetzungen für die BLF
    App->>Core: alles verbinden und initialisieren
    Core->>Emb: Welche Ports sind verlangt?
    Emb-->>Core: Namen
    Core->>Emb: Konfiguration prüfen
    Emb-->>Core: Ergebnis
    alt Port fehlt, Version passt nicht oder Einstellung ungültig
        Core-->>App: Initialisierung gescheitert, mit Code und Name
    else vollständig
        Core->>Time: Startsignal
        Core-->>App: betriebsbereit
    end
```

Das Verfahren legt LH-FA-12.a fest. Mit Open IAM in derselben Installation ist der Ablauf derselbe; die Anwendung
verbindet dann zusätzlich dessen Module.

### Use-Case: LH-FA-13 — Adapter einbinden und Bindung freigeben

```mermaid
sequenceDiagram
    participant App as Anwendung und ihre Komposition
    participant Comp as Einbindung (ARC-011)
    participant Bind as Eignung (ARC-007)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    participant Probe as Umgebungsabfrage (ARC-017)
    App->>Comp: Connector, Netzwerkprofil, Umgebungsabfrage, Zeitgrenzen
    Comp->>Comp: Profil prüfen
    Comp-->>App: Connector mit Zeitgrenzen und Quelle der Bindungskonfiguration, wenn das Profil passt
    Comp->>Bind: Umgebungsabfrage mit Zeitgrenzen
    App->>Blf: Connector mit Zeitgrenzen und Absicherung, Nachweise seiner Garantien, Zuordnung der Bereiche
    App->>Bind: Bindung mit Nachweisen vorlegen
    Bind->>Link: Vorlage
    Link->>Blf: Bindung vorlegen
    App->>Bind: Freigabe durch zweite Person
    Bind->>Link: Absicherung der Verbindung abfragen
    Link->>Blf: Bindung und Prüfobjekte lesen
    Blf-->>Link: Bindung und Prüfobjekte
    Link-->>Bind: Prüfwerte und Prüfobjekte
    break Zuordnung fehlt (SPEC-002)
        Bind->>Bind: Ziel nicht lesen, nichts festhalten
    end
    Bind->>Probe: Zielumgebung lesen
    Probe-->>Bind: Werte
    Bind->>Bind: Eignung und Schreibverantwortung prüfen
    Bind->>Bind: laufende Freigabe vermerken
    Bind->>Link: Freigabe
    Link->>Blf: erweiternde Aufträge zurückhalten (SPEC-037)
    Link->>Blf: Bindung freigeben
    Blf-->>Link: ACTIVE oder Abweisung
    Link-->>Bind: Ergebnis
    Bind->>Bind: Fassung übernehmen, Vermerk löschen
    Bind->>Link: Freigabe abgeschlossen
    Link->>Blf: Ursache beenden
    Bind->>Link: Absicherung der Verbindung abfragen
    Link->>Blf: Bindung und Prüfobjekte lesen
    Blf-->>Link: Bindung und Prüfobjekte
    Link-->>Bind: Prüfwerte und Prüfobjekte
    break Zuordnung fehlt (SPEC-002)
        Bind->>Bind: Ziel nicht lesen, nichts festhalten
    end
    Bind->>Probe: Zielumgebung erneut lesen
    Probe-->>Bind: Werte
    Bind->>Link: Umgebung bestätigt
    Link->>Blf: Bestätigung mit Zeitpunkt der Lesung
    opt andere Umsetzung oder Konfiguration
        Link->>Blf: Bestandslauf anstoßen
    end
```

Den Ablauf im Einzelnen legt LH-FA-13.a fest. Erweiterungen laufen erst nach der letzten Bestätigung. Bleibt die
Antwort auf die Freigabe aus, liest `ARC-008` in der BLF, welche Vorlage zuletzt freigegeben wurde, und `ARC-007` holt
die Übernahme nach oder verwirft den Vermerk. Eine neue Fassung einer Bindung nimmt denselben Weg, während die bisherige
weiter gilt. Die Zugangsdaten zum Schreiben ordnet der Betreiber in `ARC-016` zu; sie laufen nie durch Open NET.

**Wechsel eines Adapters** (LH-FA-13.b) läuft über dieselben Komponenten in dieser Reihenfolge:

1. Die BLF sperrt die Bindung beim Start mit der neuen Umsetzung.
2. `ARC-008` stellt offene Aufträge, Schreibsperren und unbekannte Ausgänge zusammen, `ARC-009` zeigt sie.
3. Eine berechtigte Person legt die Bindung über `ARC-007` und `ARC-008` erneut vor.
4. `ARC-007` prüft die Eignung der neuen Umsetzung, und eine andere Person gibt die Bindung frei.

Bei geänderten Ressourcenklassen legt die Person im dritten Schritt eine neue Bindung vor, die die bisherige ablöst.

### Use-Case: LH-FA-07, LH-FA-09 — Neubewertung der Zielumgebung

```mermaid
sequenceDiagram
    participant Time as Zeitgesteuerte Arbeit (ARC-012)
    participant Bind as Eignung (ARC-007)
    participant Probe as Umgebungsabfrage (ARC-017)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    participant Ops as Betriebssicht (ARC-009)
    Time->>Bind: Lesung fällig
    Bind->>Link: Absicherung der Verbindung abfragen
    Link->>Blf: Bindung und Prüfobjekte lesen
    Blf-->>Link: Bindung und Prüfobjekte
    Link-->>Bind: Prüfwerte und Prüfobjekte
    break Zuordnung fehlt (SPEC-002)
        Bind->>Bind: Ziel nicht lesen, nichts festhalten
    end
    Bind->>Probe: Zielumgebung lesen
    Probe-->>Bind: Werte oder nicht lesbar
    Bind->>Bind: mit freigegebener Umgebung vergleichen
    alt belegt
        Bind->>Bind: Zeitpunkt der Lesung festhalten
        Bind->>Link: Umgebung bestätigt
        Link->>Blf: Bestätigung mit Zeitpunkt der Lesung
    else nicht belegt
        Bind->>Bind: Umgebung als nicht belegt vermerken
        opt Abweichung oder abgelaufener Nachweis
            Bind->>Link: Umgebungssperre beginnt
            Link->>Blf: erweiternde Aufträge zurückhalten (SPEC-037)
        end
    end
    Ops->>Bind: Stand der Bindung
    Bind-->>Ops: Stand der Umgebung mit Zeitpunkt der Lesung
    Ops->>Ops: Isolationsaussage bilden
```

### Use-Case: LH-FA-09 — Abweichung erkennen und entscheiden

```mermaid
sequenceDiagram
    participant Time as Zeitgesteuerte Arbeit (ARC-012)
    participant Ops as Betriebssicht (ARC-009)
    participant Bind as Eignung (ARC-007)
    participant Des as Sollzustand (ARC-006)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    Time->>Bind: Bestandslauf fällig
    Bind->>Link: Lauf starten
    Link->>Blf: Lauf starten
    Blf->>Link: Abweichung vorlegen
    Link->>Des: Soll sie korrigiert werden?
    Des->>Des: einstufen, Befund und Antwort in der Transaktion der BLF festhalten
    Des-->>Link: nur melden
    Link-->>Blf: nur melden
    Bind->>Link: Ergebnis des Laufs lesen
    Link-->>Bind: Zustand und nicht geführte Objekte
    Ops->>Des: offene Befunde
    Des-->>Ops: Befund, Einstufung, betroffene Freigaben
    Ops->>Des: Entscheidung einer berechtigten Person
    Des->>Bind: Bestandslauf nötig
    Bind->>Link: Lauf starten
    Link->>Blf: Lauf starten
    Blf->>Link: Abweichung erneut vorlegen
    Link->>Des: Soll sie korrigiert werden?
    Des->>Des: Befund und Antwort in der Transaktion der BLF festhalten
    alt Entscheidung gilt für die Vorlage
        Des-->>Link: wiederherstellen oder verengen
        Link-->>Blf: Antwort
        Blf->>Blf: Auftrag anlegen und verifizieren
    else verfallen
        Des-->>Link: nur melden
        Link-->>Blf: nur melden
        Ops->>Des: offene Befunde
        Des-->>Ops: Befund mit neuem Stand
    end
```

`ARC-007` stellt nur fest, ob die Umgebung belegt ist. Das Aufhalten und Fortsetzen von Aufträgen liegt in `ARC-016`
(LH-FA-13.a, Schritte 7 und 8). Bleibt die Bestätigung aus, etwa weil das Ziel nicht lesbar ist, hält die BLF
Erweiterungen nach Ablauf der Frist von selbst zurück. Das Ende der Sperre geht denselben Weg.

### Use-Case: LH-FA-10 — Gescheiterter Entzug bis zur Entscheidung

```mermaid
sequenceDiagram
    participant Person as Berechtigte Person (ARC-010)
    participant Time as Zeitgesteuerte Arbeit (ARC-012)
    participant Ops as Betriebssicht (ARC-009)
    participant Des as Sollzustand (ARC-006)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    participant Way as Eskalationsweg (ARC-020)
    Time->>Ops: Expositionen und Anlässe prüfen
    Ops->>Des: offene Entzüge
    Des-->>Ops: Ressource, Beginn
    Ops->>Link: Aufträge dazu
    Link->>Blf: Aufträge lesen
    Blf-->>Link: in Quarantäne, Ursache
    Link-->>Ops: in Quarantäne, Ursache
    Ops->>Ops: Exposition und Meldung festhalten
    Ops->>Way: Meldung zustellen
    Way-->>Ops: gescheitert
    Note over Ops,Way: Exposition bleibt offen, Meldung steht aus
    Time->>Ops: Zustellung wiederholen
    Ops->>Way: dieselbe Meldung zustellen
    Way-->>Ops: angenommen
    Person->>Ops: Auftrag fortsetzen
    alt Person ist berechtigt und die Entscheidung zulässig
        Ops->>Link: Entscheidung weitergeben
        Link->>Blf: fortsetzen, im Sicherheitskontext der Person
        Blf->>Blf: lesen, entziehen, verifizieren
        Time->>Ops: Expositionen und Anlässe prüfen
        Ops->>Ops: Ende aus der Lesung belegen, Exposition schließen
        Ops->>Way: Ende zustellen
    else nicht berechtigt oder nicht zulässig
        Ops-->>Person: abgewiesen und auditiert
    end
```

Die Zustellung läuft außerhalb jeder Transaktion. Meldung und Exposition stehen vorher in der Datenhaltung, damit beide
einen Neustart überstehen.

### Use-Case: LH-FA-11 — Wiederanlauf nach einem Restore

```mermaid
sequenceDiagram
    participant App as Anwendung (ARC-010)
    participant Comp as Einbindung (ARC-011)
    participant Time as Zeitgesteuerte Arbeit (ARC-012)
    participant Nar as Verengungsprotokoll (ARC-022)
    participant Kern as BLF-Kern mit Ablage (ARC-015, ARC-021)
    participant Fach as Fachbestand (ARC-003 bis ARC-005)
    participant Des as Sollzustand (ARC-006)
    participant Link as Anbindung (ARC-008)
    participant Blf as BLF-Provisionierung (ARC-016)
    Blf->>Link: Initialisierung: Gibt es eine Ursache zum Zurückhalten?
    Link-->>Blf: ja, für jede Bindung (SPEC-037)
    Note over Comp,Blf: Startsignal, erweiternde Aufträge ruhen
    Comp->>Nar: Vergleich beginnen, gegebenenfalls mit Restore-Angabe
    Nar->>Kern: Einträge lesen
    Kern-->>Nar: Einträge oder nicht lesbar
    Nar->>Nar: vergleichen, Mandant geprüft oder ungeprüft
    alt Mandant geprüft
        Nar->>Link: Mandant geprüft
        Link->>Blf: Ursache des Starts beenden (SPEC-037)
    else Mandant ungeprüft
        Nar->>Link: Mandant ungeprüft
        Link->>Blf: eigene Ursache für alle Bindungen setzen, danach die des Starts beenden
    end
    Note over App,Blf: weiter nur bei ungeprüftem Mandanten
    Time->>Nar: Welche vorzeitigen Enden sind belegt?
    Nar-->>Time: Freigaben
    Time->>Fach: Freigaben beenden (technische Identität)
    Fach->>Des: Freigaben beendet
    Des->>Link: Entfall, danach Löschvorgabe
    Link->>Blf: Entfall erfassen, danach Löschvorgabe erteilen
    App->>Fach: betroffene Objekte neu entscheiden
    Fach->>Nar: Eintrag ist entschieden
    App->>Nar: Bestand bestätigen
    Nar->>Kern: unbekannte Einträge übernehmen, fehlende erneut übergeben, Mandant geprüft
    Nar->>Link: Mandant geprüft
    Link->>Blf: Ursache des Restores beenden
    opt der Restore war angegeben
        App->>Link: Restore-Sperre freigeben
        Link->>Blf: Freigabe im Sicherheitskontext der Person
        Blf->>Link: Darf die Restore-Sperre freigegeben werden?
        Link->>Nar: Ist der Mandant geprüft?
        Nar-->>Link: ja
        Link-->>Blf: erlaubt
    end
```

Das Verfahren legt LH-FA-11.a fest. Die Ursache des Starts endet erst, wenn auch die Umgebung und danach die
Bindung gelesen sind (`SPEC-037`). Den Bestand und die Einträge, über die zu entscheiden ist, zeigt `ARC-009`.

## 5. Fehlermodelle und Resilienz

Jede Abweisung und jeder Zustandswechsel der Tabelle wird auditiert, ohne Zugangsdaten und ohne ungeschützte
Netzwerkmetadaten (LH-FA-10, LH-QA-02, LH-QA-09). Die Codes stehen in Abschnitt 4 der Spezifikation. Die Spalte
„Logging“ nennt den Inhalt des Audits; ins Log kommt davon nur, was `SPEC-140` zulässt, also keine Person. Bricht die
Initialisierung vor dem Zugriff auf die Datenhaltung ab, entsteht kein Audit; den Grund meldet dann allein die
Initialisierung.

| Fehlerquelle | Behandlung-Schicht | Logging |
| --- | --- | --- |
| Netzwerkprofil fehlt oder passt nicht | `ARC-011` gibt den Connector nicht für die BLF heraus; eine `ACTIVE` Bindung des Zieltyps schreibt nicht, `ARC-009` zeigt offene Entzüge und eskaliert | Code, `targetKind`, Adapterversion |
| Zeitgrenzen eines Adapters sind ungültig oder zusammen nicht kleiner als die Lease | `ARC-016` beendet die Initialisierung; die ganze Installation wird nicht betriebsbereit (LH-FA-13.a, Schritt 1) | Code der BLF, Name des Werts |
| Angaben zur Absicherung einer Verbindung sind unzulässig | `ARC-016` beendet die Initialisierung; die ganze Installation wird nicht betriebsbereit (LH-FA-13.a, Schritt 1) | Code der BLF, Bindung |
| Verbindung zum Ziel ist nicht gesichert | `ARC-016` lässt Aufträge warten, auch einen Entzug; `ARC-009` zeigt die Exposition und eskaliert sofort (LH-FA-05.a) | Code, Bindung, Ressource |
| Connector kann sein Leserecht im Ziel nicht belegen | `ARC-016` wertet die Regel als nicht lesbar und ändert sie nicht, auch nicht für einen Entzug; `ARC-009` zeigt die Exposition und eskaliert (LH-FA-13.a, Schritt 1) | Code und Grund der BLF, Bindung, Ressource |
| Nachweis der Absicherung eines Adapters fehlt | `ARC-016` verweigert die Freigabe; bei einer freigegebenen Bindung ruft sie den Connector nicht auf, auch nicht für einen Entzug, und `ARC-009` zeigt die Exposition und eskaliert (`SPEC-047`) | Code der BLF, Bindung |
| Verlangter Port fehlt in der Komposition | `ARC-011` nennt der BLF die verlangten Ports, `ARC-015` beendet die Initialisierung; die ganze Installation wird nicht betriebsbereit, auch eine weitere Fachdomäne darin (LH-FA-12.a) | Name des Ports |
| Version der BLF passt nicht, oder eine Einstellung von Open NET fehlt oder ist ungültig | `ARC-011` meldet es, `ARC-015` beendet die Initialisierung (LH-FA-12.a) | Code der BLF, Artefakt oder Name der Einstellung |
| Nachweis der Schreibverantwortung fehlt oder gilt nicht | `ARC-007` verweigert die Freigabe. Entfällt er später, hält `ARC-016` Erweiterungen zurück, und `ARC-006` zeichnet nur noch Entzüge und Verengungen auf (`SPEC-047`) | Code, Bindung |
| Verwaltungsbereiche überschneiden sich | `ARC-016` verweigert die Freigabe, `ARC-009` zeigt die Bindung | Code der BLF, Bindung |
| Zuordnung der Zugangsdaten fehlt oder passt nicht | `ARC-016` lässt die Aufträge warten, `ARC-009` zeigt die Bindung | Code der BLF, Bindung |
| Regel betrifft einen Teil außerhalb des Verwaltungsbereichs | `ARC-016` schreibt nicht, auch keinen Entzug, `ARC-009` zeigt die Exposition und eskaliert | Code der BLF, Bindung, Ressource |
| Freigabe einer Bindung bricht zwischen BLF und Bindungsnachweis ab | `ARC-007` vermerkt die Freigabe vorher, klärt sie am zuletzt freigegebenen Stand der BLF und holt die Übernahme nach oder zeigt sie als nicht abgeschlossen; bis dahin ruhen Erweiterungen (`SPEC-037`) | Bindung, Fassung |
| Adapterversion hat gewechselt | `ARC-016` sperrt die Bindung, `ARC-009` zeigt blockierte Entzüge | Code der BLF, Bindung, Adapterversion |
| Neuer Adapter schließt nicht mehr aus, dass ein leeres Feld Zugriff öffnet | `ARC-016` lässt die Bindung gesperrt und weist ihre erneute Vorlage ab, `ARC-007` vergleicht beim Start, `ARC-009` eskaliert die betroffenen Regeln (LH-FA-13.b) | Bindung, Klasse, Feld, Adapterversion |
| Operation nicht nachgewiesen, mit der ein Zugriff entsteht oder endet | `ARC-007` zeigt sie vor der Freigabe, `ARC-006` zeichnet keinen erweiternden Bedarf auf, `ARC-016` hält schon aufgezeichnete zurück (`SPEC-037`), `ARC-009` eskaliert einen Entzug, der deshalb nicht läuft, und bestehenden Zugriff, dessen Entzug nicht gesichert ist | Code, Bindung, Klasse |
| Fähigkeit nicht deklariert oder nicht nachgewiesen | `ARC-007` verweigert die Freigabe, `ARC-006` zeichnet den Bedarf nicht auf | Code, Bindung, Fähigkeit |
| Ziel kann einen Parameter nicht darstellen | `ARC-006` zeichnet den Bedarf nicht auf und ersetzt ihn nicht durch einen weiteren | Code, Bindung, Parameterform |
| Zielabbildung ergibt keine genaue Regel | `ARC-006` leitet den Teil nicht ab, `ARC-009` zeigt ihn als nicht umgesetzt (LH-FA-07.a) | Code, Freigabe, Bindung |
| Zuordnung mehrdeutig oder abgelaufen | `ARC-003` lässt sie keine Freigabe begründen, `ARC-006` leitet den Entzug ab, `ARC-009` zeigt die Exposition bis zum verifizierten Entzug (LH-FA-01.b) | Objekt, Herkunft, Gültigkeit |
| Lieferung einer Quelle ist nicht zugelassen, veraltet oder lückenhaft | `ARC-003` weist sie ab oder führt nur ihre Enden aus und verlangt eine vollständige Lieferung, `ARC-009` eskaliert (LH-FA-01.a) | Code, Quelle, Nummer der Lieferung |
| Quelle liefert nicht mehr | `ARC-012` stößt die Prüfung an, `ARC-009` warnt vor dem Ablauf, danach gilt die Zeile zur abgelaufenen Zuordnung | Quelle, letzte Bestätigung, Zahl der Freigaben |
| Berechtigung ist ungültig oder überschreitet die Grenzen | `ARC-005` prüft die Form mit `ARC-002`, `ARC-006` Objekte, Umfang und Grenzen; `ARC-005` speichert sie dann nicht; verengt `ARC-004` die Grenzen, lässt `ARC-006` die Bedarfe entfallen (LH-FA-02.a) | Code, Feld |
| Antragsteller oder nicht berechtigte Person entscheidet über einen Antrag | `ARC-005` weist die Entscheidung ab, der Antrag bleibt offen (LH-FA-04.b) | Code, Antrag, Person |
| Geltende Version, Anforderung oder Wirkung ändert sich zwischen Vorlage und letzter Genehmigung | `ARC-005` macht nichts wirksam und legt neu vor (LH-FA-04.b) | Code, Antrag |
| Rezertifizierung bleibt aus | `ARC-012` stößt die Prüfung an, `ARC-005` beendet die Freigabe, `ARC-006` lässt die Bedarfe entfallen, `ARC-009` zeigt die Exposition bis zum verifizierten Entzug (LH-FA-04.d) | Freigabe, Frist |
| Widersprüchliche Regeln | `ARC-004` weist die Fassung ab, die den Widerspruch brächte; die geltende bleibt, und `ARC-006` leitet weiter nach ihr ab. Eine autorisierte Schutzmaßnahme bleibt möglich (LH-FA-03.b) | Regelversionen, betroffene Berechtigungen |
| Verwaltete Regel wurde im Ziel verändert | `ARC-006` hält den Befund fest und antwortet der BLF, `ARC-009` zeigt ihn, eskaliert und nimmt die Entscheidung entgegen (LH-FA-09.b) | Ressource, Einstufung, Zahl der Unterschiede, Antwort |
| Bestandslauf ist unvollständig, beginnt nicht oder der letzte vollständige ist zu alt | `ARC-007` führt den Bestand als veraltet, `ARC-009` zeigt Alter und Umfang und eskaliert (LH-FA-09.a) | Bindung, Code, Beginn des letzten vollständigen Laufs |
| Ressource stimmt nach einem Lauf nicht mit dem Sollzustand überein, und nichts erklärt es | `ARC-006` stellt es fest, `ARC-009` zeigt die Exposition und eskaliert (LH-FA-09.b) | Bindung, Ressource |
| Fremdes Objekt mit unbekannter Wirkung im Verwaltungsbereich | `ARC-007` führt es ohne Beurteilung, `ARC-009` weist die Isolation als nicht nachgewiesen aus (LH-FA-09.c) | Bindung, Zahl der Objekte |
| Fremdes Objekt öffnet den Verwaltungsbereich | `ARC-007` hält die Beurteilung fest und verlangt eine Bestätigung der Bindung, `ARC-016` hält Erweiterungen bis dahin zurück (`SPEC-037`), `ARC-009` eskaliert (LH-FA-09.c) | Bindung, beurteilende Person |
| Zielumgebung weicht ab, ist nicht lesbar oder die Lesung ist zu alt | `ARC-007` stellt die Umgebungssperre fest, `ARC-016` hält erweiternde Aufträge auf (`SPEC-037`) | Code, Bindung, Zeitpunkt der Lesung |
| Timeout, Teilwirkung oder unbekannter Ausgang | `ARC-016` sperrt und gleicht ab, `ARC-009` weist keinen Gesamterfolg aus | Auftrag, Ressource, Ergebnisart |
| Änderung ist nicht sicher ausführbar | `ARC-006` zeichnet nur die Entzüge auf und prüft den Rest beim Nachholen erneut, `ARC-009` zeigt ihn als nicht umgesetzt (LH-FA-06.b) | Code, Freigaben, Ressourcen |
| Entzug hat noch nicht gewirkt oder sein Ausgang ist ungeklärt | `ARC-016` setzt ihn fort, `ARC-009` meldet ihn bei der nächsten Lesung und eskaliert nach Ablauf der Frist (LH-FA-05.a) | Exposition, Zustand, Code und Grund des Adapters |
| Entzug wirkt, ist im Ziel aber nicht dauerhaft gespeichert | `ARC-016` wartet und sendet ihn erneut, wenn der Zugriff nach einem Neustart des Ziels wieder besteht, `ARC-009` hält die Exposition offen, nennt den Grund und eskaliert nach Ablauf der Frist (LH-FA-05.a) | Exposition, Beginn des Wartens |
| Bestätigte Regel fehlt im Ziel, und ihr Fehlen kann Zugriff öffnen | `ARC-009` zeigt die Exposition, eskaliert und verlangt eine Entscheidung, `ARC-016` legt die Regel danach wieder an, wenn die Bedingungen nach `SPEC-047`, „Isolation“ gelten, zu denen auch die Schreibverantwortung gehört, und keine Schutzmaßnahme sie aufhält; sonst bietet `ARC-009` den Entzug der ganzen Ressource an, wenn er wirken kann, oder eskaliert sofort (LH-FA-05.a) | Ressource, entscheidende Person |
| Fehlen eines Objekts ist nicht sicher feststellbar | `ARC-016` lässt den Entzug offen, `ARC-009` zeigt ihn und nimmt die Bestätigung zweier Personen entgegen, `ARC-008` gibt sie weiter (LH-FA-05.a) | Ressource, beide Personen |
| Entzug scheitert dauerhaft | `ARC-009` hält die Exposition offen, eskaliert und verlangt eine Entscheidung, `ARC-008` gibt sie an die BLF weiter | Exposition, Ursache, Zustellversuche |
| Betriebsgrenze überschritten | `ARC-009` macht die Überschreitung sichtbar und eskaliert | Grenze, Messwert |
| Zustellung der Eskalation scheitert | `ARC-009` zeigt die Meldung als nicht zugestellt, `ARC-012` stößt sie erneut an, bis der Weg sie annimmt; ein Aufruf ohne Antwort gilt nach Ablauf der Frist als gescheitert und hält andere Empfänger nicht auf; die Exposition bleibt offen (LH-FA-10.b) | Meldung, Zustellversuche, Code des Wegs |
| Unberechtigte oder nicht zulässige Entscheidung über einen Auftrag | `ARC-009` weist sie ab, der Auftrag bleibt unverändert; die BLF prüft die Berechtigung über `ARC-008` erneut (LH-FA-10.c) | Code, Auftrag, Person |
| BLF führt eine Ressource nicht mehr, deren Entzug nicht belegt ist | `ARC-009` hält die Exposition offen, bis zwei Personen die Prüfung des Ziels belegen (LH-FA-10.a) | Ressource, beide Personen |
| Auditnachweis fehlt oder passt nicht zu seinem Ereignis | `ARC-023` stellt es beim Prüfen fest, `ARC-009` zeigt es und eskaliert (LH-FA-10.d) | Code, Kennung des Ereignisses |
| Audit lässt sich nicht schreiben | Der ganze Vorgang scheitert; `ARC-012` wiederholt fällige Verengungen (LH-FA-10.d) | Code der BLF |
| Neustart | `ARC-016` setzt Aufträge fort, `ARC-007` liest jede Zielumgebung neu, `ARC-012` stößt Abgleich und Nachholen nicht umgesetzter Freigaben und Anordnungen an | Beginn und Ergebnis der Lesung |
| Restore, angegeben oder am Protokoll erkannt | `ARC-022` führt den Mandanten als ungeprüft, `ARC-016` hält seine erweiternden Aufträge bis zur Bestätigung zurück | Restore, Zahl der unbekannten Einträge, bestätigende Person |
| Verengungsprotokoll nach dem Start nicht lesbar, abgeschaltet oder unvollständig | `ARC-022` führt den Mandanten als ungeprüft, `ARC-009` meldet es; Entzüge laufen | Ursache, Mandant |
| Ablage der BLF beim Start nicht erreichbar, oder eine Tabelle fehlt | `ARC-015` bricht die Initialisierung ab; kein Auftrag läuft, auch kein Entzug | Code der BLF, Tabelle |
| Übertragung in das Protokoll scheitert | `ARC-015` wiederholt sie, `ARC-009` zeigt den Rückstand | Zahl und Alter der ausstehenden Einträge |
| Löschvorgabe scheitert | Der Entfall bleibt wirksam, `ARC-012` wiederholt die Löschvorgabe, `ARC-009` zeigt die Exposition | Code der BLF, Ressource |
| Eingetragene Sperre oder Stilllegung einer Bindung ist nicht vollzogen | `ARC-012` stößt das Nachholen an, `ARC-007` veranlasst es über `ARC-008`, `ARC-009` eskaliert bei Misserfolg; `ARC-008` hält Erweiterungen der Bindung bis dahin zurück | Bindung, Eintrag |
| Eigene Ressource ohne Freigabe | `ARC-006` verlangt die Löschvorgabe oder, wenn das Löschen Zugriff öffnen kann, einen Bedarf ohne erlaubende Inhalte, `ARC-009` zeigt die Exposition und eskaliert; ein nach der Sicherung angelegtes Objekt nennt ein Bestandslauf, und eine Person entscheidet darüber (LH-FA-05.a) | Bindung, Ressource oder Anzahl |
| Kennung eines Objekts wurde im Ziel geändert oder geleert | `ARC-016` schreibt nicht, `ARC-009` zeigt die Exposition, eskaliert und nimmt den Abruf des erwarteten Werts oder die Bestätigung des Entzugs entgegen, `ARC-008` gibt sie weiter (LH-FA-05.a) | Bindung, Ressource, Person; nie der Wert |
| Bindung mit nicht mehr ausführbaren Entzügen | `ARC-007` legt sie nach der Bestätigung zweier Personen über `ARC-008` mit Rest still, `ARC-009` zeigt den verbliebenen Zugriff weiter als offen (LH-FA-13.a) | Bindung, Rest, beide Personen |
| Objekt im Ziel wurde ersetzt oder umbenannt | `ARC-016` schreibt nicht, `ARC-009` zeigt die Ressource und eskaliert (LH-FA-08.a) | Bindung, Ressource |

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
| `ARC-010` | Anwendung und die Personen, für die sie handelt | `ARC-003` bis `ARC-009`, `ARC-022`, `ARC-023` | Anträge, Entscheidungen und Abfragen mit Mandant und Sicherheitskontext; Kundenregeln als Daten, nie als Code |
| `ARC-011` | Anwendung und Betreiber, die die Komposition bilden | `ARC-007` | Auswahl der Adapter, ihre Zeitgrenzen, Betriebsstelle je Mandant und der Installation (LH-FA-10.b), Kennung der Installation, Betriebsgrenzen und Angabe über entfernte Einträge des Verengungsprotokolls (LH-FA-11.a) |
| `ARC-016` | Betreiber | BLF-Provisionierung | Nachweise zu den Garantien des Connectors, Abgrenzung der Verwaltungsbereiche, Zuordnung der Zugangsdaten je Bindung; alles prüft die BLF |
| `ARC-017` | Adapterprojekt | `ARC-007`, `ARC-011` | Netzwerkprofil als Selbstauskunft, gelesene Zielumgebung |
| `ARC-018` | Zielsystem | `ARC-017` | Zielzustand, Fremdbestand und Umgebungswerte nach innen; Vorgaben nach außen |
| `ARC-019` | Quelle von Zuordnungen | `ARC-003` | Adressen, Selektoren, Zugehörigkeiten, Durchsetzungsorte und neue Objekte mit Herkunft und Gültigkeit, nur im bestätigten Verwaltungsbereich der Quelle |
| `ARC-020` | Betriebsstelle | `ARC-009` | Eskalationen mit minimierten Netzwerkmetadaten nach außen |
| `ARC-021` | Ablage der BLF außerhalb des Restore-Bereichs | `ARC-015`, `ARC-022` | Einträge nach `SPEC-033` mit Mandant, Objektkennung, Art und Zeitpunkt; sie entscheiden, ob Erweiterungen eines Mandanten ruhen |

- **Adaptercode ist keine Isolationsgrenze.** Er läuft im selben Prozess und ist vom Betreiber zugelassen (LH-FA-13,
  LH-QA-02). Die Grenze an `ARC-017` betrifft seine Aussagen: Selbstauskunft genügt für keine Freigabe.
- **Nachweise des Betreibers** zu Eignung und Schreibverantwortung kreuzen an `ARC-010`. Open NET prüft, ob sie zu
  Bindung, Version, Umgebung und Konfiguration passen, nicht ihre inhaltliche Richtigkeit.
- **Zugangsdaten** führt Open NET nur als Verweis. Die Umgebungsabfrage nutzt eine eigene Identität, die im Ziel nur
  lesen darf. Die Zugangsdaten zum Schreiben kennt Open NET nicht (`SPEC-002`, `SPEC-004`).
- **Mandanten** trennt der BLF-Kern bei jedem Zugriff (`ARC-015`).
- **Telemetrie** verlässt die Anwendung über `ARC-015` zu einem Empfänger, den der Betreiber wählt. Sie trägt weder
  Zugangsdaten noch Netzwerkmetadaten oder Angaben zu Personen (`SPEC-140`, LH-QA-06, LH-QA-09).
