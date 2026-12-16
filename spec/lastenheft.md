# Lastenheft — Open NET

**Version:** 0.1.0  
**Status:** Draft  
**Autor:** IDA (Entwurf zur Abstimmung), **Datum:** 2026-12-12.

## 1. Zweck und Geltungsbereich

Open NET ist ein quelloffenes, einbettbares Framework für Network Access Governance im Rahmen von IDA — Identity Driven
Architecture. Es verwaltet fachlich autorisierte Kommunikationsbeziehungen und leitet daraus deklarative Vorgaben für
externe Netzwerk-Zielsysteme ab. Im Mittelpunkt stehen Workloads, Dienste, Endpunkte und deren erlaubte Kommunikation,
nicht die Administration einzelner Geräte.

Open NET setzt auf dem Business Logic Framework (BLF) einschließlich einer fachdomänenunabhängigen Provisionierung auf.
Diese Fähigkeit ist eine externe Voraussetzung, keine bereits nachgewiesene Verfügbarkeit. Open NET bleibt unabhängig
von Open IAM; eine gemeinsame Komposition ist möglich. Die tatsächliche Durchsetzung liegt in den Zielsystemen. Aussagen
über erlaubte Kommunikation beziehen sich auf den nachweislich verwalteten Umfang, nicht auf unbekannte externe Regeln
oder die gesamte Netzwerkerreichbarkeit.

Konkrete Zielprodukte und unterstützte Versionen sind Gegenstand der jeweiligen Adapterprojekte, nicht Voraussetzung 
der Annahme oder Veröffentlichung von Open NET.

## 2. Stakeholder

| Stakeholder                            | Rolle                      | Erwartung                                             |
| -------------------------------------- | -------------------------- | ----------------------------------------------------- |
| Anwendungs- und Serviceverantwortliche | Bedarfsträger              | Nachvollziehbare Kommunikationsfreigaben              |
| Netzwerkbetrieb                        | Zielsystembetreiber        | Kontrollierte Änderungen und Schutz des Fremdbestands |
| Informationssicherheit                 | Richtlinienverantwortliche | Least Privilege, Entzug, Funktionstrennung            |
| Auditoren                              | Prüfer                     | Nachvollziehbare Entscheidungen und Zielzustände      |
| Integratoren                           | Einbettende Entwickler     | Stabile Ports, unabhängige Bibliotheken               |
| Plattformbetrieb                       | Betreiber                  | Sichere Wiederaufnahme und beobachtbarer Betrieb      |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `<PREFIX>-FA-<NN>` — mit Bereichssegment
`<PREFIX>-FA-<BEREICH>-<NNN>`, wenn dein Repo den Zählraum je Sub-Area führt
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe). Das Präfix ist im ganzen
Repo dasselbe und taucht in Make-Target-Kommentaren, ADRs und Commits wieder auf
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer). Jede
Anforderung trägt drei Pfade — Happy · Boundary · Negative — plus Out-of-Scope
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium). Eine
Anforderung, deren Bedarf ersatzlos entfällt, wird **nicht gelöscht**, sondern
trägt den Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Spec-Stratifizierung).
-->


### LH-FA-01 — Netzwerkobjekte und Verwaltungsbereiche

**Beschreibung:** Endpunkte, Workloads, Dienste, Zonen und Zielbindungen sind typisierte, mandantengebundene Objekte mit
stabilen Kennungen. Adressen und Selektoren sind versionierte Zuordnungen; unbekannte oder mehrdeutige Zuordnungen
begründen keine Freigabe.

Endpunktzuordnungen besitzen Herkunft, Gültigkeit und einen bestätigten Verwaltungsbereich. Änderungen, Wiederverwendung
von IP-Adressen, DNS-Auflösung und Selektorerweiterungen dürfen keine ungeprüfte Ausweitung bewirken. Bei Verlust der
eindeutigen Zuordnung wird der bisherige Bedarf neu bewertet; ein sicher ausführbarer Entzug wird veranlasst,
andernfalls wird die verbleibende Exposition gemeldet.

Die Gültigkeit einer Zuordnung wird auch bei ausbleibender Aktualisierung oder Verlust ihrer vertrauenswürdigen Quelle
neu bewertet. Abgelaufene Zuordnungen dürfen keine neuen Freigaben begründen; verbleibende Wirkung wird nach LH-FA-10
behandelt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein Dienst und eine Zone. Wenn: der Dienst der Zone und einem Ziel zugeordnet wird. Dann: ist
  die Zuordnung lesbar und eindeutig.
- **Boundary:** Gegeben: Eine bestehende Zuordnung. Wenn: sich eine Adresse ändert. Dann: werden betroffene Beziehungen
  neu bewertet.
- **Negative:** Gegeben: Ein mehrdeutiger Selektor. Wenn: eine Freigabe abgeleitet wird. Dann: entsteht keine neue
  Freigabe.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Eine IP-Adresse wird einem anderen Workload zugeteilt. Wenn: die
  Änderung bekannt wird. Dann: wird die alte Freigabe nicht auf den neuen Workload übertragen; ein erforderlicher Entzug
  wird veranlasst.

- **Boundary (Nachreview):** Gegeben: Eine Zuordnung verliert ihre Gültigkeit, ohne dass eine neue Adresse gemeldet
  wird. Wenn: der betreffende Zustand verarbeitet wird. Dann: die alte Zuordnung begründet keine neue Freigabe;
  erforderlicher Entzug wird angestoßen.

**Out-of-Scope:** Automatische Erkennung der gesamten physischen Topologie.

### LH-FA-02 — Kommunikationsberechtigungen

**Beschreibung:** Eine Berechtigung beschreibt gerichtete Kommunikation von einer Quelle zu einem Ziel mit Protokoll,
Ports beziehungsweise fachlich definiertem Dienst, Umgebung und Gültigkeit. Rückverkehr und Gegenrichtung sind nicht
gleichzusetzen. Ohne gültige Freigabe entsteht keine erlaubende Vorgabe.

Kommunikationsparameter unterscheiden Adressfamilie, Transportprotokoll, Quell- und Zielbereich, Zielports
beziehungsweise protokollspezifische Parameter und Richtung. Wildcards, Portbereiche, CIDRs und dynamische Zielauflösung
sind nur ausdrücklich und innerhalb freigegebener Grenzen zulässig. Nicht unterstützte Parameter werden nicht durch
weiter gefasste Regeln ersetzt. Zustandsbehafteter Rückverkehr ist nur entsprechend der nachgewiesenen Zielsemantik
zulässig.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: A darf B über TCP 443 erreichen. Wenn: der Sollzustand abgeleitet wird. Dann: werden nur die
  genehmigte Richtung und der Dienst berücksichtigt.
- **Boundary:** Gegeben: Eine befristete Freigabe. Wenn: ihre Gültigkeit endet. Dann: entfällt ihr Bedarf.
- **Negative:** Gegeben: Ein ungültiger Port oder ein ungültiges Ziel. Wenn: die Vorgabe geprüft wird. Dann: wird sie
  abgewiesen.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Eine IPv6-Freigabe oder ein Portbereich ist nicht darstellbar. Wenn:
  die Vorgabe geprüft wird. Dann: wird keine breitere IPv4- oder Any-Port-Regel erzeugt.

**Out-of-Scope:** Paketfilterung durch Open NET selbst.

### LH-FA-03 — Deklarative Regeln und Konflikte

**Beschreibung:** Kundenspezifische Regeln, Abbildungen und Prioritäten sind deklarativ, typisiert, versioniert und vor
Nutzung validiert. Konflikte ohne eindeutige fachliche Entscheidung sperren betroffene Änderungen; ausdrücklich
autorisierte, sicher ausführbare Schutzmaßnahmen bleiben möglich.

Änderungen an Regeln, Prioritäten und Zielabbildungen werden vor Wirksamwerden auf betroffene Freigaben und
Erweiterungen des Zugriffs geprüft. Eine Erweiterung benötigt die dafür vorgeschriebene Autorisierung; alte Freigaben
gelten nicht pauschal für neue Abbildungen. Die fachliche Konfliktentscheidung berücksichtigt überlappende Selektoren,
Bereiche und die additive oder prioritätsabhängige Wirkung der Zielregeln.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine gültige Regel. Wenn: sie freigegeben wird. Dann: bestimmt sie den Sollzustand
  nachvollziehbar.
- **Boundary:** Gegeben: Zwei widersprüchliche Regeln. Wenn: keine eindeutige Auflösung vorliegt. Dann: bleiben nur
  eindeutig autorisierte, sicher ausführbare Schutzmaßnahmen möglich.
- **Negative:** Gegeben: Eine Regel mit ausführbarem Kundencode. Wenn: sie validiert wird. Dann: wird sie abgewiesen.
- **Negative (zusätzlicher Nachweis):** Gegeben: Eine genehmigte Abbildung wird auf einen größeren Zielbereich geändert.
  Wenn: die Änderung ohne erforderliche Freigabe aktiviert werden soll. Dann: wird sie abgewiesen.

**Out-of-Scope:** Beliebige Skripte und implizite Konfliktauflösung durch Connectoren.

### LH-FA-04 — Governance und Lebenszyklus

**Beschreibung:** Kommunikationsberechtigungen können beantragt, genehmigt, befristet, widerrufen und rezertifiziert
werden. Genehmigungspflichten und Funktionstrennung sind konfigurierbar; niemand genehmigt eine eigene
genehmigungspflichtige Anfrage. Entzug und Ablauf lösen Neubewertung aus.

Freigaben besitzen verantwortliche Stellen, Geltungsbereich und nachvollziehbare Entscheidung. Ablehnung, Widerruf,
Ablauf und ausbleibende Rezertifizierung nach der festgelegten Frist beenden den betroffenen Bedarf; eine Verlängerung
erfordert eine gültige Entscheidung. Änderungen mit Zugriffserweiterung werden erneut gemäß Genehmigungspolitik
bewertet. Notfallentzüge sind ausdrücklich autorisiert und auditiert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine genehmigungspflichtige Anfrage. Wenn: eine unabhängige berechtigte Person genehmigt.
  Dann: wird die Freigabe wirksam und auditiert.
- **Boundary:** Gegeben: Eine befristete Freigabe. Wenn: sie abläuft. Dann: wird ihr Bedarf entzogen.
- **Negative:** Gegeben: Ein Antragsteller. Wenn: er seine eigene genehmigungspflichtige Anfrage genehmigt. Dann:
  scheitert die Genehmigung.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Eine Rezertifizierungsfrist endet ohne Bestätigung. Wenn: die Frist
  verarbeitet wird. Dann: endet der Bedarf und der Entzug wird angestoßen.

**Out-of-Scope:** Identitätsverwaltung und Authentisierung als eigener Dienst.

### LH-FA-05 — Sollzustand und gemeinsam genutzte Ressourcen

**Beschreibung:** Genehmigte Bedarfe werden je verwalteter Zielressource zu einer eindeutigen versionierten Vorgabe
zusammengeführt. Ein Bedarf kann mehrere Ressourcen betreffen; gemeinsam benötigte Regeln bleiben bei Wegfall eines
einzelnen Bedarfs erhalten. Nicht auflösbare Zuordnungen werden gemeldet.

Die Aggregation berücksichtigt auch teilweise überlappende Adress- und Portbereiche. Nach Entzug des letzten Bedarfs
wird die nicht mehr autorisierte verwaltete Wirkung entfernt, ohne verbleibende Bedarfe zu erweitern. Kann eine
Zielregel nicht sicher aufgeteilt oder ersetzt werden, wird der Konflikt gemeldet und keine unautorisierte Erweiterung
begonnen.

Der fachliche Gesamtstatus einer Kommunikationsberechtigung unterscheidet Freigabe, ausstehende Umsetzung, vollständig
verifizierte Umsetzung, Teilwirkung, unbekannte Wirkung und ausstehenden oder gescheiterten Entzug. Eine neue
Sollversion macht ältere Verifikationen als Nachweis der aktuellen Vorgabe ungültig.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine Beziehung benötigt Ingress und Egress. Wenn: der Sollzustand abgeleitet wird. Dann:
  entstehen beide Zielvorgaben.
- **Boundary:** Gegeben: Zwei gültige Bedarfe für dieselbe Regel. Wenn: einer entfällt. Dann: bleibt die weiterhin
  benötigte Freigabe erhalten.
- **Negative:** Gegeben: Unauflösbar widersprüchliche Vorgaben. Wenn: sie verarbeitet werden. Dann: wird keine
  widersprüchliche Änderung begonnen.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Zwei Freigaben überlappen sich teilweise. Wenn: eine entfällt. Dann:
  bleibt nur die durch gültige Bedarfe gedeckte verwaltete Wirkung erhalten oder ein nicht sicher lösbarer Konflikt wird
  ausgewiesen.

- **Boundary (Nachreview):** Gegeben: Eine von zwei erforderlichen Zielressourcen ist verifiziert, die andere unbekannt.
  Wenn: der betreffende Zustand verarbeitet wird. Dann: die Gesamtumsetzung wird nicht als verifiziert ausgewiesen.

**Out-of-Scope:** Automatische fachliche Entscheidung durch die Provisionierungsengine.

### LH-FA-06 — Provisionierung und Verifikation

**Beschreibung:** Externe Zielsysteme werden über austauschbare Connectoren mit dem autorisierten Sollzustand
abgeglichen. Fachliche Änderung und dauerhafte Auftragsabsicht werden konsistent gespeichert; externe Aufrufe erfolgen
getrennt. Erfolg setzt vollständige Verifikation des verwalteten Umfangs durch Lesen voraus. Wiederholung, unbekannter
Ausgang, Teilwirkung, Quarantäne und autorisierte Wiederaufnahme werden kontrolliert behandelt. Überholte oder nicht
mehr freigegebene Aufträge beginnen keine weiteren Schreiboperationen; bei nicht sicher auflösbarem Ausgang bleibt der
betroffene Umfang gesperrt.

Bei mehreren Zielressourcen werden fachlich erforderliche Abhängigkeiten und sichere Zwischenzustände berücksichtigt.
Kann eine Änderung nicht ohne unautorisierte Erweiterung durchgeführt werden, wird sie nicht begonnen. Teilwirkungen und
verbleibende Exposition werden separat ausgewiesen. Vor jedem weiteren Schreibaufruf werden aktuelle Freigabe,
Zielbindung und Ausführbarkeit geprüft. Bereits abgesendete Aufrufe können verspätet wirken; sichere Fortsetzung setzt
deren kontrollierte Klärung voraus. Dauerhafte Fehler und ausgeschöpfte Wiederholungen führen zu einem sichtbaren
kontrollierten Fehlerzustand beziehungsweise Quarantäne.

Die Prüfung vor dem Schreiben ist keine Garantie gegen nachträgliche Wirkung bereits abgesendeter Aufrufe. Bei
zwischenzeitlichem Widerruf werden solche Aufrufe als potenzielle Exposition behandelt, abgeglichen und
erforderlichenfalls durch autorisierte sichere Schutzmaßnahmen korrigiert. Ist eine sichere Reihenfolge oder Auflösung
nicht nachweisbar, bleibt der betroffene Schreibumfang gesperrt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein gültiger Auftrag. Wenn: er verarbeitet wird. Dann: entspricht der gelesene Zielzustand
  der Vorgabe.
- **Boundary:** Gegeben: Ein Schreibaufruf endet mit Timeout oder Teilwirkung. Wenn: die Verarbeitung wiederaufgenommen
  wird. Dann: wird vor sicherer Fortsetzung abgeglichen; kein falscher Erfolg wird gemeldet.
- **Negative:** Gegeben: Eine nicht sicher ausführbare Operation. Wenn: sie verarbeitet wird. Dann: wird sie abgewiesen
  oder quarantänisiert.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Zwei Ziele müssen geändert werden und das zweite fällt aus. Wenn: die
  erste Änderung bereits wirksam ist. Dann: wird Teilwirkung statt Gesamterfolg gemeldet und nur eine autorisierte
  sichere Fortsetzung oder Kompensation zugelassen.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Eine Freigabe wird während der Verarbeitung widerrufen. Wenn: ein
  weiterer Schreibaufruf vorbereitet wird. Dann: wird kein weiterer auf der alten Freigabe beruhender erlaubender Aufruf
  begonnen.

- **Boundary (Nachreview):** Gegeben: Ein bereits abgesendeter erlaubender Aufruf wirkt erst nach einem Widerruf. Wenn:
  der betreffende Zustand verarbeitet wird. Dann: die verspätete Wirkung wird nicht als gültige Freigabe behandelt;
  Abgleich und sichere Korrektur oder Expositionsmeldung erfolgen.

**Out-of-Scope:** Systemübergreifende Atomarität und garantierte Rücknahme bereits abgesendeter Aufrufe.

### LH-FA-07 — Ingress, Egress und Firewall-Regeln

**Beschreibung:** Open NET unterstützt die deklarative Verwaltung erlaubender eingehender und ausgehender
Kommunikationsregeln sowie Firewall-Freigaben über geeignete Zieladapter. Der verwaltete Umfang und unterstützte
Operationen sind je Ziel explizit festgelegt. Der Nachweis der Framework-Fähigkeiten erfolgt mit einem simulierten
Netzwerk-Zielsystemadapter gemäß LH-FA-13 und LH-QA-07.

Ingress und Egress bezeichnen hier Netzwerkzugriffsregeln, nicht die Bereitstellung von HTTP-Routen oder Gateways. Je
Ziel werden die jeweils unterstützten Operationen zum Anlegen, Ändern und Entfernen verwalteter Regeln sowie die
Semantik von Isolation, Regelkombination, Rückverkehr und bestehenden Verbindungen nachgewiesen. Eine
Default-Deny-Zusage gilt nur für einen nachweislich isolierten Verwaltungsbereich; andernfalls wird der Bereich als
nicht nachweislich isoliert ausgewiesen. Eine Zielkonfiguration ohne nachgewiesene Durchsetzung der Regeln begründet
keine Isolationszusage. Fremde additive Regeln können die Wirkung erweitern und dürfen nicht stillschweigend ignoriert
werden. Der Entzug einer Regel ist keine Zusage, bestehende Verbindungen zu beenden; diese Fähigkeit wird separat
ausgewiesen. Konfigurationsverifikation, nachgewiesene Policy-Wirkung und gemessene Erreichbarkeit sind getrennte
Aussagen.

Die Eignung eines Zielbereichs setzt neben nachgewiesener Adaptersemantik auch die Prüfung der konkreten Isolations- und
Durchsetzungsvoraussetzungen voraus. Bei Verlust dieser Voraussetzungen wird die Isolationsaussage zurückgenommen;
betroffene erlaubende Änderungen bleiben bis zur erneuten Freigabe gesperrt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine genehmigte Verbindung. Wenn: sie auf ein geeignetes Ziel abgebildet wird. Dann: wird die
  verwaltete Regel eingerichtet und gelesen.
- **Boundary:** Gegeben: Ein Ziel ohne erforderliche Einschränkungsmöglichkeit. Wenn: eine entsprechende Vorgabe
  verarbeitet wird. Dann: wird die Vorgabe nicht abgeschwächt.
- **Negative:** Gegeben: Eine Regel außerhalb des freigegebenen Umfangs. Wenn: sie provisioniert werden soll. Dann:
  erfolgt kein Schreibzugriff.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Eine fremde additive Policy erlaubt weiteren Verkehr. Wenn: die eigene
  Regel verifiziert wird. Dann: wird keine vollständige Isolation bestätigt.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Ein Ziel beendet bestehende Verbindungen beim Regelentzug nicht
  nachweislich. Wenn: der Entzug verifiziert wird. Dann: wird keine Beendigung bestehender Verbindungen zugesagt.
- **Negative (zusätzlicher Nachweis):** Gegeben: Ein Ziel ohne nachgewiesene Policy-Durchsetzung. Wenn: das Ziel für
  eine Isolationszusage freigegeben werden soll. Dann: wird diese Freigabe verweigert.

- **Boundary (Nachreview):** Gegeben: Eine zuvor bestätigte Durchsetzungsvoraussetzung entfällt. Wenn: der betreffende
  Zustand verarbeitet wird. Dann: die Isolationsaussage wird zurückgenommen und betroffene erlaubende Änderungen werden
  gesperrt.

**Out-of-Scope:** Routing, NAT, Load Balancing, TLS-Terminierung und allgemeine Gateway-Konfiguration.

### LH-FA-08 — Zielbindung und Fremdbestand

**Beschreibung:** Zielbindungen beschränken Mandant, Ziel, Verwaltungsumfang, technische Rechte und unterstützte
Fähigkeiten. Überlappende Schreibbereiche sind nur bei nachweislich koordinierter Verwaltung zulässig. Eigentumsnachweis
und freigegebener Änderungsumfang werden getrennt geprüft. Fremdbestand bleibt unverändert; Übernahme erfordert
eindeutige Zuordnung und ausdrückliche Freigabe.

Zielidentität und Verwaltungsumfang werden auch über unterschiedliche Bindungen und Mandanten hinweg auf
Überschneidungen geprüft, soweit dies nachweisbar ist. Nicht sicher abgrenzbare Schreibbereiche werden nicht
freigegeben. Die Freigabe einer Bindung und ihrer Änderungen ist autorisiert und auditiert; ein Eigentumsnachweis allein
berechtigt nicht zur Änderung sämtlicher Ressourcenteile.

Die Abgrenzung umfasst auch andere Installationen und externe Verwaltungsinstanzen. Das Framework verspricht keine
globale Entdeckung unbekannter Schreiber. Der Betreiber muss exklusive oder nachweislich koordinierte
Schreibverantwortung für den Umfang belegen; bei fehlendem oder ungültigem Nachweis bleibt die Schreibfreigabe gesperrt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine eindeutig erkannte eigene Regel. Wenn: sie geändert wird. Dann: werden nur freigegebene
  Teile geändert.
- **Boundary:** Gegeben: Eine vorhandene fremde Regel. Wenn: sie entdeckt wird. Dann: wird sie gemeldet, nicht
  übernommen.
- **Negative:** Gegeben: Zwei unkoordinierte Bindungen beanspruchen dieselbe Ressource. Wenn: die Bindungen freigegeben
  werden sollen. Dann: wird die schreibende Freigabe verweigert.
- **Negative (zusätzlicher Nachweis):** Gegeben: Zwei verschiedene Zugangspunkte bezeichnen denselben externen
  Verwaltungsbereich. Wenn: keine sichere Koordination nachgewiesen ist. Dann: wird die überlappende Schreibfreigabe
  verweigert.

- **Boundary (Nachreview):** Gegeben: Zwei unabhängige Installationen beanspruchen denselben Umfang ohne
  Koordinationsnachweis. Wenn: der betreffende Zustand verarbeitet wird. Dann: keine schreibende Freigabe für den
  ungesichert überlappenden Umfang erfolgt.

**Out-of-Scope:** Unbeschränkte administrative Zielzugänge.

### LH-FA-09 — Bestandsaufnahme und Drift

**Beschreibung:** Der lesbare Zielbestand wird vollständig innerhalb des zugesagten Umfangs erfasst; unvollständige oder
fehlgeschlagene Läufe werden als solche ausgewiesen. Abweichungen werden erkannt und nach fachlich autorisierter
Entscheidung gemeldet oder korrigiert.

Bestandsaufnahme und Drift-Abgleich erfolgen wiederkehrend und auf autorisierte Anforderung. Alter, Umfang und
Vollständigkeit der Beobachtung sind sichtbar. Abweichungen umfassen auch unerwartet breite verwaltete Regeln und
erkennbare fremde Regeln, die eine Isolationszusage beeinträchtigen. Unbekannte Wirkung wird nicht als sicherer Zustand
ausgewiesen. Aktive Erreichbarkeitstests sind nicht Voraussetzung der Konfigurationsverifikation und werden nicht als
bereits vorhandene Fähigkeit zugesagt.

Änderungen an Zielversion, Konfiguration oder nachgewiesenen Fähigkeiten lösen eine erneute Eignungsbewertung aus. Nicht
mehr aktuelle oder unvollständige Nachweise dürfen keine aktuelle Isolationszusage begründen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine extern veränderte verwaltete Regel. Wenn: der Abgleich erfolgt. Dann: wird die
  Abweichung erkannt.
- **Boundary:** Gegeben: Ein unvollständiger Inventarlauf. Wenn: er ausgewertet wird. Dann: werden fehlende Objekte
  nicht als gelöscht gewertet.
- **Negative:** Gegeben: Eine fremde Regel weicht von einer Vorgabe ab. Wenn: der Abgleich erfolgt. Dann: wird sie nicht
  eigenmächtig verändert.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Der letzte vollständige Abgleich ist veraltet. Wenn: der Zustand
  angezeigt wird. Dann: sind Beobachtungszeit und fehlende Aktualität erkennbar.

- **Boundary (Nachreview):** Gegeben: Die Zielkonfiguration ändert sich außerhalb von Open NET und ein erforderlicher
  Nachweis verliert seine Gültigkeit. Wenn: der betreffende Zustand verarbeitet wird. Dann: die Eignung wird neu
  bewertet und die bisherige Isolationsaussage nicht als aktuell angezeigt.

**Out-of-Scope:** Vollständige Inventarisierung nicht lesbarer Zielbereiche.

### LH-FA-10 — Audit und Betriebssteuerung

**Beschreibung:** Fachliche Entscheidungen, Freigaben, Zieländerungen, Fehler, manuelle Entscheidungen und Verifikation
sind mit Mandant, Ursache und Korrelation nachvollziehbar. Berechtigte Betreiber können Aufträge und Abweichungen
einsehen und zulässige Wiederaufnahmen veranlassen.

Auditdaten enthalten die maßgebliche Freigabe- und Abbildungsversion, Ressourcenzuordnung und Ergebnisart. Audit und
Betriebsansichten sind zugriffsgeschützt; Änderungen oder Verlust von Auditnachweisen müssen erkennbar sein.
Netzwerkmetadaten werden entsprechend ihrer Schutzklasse minimiert, maskiert und nach festgelegten Aufbewahrungsregeln
behandelt. Ein fehlgeschlagener Sicherheitsentzug ist als solcher sichtbar und eskalierbar.

Eine bekannte oder nicht sicher ausgeschlossene verbleibende Exposition nach Entzug bleibt bis zur nachgewiesenen
Beseitigung oder einer ausdrücklich autorisierten und dokumentierten Risikoentscheidung als offen sichtbar. Eine
Risikoentscheidung ist kein erfolgreicher Entzug. Die verantwortliche Betriebsstelle wird über den konfigurierten
Eskalationsweg benachrichtigt; fehlgeschlagene Zustellung bleibt sichtbar und wird erneut versucht.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein ausgeführter Auftrag. Wenn: er verifiziert wird. Dann: ist die Entscheidungskette
  nachvollziehbar.
- **Boundary:** Gegeben: Ausgeschöpfte Wiederholungen. Wenn: der Auftrag nicht sicher fortgesetzt werden kann. Dann:
  sind Quarantäne und Ursache sichtbar.
- **Negative:** Gegeben: Ein unberechtigter Betreiber. Wenn: er eine Wiederaufnahme versucht. Dann: wird der Versuch
  abgewiesen und auditiert.
- **Boundary (zusätzlicher Nachweis):** Gegeben: Ein Entzug scheitert dauerhaft. Wenn: der Betreiber den Zustand abruft.
  Dann: sind verbleibende Exposition, Fehler und Eskalationsbedarf erkennbar.

- **Boundary (Nachreview):** Gegeben: Ein Sicherheitsentzug scheitert und die erste Eskalationszustellung schlägt fehl.
  Wenn: der betreffende Zustand verarbeitet wird. Dann: die Exposition bleibt offen sichtbar und die Zustellung wird
  erneut versucht; kein erfolgreicher Entzug wird gemeldet.

**Out-of-Scope:** Speicherung von Zugangsdaten oder ungeschützten vertraulichen Nutzdaten im Audit.

### LH-FA-11 — Wiederherstellung

**Beschreibung:** Nach Neustart werden offene Aufträge kontrolliert fortgesetzt. Nach Restore darf die Gültigkeit von
Freigaben nicht allein aus zurückgesetzten Daten oder externem Istzustand abgeleitet werden. Schreibende Wiederaufnahme
erfordert eine nachweislich gültige Grundlage einschließlich erforderlicher außerhalb des Restore-Bereichs geführter
Nachweise.

Die Wiederaufnahme berücksichtigt außerhalb der wiederherzustellenden Datenhaltung gesicherte Freigabe-, Widerrufs- und
Eigentumsnachweise, soweit für die sichere Entscheidung erforderlich. Fehlende oder widersprüchliche Nachweise sperren
betroffene Schreiboperationen; ausdrücklich autorisierte sichere Schutzmaßnahmen sind nur bei nachgewiesener Grundlage
zulässig.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Offene Aufträge. Wenn: ein Worker neu startet. Dann: werden die Aufträge abgeglichen.
- **Boundary:** Gegeben: Ein Restore auf einen Stand vor einem bereits vollzogenen Entzug. Wenn: die Verarbeitung
  wiederaufgenommen wird. Dann: wird die alte Freigabe nicht unzulässig wieder eingerichtet.
- **Negative:** Gegeben: Fehlende maßgebliche Nachweise. Wenn: die Wiederaufnahme versucht wird. Dann: bleiben
  betroffene Schreiboperationen gesperrt.

**Out-of-Scope:** Automatische Rekonstruktion fachlicher Freigaben allein aus Firewall-Regeln.

### LH-FA-12 — Einbettung und fachdomänenübergreifende Nutzung

**Beschreibung:** Open NET ist als eigenständig einbettbare JVM-Bibliothek ohne IAM-spezifische Abhängigkeit nutzbar und
verwendet veröffentlichte BLF-Fähigkeiten einschließlich generischer Provisionierung. Eine Anwendung kann IAM und NET
gemeinsam komponieren; fachliche Kopplung erfolgt über dokumentierte Verträge und autorisierte Zuordnungen.

NET verantwortet Netzwerksemantik, Governance, fachliche Aggregation und Sollzustandsableitung. Die generische
Provisionierung stellt die fachdomänenneutralen Auftrags-, Abgleichs-, Wiederaufnahme- und Schutzmechanismen bereit;
NET-Connectoren verantworten die zielabhängige Übersetzung und technische Schutzgrenzen. Fehlende BLF-Zusagen werden als
externe Abhängigkeit behandelt, nicht durch eine zweite generische Engine ersetzt. Die konkrete Modulzerlegung bleibt
der Architektur vorbehalten.

Die generischen BLF-Verträge tragen Auftragsverarbeitung und fachdomänenneutrale Zielinteraktion; NET ergänzt nur
Netzwerksemantik, fachliche Vorgaben und netzwerkspezifische Eignungsanforderungen. Externe Adapter verwenden
veröffentlichte Verträge beider Ebenen, soweit erforderlich. Die konkrete Aufteilung der Schnittstellen ist Gegenstand
der Spezifikation; eine zweite generische Auftragsmaschine ist ausgeschlossen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine Anwendung bindet NET ohne IAM ein. Wenn: sie eine genehmigte Kommunikationsberechtigung
  verarbeitet. Dann: kann sie diese provisionieren.
- **Boundary:** Gegeben: Eine gemeinsame IAM- und NET-Komposition. Wenn: beide eingebunden werden. Dann: bleiben beide
  Domänen unabhängig nutzbar.
- **Negative:** Gegeben: Eine fehlende erforderliche BLF-Fähigkeit. Wenn: die Komposition initialisiert wird. Dann: wird
  sie nicht als betriebsbereit gemeldet.

- **Boundary (Nachreview):** Gegeben: Ein unabhängiger NET-Consumer nutzt die veröffentlichte BLF-Provisionierung. Wenn:
  der betreffende Zustand verarbeitet wird. Dann: die NET-spezifische Vorgabe wird ohne IAM und ohne zweite generische
  Auftragsmaschine verarbeitet.

**Out-of-Scope:** Implementierung oder Duplizierung der generischen BLF-Provisionierung in NET.

### LH-FA-13 — Produktunabhängige Zielsystemintegration

**Beschreibung:** Open NET stellt dokumentierte, produktunabhängige öffentliche Portverträge für externe
Netzwerk-Zielsystemadapter bereit. Adapter können in unabhängigen Repositories entwickelt, versioniert, veröffentlicht
und ohne Änderungen an Framework-Modulen eingebunden werden. Kein konkretes Netzwerkprodukt und keine konkrete
Netzwerkimplementierung ist Pflichtabhängigkeit oder Voraussetzung der Framework-Veröffentlichung.

Eine Open-NET-Installation kann unterschiedliche Adapter gleichzeitig betreiben. Derselbe Adapter kann mehrere
Zielsysteminstanzen bedienen. Aufträge werden über die jeweils freigegebene Zielbindung ausgeführt und verifiziert,
auch wenn Ressourcen in verschiedenen Instanzen dieselbe lokale Kennung haben. Ein einzelner Adapter kann aktualisiert
werden, wenn die Kombination mit den installierten Framework-Versionen und den betroffenen Zielversionen kompatibel
bleibt. Die Aktualisierung erfordert in diesem Fall keinen Versionswechsel des Frameworks oder anderer Adapter.

Adapter deklarieren unterstützte Fähigkeiten, Operationen, Einschränkungen, Sicherheitsgrenzen und kompatible
Framework-Versionen. Open NET stellt ein unabhängig nutzbares Testkit mit Contract-Tests bereit. Die Freigabe einer
konkreten Zielbindung setzt nachgewiesene Eignung für die verlangten Operationen und Sicherheitszusagen voraus. Nicht
unterstützte oder nicht sicher umsetzbare Vorgaben werden abgewiesen, ohne sie stillschweigend abzuschwächen. Die
produktspezifischen Integrationsnachweise liegen beim jeweiligen Adapterprojekt; ein bestandener Framework-Test ersetzt
sie nicht.

Adaptercode ist vertrauenswürdiger, vom Betreiber ausdrücklich zugelassener Integrationscode und kein
Sandbox-Kundenskript. Freigaben binden die konkrete Adapterversion, Zielversion, Konfiguration, den Verwaltungsumfang
und die erforderlichen Nachweise. Selbstauskunft genügt nicht. Bei Wechsel oder inkompatibler Änderung sind offene
Aufträge, Ressourcenidentitäten, Eigentumsnachweise und unbekannte Ausgänge vor erneuter Schreibfreigabe kontrolliert
abzugleichen; alte Freigaben werden nicht ungeprüft übertragen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein außerhalb des Framework-Repositories entwickelter simulierter Netzwerkadapter erfüllt die
  öffentlichen Verträge. Wenn: er als unabhängige Bibliothek eingebunden wird. Dann: wird eine genehmigte
  Kommunikationsvorgabe ohne Änderung der Framework-Module provisioniert und verifiziert.
- **Boundary:** Gegeben: Zwei Testadapter mit unterschiedlichen deklarierten Fähigkeiten. Wenn: dieselbe fachliche
  Vorgabe verarbeitet wird. Dann: wird sie nur bei nachgewiesener Eignung umgesetzt; die Einschränkungen werden
  nachvollziehbar ausgewiesen.
- **Boundary (gleichzeitiger Betrieb):** Gegeben: Zwei unterschiedliche Testadapter in derselben Installation. Einer
  bedient zwei getrennte Zielsysteminstanzen mit je einer Ressource derselben lokalen Kennung. Wenn: gleichzeitig
  Aufträge für alle drei freigegebenen Zielbindungen vorliegen und die Aufträge für die Ressourcen mit gleicher Kennung
  unterschiedliche Sollzustände vorgeben. Dann: wird jeder Auftrag ausschließlich an der zugeordneten Instanz ausgeführt
  und dort verifiziert. Der Test liest die Ressource in jeder der beiden Instanzen aus und bestätigt ihren Sollzustand.
- **Boundary (Einzelupdate):** Gegeben: Zwei freigegebene Adapter und eine kompatible neue Version eines Adapters.
  Wenn: nur dieser Adapter aktualisiert und für seine betroffenen Zielbindungen erneut freigegeben wird. Dann: kann
  die Installation Aufträge über beide Adapter verarbeiten und verifizieren, bei unveränderten Versionen des
  Frameworks und des anderen Adapters.
- **Negative:** Gegeben: Ein Adapter ohne erforderliche Sicherheitsfähigkeit oder mit inkompatiblem Portvertrag. Wenn:
  die betroffene Zielbindung oder Operation freigegeben werden soll. Dann: wird sie abgewiesen; keine
  sicherheitsabschwächende Zieländerung erfolgt.
- **Boundary (Veröffentlichung):** Gegeben: Kein produktspezifischer Adapter ist verfügbar. Wenn: die
  Framework-Release-Prüfung mit dem simulierten Netzwerkziel und dem unabhängigen Consumer erfolgt. Dann: blockiert
  allein das Fehlen eines Produktadapters die Veröffentlichung nicht.

- **Boundary (Nachreview):** Gegeben: Ein Adapterwechsel erfolgt bei offenem Auftrag mit unbekanntem Ausgang. Wenn: der
  betreffende Zustand verarbeitet wird. Dann: die neue Schreibfreigabe bleibt bis zur sicheren Klärung und erneuten
  Eignungsprüfung gesperrt.

**Out-of-Scope:** Entwicklung, Veröffentlichung und produktspezifische Zertifizierung konkreter Zielsystemadapter als
Bestandteil von Open NET.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Ausschließlich deklarative Kundenlogik

- **Anforderung:** Kundenspezifische Entscheidungen und Abbildungen werden ausschließlich durch validierte deklarative
  Modelle beschrieben. Vertrauenswürdige Framework- und Adapterimplementierungen sind davon zu unterscheiden.
- **Messmethode:** Negative Tests mit ausführbaren Skripten, unbekannten Feldern und unzulässigen Ausdrücken; keine
  Ausführung und keine Zieländerung.

### LH-QA-02 — Sicherheit und Mandantentrennung

- **Anforderung:** Jeder Zugriff ist mandantengebunden und autorisiert. Connectoren verwenden dedizierte minimal
  berechtigte technische Identitäten, geschützte Transporte und Secret-Referenzen. Secrets erscheinen nicht in Logs,
  Audit oder Fehlerantworten. Externe Adapter sind ausdrücklich zugelassener Code; die Einbettung bietet keine Isolation
  gegenüber bösartigem JVM-Code. Betreiber prüfen Herkunft und Integrität der eingebundenen Artefakte. Die öffentliche
  Betriebsansicht darf keine fremden Mandantendaten offenlegen.
- **Messmethode:** Negative Mandanten-, Rechte-, Transport- und Redaction-Tests mit nachweislich ausbleibendem
  unzulässigem Zielzugriff.

### LH-QA-03 — Resilienz und Konsistenz

- **Anforderung:** Neustart, konkurrierende Aufträge, verspätete Zielwirkungen, Teilfehler und unbekannte Ausgänge
  führen weder zu fälschlichem Erfolg noch zu unkontrollierten Wiederholungen. Zusagen gelten innerhalb nachgewiesener
  Zielsystemfähigkeiten.
- **Messmethode:** Reproduzierbare Fehlereinjektion und Contract-Tests einschließlich verzögerter Sichtbarkeit,
  Lease-Verlust und Restore.

### LH-QA-04 — Architektur und Unabhängigkeit

- **Anforderung:** Keine Abhängigkeit von IAM-Modulen, keine Modulzyklen, keine Zielclient-Abhängigkeit im fachlichen
  Kern. Ports und Adapter sind getrennt; der BLF-Kern wird nicht durch NET-spezifische Logik erweitert.
- **Messmethode:** Abhängigkeits- und Architekturtests sowie unabhängiger Consumer-Test ohne IAM.

### LH-QA-05 — Veröffentlichungsqualität

- **Anforderung:** Veröffentlichte Bibliotheken besitzen dokumentierte öffentliche APIs, unveränderliche Versionen,
  kompatible BLF-Abhängigkeiten, Lizenz- und SBOM-Nachweise. Brechende Änderungen werden entsprechend der dokumentierten
  Versionierung behandelt.
- **Messmethode:** Maven-/Gradle-Consumer-Test, Metadaten-, API- und SBOM-Prüfung vor Veröffentlichung.

### LH-QA-06 — Beobachtbarkeit

- **Anforderung:** Auftragszustände, Rückstände, Fehler und Drift sind ohne Offenlegung geschützter Daten beobachtbar.
- **Messmethode:** Integrationstest mit erfolgreichem Auftrag, Fehler und Quarantäne; jeder Zustand ist über
  dokumentierte Betriebsschnittstellen unterscheidbar.

### LH-QA-07 — Reproduzierbare Adapterkonformität

- **Anforderung:** Open NET weist seine fachlichen und technischen Verträge mit einem simulierten Netzwerkziel und einem
  unabhängigen Consumer nach. Das veröffentlichte Testkit ermöglicht externen Adapterprojekten reproduzierbare
  Contract-Tests. Produktspezifische Fähigkeiten erfordern zusätzlich Integrationsnachweise des jeweiligen
  Adapterprojekts; nicht nachgewiesene Fähigkeiten werden nicht als unterstützt ausgewiesen.
- **Messmethode:** Framework-Release-Gate mit simulierten Netzwerkszenarien für Ingress, Egress, Isolation, überlappende
  Regeln, gemeinsame Bedarfe, Fremdbestand, Entzug, Drift, Timeout, Teilwirkung und Verifikation sowie einem
  unabhängigen Consumer ohne IAM und ohne Produktadapter. Für konkrete Adapter: Contract- und Integrationstests gegen
  die vom Adapterprojekt ausgewiesenen Zielversionen; diese sind kein Framework-Release-Gate. Das simulierte Ziel bildet
  mindestens additive und prioritätsabhängige Regelkombination, Adress- und Portüberlappung, fehlende Fähigkeiten,
  Fremdbestand, verzögerte Sichtbarkeit und verspätete Schreibwirkung als kontrollierbare Testfälle ab. Erwartete
  Ergebnisse werden unabhängig von der getesteten Sollzustandsableitung festgelegt. Die Simulation belegt keine reale
  Paketdurchsetzung.

### LH-QA-08 — Betriebsgrenzen und zeitliche Nachweise

- **Anforderung:** Vor der Abnahme legt der Auftraggeber das Lastprofil und die dazugehörigen messbaren Grenzwerte
  fest. Die Grenzwerte umfassen verbindliche Obergrenzen für Sollzustandsableitung, Auftragsrückstand, Erkennung
  abgelaufener Freigaben, Beginn des Entzugs und Drift-Erkennung. Das Lastprofil nennt Mandanten-, Endpunkt- und
  Regelzahlen, die Anzahl gleichzeitig betriebener Adapter und Zielsysteminstanzen sowie Änderungsraten und Zeitspannen
  für Dauer- und Spitzenlast. Die Dauer externer Zieloperationen wird separat gemessen. Bei Zielausfall wird keine
  erfolgreiche Entzugsfrist garantiert. Überschreitungen werden sichtbar und eskalierbar. Die produktive Freigabe setzt
  voraus, dass die Einhaltung der Grenzwerte unter dem festgelegten Lastprofil nachgewiesen ist.
- **Messmethode:** Reproduzierbarer Last- und Ausfalltest gegen das festgelegte Lastprofil und die zugehörigen
  Grenzwerte. Für ein Framework-Release werden lokale Grenzwerte mit simulierten Zielen nachgewiesen. Produktive
  Freigaben erfordern zusätzlich installationsbezogene Nachweise. Lokale Verarbeitung und externe Zielwirkung werden
  getrennt gemessen. Externe Zielausfälle werden gesondert ausgewiesen.

### LH-QA-09 — Schutz von Audit und Netzwerkmetadaten

- **Anforderung:** Auditnachweise sind gegen unautorisierte Änderung und Zugriff geschützt; sensible Topologie-, Adress-
  und Identitätsdaten werden nur zweckgebunden offengelegt. Aufbewahrung und Löschung sind gemäß Betreiberanforderungen
  festgelegt.
- **Messmethode:** Rechte-, Manipulations-, Redaction- und Aufbewahrungstests mit mandantenübergreifenden Negativfällen.

### LH-RB-01 — Plattform und Einbettung

- **Art:** technisch
- **Vorgabe:** Kotlin/JVM, veröffentlichte BLF-Artefakte, kein verpflichtender Server, Broker oder Kubernetes-Cluster
  für den fachlichen Kern.
- **Nachweis:** Build und unabhängiger In-Process-Consumer-Test.

### LH-RB-02 — Externe Provisionierungsfähigkeit

- **Art:** technisch
- **Vorgabe:** Eine kompatible fachdomänenunabhängige BLF-Provisionierung ist Voraussetzung für die produktive
  Zielausführung. Keine Abhängigkeit von internen IAM-Klassen.
- **Nachweis:** Abhängigkeitsgraph und Contract-Tests gegen die veröffentlichte BLF-Version.

### LH-RB-03 — Lizenz und externe Zieladapter

- **Art:** technisch und rechtlich
- **Vorgabe:** Externe Zieladapter nutzen dokumentierte Schnittstellen und weisen geeignete Zielversionen in ihrem
  jeweiligen Projekt aus. Open NET wird unter der MIT-Lizenz veröffentlicht.
- **Nachweis:** Lizenzprüfung für Open NET; Zielmatrix und reale Integrationstests liegen beim jeweiligen
  Adapterprojekt.

### LH-RB-04 — Nachweis der Zielsemantik

- **Art:** technisch
- **Vorgabe:** Je konkretem Adapter und unterstützter Zielversion sind unterstützte Operationen, Regelkombination,
  Isolationsvoraussetzungen, Adressfamilien, Sichtbarkeitsverzögerungen, Verhalten bestehender Verbindungen und Grenzen
  der Konkurrenzkontrolle dokumentiert. Nicht nachgewiesene Fähigkeiten dürfen nicht freigegeben werden. Nachweise
  müssen zur eingesetzten Version und Konfiguration passen; Änderungen oder Verlust erforderlicher Voraussetzungen
  führen zur erneuten Bewertung vor weiteren betroffenen erlaubenden Schreiboperationen.
- **Nachweis:** Das Framework prüft die Auswertung deklarierter Fähigkeiten am simulierten Ziel. Das jeweilige
  Adapterprojekt weist die reale Zielsemantik durch reproduzierbare Tests gegen das konkrete Ziel nach, einschließlich
  tatsächlicher erlaubter und untersagter Testkommunikation für zugesicherte Isolationssemantik. Simulation und
  Integrationstests sind kein allgemeiner Laufzeit-Erreichbarkeitsnachweis.

## 5. Globale Out-of-Scope-Punkte

- Eigene Firewall, Paketfilterung, Routing, NAT, Load Balancing oder allgemeine Infrastrukturverwaltung.
- Authentisierungsdienst, SSO und vollständige Identitätsverwaltung.
- Garantie der globalen Netzwerkerreichbarkeit oder Isolation außerhalb nachgewiesener Verwaltungsbereiche.
- Systemübergreifende ACID-Transaktionen und pauschale Exactly-once-Garantien für externe APIs.
- Beliebige ausführbare Kundenlogik.
- Entwicklung der generischen Provisionierung innerhalb von Open NET.
- Entwicklung und Veröffentlichung konkreter Produktadapter als Bestandteil des Framework-Releases.

## 6. Glossar

| Begriff                    | Bedeutung im Lastenheft                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------- |
| BLF                        | Business Logic Framework, gemeinsame fachdomänenneutrale Grundlage                          |
| Endpunkt                   | Fachlich identifizierbare Kommunikationsquelle oder -senke                                  |
| Workload                   | Ausführbare Anwendung oder Dienst mit fachlicher Identität                                  |
| Zone                       | Fachliche Gruppierung von Netzwerkendpunkten                                                |
| Kommunikationsberechtigung | Autorisierte gerichtete Kommunikation mit definiertem Umfang                                |
| Bedarf                     | Gültige fachliche Begründung einer Zielvorgabe                                              |
| Ingress / Egress           | Eingehende beziehungsweise ausgehende Kommunikation relativ zum Endpunkt                    |
| Zielbindung                | Autorisierte Verbindung zu einem Ziel mit begrenztem Verwaltungsumfang                      |
| Sollzustand                | Eindeutige autorisierte Vorgabe für verwaltete Zielressourcen                               |
| Drift                      | Abweichung des beobachteten verwalteten Zustands von der Vorgabe                            |
| Fremdbestand               | Nicht zur Verwaltung freigegebene Zielressourcen oder Ressourcenteile                       |
| Konfigurationsverifikation | Nachweis, dass der gelesene verwaltete Zielzustand der Vorgabe entspricht                   |
| Isolation                  | Nachgewiesene Begrenzung der Kommunikation innerhalb eines ausdrücklich bestimmten Bereichs |
| Exposition                 | Bekannte oder nicht sicher ausgeschlossene verbleibende Zugriffsmöglichkeit                 |
| Zielsystemadapter          | Unabhängig einbindbare Implementierung der öffentlichen Zielverträge                        |
| Testkit                    | Wiederverwendbare Contract-Tests für externe Adapter                                        |
| Quarantäne                 | Kontrollierter Zustand, der unsichere automatische Fortsetzung verhindert                   |

## 7. Historie

<!--
Regeln dieser Sektion: Ab Status `Accepted` ist **jede** Änderung an diesem
Dokument eine Vertragsänderung — auch das **Hinzufügen** einer neuen
Anforderung. Sie entsteht **nur** aus einem Change Request, nie aus einem
ADR oder Slice. Fußabdruck pro angenommenem CR: Version-Bump oben plus eine
Zeile hier, mit dem CR unter „Verweis" (Baseline-Regelwerk
`grundlagen-source-precedence.md` §Spec-Stratifizierung).

**Einzige Ausnahme: die Tatsachenberichtigung** — eine Stelle, die etwas anderes
behauptete, als vereinbart war. Sie braucht keinen Change Request, wenn sie hier
**als solche ausgewiesen** ist und keine Aussage einer Anforderung berührt;
„Verweis" trägt dann `—`. Wer eine Sinn-Änderung so etikettiert, hat die
Trennung von Entscheidung und Umsetzung verloren.

Sind Auftraggeber und Entwickler **dieselbe Person**, fehlt nur die
Ticket-Form, nicht der Vorgang. Dann trägt der **Commit** die Trennung: Die
Änderung an dieser Datei liegt in einem eigenen Commit, **vor** dem Slice, der
sie umsetzt — und „Verweis" nennt diesen Vorgang statt eines Tickets.

**Auch hier gilt die Decken-Regel:** keine ADR, kein Slice, kein Carveout,
keine Welle, kein Verweis auf `specification.md` oder `architecture.md` — in
keiner Spalte. Kein Spec-Stratum nimmt seine Historie davon aus. Die Spalte
„Verweis" trägt den **externen** CR; der steht außerhalb des Repos und damit
außerhalb der Referenz-Richtung. Wer im Repo bemerkt hat, dass eine Änderung
nötig wird, hält das auf seiner Seite fest — etwa in der Closure-Notiz des
Slice (Baseline-Regelwerk `modul-03-spec.md`
§Ziel-Form: Akzeptanzkriterium).
-->


| Version | Datum      | Änderung                                                   | Verweis |
| ------- | ---------- | ---------------------------------------------------------- | ------- |
| 0.1.0   | 2026-12-12 | Initialer fachlicher Entwurf, nach Nachreview überarbeitet | —       |
