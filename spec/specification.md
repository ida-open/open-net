# Spezifikation — Open NET

**Bezug zum Lastenheft:** Diese Spezifikation präzisiert die in `spec/lastenheft.md` formulierten Anforderungen
(`LH-*`-IDs). Bei Konflikt gewinnt das Lastenheft — präzisieren ja, erweitern nie.

**Rolle:** Technik-Stratum — fortschreibbar ohne Change Request; eine ADR darf sie schärfen, das Lastenheft nicht.
Regeln: Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation.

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

### LH-FA-01.a — Zuordnungen übernehmen

**Eingabe:** eine Lieferung einer zugelassenen Quelle (`SPEC-050`) oder die Angabe einer Person. **Ausgabe:** neue,
geänderte und beendete Zuordnungen (`SPEC-049`) und die daraus folgenden Bedarfe. **Schritte:**

1. **Quelle prüfen.** NET nimmt eine Lieferung nur von der technischen Identität an, die für die Quelle hinterlegt ist,
   und nur im Mandanten der Quelle. Sonst weist es sie ganz ab (`ASSIGNMENT_SOURCE_NOT_TRUSTED`).
2. **Reihenfolge prüfen.** Maßstab ist der Lieferstand der Quelle (`SourceState` in `SPEC-050`).
   - Ist `sequence` nicht größer als `lastSequence` oder liegt `observedAt` vor `lastObservedAt`, weist NET die
     Lieferung ab (`ASSIGNMENT_DELIVERY_OUTDATED`).
   - NET verlangt eine vollständige Lieferung und setzt dafür `fullRequiredFrom`, wenn einer dieser Anlässe eintritt.
     Kommt ein weiterer Anlass hinzu, gilt der spätere der beiden Zeitpunkte.
     - Vor einer Lieferung mit `mode = CHANGES` fehlt eine andere, oder sie nennt zu einem `externalKey` eine andere
       Vorgabe, nachdem die bisherige entfallen ist (`SPEC-050`). Der Zeitpunkt ist das `observedAt` dieser Lieferung.
     - Eine neue Fassung der Quelle gilt, auch nach erneuter Zulassung, ihre Zählung ist zurückgesetzt, der Mandant ist
       nach LH-FA-11.a ungeprüft geworden, oder über ein verlangtes Ende (`endRequestedBy`) an einem Wert, den sie
       führt, ist entschieden. Der Zeitpunkt ist der des Anlasses zuzüglich `NET_SOURCE_CLOCK_TOLERANCE`.
   - Solange `fullRequiredFrom` gesetzt ist, gilt nur eine Lieferung mit `mode = FULL`, deren `observedAt` nicht davor
     liegt; sie löscht es. Jede andere beantwortet NET mit `FULL_REQUIRED`. Aus ihr übernimmt und bestätigt es nichts
     und beendet nichts. Was nach Schritt 4 enden würde, macht es mit `unconfirmed` sofort unwirksam. So wirkt ein
     echtes Ende gleich, und ein veralteter Stand öffnet nichts.
3. **Einträge prüfen.** Ein Eintrag nennt für ein Objekt und eine Art alle Werte, die gelten sollen. NET prüft jeden
   Wert für sich:
   - Form und Inhalt entsprechen `SPEC-049`, sonst `ASSIGNMENT_INVALID`.
   - Die Quelle führt diese Art für dieses Objekt, und der Wert liegt ganz in ihrem bestätigten Verwaltungsbereich,
     sonst `ASSIGNMENT_OUT_OF_SCOPE`.

   Einen abgewiesenen Wert übernimmt NET nicht. Gibt es dazu schon eine Zuordnung, endet sie nicht, sondern wird mit
   `unconfirmed` unwirksam, bis eine Lieferung, die nach Schritt 2 gilt, den Wert zulässig nennt. Ein Eintrag wirkt nur
   auf Zuordnungen, deren Objekt und Art diese Quelle führt.
4. **Enden zuerst.** Eine Zuordnung, deren Objekt und Art die Quelle führt, endet, wenn der Eintrag dazu ihren Wert
   nicht nennt, bei `mode = FULL` auch, wenn der Eintrag fehlt. Das gilt auch für eine, die ein früherer Führender
   angegeben hat. Erst danach übernimmt NET neue Werte. Zieht eine Adresse um, verliert sie so das bisherige Objekt,
   bevor das neue sie erhält.
5. **Zustand bestimmen.** Nach jeder Änderung bestimmt NET den Zustand aller Zuordnungen neu, auf die sie nach
   `SPEC-049`, „Eindeutig“ wirken kann. Prüfung und Festschreiben laufen im selben `addressSpace` und im selben Teil
   einer Bindung nacheinander.
6. **Aufzeichnen.** Die Änderung an einem Objekt, der Eintrag einer Verengung (LH-FA-11.a) und die Bedarfe, die
   entfallen oder entstehen (LH-FA-05.a), stehen in einer Transaktion. Eine Lieferung für viele Objekte verteilt NET auf
   mehrere Transaktionen in der Reihenfolge aus Schritt 4. Scheitert eine Transaktion, die etwas verengt, gilt
   LH-FA-01.b, „Gescheiterte Neubewertung“.
7. **Abschließen.** Sind alle Einträge verarbeitet, schreibt NET `lastSequence` und `lastObservedAt` fest, auch bei
   gesetztem `fullRequiredFrom`. Nach einem Abbruch liefert die Quelle dieselbe Lieferung erneut; sie führt zum selben
   Ergebnis.

**Angabe einer Person:** Für eine Art, die an einem Objekt Personen führen, trägt eine berechtigte Person den Wert mit
`validUntil` ein. Er gilt erst, wenn eine zweite berechtigte Person ihn bestätigt hat (`confirmedBy`), sonst
`FOUR_EYES_VIOLATION`. Damit ist auch sein Verwaltungsbereich bestätigt.

**Ende einer Zuordnung:** Eine Zuordnung kann einer anderen im Weg stehen (`SPEC-049`, „Gemeldet“); ihr Ende kann
deshalb Zugriff öffnen. Sie endet nur, wenn ihr Wert am selben Objekt ersetzt wird (`SPEC-049`, „Ein Wert, eine
Zuordnung“), oder auf einem dieser Wege:

- Die Quelle, die Objekt und Art führt, nennt den Wert in einer angenommenen Lieferung nicht mehr, oder die Quelle
  beendet das Objekt, das sie selbst angelegt hat (`SPEC-050`, „Anlegen“). Beides gilt nur in einer Lieferung, die nach
  Schritt 2 gilt.
- Eine berechtigte Person verlangt das Ende (`endRequestedBy`), und eine zweite bestätigt es (`endConfirmedBy`). NET
  zeigt beiden, welche Zuordnungen dadurch wirksam werden und welche Freigaben Zugriff hinzugewinnen, auch noch nicht
  gültige. Bei einer Zuordnung, die eine zugelassene Quelle führt, lässt sich das Ende nur verlangen, wenn sie gerade
  abgelaufen oder `unconfirmed` ist oder die Quelle den Wert nicht mehr nennen darf. Liefert die Quelle danach, bleibt
  das Verlangen bestehen: Eine zweite Person bestätigt es, oder eine Person nimmt es zurück (`endWithdrawnBy`), und eine
  zweite bestätigt das (`endWithdrawalConfirmedBy`). Erst damit löscht NET das Verlangen.

Alles andere macht sie nur unwirksam: eine Sperre, das Verlangen einer einzelnen Person, der Ablauf, die
Außerbetriebnahme eines Objekts, der Entzug des Vertrauens und ein Wechsel der Führung. Das wirkt sofort und öffnet
nirgends Zugriff. Eine Angabe, die noch niemand bestätigt hat, darf eine Person allein zurücknehmen.

**Sperre durch eine Person:** Eine berechtigte Person darf eine Zuordnung allein sperren (`AssignmentBlock` in
`SPEC-049`). Keine Lieferung hebt eine Sperre auf, nur eine berechtigte Person mit Bestätigung durch eine zweite. Eine
Sperre und das Verlangen nach einem Ende sind Verengungen mit `origin = PERSON` (LH-FA-11.a).

**Keine Übertragung:** Eine Freigabe nennt Objekte, nie Adressen als Kennung eines Objekts. Erhält ein anderer Workload
eine frei gewordene Adresse, gilt für ihn keine Freigabe des bisherigen. Ein außer Betrieb genommenes Objekt wird nicht
wieder aktiv; ein neues mit demselben Namen hat eine neue `objectId` und keine Freigaben.

**Eskalation:** NET eskaliert (LH-FA-10) eine abgewiesene Lieferung, einen abgewiesenen Wert, eine Lücke und eine
Zuordnung, die mehrdeutig wird. Zu jeder Zuordnung, die nicht wirkt, zeigt es den Grund und die Zuordnung, die ihr im
Weg steht. Beendet eine Quelle eine Zuordnung, ist das der Normalfall, und NET zeigt es am Status der betroffenen
Freigaben. Verliert eine Freigabe dadurch auf einer Seite den letzten auflösbaren Teil, eskaliert NET auch das, je
Lieferung in einer Meldung.

**Komplexität:** O(n log n) in der Zahl der Einträge und der Zuordnungen, die sich mit ihnen überschneiden,
**Fehlermodi:** Abweisungen tragen die Codes aus §4 und werden auditiert.

**Grenzen:** NET erkennt nicht, ob eine zugelassene Quelle falsche Werte liefert. Der Verwaltungsbereich begrenzt den
Schaden. Eine Quelle, die ihren Stand nicht vollständig kennt, darf nicht mit `mode = FULL` liefern, weil jede fehlende
Zuordnung endet.

### LH-FA-01.b — Gültigkeit und Neubewertung

**Eingabe:** eine Zuordnung, deren Zustand sich geändert hat oder deren Frist abläuft. **Ausgabe:** neu bewertete
Freigaben, angestoßene Entzüge und offene Expositionen. **Schritte:**

1. **Ablauf bestimmen.** Eine Zuordnung läuft zum früheren dieser Zeitpunkte ab: `validUntil` oder, bei einer Quelle,
   `observedAt` der letzten Lieferung, die sie bestätigt hat, zuzüglich `maxAge` der Quelle. Meldet eine Quelle, dass
   sie nicht verfügbar ist, oder schweigt sie, läuft die Frist weiter.
2. **Vorwarnen.** Hat eine Quelle ihre Zuordnungen seit der Hälfte von `maxAge` nicht bestätigt, eskaliert NET
   (LH-FA-10) und nennt, wie viele Freigaben am Ablauf hängen.
3. **Feststellen.** NET prüft mindestens alle `NET_ASSIGNMENT_CHECK_INTERVAL` (`SPEC-053`) auf abgelaufene Zuordnungen
   und setzt `expiredAt` (`SPEC-049`). Unabhängig davon prüft jede Ableitung die Frist selbst, sodass eine abgelaufene
   Zuordnung auch vorher keinen neuen Bedarf begründet. Eine zurückgestellte Uhr belebt sie nicht wieder.
4. **Neu bewerten.** NET leitet jede Freigabe neu ab (LH-FA-02.b), deren letzte Auflösung die Zuordnung benutzt hat, und
   jede, deren neue sie benutzen kann. Dazu zählt jeder Weg vom Objekt zur Freigabe: das Objekt selbst, ein Workload,
   ein Dienst oder eine Zone darüber und jedes Objekt, das seinen Ort von ihm erbt. Ebenso leitet es jede Freigabe neu
   ab, die ein Verbot (LH-FA-03.b) oder eine geltende Anordnung (LH-FA-04.a) mit der geänderten Zuordnung trifft oder
   bisher traf, auch wenn das Objekt nicht zur Freigabe gehört. Was nicht mehr folgt, entfällt nach LH-FA-05.a. Die
   Freigabe bleibt bestehen und erscheint als nicht oder nur teilweise umgesetzt.
5. **Exposition zeigen.** Bis der Entzug verifiziert ist, gilt der alte Wert im Ziel als wirksam (LH-FA-05.a, „Wirksamer
   Umfang“). Gehört eine Adresse inzwischen einem anderen Objekt des Mandanten, zeigt NET, dass der Zugriff jetzt dieses
   trifft. Lässt sich der Entzug nicht sicher ausführen, eskaliert NET sofort.
6. **Wieder wirksam.** Wird eine Zuordnung erneut bestätigt oder wieder eindeutig, holt NET die Bedarfe gültiger
   Freigaben nach `SPEC-047`, „Nachholen“ nach. Eine neue Genehmigung ist nicht nötig, weil die Freigabe das Objekt
   nennt und der Wert im bestätigten Verwaltungsbereich liegt. Eindeutig wird eine Zuordnung nur, wenn die andere nach
   LH-FA-01.a, „Ende einer Zuordnung“ endet.

**Gescheiterte Neubewertung:** Scheitert die gemeinsame Transaktion, obwohl die Änderung etwas verengt, schreibt NET die
ganze Änderung am Objekt mit ihrem Protokolleintrag ohne die Bedarfe fest, auch neue Werte. An jeder geänderten
Zuordnung, an jeder, deren Zustand sich dadurch ändert, und an einem geänderten Objekt setzt es `derivationPending`.
Solche Zuordnungen begründen keinen Bedarf. Ob sie gemeldet sind, ändert der Vermerk nicht (`SPEC-049`). NET zeigt den
bisherigen Zugriff als offene Exposition, eskaliert und wiederholt die Ableitung; erst mit ihr endet der Vermerk. Einer
reinen Erweiterung geht nichts voraus, das offen bleiben könnte; sie wiederholt NET ganz.

**Entzug des Vertrauens:** Nimmt der Betreiber die Zulassung einer Quelle zurück, sind alle ihre Zuordnungen sofort
`BLOCKED`, ohne auf `maxAge` zu warten. Verengt er ihren Verwaltungsbereich, sind es die, die nicht mehr ganz darin
liegen. Vorher zeigt NET, welche Freigaben das trifft.

**Komplexität:** linear in der Zahl der Freigaben, die das Objekt betreffen, **Fehlermodi:** siehe „Gescheiterte
Neubewertung“.

**Grenzen:** Fällt eine Quelle länger als `maxAge` aus, verlieren alle Freigaben, die auf ihr beruhen, ihre Wirkung. Das
ist gewollt; der Betreiber wählt `maxAge` entsprechend. Zwischen einer Änderung im Netz und der Lieferung, die sie
nennt, kann eine Regel ein fremdes Objekt treffen, höchstens bis zum Ablauf und dem Entzug danach.

### LH-FA-02.a — Prüfung einer Kommunikationsberechtigung

**Eingabe:** eine beantragte oder geänderte Berechtigung (`SPEC-051`). **Ausgabe:** eine geprüfte Berechtigung in
Normalform, die genehmigt werden kann, oder eine Abweisung. **Schritte:**

1. **Form prüfen.** NET prüft Typen, Wertebereiche und die Kombinationen aus `SPEC-051`. Ein Verstoß ist
   `COMMUNICATION_INVALID` und nennt das Feld. NET korrigiert keinen Wert.
2. **Objekte prüfen.** Quelle und Ziel sind aktive Objekte des Mandanten. Nennt ein Objekt eine Umgebung, ist es die der
   Berechtigung. Keines ist von einer Quelle angelegt (`externalKey` in `SPEC-048`). Sonst gilt `COMMUNICATION_INVALID`.
3. **Normalform bilden.** Ports werden sortiert, und Überlappendes wird zusammengefasst. Folgen Angaben lückenlos
   aufeinander und ist mindestens ein Bereich mit verschiedenen Grenzen darunter, werden sie zu einem Bereich; sonst
   bleiben einzelne Ports einzeln. Das Ergebnis erlaubt genau dieselbe Kommunikation.
4. **Weite Angaben prüfen.** Jede weite Angabe nach der Tabelle unten steht ausdrücklich in der Berechtigung und liegt
   innerhalb der geltenden Grenzen (`SPEC-052`), sonst `COMMUNICATION_LIMIT_EXCEEDED`. Eine fehlende Angabe wird nie als
   „beliebig“ gelesen, außer beim Quellport.
5. **Vorlegen.** NET bestimmt den Umfang beider Seiten (`Extent` in `SPEC-051`) und zeigt ihn der genehmigenden Person:
   die Mitglieder, die Workloads, die sich einen Endpunkt mit ihnen teilen, und die Netze mit den bekannten Endpunkten
   darin. Dazu zeigt es jede weite Angabe und jede Seite, die Open NET nicht durchsetzt.
6. **Genehmigen.** Die Genehmigung gilt für diese Version und den vorgelegten Umfang (LH-FA-04.b). `approvedExtent` ist,
   was davon bei der letzten Genehmigung noch besteht; was seither hinzugekommen ist, gehört nicht dazu.

| Weite Angabe | Steht in der Berechtigung als |
| --- | --- |
| Beliebige Adresse | Endpunkt, dessen Netz `0.0.0.0/0` oder `::/0` ist |
| Netz | Endpunkt mit `extent = NETWORK` |
| Beliebiger Port | `destinationPorts = ANY` |
| Portbereich | ein `PortRange`, dessen Grenzen verschieden sind |
| Viele einzelne Ports | mehr als `NET_SINGLE_PORT_LIMIT` (`SPEC-077`) verschiedene einzelne Zielports in der ganzen Berechtigung |
| Beliebiges Protokoll | `protocol = any` |
| Künftige Mitglieder | `membership = FOLLOW` mit `limits` |

Nennt die Berechtigung einen Dienst als Kommunikation, zählt dessen `traffic` in der genannten Version, als stünde er in
ihr. Die Grenze für einzelne Ports gilt je Berechtigung. Verzichtet die Politik auf Genehmigungen, kann eine Person mehr
Ports über mehrere Berechtigungen freigeben; NET verhindert das nicht.

**Geänderte Berechtigung:** Eine Änderung, die Kommunikation hinzufügt, die Gültigkeit verlängert oder `limits` weitet,
ist eine Erweiterung und braucht eine neue Genehmigung; bis dahin gilt die bisherige Version. Eine reine Verengung gilt
sofort und steht im Verengungsprotokoll (LH-FA-11.a). Tauscht eine Änderung etwas aus, ist sie beides und braucht die
Genehmigung.

**Verengte Grenzen:** Die Grenzen sind eine Regel nach LH-FA-03.a; jede Fassung, die mehr zulässt als die geltende, ist
eine Erweiterung. Überschreitet eine bestehende Berechtigung nach einer Verengung die Grenzen, entfallen ihre Bedarfe
ganz, und NET zeigt sie mit `COMMUNICATION_LIMIT_EXCEEDED` als nicht umgesetzt. NET kürzt sie nicht. Die Vorschau nennt
sie vor der Aktivierung.

**Komplexität:** O(n log n) in der Zahl der Bereiche, **Fehlermodi:** Eine abgewiesene Berechtigung wird nicht
gespeichert und kann nicht genehmigt werden.

### LH-FA-02.b — Auflösung einer Kommunikationsberechtigung

**Eingabe:** eine genehmigte Berechtigung und die Zuordnungen des Mandanten. **Ausgabe:** je durchsetzender Seite die
aufgelöste Kommunikation, aus der NET die Bedarfe ableitet (LH-FA-05.a), und jeder Teil, der sich nicht auflösen lässt,
mit Grund. **Schritte:**

1. **Gültigkeit prüfen.** Die Freigabe gilt nach LH-FA-04.c. Sonst ist das Ergebnis leer, ebenso, wenn die Berechtigung
   mit ihrem `approvedExtent` die geltenden Grenzen (`SPEC-052`) überschreitet oder ein genanntes Objekt nicht mehr
   aktiv ist. Eine einmal abgelaufene Berechtigung lebt nicht wieder auf, auch nicht mit einer zurückgestellten Uhr.
2. **Mitglieder bestimmen.** Eine Zone oder ein Dienst steht für alle Workloads und Endpunkte, die ihm wirksam
   zugeordnet sind, bei einer Zone auch über einen Dienst. Es zählt nur, was `ACTIVE` ist und keine andere Umgebung als
   die der Berechtigung nennt. Das gilt für jedes Objekt auf dem Weg, also auch für den Dienst dazwischen und für jeden
   Endpunkt eines Workloads.
   - `FIXED`: Es zählen allein die in `approvedExtent.members`, die noch dazugehören.
   - `FOLLOW`: Die in `approvedExtent.members`, die noch dazugehören, zählen immer mit. Andere zählen, solange sie ganz
     in `limits` liegen und alle zusammen `maxMembers` nicht überschreiten. NET nimmt sie in der Reihenfolge ihres
     `validFrom`, bei Gleichstand der `objectId`, und hält sie in `followedMembers` fest; wer dort steht, geht neuen
     vor. Solange die Sperre für einen ungeprüften Mandanten gilt (LH-FA-04.b), nimmt NET kein neues auf. Sonst prüft es
     jedes neue Mitglied einzeln gegen die geltende Politik: Es zählt nicht, wenn eine Regel es über `environments` oder
     `objects` trifft und für eine `authority` mehr Personen verlangt, als `approvedBy` der Freigabe nennt (`SPEC-065`).
     Eine Regel ohne diese Bedingungen schließt kein Mitglied aus. Ein ausgeschlossenes zählt, sobald eine
     Rezertifizierung oder Änderung mit den verlangten Personen genehmigt ist. Einen Platz gibt ein Mitglied erst frei,
     wenn seine Zugehörigkeit nicht mehr gemeldet ist (`SPEC-049`).
3. **Werte bestimmen.** Für jedes Mitglied nimmt NET allein Zuordnungen in `EFFECTIVE`, bei Adressen nur die im
   `addressSpace` des Durchsetzungsorts (Schritt 6). Ein Selektor gilt nur in dem Teil einer Bindung, den seine
   Zuordnung nennt; sonst zählen die Adressen. NET wandelt einen Selektor nie selbst in Adressen um und löst keinen
   DNS-Namen auf.
   - **Netz:** Von einem Endpunkt mit `extent = NETWORK` zählt nur, was zugleich in `approvedExtent.networks` liegt, bei
     `FOLLOW` auch, was in `limits.addresses` und den Grenzen nach `SPEC-052` liegt. Wächst das Netz in der Zuordnung,
     wächst der Zugriff nicht mit.
   - **Geteilter Endpunkt:** Ist ein Endpunkt noch anderen Workloads als Mitglied gemeldet (`SPEC-049`), zählt er nur,
     wenn jeder davon jetzt nach Schritt 2 als Mitglied dieser Seite zählt oder in `approvedExtent.sharedWith` steht.
     Sonst träfe die Freigabe einen Workload, den niemand genehmigt hat; NET eskaliert das.

   Was hier und in Schritt 2 ausgelassen wird, zeigt NET mit `RESOLUTION_LIMIT_EXCEEDED` und dem Grund.
4. **Dienst anwenden.** Nennt die Berechtigung einen Dienst als Kommunikation, gilt die Schnittmenge aller seiner
   Versionen von der genannten bis zur geltenden, also was ununterbrochen zum Dienst gehört hat. Ein neuer Port des
   Dienstes verlangt eine neue Genehmigung der Berechtigung, auch einer, der gestrichen war und wiederkommt; ein
   entfallener entfällt sofort.
5. **Adressfamilien trennen.** Quelle und Ziel werden nur innerhalb derselben Adressfamilie verbunden. Steht eine Seite
   mit Adressen in der Regel und fehlt ihr für eine verlangte Familie eine, ist dieser Teil nicht auflösbar; die andere
   Familie ersetzt ihn nicht.
6. **Seiten bestimmen.** Die Quelle wird mit Egress an ihrem Durchsetzungsort durchgesetzt, das Ziel mit Ingress an
   seinem (`PLACEMENT` in `SPEC-049`). Ein Objekt mit `enforcement = EXTERNAL` hat keinen; NET zeigt seine Seite als
   nicht verwaltet. Sind beide Seiten `EXTERNAL`, ist die Berechtigung nicht umsetzbar. Fehlt einem Objekt mit `MANAGED`
   ein wirksamer Ort, ist dieser Teil nicht auflösbar.
7. **Übergeben.** Jeder aufgelöste Teil nennt Berechtigung und Version, die Versionen der benutzten Zuordnungen, Seite,
   Bindung und Teil, Quelle, Ziel, Protokoll und Ports. NET hält je Freigabe fest, welche Zuordnungen ihre letzte
   Auflösung benutzt hat. Haben sich die Zuordnungen bis zur Transaktion nach LH-FA-05.a geändert, beginnt die Auflösung
   neu.

**Nur enger, nie weiter:** Lässt sich ein Teil nicht auflösen, fehlt er mit `ASSIGNMENT_NOT_EFFECTIVE`, und die übrigen
Teile werden umgesetzt; der Umsetzungsstand nennt den fehlenden Teil (LH-FA-05.b). NET fasst Teile nur zusammen, wenn
das Ergebnis genau dieselbe Kommunikation erlaubt. Kann das Ziel eine Form nicht darstellen, weist die Prüfung nach
LH-FA-13.a, Schritt 6 den Bedarf ab; NET wählt keine andere Form.

**Rückverkehr:** `from` nennt, wer die Verbindung aufbaut. Die Gegenrichtung ist eine eigene Berechtigung. Antworten
sind nur über die Zustandsverfolgung des Ziels zulässig:

- Mit `expectsReply = true` braucht jede beteiligte Bindung die Fähigkeit `RETURN_TRAFFIC_STATEFUL` (`SPEC-003`), sonst
  weist NET den Bedarf ab. Es legt dafür keine Regel in Gegenrichtung an.
- Mit `expectsReply = false` ist die Fähigkeit nicht verlangt. Lässt das Ziel Antworten trotzdem zu (`returnTraffic =
  STATEFUL`), zeigt NET das vor der Genehmigung.

**Formen der Parameter:** Für `restrictions` und `portRanges` (`SPEC-001`) verwendet eine aufgelöste Kommunikation diese
Formen:

| Form | Verwendet, wenn |
| --- | --- |
| `PORT_RANGE` | ein `PortRange` mit verschiedenen Grenzen vorkommt |
| `SOURCE_PORT` | `sourcePorts` nicht `ANY` ist |
| `ANY_PORT` | `destinationPorts = ANY` bei einem Protokoll mit Ports, oder `protocol = any` |
| `ADDRESS_RANGE` | ein Adressbereich mehr als eine Adresse umfasst, aber nicht die ganze Familie |
| `ANY_ADDRESS` | ein Adressbereich die ganze Familie umfasst |
| `PROTOCOL_PARAMETER` | `icmp` steht |
| `DYNAMIC_TARGET` | ein Selektor steht, den das Ziel selbst auswertet |

**Komplexität:** linear in der Zahl der Paare aus Quell- und Zielwerten, **Fehlermodi:** Ein nicht auflösbarer Teil
begründet keinen Bedarf. NET zeigt ihn mit Objekt und Grund.

### LH-FA-03.a — Vorschau vor der Aktivierung einer Regel

**Eingabe:** eine geprüfte neue Version einer Regel, Priorität oder Zielabbildung und die genehmigten Freigaben, auch
die noch nicht gültigen. **Ausgabe:** die aktivierte Version oder eine Abweisung. **Schritte:**

1. NET leitet mit der geltenden und mit der neuen Version ab, welchen Zugriff jede Freigabe für sich allein begründet,
   und dazu den zusammengeführten Sollzustand. Es zeichnet nichts davon auf.
2. Es vergleicht beide Ableitungen und nennt die betroffenen Freigaben und jede Erweiterung. Eine Erweiterung liegt vor,
   wenn der Zugriff einer einzelnen Freigabe oder der zusammengeführte Sollzustand wächst, auch wenn eine andere
   Freigabe den neuen Bereich schon abdeckt. Bei Quellen (`SPEC-050`), Grenzen (`SPEC-052`), Zielabbildungen
   (`SPEC-126`) und Verboten (`SPEC-127`) liegt sie auch vor, wenn die Version mehr zulässt, ohne dass sich jetzt ein
   Zugriff ändert.
3. Ohne Erweiterung wird die Version aktiviert. Mit Erweiterung braucht sie die Genehmigung nach LH-FA-04.b.
4. Hat sich seit Schritt 1 etwas geändert, wovon die Ableitung abhängt, also eine Freigabe, eine Zuordnung oder eine
   andere Regel, Priorität, Zielabbildung, Quelle oder Grenze, wiederholt NET die Schritte 1 und 2 in der Transaktion
   der Aktivierung. Ergibt sich dabei ohne Genehmigung eine Erweiterung, gilt Schritt 3. Eine erteilte Genehmigung deckt
   nur, was ihre Vorlage zeigt: Jede jetzige Erweiterung, die einer einzelnen Freigabe und die des Sollzustands, muss
   dort mit Freigabe, Protokoll, Port, Richtung, Durchsetzungsort, Mitgliedern und Adressen stehen. Weniger als
   vorgelegt ist gedeckt. Andere Mitglieder und Adressen einer genannten Freigabe hindern die Deckung nur dann nicht,
   wenn sie allein aus geänderten Zuordnungen stammen, weil sie der Freigabe dann folgen. Sonst gilt `APPROVAL_STALE`
   (LH-FA-04.b, Schritt 6).

**Neue und geänderte Freigaben:** Wird eine Freigabe oder ihre Erweiterung nach der Vorlage wirksam und erweitert die
Version sie über das Vorgelegte hinaus, ist das nicht gedeckt, und NET legt die Version neu vor. Kommen ständig solche
Freigaben hinzu, kann sich das wiederholen; die nötigen Personen entscheiden dann kurz nacheinander über dieselbe
Vorlage.

**Komplexität:** linear in der Zahl der betroffenen Freigaben, **Fehlermodi:** Ist die Wirkung nicht bestimmbar, wird
die Version nicht aktiviert.

### LH-FA-03.b — Kundenregeln und Zielabbildung

**Eingabe:** eine neue Fassung einer Zielabbildung (`SPEC-126`), einer Kundenregel oder der Rangfolge (`SPEC-127`).
**Ausgabe:** eine geprüfte Fassung für die Vorschau nach LH-FA-03.a oder eine Abweisung. **Schritte:**

1. **Lesen.** Eine Fassung besteht allein aus Daten in der Form dieser Abschnitte. Ein unbekanntes Feld, ein fehlendes
   Pflichtfeld oder ein falscher Typ ist `RULE_INVALID` (`SPEC-130`) und nennt die Stelle. Es gibt keine Ausdrücke,
   Platzhalter oder Verweise auf Code. NET wertet keinen Text aus; was wie ein Ausdruck aussieht, ist ein gewöhnlicher
   Wert.
2. **Gegen das Ziel prüfen.** Jede Klasse, Form und Zusatzangabe muss das Netzwerkprofil des Adapters und die geltende
   Fassung jeder genannten Bindung zulassen, bei einer Ablösung die vorgelegte (`SPEC-126`). Sonst gilt `RULE_INVALID`,
   bei einer Form ohne Nachweis `CAPABILITY_NOT_EVIDENCED`.
3. **Widersprüche suchen.** NET vergleicht die neue Fassung mit allen geltenden Kundenregeln („Widerspruch“). Bleibt
   einer ohne Entscheidung, gilt `RULE_CONFLICT` (`SPEC-131`), und NET nennt beide Regeln und worin sie sich
   widersprechen.
4. **Vorschau.** Es folgt LH-FA-03.a. Bis zur Aktivierung gilt die bisherige Fassung unverändert.

**Was eine Kundenregel kann:**

- **Verbieten (`FORBID`):** Kommunikation, die sie trifft, begründet keinen Bedarf, auch wenn eine Freigabe sie erlaubt.
  Ein Verbot geht jeder Freigabe vor, und keine andere Regel hebt es auf. So kann ein Kunde die Grenzen nach `SPEC-052`
  enger fassen.
- **Angaben setzen (`SET`):** Sie bestimmt Zusatzangaben und Rangbereich der Zielregeln. Was diese erlauben, ändert sie
  nicht.

Erlauben kann eine Kundenregel nichts. Das kann allein eine Freigabe.

**Treffen:** NET prüft jeden aufgelösten Teil einer Berechtigung (LH-FA-02.b, Schritt 7) einzeln, zerlegt in je eine
Quelle, ein Ziel und eine Angabe zu Protokoll und Ports.

- Ein **Verbot** trifft, sobald sich beide überschneiden. Für die Seiten gilt „Überschneidung“ aus `SPEC-109`; statt der
  dort festgehaltenen Endpunkte zählt, was `heldMembers` festhält (`SPEC-127`). NET schneidet nichts heraus: Umfasst ein
  genehmigter Portbereich einen verbotenen Port, entfällt der ganze Bereich. Der Teil erscheint mit `RULE_FORBIDS`
  (`SPEC-132`), der Regel und ihrer Version als nicht umgesetzt.
- Eine Regel mit **`SET`** trifft nur, wenn der Teil ganz in ihrer Bedingung liegt.
- Vor jeder Genehmigung einer Berechtigung zeigt NET, was ein Verbot davon aufhält.

**Widerspruch:** Zwei Regeln mit `SET` widersprechen sich, wenn sie für dieselbe Zusatzangabe oder den Rangbereich
Verschiedenes verlangen und denselben Teil treffen können.

- Ausgeschlossen ist das nur bei einem Merkmal, das keine Zuordnung ändern kann: verschiedene Umgebungen, Richtungen,
  Adressfamilien, Bindungen oder Teile einer Bindung oder sich nicht überschneidende Protokolle oder Ports. Verschiedene
  Objekte schließen es nicht aus, weil sie einander enthalten oder später gemeinsame Mitglieder haben können. Eine
  Fassung, die gilt, kann so nicht nachträglich widersprüchlich werden.
- Die Rangfolge entscheidet, wenn sie beide Regeln nennt: Die frühere gilt. Nennt sie eine nicht, bleibt der
  Widerspruch. Weder Alter noch Genauigkeit entscheidet.
- Eine Regel geht der Vorgabe der Zielabbildung immer vor. Das ist kein Widerspruch.
- Eine Schutzmaßnahme (LH-FA-04.a) bleibt immer möglich. Sie hängt von keiner Kundenregel ab.

**Mehrere Freigaben in derselben Zielregel** können sich nicht widersprechen: Alles, was eine Regel im Ziel ausmacht,
geht in ihre Kennung ein (`SPEC-128`). Bedarfe mit verschiedenen Zusatzangaben ergeben verschiedene Regeln.

**Wirkung des Ziels:** Alle Regeln, die NET anlegt, erlauben etwas oder nichts; keine verbietet. Untereinander ist ihre
Wirkung deshalb die Summe, auch bei `PRIORITY`. Gegenüber fremden Regeln zählt dort der Rang; das prüft NET nach
LH-FA-06.b, Schritt 6 und LH-FA-09.c. Ein Adapter löst keinen Widerspruch auf: Er erhält nur entschiedene Werte.

**Aktivieren:** In der Transaktion der Aktivierung setzt NET an der Fassung `derivationPending` und erhöht den Zähler
nach LH-FA-04.a, Schritt 6, „Gleichzeitige Ableitung“, damit keine früher begonnene Ableitung etwas Verbotenes
festschreibt. Nach dieser Transaktion leitet es jede betroffene Freigabe neu ab und zeichnet nach LH-FA-06.b auf; erst
dann löscht es den Vermerk. Bis zum verifizierten Entzug zeigt es verbotenen Zugriff als offene Exposition. Nach einem
Abbruch setzt es das fort. Die Vorschau nennt auch Zugriff, den eine Anordnung bisher bestehen ließ (`leftOpen` in
`SPEC-109`) und der mit einer anderen Zielregel unter ihre Sperre fällt. Wechselt nur die Zielregel und nicht die
erlaubte Kommunikation, bleibt die bisherige bestehen, bis die neue verifiziert ist (LH-FA-06.b, Schritt 2).

**Nachvollziehen:** Jeder erfasste Bedarf nennt die Fassungen der Zielabbildung, der Rangfolge und jeder Regel, die ihn
bestimmt haben (`versions` in `SPEC-107`). NET bewahrt jede Fassung so lange auf wie die Nachweise, die sie nennen
(LH-FA-10.d).

**Komplexität:** quadratisch in der Zahl der Regeln mit `SET`, bei der Ableitung linear in der Zahl der Regeln je Teil,
**Fehlermodi:** Eine abgewiesene Fassung ändert nichts. Trifft eine Regel wegen einer fehlenden Zuordnung nicht
feststellbar, gilt ein Verbot als treffend und `SET` als nicht treffend.

**Grenzen:**

- Ein Verbot entfernt nur, was NET verwaltet. Es legt im Ziel keine sperrende Regel an; eine fremde Regel kann dieselbe
  Kommunikation weiter erlauben (LH-FA-09.c).
- Ausnahmen von einem Verbot gibt es nicht. Wer eine braucht, fasst das Verbot enger. Das ist eine Erweiterung nach
  LH-FA-03.a.

### LH-FA-04.a — Notfallentzug

**Eingabe:** eine Freigabe oder Ressource und die Anordnung einer dafür berechtigten Person. **Ausgabe:** die beendete
Freigabe und eine Schutzmaßnahme. **Schritte:**

1. NET prüft die Berechtigung, legt je betroffener Ressource eine Anordnung mit eigener zufälliger Kennung an
   (`SPEC-109`) und auditiert sie. Nennt die Person eine Freigabe, sind das alle Ressourcen, deren Bedarfe auf ihr
   beruhen. Jede Anordnung wird einzeln aufgehoben. Eine Anordnung kann auch eine Ressource nennen, die es noch nicht
   gibt.
2. Es beendet die Freigabe, lässt deren Bedarfe entfallen und erfasst in derselben Transaktion einen Bedarf mit
   `protective = true` (`open-iam:SPEC-676` Nr. 3), auch wenn für die Ressource ein Konflikt besteht. Seine `priority`
   liegt über der jedes anderen Bedarfs; Kundenregeln können diesen Wert nicht vergeben. Je Ressource führt NET
   höchstens einen solchen Bedarf und fasst mehrere Anordnungen darin zusammen. Was er entzieht, sagt „Form der
   Schutzmaßnahme“.
3. Unmittelbar nach dieser Transaktion erteilt NET für jede Ressource, die ganz entfernt werden soll oder die danach
   kein anderer Bedarf mehr verlangt, die Löschvorgabe nach LH-FA-05.a, Schritt 3. Dasselbe gilt nach jeder Transaktion,
   die eine bestehende Schutzmaßnahme auf `ABSENT` ändert. Gibt es zu ihr noch keinen Eigentumsnachweis, erteilt NET
   sie, sobald einer vorliegt. NET holt sie auch nach einem Abbruch nach: Sie steht aus, solange die Schutzmaßnahme mit
   `ABSENT` lebt, `ResourceView.removalRelease` sie nicht nennt und das Löschen nicht verifiziert ist. Taucht die
   Ressource später wieder auf, steht sie erneut aus. Für eine Klasse mit `absenceGrants = true` gilt dieser Schritt
   nicht, weil das Löschen Zugriff öffnen kann.
4. Der Zugriff gilt als offen, bis der Entzug verifiziert ist. Hält die BLF den Entzug auf, eskaliert NET (LH-FA-10).
5. Eine Anordnung gilt, bis eine berechtigte Person sie aufhebt. Verlangt eine gültige Freigabe, was die Anordnung
   einschränkt, ist die Aufhebung eine Erweiterung und braucht die Genehmigung nach LH-FA-04.b. Bei jeder neuen Freigabe
   für die Ressource zeigt NET, dass die Schutzmaßnahme sie aufhält.
6. Die Anordnung sperrt auch dieselbe Kommunikation über eine andere Regel. NET hält in `blocked` fest, was sie sperrt
   (`SPEC-109`). Solange sie gilt, zeichnet es in keiner Bindung des Mandanten erlaubenden Inhalt auf, der sich damit
   überschneidet, in keiner Regel, auch nicht nach einer geänderten Zuordnung oder wenn er nur aus der gesperrten Regel
   in eine andere wandert. Einträge, die sich nicht überschneiden, bleiben möglich; lässt sich beides nicht trennen,
   entfällt der ganze Bedarf. Der Umsetzungsstand nennt dafür `MEASURE`, und die genehmigende Person sieht es vorher.
   - **Noch nicht verifiziert:** Überschneidet sich bei der Anordnung ein aufgezeichneter Inhalt einer anderen Regel,
     den noch keine Lesung im Ziel bestätigt hat, lässt NET ihn in derselben Transaktion entfallen und führt ihn als
     `MEASURE`. Eine neue Sollversion der Regel macht einen schon bestätigten Inhalt nicht wieder unbestätigt.
   - **Schon verifiziert:** Erlaubt eine andere Regel denselben Zugriff bereits, zeigt NET sie der anordnenden Person
     und bietet an, sie mit zu sperren. Ohne ihre Entscheidung bleibt sie bestehen, und NET sagt, dass der Zugriff
     darüber offen ist. Es hält den belassenen Inhalt in `leftOpen` fest (`SPEC-109`) und nimmt ihn von der Sperre aus,
     solange er in derselben Regel unverändert verlangt ist. Entfällt er, gilt die Sperre auch für ihn.
   - **Gleichzeitige Ableitung:** Jede Anordnung und Aufhebung erhöht in ihrer Transaktion einen Zähler je Mandant. Eine
     Ableitung liest ihn zu Beginn und sperrt ihn in der Transaktion, in der sie erlaubenden Inhalt aufzeichnet. Hat er
     sich geändert, beginnt sie neu.
   - **Hilfsobjekte** (LH-FA-07.a) erhalten keine eigene Anordnung. Sie folgen ihrer Regel, auch in der Löschreihenfolge
     nach LH-FA-06.b, Schritt 3. Sperrt eine Anordnung nur einzelne Gegenseiten der Regel, nennt sie die Regel, und ihr
     Bedarf entzieht diese im Hilfsobjekt. Entzieht NET statt einzelner Inhalte die ganze Ressource, ist das immer die
     Regel, nie das Hilfsobjekt.

**Form der Schutzmaßnahme** (`open-iam:SPEC-675` Nr. 2):

- **Ganze Ressource:** Der Bedarf verlangt `ABSENT`.
- **Einzelne Inhalte:** Der Bedarf nennt in `absentEntries` die Einträge und in `absentMembers` die Mitglieder, die
  fehlen sollen, mit `presence = PRESENT`. Das geht nur, wenn die Klasse die Operation dafür freigibt, das Feld `UNION`,
  nicht `secret` und nicht das Feld nach `partField` ist und das Entfernen keinen Zugriff öffnet: Das Feld trägt
  `removalGrants = NEVER`, bei Mitgliedern die Klasse `memberRemovalGrants = NEVER`. Bei `LAST` hielte die
  BLF einen öffnenden Rest zurück, und der verbotene Zugriff bliebe (`open-iam:SPEC-676` Nr. 3). Je Feld nennt der
  Bedarf alle Einträge, die die geltenden Anordnungen zusammen entziehen. NET prüft das vor der Transaktion aus Schritt
  2. Fehlt eine Voraussetzung, entzieht es die ganze Ressource. Endet der Auftrag für einzelne Inhalte mit
  `CAPABILITY_MISSING`, weil der Nachweis der Operation fehlt, ändert NET die Schutzmaßnahme auf `ABSENT`, sobald es das
  liest; danach gilt Schritt 3. Die anordnende Person erfährt schon bei der Anordnung, dass das auch andere Freigaben
  der Ressource treffen kann. Bei `absenceGrants = true` wechselt NET nicht, weil das Leeren der Ressource dieselbe
  Operation braucht. Ein Bedarf für einzelne Inhalte hält die Ressource nicht am Leben; entfällt ihr letzter anderer
  Bedarf, gilt LH-FA-05.a.
- **Ganze Ressource bei `absenceGrants = true`:** Einen Bedarf mit `ABSENT` erfasst NET hier nicht. Es ersetzt in der
  Transaktion aus Schritt 2 alle Bedarfe der Ressource, auch eine Schutzmaßnahme für einzelne Inhalte, durch einen
  einzigen ohne erlaubende Inhalte (LH-FA-05.a) und leitet keinen anderen für sie ab, solange die Anordnung gilt. Das
  Leeren öffnet nichts, weil NET allein leerbare Klassen annimmt (LH-FA-13.a, Schritt 3).
- **Ohne nachgewiesenen Entzug:** Endet der Entzug der ganzen Ressource mit `CAPABILITY_MISSING`, bei `absenceGrants =
  true` auch der einzelner Inhalte, bleibt die Anordnung bestehen. NET sagt der anordnenden Person, dass sie nicht
  wirkt, und eskaliert sofort; der Betreiber sperrt den Zugriff im Ziel.
- **Hinweis an den Betreiber:** Bei jeder Eskalation eines nicht verifizierten Entzugs sagt NET dem Betreiber, dass er
  am Ziel feststellt, welche Einträge noch Zugriff geben, weil der Bestand von NET das nicht sicher sagt. Es warnt
  davor, die Regel im Ziel zu leeren, wenn der Connector das Öffnen dadurch nicht ausschließt (LH-FA-13.a, Schritt 3,
  „Leer im Ziel“), und davor, sie zu löschen, wenn ihre Klasse `absenceGrants = true` trägt.
- **Noch nicht vorhandene Ressource bei `absenceGrants = true`:** NET legt sie nicht an. Es sagt der anordnenden Person,
  dass die Anordnung bis zu einer Freigabe nichts sperrt und dass der Workload ohne diese Regel offen sein kann, und
  führt die Anordnung so lange als noch nicht wirksam. Verlangt später eine Freigabe die Ressource, erfasst NET für sie
  nur den Bedarf ohne erlaubende Inhalte. So entsteht die Isolation, aber kein Zugriff.

**Komplexität:** linear in der Zahl der betroffenen Ressourcen, **Fehlermodi:** Ohne Berechtigung ändert sich nichts.

### LH-FA-04.b — Antrag und Genehmigung

**Eingabe:** ein Antrag (`SPEC-064`) und die geltende Genehmigungspolitik (`SPEC-063`). **Ausgabe:** der wirksam
gewordene Gegenstand des Antrags, bei einer Berechtigung eine Freigabe (`SPEC-065`), oder ein ohne Wirkung geschlossener
Antrag. **Schritte:**

1. **Beantragen.** Eine dafür berechtigte Person nennt Gegenstand, Zweck und verantwortliche Stelle. NET prüft den
   Gegenstand nach seinem Verfahren, eine Berechtigung nach LH-FA-02.a, eine Regel, Quelle oder Grenze nach LH-FA-03.a.
   Ein ungültiger Gegenstand ergibt keinen Antrag.
2. **Anforderung bestimmen.** NET bestimmt aus der Politik, welche Personen genehmigen müssen und welche Fristen
   höchstens gelten. Überschreitet eine Berechtigung sie, gilt `GRANT_VALIDITY_EXCEEDED`; NET kürzt nichts selbst.
3. **Vorlegen.** NET hält in einer Vorlage (`Presentation`) fest, was genehmigt werden soll: den Gegenstand mit Zweck
   und verantwortlicher Stelle, bei einer Änderung den Unterschied zur geltenden Version, bei einer Berechtigung den
   Umfang nach LH-FA-02.a, Schritt 5 und ihre Wirkung nach den geltenden Regeln, Quellen und Grenzen, bei einer Regel,
   Quelle oder Grenze die Wirkung nach LH-FA-03.a, und die Anforderung. Eine Vorlage ändert sich nie. Ändert jemand
   irgendetwas am Antrag, zählt diese Person zu `contributors`, alle Genehmigungen verfallen, und NET legt neu vor.
4. **Entscheiden.** Jede Entscheidung gilt für genau eine Vorlage. NET nimmt eine Genehmigung nur an, wenn die Person
   die Berechtigung ihrer Gruppe hat, sonst `APPROVAL_NOT_AUTHORIZED`, und weder den Antrag gestellt hat noch in
   `contributors` steht, sonst `FOUR_EYES_VIOLATION`. Je Vorlage zählt eine Person einmal und in einer Gruppe. Eine
   technische Identität genehmigt nie. Wann zwei Identitäten dieselbe Person sind, sagt LH-FA-13.a, „Zwei Personen“. Bis
   zur letzten Genehmigung darf jede Person ihre eigene zurücknehmen.
5. **Ablehnen.** Die Ablehnung einer Person, die genehmigen dürfte, schließt den Antrag. Zurückziehen darf ihn, wer ihn
   gestellt hat. Eine schon geltende Version bleibt davon unberührt, außer bei einer Rezertifizierung (LH-FA-04.d).
6. **Wirksam machen.** Mit der letzten nötigen Genehmigung prüft NET in einer Transaktion erneut, in dieser Reihenfolge:
   - Ist der Gegenstand nach seinem Verfahren nicht mehr gültig, etwa weil Grenzen verengt sind oder ein genanntes
     Objekt `RETIRED` ist, oder überschreitet eine Berechtigung die Fristen der geltenden Politik
     (`GRANT_VALIDITY_EXCEEDED`), wird der Antrag mit `INVALID` und dem Code dieses Verfahrens geschlossen.
   - Verlangt die geltende Politik mehr, als erfüllt ist, gilt eine andere Version als `baseVersion`, ist die Wirkung
     einer Regel, Quelle oder Grenze nach LH-FA-03.a, Schritt 4 nicht gedeckt, oder hat eine seit der Vorlage aktivierte
     Regel, Quelle oder Grenze die Wirkung einer Berechtigung über die vorgelegte hinaus erweitert, gilt
     `APPROVAL_STALE`: Alle Genehmigungen verfallen, und NET legt neu vor.
   - Sonst wird der Gegenstand in dieser Transaktion wirksam, und der Antrag ist geschlossen.

**Höchstens die Vorlage:** Wirksam wird nie mehr, als die Vorlage nennt. Bei einer Berechtigung ist das der vorgelegte
Umfang, soweit er noch besteht. Ein neues Mitglied, ein neuer geteilter Workload oder ein größeres Netz macht die
Genehmigung deshalb nicht ungültig, gehört aber auch nicht dazu; unter `FOLLOW` gelten für neue Mitglieder die
vorgelegten `limits` (LH-FA-02.b, Schritt 2).

**Audit:** Antrag, Vorlage, jede Entscheidung und ihre Rücknahme, das Wirksamwerden und jedes Schließen auditiert NET in
der Transaktion, in der sie geschehen, mit Mandant, Person, Antrag, Fassung der Politik und Korrelation. Dasselbe gilt
für Verengung, Widerruf und jedes Ende einer Freigabe sowie für jede Rezertifizierung. Lässt sich das Audit nicht
schreiben, wird keine Erweiterung wirksam.

**Ohne genehmigende Person:** Verlangt die Politik für eine Berechtigung keine Genehmigung, durchläuft der Antrag
dieselben Schritte ohne Schritt 4. NET hält fest, welche Fassung der Politik das zuließ.

**Ablauf:** Ein Antrag, der nach `NET_APPROVAL_REQUEST_MAX_AGE` (`SPEC-066`) nicht entschieden ist, wird ohne Wirkung
geschlossen; für eine Rezertifizierung gilt stattdessen `recertifyBy`. Dasselbe gilt, wenn die Berechtigung beim
Wirksamwerden schon abgelaufen wäre. Liegt `validFrom` in der Vergangenheit, gilt sie ab der Genehmigung.

**Ungeprüfter Mandant:** Welche Genehmigungen nach einem Restore weiter zählen, sagt LH-FA-11.a, Schritt 5. Ältere
verfallen, und NET legt neu vor. Die wiederhergestellte Politik kann schwächer sein als die zuletzt geltende, auch ohne
dass ein Eintrag das belegt. Ist der Vergleich nach LH-FA-11.a, Schritt 3 nicht abgeschlossen oder der Mandant
ungeprüft, wird deshalb kein Antrag wirksam, bis seit dieser Feststellung ein Antrag mit `POLICY` wirksam geworden ist;
er führt eine neue Fassung ein oder behält die geltende bei. Die Sperre gilt auch, solange ein unbekannter Eintrag mit
`APPROVAL_POLICY` nicht entschieden ist, gleich wann er bekannt wurde. Ausgenommen sind:

- der Antrag mit `POLICY` selbst;
- eine Rezertifizierung. Sie setzt `recertifyBy` dann höchstens auf den Zeitpunkt der letzten Bestätigung zuzüglich
  `NET_RECERTIFICATION_NOTICE`, verkürzt es aber nie. NET eröffnet sofort die nächste.

Andere Anträge bleiben mit ihren Genehmigungen offen, soweit diese nach LH-FA-11.a, Schritt 5 zählen. Endet die Sperre,
wiederholt NET für sie Schritt 6.

**Gegenstände:** Das Verfahren gilt für jede Genehmigung, die diese Spezifikation nach LH-FA-03 oder LH-FA-04 verlangt.
Regelt ein Verfahren selbst, dass eine zweite Person bestätigt, etwa bei einer Zuordnung (LH-FA-01.a) oder einer
Zielbindung (LH-FA-13.a), ist das kein Antrag, und die Politik ändert daran nichts.

**Komplexität:** linear in der Zahl der Regeln der Politik und der Größe des Umfangs, **Fehlermodi:** Scheitert die
Transaktion in Schritt 6, ist nichts wirksam, und der Antrag bleibt offen.

**Grenze:** Ob eine Person die Berechtigung ihrer Gruppe hat, prüft NET bei ihrer Entscheidung. Verliert sie sie danach,
zählt ihre Genehmigung für diese Vorlage weiter, höchstens bis zum Ablauf des Antrags.

### LH-FA-04.c — Geltung, Änderung und Ende einer Freigabe

**Eingabe:** eine Freigabe und ein Zeitpunkt, eine Änderung oder ein Widerruf. **Ausgabe:** die geltende Version oder
das Ende der Freigabe mit den entfallenen Bedarfen (LH-FA-05.a).

**Geltung:** Eine Freigabe begründet Bedarfe, solange alle Bedingungen zugleich zutreffen. Jede Ableitung prüft sie
selbst:

- `endedAt` fehlt.
- Der Zeitpunkt liegt in `validFrom` bis vor `validUntil` der genehmigten Version.
- Der Zeitpunkt liegt vor `recertifyBy`.

**Ausstehende Ableitung:** Solange `derivationPending` gesetzt ist, ruhen die erweiternden Aufträge jeder Bindung, an
der die Freigabe Bedarfe hat (`NET_DERIVATION_PENDING` in `SPEC-037`). Das gilt für eine verengte und eine beendete
Freigabe gleich. Entzüge laufen weiter, auch die anderer Freigaben.

**Rückfrage der BLF:** Die Antwort gilt für eine ganze Sollversion, und eine Verneinung verwirft auch deren Entzüge.
Eine Sollversion trägt auch mit, was ältere derselben Ressource ändern und noch nicht verifiziert ist. NET verneint
deshalb nur, wenn sie etwas hinzufügt oder so mitträgt, das keine geltende Freigabe mehr begründet, und mit ihr kein
Entzug verworfen würde. Das ist der Fall, wenn weder sie selbst einen Entzug enthält noch eine ältere Sollversion
derselben Ressource, deren Entzug noch nicht verifiziert ist. Sonst bejaht NET; den hinzugefügten Teil hält die Ursache
nach `SPEC-037` zurück. Trifft die Rückfrage auf eine erreichte Frist, stößt NET das Ende der Freigabe sofort an.

**Ende:** NET prüft mindestens alle `NET_GRANT_CHECK_INTERVAL` (`SPEC-070`), ob `validUntil` oder `recertifyBy` erreicht
ist, und setzt dann `endedAt`. Auch jede Änderung, Genehmigung und Rezertifizierung prüft das in ihrer Transaktion
zuerst: Ist eine Frist erreicht, beendet sie die Freigabe und scheitert mit `GRANT_ENDED`. Das Ende ist endgültig; eine
zurückgestellte Uhr, eine spätere Genehmigung oder eine neue Fassung der Politik belebt die Freigabe nicht wieder. Wer
den Zugriff weiter braucht, beantragt eine neue Berechtigung.

**Widerruf:** Eine berechtigte Person beendet eine Freigabe allein und sofort, auch die Person, die sie beantragt hat.
Das ist ein vorzeitiges Ende und eine Verengung (LH-FA-11.a). Soll der Zugriff auch dann enden, wenn andere Freigaben
ihn begründen, ist der Notfallentzug nötig (LH-FA-04.a); NET sagt das beim Widerruf und nennt diese Freigaben.

**Änderung:** Was eine Erweiterung ist, sagt LH-FA-02.a, „Geänderte Berechtigung“.

- Eine reine Verengung setzt eine berechtigte Person allein in Kraft. `recertifyBy` ändert sich nicht.
- Eine Erweiterung, auch eine Verlängerung, ist ein Antrag nach LH-FA-04.b. Bis zur Genehmigung gilt die bisherige
  Version unverändert, auch ihr Ablauf. Mit der Genehmigung ersetzt die neue Version sie in einer Transaktion.
  `recertifyBy` beginnt nur neu, wenn mindestens eine Person genehmigt hat; verlangte die Politik niemanden, bleibt es.
- Je Freigabe ist höchstens ein Antrag auf Änderung offen. Eine Verengung während dieser Zeit ändert die geltende
  Version; der Antrag wird deshalb neu vorgelegt (LH-FA-04.b, Schritt 6) und zeigt, dass er die Verengung wieder
  aufheben würde.
- Endet die Freigabe, schließt das in derselben Transaktion ihre offenen Anträge. Ein späterer Antrag darauf scheitert
  mit `GRANT_ENDED`.

**Reihenfolge:** Genehmigung, Änderung, Widerruf und Ablauf derselben Freigabe laufen nacheinander. Wird ein Widerruf
gleichzeitig mit einer Genehmigung verarbeitet, bleibt die Freigabe in jeder Reihenfolge beendet.

**Fehlermodi:** Scheitert die gemeinsame Transaktion aus Ende oder Verengung und entfallenen Bedarfen, schreibt NET die
Änderung an der Freigabe mit ihrem Protokolleintrag allein fest und setzt `derivationPending`. Es zeigt den bisherigen
Zugriff als offene Exposition, eskaliert und wiederholt die Ableitung. Erst mit ihr endet der Vermerk.

**Komplexität:** linear in der Zahl der Bedarfe der Freigabe.

**Grenze:** Eine Sollversion, die NET wegen eines Entzugs bejaht, kann den hinzugefügten Teil noch öffnen, bis das Ende
festgeschrieben (`NET_GRANT_CHECK_INTERVAL`) und die Ursache gesetzt ist (`NET_HOLD_RECONCILE_INTERVAL`). NET zeigt ihn
als offene Exposition und entzieht ihn mit der nächsten Ableitung.

### LH-FA-04.d — Rezertifizierung

**Eingabe:** eine Freigabe, deren `recertifyBy` näher rückt. **Ausgabe:** eine neue Frist oder das Ende der Freigabe.
**Schritte:**

1. **Ankündigen.** `NET_RECERTIFICATION_NOTICE` (`SPEC-069`) vor `recertifyBy`, bei einer kürzeren Frist nach deren
   Hälfte, eröffnet NET einen Antrag mit `RECERTIFICATION` als Gegenstand und benachrichtigt die verantwortliche Stelle.
   Scheitert die Zustellung, gilt LH-FA-10; die Frist läuft weiter. Eine berechtigte Person kann ihn auch früher
   eröffnen.
2. **Vorlegen.** Die Vorlage zeigt Zweck, Umfang und Ablauf, dazu die Mitglieder, die seit der Vorlage der letzten
   Entscheidung nach `FOLLOW` hinzugekommen oder von der Politik ausgeschlossen sind, den Umsetzungsstand und jede
   Abweichung von der geltenden Politik. Lässt die Politik inzwischen nur eine kürzere oder keine unbefristete
   Gültigkeit mehr zu, hindert das die Bestätigung nicht, weil sie `validUntil` nicht ändert; `GRANT_VALIDITY_EXCEEDED`
   gilt hier nicht.
3. **Entscheiden.** Es gelten LH-FA-04.b, Schritte 4 und 6, und die Anforderung, die die geltende Politik an einen
   Antrag auf dieselbe Berechtigung mit ihren jetzigen Mitgliedern stellt, auch mit denen, die nur die Politik
   ausschließt (LH-FA-02.b, Schritt 2), mindestens aber eine Person. Eine Verengung seit der Vorlage macht die
   Bestätigungen nicht ungültig. Als Antragsteller zählt, wer die geltende Version beantragt hat oder in deren
   `contributors` stand. Diese Personen bestätigen den Bedarf nicht selbst.
4. **Bestätigen.** `recertifyBy` wird der Zeitpunkt der letzten Bestätigung zuzüglich der Frist `recertifyEvery`, die
   für diese Berechtigung gilt. Umfang, Version und `validUntil` ändern sich nicht. Wer mehr oder länger braucht, stellt
   einen Antrag auf Änderung; wer weniger braucht, verengt zuerst.
5. **Ablehnen.** Die Ablehnung einer Person, die bestätigen dürfte, beendet die Freigabe sofort. Das ist ein vorzeitiges
   Ende (LH-FA-11.a).
6. **Versäumen.** Ist bis `recertifyBy` nicht entschieden, endet die Freigabe nach LH-FA-04.c. Eine Nachfrist gibt es
   nicht.

**Komplexität:** linear in der Zahl der fälligen Freigaben, **Fehlermodi:** Ist NET bei Fälligkeit nicht in Betrieb,
endet die Freigabe mit der ersten Prüfung danach. Bis dahin besteht der Zugriff im Ziel; NET zeigt ihn als offene
Exposition.

### LH-FA-05.a — Aufzeichnen und Entfall von Bedarfen

**Eingabe:** eine geänderte, beendete oder neue Freigabe oder eine geänderte Zuordnung (LH-FA-01.b). **Ausgabe:**
erfasste und entfallene Bedarfe. **Schritte:**

1. NET löst die Freigabe auf (LH-FA-02.b), leitet daraus die Bedarfe ab und prüft jeden nach LH-FA-13.a, Schritt 6. Ein
   abgewiesener Bedarf wird nicht aufgezeichnet. Die Genehmigung bleibt bestehen, und der Umsetzungsstand weist den Teil
   als nicht umgesetzt aus (LH-FA-05.b).
2. NET zeichnet die fachliche Änderung, die neuen und die entfallenen Bedarfe in einer Transaktion auf, in den Stufen
   und mit der Prüfung nach LH-FA-06.b. Ein Entzug wird auch aufgezeichnet, wenn ein anderer Bedarf derselben Ableitung
   abgewiesen wurde. Änderungen an derselben Ressource laufen nacheinander. Scheitert die Transaktion mit
   `FIELD_NOT_MANAGED`, etwa weil gleichzeitig eine neue Fassung der Bindung freigegeben wurde, leitet NET neu ab. Kann
   ein neuer Bedarf auch dann nicht aufgezeichnet werden, zeichnet NET die Entfälle ohne ihn auf. Fehlt dadurch ein
   Ersatz nach „Entfernen, das Zugriff öffnet“, erteilt NET keine Löschvorgabe.
3. Hat eine Ressource danach keinen Bedarf mehr, der sie verlangt, erteilt NET unmittelbar nach dem Commit, bei einem
   Hilfsobjekt nach LH-FA-06.b, Schritt 3, die Löschvorgabe über `releaseRemoval` (`open-iam:SPEC-675` Nr. 2 c)). Sie
   nennt genau die Bedarfe, die dann noch leben, also keinen oder die Schutzmaßnahme und die Bedarfe, denen sie vorgeht.

**Ausstehende Löschvorgabe:** Der letzte Bedarf entfällt auch dann sofort, wenn die Löschvorgabe scheitert; die BLF
meldet die Ressource solange als `ORPHANED`. NET zeigt den Zugriff als offene Exposition und wiederholt den Aufruf mit
der jeweils aktuellen Liste, auch nach `OBJECT_VERSION_CONFLICT` und nach einem Neustart. Ausstehende Fälle findet es
über `bindingResources` mit `openOnly`. Entsteht vorher ein neuer Bedarf für die Ressource, ist nichts zu löschen.

**Entfernen, das Zugriff öffnet:** Bei einer Klasse mit `absenceGrants = true` kann das Löschen einer Regel Zugriff
öffnen, etwa weil ein Workload nur isoliert ist, solange ihn eine Regel auswählt. Das gilt für jeden Weg zum Löschen,
auch für den Notfallentzug (LH-FA-04.a) und für verwaiste Ressourcen.

- NET lässt den letzten Bedarf einer solchen Ressource nicht ersatzlos entfallen. Es ersetzt ihn in derselben
  Transaktion durch einen Bedarf ohne erlaubende Inhalte, den das Ziel als „nichts erlaubt“ umsetzt. Damit endet der
  Zugriff, und die Isolation bleibt. Weil dieser Bedarf nichts erlaubt, gilt die Prüfung nach LH-FA-13.a, Schritt 6 für
  ihn nicht.
- Lässt er sich nicht aufzeichnen, entfällt der bisherige Bedarf trotzdem. NET erteilt keine
  Löschvorgabe, zeigt die Ressource als verwaist mit offener Exposition, eskaliert und wiederholt das Aufzeichnen.
- Diesen Bedarf lässt NET erst entfallen, wenn eine andere verifizierte verwaltete Ressource die Isolation herstellt
  oder die Öffnung nach LH-FA-04.b genehmigt ist. Danach folgt die Löschvorgabe.

**Wirksamer Umfang:** Ein entfallener oder verengter Inhalt gilt im Ziel als wirksam, bis `ResourceView.inSync` wahr
oder das Löschen verifiziert ist (`open-iam:SPEC-677` Nr. 4). So lange zeigt NET ihn als offene Exposition. Dass die BLF
den Auftrag als `VERIFIED` beendet hat, genügt nicht: Das sagt nur, dass das Entzogene fehlt, nicht, dass die Regel
keinen Zugang mehr gibt. Ist `inSync` wegen `undeclaredContent` falsch, nennt NET das als Grund.

**Nicht ausgeführter Entzug:** NET liest jede Ressource mit offenem Entzug und ihre offenen Aufträge mindestens alle
`NET_REMOVAL_CHECK_INTERVAL` (`SPEC-044`).

- **Lesen:** NET wertet jeden offenen Auftrag in dieser Reihenfolge aus (`open-iam:SPEC-675` Nr. 5 f)):
  1. `QUARANTINED`: Er wartet auf eine Entscheidung; `code` und `reasonCode` nennen die Ursache.
  2. `HELD`: Er ist zurückgehalten; `holds` nennt die Gründe.
  3. `waitingSince` ist gesetzt: Der Auftrag wartet seit diesem Zeitpunkt. Mit `reasonCode` `DOMAIN_CHECK_FAILED` wartet
     er auf eine Antwort von NET (LH-FA-06.a, Schritt 2), sonst auf das Ziel. Mit `NOT_PERSISTED` hat ein Lesen die
     Änderung gezeigt, aber nicht belegt, dass sie dauerhaft gespeichert ist. Mit `TRANSPORT_NOT_SECURED` ist das Ziel
     nicht gesichert. Sonst ist es belegt oder erlaubt das Schreiben gerade nicht, etwa weil es die Dauer einer Sperre
     nicht begrenzt; `reasonCode` nennt dann den Grund des Adapters.
  4. `reasonCode` ist `CONNECTOR_NOT_ADMITTED` oder `ADMISSION_UNAVAILABLE`: Der Adapter ist gesperrt oder seine
     Zulassung nicht lesbar.
  5. Sonst nennt `code` in `RETRYABLE` die Ursache des letzten Ausgangs.

  In `PENDING`, `IN_PROGRESS` und `RECONCILING` stammen die Angaben vom letzten Ausgang und können überholt sein. Ein
  belegtes oder nicht gesichertes Ziel, eine nicht dauerhaft gespeicherte Änderung und eine ausgebliebene Antwort
  erkennt NET allein an `waitingSince`, nicht an den Zählern `attempts` und `readRetries`.
- **Noch nicht gewirkt:** Zeigt eine Lesung den Auftrag in `RETRYABLE` oder `RECONCILING`, meldet NET das der
  Betriebsstelle mit der Ursache nach „Lesen“, je Sollversion einmal und erneut, wenn sich Zustand, Code oder Grund
  ändert. In `RECONCILING` ist die Wirkung ungeklärt; mit `NOT_PERSISTED` gilt „Nicht dauerhaft gespeichert“. Die BLF
  setzt beide selbst fort. NET zeigt `attempts` und `readRetries` an, schließt aus ihnen aber nicht auf einen
  Fehlversuch: `attempts` steigt schon mit dem ersten Schreibaufruf, und nach `RESUME` beginnen beide neu.
- **Nicht gesichertes Ziel:** Konnte der Adapter keine gesicherte Verbindung aufbauen, etwa weil sich das Ziel mit einem
  unbekannten Schlüssel ausweist, und war noch nichts gesendet, wartet auch ein Entzug in `RETRYABLE`, statt nach
  `QUARANTINED` zu gehen (`open-iam:SPEC-677` Nr. 9 f)). NET eskaliert ihn mit der ersten solchen Lesung und sagt, dass
  an der Adresse ein anderes Gerät antworten kann. Der Betreiber klärt das. Ist es das richtige Gerät mit neuem
  SSH-Schlüssel, hinterlegt er diesen; braucht es einen anderen Vertrauensanker für TLS, startet er dafür alle Instanzen
  neu (LH-FA-13.a, Schritt 1). Danach setzt die BLF den Auftrag selbst fort. `RESUME` und `DISCARD` gibt es für ihn
  nicht. Steht ein Auftrag mit diesem Grund in `QUARANTINED`, gilt „`QUARANTINED`“.
- **Nicht dauerhaft gespeichert:** Manche Ziele kehren mit einem Neustart zu einem gespeicherten Stand zurück. Ein
  Auftrag ist deshalb erst `VERIFIED`, wenn auch belegt ist, dass die Änderung einen Neustart übersteht
  (`open-iam:SPEC-677` Nr. 4). Bis dahin wartet ein Entzug mit `NOT_PERSISTED`: Ein Lesen hat gezeigt, dass der Zugriff
  im Ziel entzogen war, er kann mit einem Neustart aber zurückkehren. Er bleibt eine offene Exposition, und NET sagt
  beides, auch dass er schon zurückgekehrt sein kann: Der Grund bleibt stehen, solange das Ziel nicht lesbar ist, der
  Entzug erneut zu senden ist oder die Bindung gesperrt ist. Der Adapter speichert nicht selbst, wenn das fremde
  Änderungen mitspeichern würde; der Betreiber speichert den Stand im Ziel oder richtet das Ziel so ein, dass es jede
  Änderung speichert, nach der Prüfung in LH-FA-13.a, Schritt 1. Danach beendet die BLF den Auftrag selbst; ist der
  Zugriff vorher zurückgekehrt, sendet sie den Entzug erneut, unter einer Sperre der Bindung erst nach deren Ende.
  `RESUME` und `DISCARD` gibt es für ihn nicht. Bleibt der Grund trotz gespeicherten Stands bestehen, kann der Adapter
  den Beleg nicht führen, oder ihm fehlt der Nachweis dafür (LH-FA-13.a, Schritt 1). Kehrt das Ziel auf anderem Weg zu
  einem älteren Stand zurück, etwa durch eine Sicherung, deckt der Beleg das nicht ab; das zeigt erst ein Bestandslauf.
- **Wieder offener Entzug:** Endet ein Aufruf erst spät mit unbekanntem Ausgang, kann ein schon verifizierter Entzug
  wieder geschuldet sein (`open-iam:SPEC-677` Nr. 9 a)). Die Ressource steht dann erneut in `bindingResources` mit
  `openOnly`, und NET führt den Entzug wieder als offen. Das unterbleibt, wenn die Instanz endet, bevor sie den Ausgang
  speichert, wenn die BLF die Ressource nicht mehr führt oder wenn die Bindung stillgelegt ist. Wirkt der Aufruf dann
  noch, zeigt es erst ein Bestandslauf, an einer stillgelegten Bindung keiner. Einen nicht gespeicherten Aufruf nennt
  auch `areaHeld` nicht; für ihn bleibt höchstens ein Eintrag im Log der BLF (`open-iam:SPEC-119` Nr. 3).
- **Zu lange offen:** Ist ein Entzug nach `NET_REMOVAL_ESCALATION_AGE` (`SPEC-046`) nicht verifiziert, eskaliert NET
  (LH-FA-10), gleich in welchem Zustand sein Auftrag steht und auch ohne offenen Auftrag.
- **`QUARANTINED`:** Die BLF wiederholt nicht mehr. NET eskaliert sofort und verlangt von einer berechtigten Person die
  Entscheidung `RESUME` (`open-iam:SPEC-677` Nr. 5), sobald die Ursache behoben und die Bindung nicht gesperrt ist, bei
  `CAPABILITY_MISSING` nach `SPEC-047`, „Fortsetzen“. Unter einer Sperre sendet die BLF nichts.
- **`DISCARD`** beendet den Auftrag. Den Entzug gibt es nur auf, wenn kein Bedarf ohne `protective` lebt, und den einer
  Schutzmaßnahme nie. NET bietet es nur an, wenn die BLF das Objekt im Ziel nicht mehr als eigenes erkennt
  (`OWNERSHIP_MISSING`) und `identityUnproven` falsch ist; sonst gilt „Verlorene Kennung“. War die Kennung verloren und
  ist wieder eingetragen, verlangt NET zuerst `RESUME` und bietet `DISCARD` nur an, wenn der Auftrag danach erneut mit
  diesem Code endet. Vorher lässt NET einen Bedarf mit `ABSENT` entfallen (`open-iam:SPEC-675` Nr. 4 a)); gehört er zu
  einer Schutzmaßnahme, hebt eine berechtigte Person zuerst die Anordnung auf. Danach zeigt NET den Zugriff weiter als
  offen und eskaliert, bis der Betreiber nachweist, dass er das Objekt im Ziel geprüft hat (LH-FA-10.a, „Nachweis des
  Betreibers“).
- **Hängender Aufruf:** Hält ein Adapter seine Zeitgrenze nicht ein, bricht die BLF ihn nicht ab. Ein Entzug an
  derselben Ressource wartet dann mindestens, bis die Lease des laufenden Auftrags endet (`open-iam:SPEC-677` Nr. 1 e),
  `open-iam:SPEC-678` Nr. 1). War der Aufruf schon gesendet, gilt danach die Schreibsperre (`open-iam:SPEC-677` Nr. 3).
  NET zeigt den Zugriff als offene Exposition, bis „Wirksamer Umfang“ erfüllt ist.
- **Verspätetes Senden:** Ein Adapter darf nach Ablauf beider Zeitgrenzen nichts mehr senden; er prüft das unmittelbar
  vor jedem schreibenden Aufruf (`open-iam:SPEC-678` Nr. 1). Ohne den Nachweis dafür (`PTC-CT-28`) führt die BLF die
  Operation nicht aus (LH-FA-13.a, Schritt 1). Sendet ein Adapter trotzdem erst nach den Fristen, hält keine Sperre das
  auf, und ein schon verifiziert entzogener Zugriff kann wieder öffnen. Möglich bleibt das auch mit Nachweis, wenn der
  Prozess zwischen Prüfung und Senden oder die ganze Maschine steht. Der Auftrag des Entzugs bleibt dann `VERIFIED`;
  erst ein Bestandslauf zeigt die Abweichung. NET zeigt sie als offene Exposition und eskaliert. Sieht NET an einer
  Ressource mit offenem Entzug einen Auftrag über seine Lesungen hinweg länger als `connect` und `request` zusammen in
  `IN_PROGRESS`, eskaliert es mit dem Hinweis, dass der Adapter hängen kann. Das ist kein Beweis, weil ein Auftrag
  mehrere Zielaufrufe enthalten darf. Übernimmt eine andere Instanz den Auftrag nach dem Ende der Lease, nennt das Log
  der BLF die hängende (`lease_owner`), und `blf.provisioning.lease.lost` steigt (`open-iam:SPEC-119` Nr. 3,
  `open-iam:SPEC-1008`). NET verweist in der Eskalation darauf. Der Betreiber beendet diese Instanz, ohne einen solchen
  Eintrag im Zweifel alle.
- **Grenze:** Einen Fehlversuch, den die BLF zwischen zwei Lesungen selbst wiederholt hat, meldet NET nicht.

**Ungeklärtes Fehlen:** Mit `absenceUnconfirmed` meldet die BLF, dass sie das Fehlen eines Objekts nicht sicher
feststellen kann, etwa nach der Freigabe einer neuen Version oder nach einem Wechsel des Zugangs. Bis das geklärt ist,
bleibt ein Entzug offen, und eine weiter verlangte Regel wird nicht wieder angelegt.

- NET zeigt jede solche Ressource und eskaliert, auch wenn kein Entzug offen ist. Zwei verschiedene berechtigte Personen
  können das Fehlen über `confirmAbsence` bestätigen (`open-iam:SPEC-675` Nr. 6). Jede stellt vorher unabhängig vom
  Adapter fest, dass das Objekt im Ziel fehlt, auch unter anderem Namen.
- Danach liest die BLF erneut. Erst dieses Lesen erfüllt einen Entzug. Bei einer Klasse mit `absenceGrants = true` gilt
  zusätzlich der folgende Absatz.

**Verlorene Kennung:** Bei manchen Klassen ist die Kennung eines Objekts ein Wert, den der Adapter bei der Anlage
einträgt, etwa in ein Beschreibungsfeld. Ändert oder leert ihn jemand im Ziel, meldet die BLF `identityUnproven` und
schreibt an der Ressource nicht mehr (`open-iam:SPEC-675` Nr. 4 f)). NET zeigt sie mit offener Exposition und eskaliert.

- **Wert wieder eintragen:** Eine Person mit der Berechtigung `IDENTITY_DISCLOSE` ruft den erwarteten Wert über
  `expectedIdentity` ab. NET zeigt ihn allein ihr und hält ihn nirgends fest. Sie prüft im Ziel, dass es dasselbe Objekt
  ist, lässt den Wert zeichengleich eintragen und setzt wartende Aufträge mit `RESUME` fort, ohne Schreibverantwortung
  nur Entzüge (`SPEC-047`). Danach ist die Ressource wieder verwaltbar.
- **Entzug bestätigen:** Steht ein Entzug allein deshalb in `QUARANTINED`, kann eine Person mit der Berechtigung
  `REMOVAL_CONFIRM` ihn über `confirmRemoval` für genau den gelesenen Stand bestätigen (`open-iam:SPEC-675` Nr. 4 g)).
  NET zeigt ihr vorher aus `identityFinding` den gelesenen und den zuletzt bestätigten Stand und was entfernt oder
  verengt wird, geheime Felder allein mit Namen. Löscht der Auftrag, darf sie die Löschvorgabe nicht selbst erteilt
  haben. Die Bestätigung gilt nur für diesen Auftrag; die Kennung bleibt verloren, und Erweiterungen laufen nicht.
  Ändert sich das Objekt vor dem Schreiben, endet sie; nach `RESUME` liest die BLF neu, und der neue Befund ist neu zu
  bestätigen. Besteht das Objekt nach dem Entzug weiter, bleibt `inSync` falsch, und NET zeigt die Exposition weiter,
  bis die Kennung wieder eingetragen oder das Objekt gelöscht ist. Das sagt NET der Person vorher.
- **Grenzen der Bestätigung:** Kein Befund entsteht zum Beispiel bei gemeinsamer `coordinationRef`, bei einem fremden
  Eigentumsmerkmal, bei einem Teil außerhalb der Bindung oder wenn das Objekt inzwischen sperren statt erlauben kann.
  Ohne den Nachweis `PTC-CT-26` entsteht er, aber die BLF weist die Bestätigung mit `CAPABILITY_MISSING` ab. Dann bleibt
  der erste Weg, oder der Betreiber sperrt den Zugriff im Ziel. Ist ein Befund entfallen, etwa durch eine neue Fassung,
  entsteht er nach `RESUME` neu.
- **Anderes Objekt:** War das Objekt zwischendurch nachweislich abwesend, gilt das vorgefundene als ein anderes. Beide
  Wege sind dann verschlossen (`OBJECT_VERSION_CONFLICT` bei `expectedIdentity`); der Betreiber klärt das Objekt im
  Ziel.

**Fehlende Regel, deren Fehlen Zugriff öffnet:** Fehlt bei einer Klasse mit `absenceGrants = true` eine schon einmal
bestätigte Ressource, die ein Bedarf verlangt, kann der Workload offen sein. NET erkennt das an `absenceUnconfirmed` und
an einer Abweichung mit `presenceDiffers`. Ein Auftrag, der mit `DRIFT_DETECTED` in `QUARANTINED` steht, kann dieselbe
Ursache haben (`open-iam:SPEC-677` Nr. 7 e)); NET verlangt dann dieselbe Entscheidung. Eine noch nie angelegte Regel
zählt nicht dazu; sie weist der Gesamtstatus als nicht umgesetzt aus.

- NET zeigt eine offene Exposition und eskaliert (LH-FA-10), bis die Regel wieder besteht und `ResourceView.inSync` wahr
  ist oder eine andere verifizierte verwaltete Ressource die Isolation herstellt. Das gilt auch für einen Bedarf ohne
  erlaubende Inhalte und unabhängig davon, ob ein Entzug einzelner Inhalte als verifiziert gilt.
- Ist das Fehlen festgestellt, legt die BLF die Regel nur nach der Entscheidung `RESTORE` wieder an (`open-iam:SPEC-677`
  Nr. 7 e)). NET verlangt sie von einer dafür berechtigten Person (LH-FA-09) und nennt ihr und den beiden Personen, die
  das Fehlen bestätigen, die mögliche Öffnung.
- Schränkt eine Schutzmaßnahme ein, was ein anderer Bedarf weiter verlangt, legt die BLF die Regel auch nach `RESTORE`
  nicht an (`open-iam:SPEC-676` Nr. 3). NET sagt das und bietet nach `SPEC-047` an, den Entzug der ganzen Ressource
  anzuordnen (LH-FA-04.a). Danach steht nur noch ein Bedarf ohne erlaubende Inhalte, und `RESTORE` stellt die Isolation
  her.
- Ob `RESTORE` oder der Entzug der ganzen Ressource die Isolation herstellen kann, sagt `SPEC-047`, „Isolation“. Kann es
  keines von beiden, eskaliert NET sofort, und der Betreiber sperrt den Zugriff im Ziel.

**Vollständigkeitsbeleg:** Nach der ersten Inbetriebnahme und wenn der BLF der Beleg fehlt, übergibt NET alle
Bedarfe eines Mandanten in einer Transaktion. Bis dahin hält die BLF Entfernungen zurück (`open-iam:SPEC-676` Nr. 1 a)
und e)); NET zeigt sie als offen.

- Übergeben werden alle Bedarfe, die NET aufgezeichnet und nicht als entfallen übergeben hat, dazu die nachgewiesenen
  Entfälle. Das schließt Schutzmaßnahmen und Bedarfe ein, die NET heute abweisen würde.
- Entsteht kein Beleg, weil die Menge der BLF abweicht, übergibt NET die Bedarfe je Ressource (`open-iam:SPEC-676` Nr. 1
  a) (2)). So hält eine Abweichung nur die Entfernungen ihrer eigenen Ressource auf. NET meldet diese Ressource und
  eskaliert (LH-FA-10). Ist die Abweichung geklärt, nennt NET die entfallenen Bedarfe ausdrücklich und wiederholt den
  Aufbau. Erst ein übereinstimmender Aufbau belegt auch Ressourcen, die danach entstehen (`open-iam:SPEC-676` Nr. 1 b)).
- Einzeln übergibt NET auch jede später angelegte Ressource, die die BLF mit `removalWithheld` meldet. Das geschieht,
  sobald NET es liest, und je Sollversion einmal.

**Verwaiste Ressource:** Eine eigene Ressource, zu der es keine Freigabe gibt, meldet die BLF mit `ORPHANED`. Das
geschieht etwa nach einem Restore, wenn die Freigabe erst nach der Sicherung entstand. NET zeigt den Zugriff als offene
Exposition und eskaliert (LH-FA-10), bis die Ressource entfernt ist oder verifiziert nichts mehr erlaubt.

- **Mit `resourceId`:** Die Ressource steht im Bestand der BLF. NET erteilt die Löschvorgabe mit leerer Liste, in einem
  ungeprüften Mandanten erst nach der Bestätigung (LH-FA-11.a). Hat der Restore einen beendeten Bedarf zurückgebracht,
  lässt NET ihn vorher erneut entfallen. Bei einer Klasse mit `absenceGrants = true` erfasst NET statt der Löschvorgabe
  einen Bedarf ohne erlaubende Inhalte; für ihn gilt der Absatz „Entfernen, das Zugriff öffnet“.
- **Ohne `resourceId`:** Die Ressource wurde erst nach der Sicherung angelegt. Ein Bestandslauf nennt sie in `findings`
  mit `OWN`, wenn der Adapter eigene Objekte im Ziel nachweislich kennzeichnet (`PTC-CT-20`, `open-iam:SPEC-679` Nr. 1).
  `OWN` heißt nicht, dass sie überflüssig ist. Eine berechtigte Person entscheidet, ob sie entfernt wird; kann das
  Löschen Zugriff öffnen (`absenceGrants = true`), braucht das die Genehmigung nach LH-FA-04.
  - NET handelt nur nach einem Lauf in `COMPLETE` und bei einem ungeprüften Mandanten erst nach der Bestätigung
    (LH-FA-11.a). Es erfasst einen Bedarf mit `ABSENT` und erteilt die Löschvorgabe, die ihn nennt. Ist das Löschen
    verifiziert oder verlangt inzwischen eine Freigabe die Ressource, lässt es den Bedarf entfallen.
  - In einem geteilten Bereich (`coordinationRef`) entfernt NET sie nicht, weil sie zu einer anderen Bindung gehören
    kann. Dort und bei einem Objekt mit unbekannter Herkunft (`UNDETERMINED`) prüft der Betreiber das Ziel und entfernt,
    was keine Freigabe hat (LH-FA-11.a, Schritt 5).

**Komplexität:** linear in der Zahl der betroffenen Bedarfe, beim Aufbau in der aller Bedarfe des Mandanten,
**Fehlermodi:** Eine ausstehende Löschvorgabe bleibt sichtbar und wird eskaliert (LH-FA-10), bis sie erteilt ist.

### LH-FA-05.b — Umsetzungsstand einer Freigabe

**Eingabe:** eine Freigabe, ihre letzte Auflösung (LH-FA-02.b), ihre Bedarfe (`SPEC-107`) und die Sicht der BLF auf
deren Ressourcen. **Ausgabe:** der Gesamtstatus der Freigabe (`SPEC-117`). NET bildet ihn bei jeder Anzeige neu und
speichert ihn nicht. **Schritte:**

1. **Teile bestimmen.** Ein Teil ist, was die Freigabe an einer durchsetzenden Seite, in einem Teil einer Bindung und in
   einer Adressfamilie verlangt, bei einer Zone für alle ihre Mitglieder an diesem Ort zusammen. Dazu gehört auch, was
   nicht auflösbar ist, als Bedarf abgewiesen wurde oder noch nicht aufgezeichnet ist; NET nennt es je Teil mit seinem
   Grund (`missing`). Eine Seite, die NET nicht verwaltet (`enforcement = EXTERNAL`), ist kein Teil; NET nennt sie
   daneben. Ergibt die Auflösung gar keinen Teil, steht ihr Code am Gesamtstatus.
2. **Jeden Teil einordnen.** Es gilt der erste zutreffende Punkt:
   - `UNKNOWN`: NET kann den Stand einer Ressource des Teils nicht lesen, ein Aufruf an ihr ist ungeklärt (`writeLock`),
     ein Auftrag an ihr steht in `RECONCILING`, oder ihre Abwesenheit oder Kennung ist ungeklärt (`absenceUnconfirmed`,
     `identityUnproven`).
   - `VERIFIED`: `missing` ist leer, jede Ressource des Teils ist `inSync`, und eine Lesung nach der Transaktion ihres
     letzten Bedarfs hat das gezeigt. Eine neue Sollversion macht eine frühere Verifikation damit ungültig, auch wenn
     ein anderer Bedarf derselben Ressource sie ausgelöst hat.
   - `BLOCKED`: Ein Auftrag des Teils steht in `QUARANTINED`, eine Schutzmaßnahme schränkt ihn ein oder ersetzt seine
     Bedarfe, oder die Ressource trägt einen Konflikt oder eine Abweichung, über die eine Person entscheiden muss.
   - `PENDING`: Ein aufgezeichneter Bedarf ist noch nicht verifiziert, die Ableitung steht aus, oder der Teil wartet auf
     eine Stufe (LH-FA-06.b). Der Grund nach LH-FA-05.a, „Lesen“ oder die Stufe steht dabei.
   - `REJECTED`: sonst. Es fehlt nur noch, was nicht auflösbar ist oder abgewiesen wurde.

   Unabhängig davon hält NET für jeden Teil, der nicht `VERIFIED` ist, fest, ob er **zum Teil wirkt**
   (`partlyEffective`):
   - `YES`: Mindestens eine Ressource, die etwas erlaubt, was die Freigabe verlangt, ist verifiziert. Ein Bedarf ohne
     erlaubende Inhalte und eine Schutzmaßnahme zählen nicht.
   - `POSSIBLE`: NET kann eine Wirkung nicht ausschließen (`effectPossible` in `SPEC-107`). Welche Operationen eines
     offenen Auftrags das Ziel angenommen hat, zeigt es nach LH-FA-10.c; das belegt die Wirkung des Teils nicht.
   - `NO`: sonst.
3. **Zusammenfassen.** Es gilt der erste zutreffende Punkt:

   | Umsetzung | Bedingung |
   | --- | --- |
   | `ENDED` | Die Freigabe hat geendet |
   | `NOT_YET_VALID` | Ihre Gültigkeit hat noch nicht begonnen |
   | `UNKNOWN` | Ein Teil ist `UNKNOWN` |
   | `VERIFIED` | Es gibt mindestens einen Teil, und jeder ist `VERIFIED` |
   | `PARTIAL` | Mindestens ein Teil ist `VERIFIED`, oder `partlyEffective` ist `YES` oder `POSSIBLE`; bei `POSSIBLE` sagt NET, dass die Wirkung nicht belegt ist |
   | `PENDING` | Mindestens ein Teil ist `PENDING` |
   | `NOT_IMPLEMENTED` | sonst; NET nennt je Teil Grund und nötige Entscheidung |

4. **Entzug getrennt ausweisen.** Was die Freigabe nicht mehr verlangt, aber noch wirken kann, steht in jeder Zeile
   daneben: `NONE`, `OPEN` oder `FAILED`, wenn ein Auftrag des Entzugs in `QUARANTINED` steht oder die Exposition als
   `NOT_MANAGED` geführt wird (LH-FA-10.a). Auch eine verifizierte Umsetzung kann so einen offenen Entzug tragen. Dazu
   nennt NET jede offene Exposition der Freigabe, gleich aus welcher Ursache.

**Nicht verifiziert heißt nicht wirkungslos:** Zu jedem Teil mit Bedarf, der nicht `VERIFIED` ist, sagt NET, dass er
ganz oder zum Teil schon wirken kann. Wird die Freigabe beendet, gilt das ebenso, bis der Entzug belegt ist.

**Komplexität:** linear in der Zahl der Teile und ihrer Ressourcen, **Fehlermodi:** Ist die BLF nicht erreichbar, sind
alle Teile mit Bedarf `UNKNOWN`. NET zeigt den Zeitpunkt der letzten Lesung.

**Grenze:** Der Stand beschreibt die Konfiguration im Ziel. Daneben stehen die Isolationsaussage je Teil und die Zusage
zu bestehenden Verbindungen; die Erreichbarkeit misst NET nicht (LH-FA-07.a). Weil `inSync` für eine ganze
Ressource gilt, kann ein Teil als ausstehend erscheinen, obwohl nur der Inhalt einer anderen Freigabe an derselben
Ressource fehlt. NET nennt dann die Ressource als gemeinsam genutzt.

### LH-FA-06.a — Ausführung, unklarer Ausgang und Teilwirkung

**Eingabe:** aufgezeichnete Bedarfe (LH-FA-05.a). **Ausgabe:** verifizierte Ressourcen oder ein sichtbarer Zustand, der
eine Klärung verlangt. NET schreibt nie selbst ins Ziel. Aufträge, Wiederholung und Verifikation führt die BLF
(LH-FA-12).

1. **Beauftragen.** Mit der Transaktion nach LH-FA-05.a, Schritt 2 ist die Absicht dauerhaft; ohne sie gibt es weder die
   fachliche Änderung noch einen Auftrag. Ein Zielaufruf ist nie Teil dieser Transaktion.
2. **Vor jedem Schreibaufruf prüfen.** Die BLF prüft Bindung, Aktualität der Sollversion, Freigabe, Ausführbarkeit und
   Zurückhalten jedes Mal neu (`open-iam:SPEC-677` Nr. 2). NET beantwortet die Rückfrage nach LH-FA-04.c. Kann es seinen
   Bestand nicht lesen, bejaht und verneint es nicht, sondern bricht die Rückfrage mit einer Ausnahme ab: Eine
   Verneinung verwürfe den Auftrag, auch einen Entzug. Die BLF schreibt dann nichts. Der Auftrag wartet in `RETRYABLE`
   mit `DOMAIN_CHECK_FAILED`, ohne dass dadurch ein Zähler steigt, und läuft weiter, sobald NET wieder antwortet
   (`open-iam:SPEC-677` Nr. 2 h)). Nach `QUARANTINED` geht er aus diesem Grund nur, wenn die Antwort im letzten
   zulässigen Versuch fehlte und auch der eine weitere Versuch scheitert, den die BLF danach zulässt. NET fängt in der
   Rückfrage keinen Fehler der Datenhaltung ab und ruft darin weder ein Ziel noch ein anderes System auf, damit sie
   nicht hängt. Ein Entzug bleibt für NET offen, bis er verifiziert ist, auch wenn kein Auftrag mehr besteht.
3. **Verifizieren.** Was als wirksam und was als beendet gilt, sagen LH-FA-05.a, „Wirksamer Umfang“ und LH-FA-05.b.
4. **Unklarer Ausgang.** Endet ein Aufruf ohne bekanntes Ergebnis, sperrt die BLF die Ressource, bis er geklärt ist
   (`open-iam:SPEC-677` Nr. 3).
   - Weder NET noch eine Person kann die Sperre durch eine Entscheidung aufheben. `RESUME` beginnt mit Lesen und
     ersetzt den nötigen Nachweis nicht.
   - Entzüge laufen trotz der Sperre, wenn der Adapter `PTC-CT-15` bestanden hat; verifiziert sind sie erst, wenn kein
     offener Aufruf sie zurücknehmen kann. Gehören alle offenen Aufrufe zu einem Auftrag und gilt `CONVERGENT_SET`, darf
     dieser Auftrag nach dem Lesen erneut senden, was noch fehlt, auch etwas Erlaubendes (`open-iam:SPEC-677` Nr. 3 d)).
     Alles andere an der Ressource wartet, auch Bedarfe anderer Freigaben. NET nennt an jeder davon die Sperre als
     Grund.
   - Ohne belegte Grenze für verspätete Wirkung (`lateEffectBound`) oder einen anderen Nachweis sicherer Fortsetzung
     kann die Sperre dauerhaft bestehen. Maßgeblich ist der Nachweis zur Konfiguration der Bindung, nicht die Angabe im
     `ConnectorDescriptor` (`open-iam:SPEC-678` Nr. 2). NET warnt die Person, die eine Bindung freigibt, wenn dieser
     Nachweis keine Fortsetzung zulässt oder NET ihn nicht kennt.
   - NET liest jede Ressource mit einem nicht verifizierten Bedarf oder einer Schreibsperre mindestens alle
     `NET_REMOVAL_CHECK_INTERVAL` (`SPEC-044`). Es eskaliert eine Sperre, die es seit mehr als
     `NET_WRITE_LOCK_ESCALATION_AGE` (`SPEC-118`) sieht (`lockSeenAt` in `SPEC-107`).
5. **Verspätete Wirkung nach einem Ende.** Endet eine Freigabe, während ein erlaubender Aufruf unterwegs ist, kann er
   danach noch wirken. Er begründet keine Freigabe. NET führt den Inhalt ab dem Ende als offene Exposition, auch wenn er
   nie verifiziert war, und lässt ihn nach LH-FA-05.a entziehen. Sie endet erst, wenn dieser Entzug verifiziert ist;
   dass das Ziel vorher nichts zeigt, genügt nicht.
6. **Teilwirkung.** Gelingt eine Änderung nur an einem Teil der Ressourcen, bleibt das Gelungene bestehen. NET nimmt es
   nicht von selbst zurück: Jeder Teil ist für sich genehmigt, und LH-FA-06.b schließt unsichere Zwischenzustände vorher
   aus. NET meldet `PARTIAL` und bietet an, was zulässig ist: warten, die Ursache beheben und fortsetzen (LH-FA-10.c)
   oder die Freigabe verengen oder widerrufen (LH-FA-04.c). Eine Kompensation ist immer eine solche Entscheidung einer
   Person.
7. **Dauerhafter Fehler.** Ein Auftrag in `QUARANTINED` wartet auf eine Entscheidung nach LH-FA-10.c und eskaliert
   (LH-FA-10.b).

**Komplexität:** linear in der Zahl der betroffenen Ressourcen, **Fehlermodi:** Fällt NET nach dem Commit aus, läuft der
Auftrag in der BLF weiter, sobald die Installation wieder arbeitet.

**Grenze:** Zwischen Prüfung und Wirkung eines Aufrufs kann eine Freigabe enden. Einen schon gesendeten Aufruf holt
niemand zurück; NET zeigt den möglichen Zugriff und lässt ihn entziehen.

### LH-FA-06.b — Änderung in Stufen

**Eingabe:** eine Ableitung nach LH-FA-05.a und der Bestand an den Durchsetzungsorten, die sie berührt. **Ausgabe:**
Stufen, die NET nacheinander aufzeichnet, oder eine Abweisung.

Das Verfahren gilt für jede Aufzeichnung, die etwas ändert, auch beim Nachholen (`SPEC-047`), nach einer Stufe und wenn
nur eine Ressource betroffen ist. Ein **Durchsetzungsort** ist ein Teil einer Bindung, etwa ein Namespace oder ein
Gerät. Er ist **additiv**, wenn die geltende Fassung `COMBINATION_ADDITIVE` und nicht `COMBINATION_PRIORITY` verlangt
(`SPEC-003`, „Immer verlangt“), sonst **geordnet**. Ableitungen, die denselben geordneten Ort oder dieselbe Seite
desselben Netzwerkobjekts berühren, führt NET nacheinander aus, auch wenn sie zu verschiedenen Freigaben gehören. Zum
Bestand zählt alles, was dort noch wirken kann, auch ein nicht verifizierter Entzug.

Die BLF ordnet Aufträge nur innerhalb einer Ressource. Eine Reihenfolge zwischen Ressourcen entsteht allein dadurch,
dass NET einen Bedarf erst aufzeichnet oder entfallen lässt, wenn die Ressourcen verifiziert sind, von denen er abhängt.
Eine Stufe ist, was NET in einer Transaktion aufzeichnet. **Schritte:**

1. **Entziehen.** Ein erlaubender Inhalt, der nicht mehr gedeckt ist, entfällt sofort und in der ersten Stufe, auch wenn
   dadurch weiter genehmigte Kommunikation ausfällt. **Gedeckt** ist ein Inhalt, wenn eine geltende Freigabe ihn mit den
   jetzt geltenden Regeln, Zuordnungen und Zielabbildungen an diesem Durchsetzungsort noch ergibt (LH-FA-02.b). Eine
   Freigabe allein genügt nicht: Was eine geänderte Zielabbildung nicht mehr trägt, ist nicht gedeckt. Es zählt die
   ganze Kombination aus Gegenseite, Protokoll und Ports, nicht jeder Wert für sich. Bedarfe ohne erlaubende Inhalte,
   Schutzmaßnahmen und Bedarfe mit `ABSENT` enden nur nach LH-FA-05.a und LH-FA-04.a.
2. **Bisherige Regel behalten.** Verlangt die neue Ableitung einen Bedarf nicht mehr, ist aber jeder seiner Inhalte
   weiter gedeckt, bleibt er zunächst bestehen (`retention` in `SPEC-107`). Das ist der Fall, wenn dieselbe
   Kommunikation am selben Ort in eine andere Regel wandert.
   - Er entfällt, sobald jeder Bedarf, der ihn nach der jeweils letzten Ableitung ersetzt, aufgezeichnet und verifiziert
     ist. Ein abgewiesener Ersatz ist nicht aufgezeichnet; die bisherige Regel bleibt dann bestehen.
   - Er entfällt sofort, wenn einer seiner Inhalte nicht mehr gedeckt ist oder NET das nicht feststellen kann.
   - Besteht er länger als `NET_REMOVAL_ESCALATION_AGE` (`SPEC-046`) nur noch deshalb, eskaliert NET und nennt den
     fehlenden Ersatz.
3. **Begrenzen vor Erlauben.** Hängt an der Ressource einer Klasse mit `absenceGrants = true`, dass ein Netzwerkobjekt
   isoliert ist, zeichnet NET zuerst ihren Bedarf auf. Bedarfe, die an derselben Seite desselben Objekts über andere
   Ressourcen etwas erlauben, folgen, wenn sie verifiziert ist. Beim Abbau gilt die umgekehrte Folge (LH-FA-05.a,
   „Entfernen, das Zugriff öffnet“).
   - **Hilfsobjekte:** Braucht eine Regel ein Hilfsobjekt (LH-FA-07.a), zeichnet NET zuerst dessen Bedarf auf und den
     der Regel, wenn es verifiziert ist. Endet die Regel, entfallen beide Bedarfe sofort; die Löschvorgabe für das
     Hilfsobjekt erteilt NET auf jedem Weg zum Löschen erst, wenn keine Regel mehr darauf verweist: Sie ist verifiziert
     gelöscht, verifiziert geleert ohne den Verweis oder nie an die BLF übergeben worden. Bleibt die Regel, entfällt ein
     Eintrag der Gegenseite sofort. An einem geordneten Ort zählen Hilfsobjekt und Regel als ein Bedarf nach Schritt 5.
4. **Alles Übrige.** Bedarfe ohne eine solche Abhängigkeit gehören in die erste Stufe, zusammen mit den Entzügen, etwa
   Egress an der Quelle und Ingress am Ziel. An einem additiven Ort warten sie nicht darauf, dass ein Entzug verifiziert
   ist.
5. **Geordneter Ort.** Dort zeichnet NET je Stufe nur einen erlaubenden Bedarf auf, der etwas anlegt oder hinzufügt, und
   erst, wenn an diesem Ort jede frühere Änderung **abgeschlossen** ist, auch die anderer Freigaben. Abgeschlossen ist
   sie, wenn sie verifiziert ist oder für ihre Ressource ein Nachweis des Betreibers gilt (LH-FA-10.a). `DISCARD` allein
   schließt nichts ab. Eine Anlage auf einer belegten Rangnummer ist es, sobald die Regel eine neue Nummer hat
   (`SPEC-129`, „Kollision“). Ein `RESTORE` ist auch abgeschlossen, wenn die Entscheidung verfallen oder beantwortet ist
   und an der Ressource weder ein Auftrag noch ein Aufruf offen ist.
   - **Ohne Warten:** Entzüge, Verengungen, Schutzmaßnahmen und Bedarfe ohne erlaubende Inhalte warten auf nichts, auch
     der Ersatz nach LH-FA-05.a, „Entfernen, das Zugriff öffnet“. Für sie gelten auch die Schritte 6 und 7 nicht.
   - **Entscheidung einer Person:** Die Aufhebung einer Schutzmaßnahme, `RESTORE` (LH-FA-09.b) und eine genehmigte
     Öffnung (LH-FA-05.a) wirken sofort, wie ihr Abschnitt es sagt; auch für sie gelten die Schritte 6 und 7 nicht. Sie
     stellen nur her, was geltende Freigaben decken oder die Genehmigung nennt, und können nötig sein, damit eine
     stehende Änderung abschließt. Neben ihnen kann deshalb eine weitere Erweiterung unterwegs sein. Bis sie
     abgeschlossen sind, zeichnet NET an diesem Ort keinen weiteren erlaubenden Bedarf auf, außer den Bedarfen, die eine
     aufgehobene Schutzmaßnahme ersetzt hatte; sie gehören zur Aufhebung und folgen sofort. NET prüft vor der
     Entscheidung auch hier nach Schritt 6 und zeigt der Person ein Scheitern, hält sie aber nicht auf.
   - **Reihenfolge:** Begrenzende Bedarfe nach Schritt 3 kommen zuerst, sonst zählt der Zeitpunkt, zu dem der Antrag der
     Freigabe wirksam wurde (`closedAt` in `SPEC-064`), bei mehreren Freigaben der früheste und bei gleichem die Kennung
     der Freigabe. Einen Bedarf mit `CHANGE_NOT_SAFE` überspringt NET.
   - **Unter einer Schutzmaßnahme:** Ein Bedarf, den nur eine geltende Schutzmaßnahme aufhält, belegt den Ort nicht,
     solange an seiner Ressource kein Aufruf ungeklärt ist. Die BLF führt ihn erst nach der Aufhebung aus
     (`open-iam:SPEC-676` Nr. 3).
   - **Stillstand:** Bleibt eine Änderung stehen, etwa in `QUARANTINED`, warten an diesem Ort alle weiteren
     Erweiterungen; andere Orte sind nicht betroffen. NET eskaliert die stehende Änderung, wenn sie nach
     `NET_REMOVAL_ESCALATION_AGE` (`SPEC-046`) nicht abgeschlossen ist, und nennt die Zahl der wartenden. Planmäßiges
     Warten eskaliert es nicht.
6. **Prüfen.** Vor jeder Stufe prüft NET, dass kein Zustand während der Stufe mehr erlaubt, als der Bestand schon
   erlaubt oder geltende Freigaben decken. An einem additiven Ort genügt es, dass jeder neue Inhalt gedeckt ist. An
   einem geordneten prüft NET den Zustand mit dem neuen Bedarf nach der nachgewiesenen Semantik des Adapters, einmal mit
   den geltenden Schutzmaßnahmen und einmal so, als wären alle aufgehoben. Ist eine verlangte Regel nicht verifiziert
   oder fehlt sie im Ziel, zählt ihr erlaubender Inhalt dabei als vorhanden und ihre Begrenzung als fehlend. Ist die
   Semantik nicht bekannt, gilt die Prüfung als gescheitert.
7. **Nicht sicher ausführbar.** Scheitert die Prüfung, zeichnet NET von dieser Stufe nur die Entzüge auf und meldet die
   übrigen Bedarfe mit `CHANGE_NOT_SAFE` (`SPEC-119`). Die Genehmigung bleibt bestehen. Beim Nachholen (`SPEC-047`)
   prüft NET erneut; ohne bestandene Prüfung zeichnet es sie auch dann nicht auf.
8. **Fortsetzen.** Nach jeder Stufe leitet NET neu ab, statt einen gespeicherten Plan auszuführen. Eine inzwischen
   geänderte Freigabe, Zuordnung oder Bindung wirkt so sofort. NET prüft wartende Stufen mindestens alle
   `NET_REMOVAL_CHECK_INTERVAL` (`SPEC-044`) und nach jedem Start.

**Unterbrechung zeigen:** Nach Schritt 1 kann weiter genehmigte Kommunikation ausfallen, etwa weil eine Regel mit einem
weiteren Portbereich durch eine engere ersetzt wird. NET nennt das vor der Genehmigung oder Verengung mit den
betroffenen Freigaben. Es prüft dabei, ob der Ersatz jetzt aufgezeichnet und ausgeführt werden kann. Ruhen die
Erweiterungen der Bindung (`SPEC-037`), würde der Bedarf abgewiesen oder wartet er an einem geordneten Ort auf eine
stehende Änderung, sagt NET, dass die Kommunikation bis zur Klärung ausfällt, nicht nur kurz. Bei einem Ablauf oder
einer geänderten Zuordnung gibt es keine Vorlage; NET zeigt den Ausfall dann am Umsetzungsstand (LH-FA-05.b).

**Komplexität:** je Stufe an einem additiven Ort linear in der Zahl der geänderten Bedarfe, an einem geordneten in der
Zahl der Regeln dort, **Fehlermodi:** Bleibt eine Stufe stehen, beginnt keine, die von ihr abhängt. Behaltene Regeln
wirken weiter, weil sie gedeckt sind; der Umsetzungsstand nennt, worauf er wartet.

### LH-FA-07.a — Umsetzung als Regel im Ziel

**Eingabe:** ein aufgelöster Teil einer Berechtigung (LH-FA-02.b, Schritt 7), die geltende Zielabbildung (LH-FA-03) und
die geltende Fassung der Bindung. **Ausgabe:** die Bedarfe für die Regeln, die den Teil umsetzen, oder eine Abweisung.
**Schritte:**

1. **Umfang bestimmen.** Was NET in einer Bindung verwaltet, nennt allein deren geltende Fassung: die Teile des
   Verwaltungsbereichs, die Klassen mit ihren freigegebenen Operationen und die verlangten Fähigkeiten (`SPEC-003`). NET
   zeigt dazu je Klasse, welche Operationen ausführbar sind und ob der Entzug gesichert ist (`SPEC-047`). Eine Klasse,
   in der eine Operation freigegeben ist, muss in `ruleClasses` des Netzwerkprofils stehen (`SPEC-001`), sonst weist NET
   die Vorlage der Bindung mit `CAPABILITY_NOT_DECLARED` ab.
2. **Abbilden.** Trifft kein Verbot den Teil (LH-FA-03.b), bestimmt die Zielabbildung (`SPEC-126`) aus ihm die Klasse,
   die Ressource und ihre Inhalte. Eine Regel erlaubt genau eine Richtung an einer Seite. Die Abbildung ist nur
   zulässig, wenn jede dieser Bedingungen gilt:
   - **Genau:** Die Regeln erlauben zusammen genau die Kommunikation des Teils, mit Richtung, Adressfamilie, Protokoll
     und Ports. Kennt das Ziel eine Form nicht (`restrictions` in `SPEC-001`), weist erst Schritt 3 den Bedarf mit
     `PARAMETER_NOT_SUPPORTED` ab; die Abbildung ersetzt sie nicht durch eine andere.
   - **Trennbar:** Teilen sich Bedarfe eine Ressource, erlaubt die Regel genau die Summe ihrer Inhalte, auch nachdem
     einer davon entfallen oder geändert ist. Die Fassung der Zielabbildung legt je Klasse eine von zwei Formen fest:
     - **Ein Wert je Regel:** Eine Regel trägt genau ein Protokoll mit genau einer Angabe zu Quell- und Zielport, also
       einem Port, einem Bereich oder einer weiten Angabe, bei ICMP mit genau einem Typ und Code oder der weiten Angabe.
       Zwei Ports ergeben zwei Regeln. Unterscheiden dürfen sich die Bedarfe einer Regel allein in der Gegenseite. Ihr
       Feld ist `UNION`, oder sie steht in den Mitgliedern; sonst steht jeder Eintrag der Gegenseite in einer eigenen
       Regel.
     - **Paare:** Jeder Eintrag der Regel trägt Gegenseite, Protokoll und Ports zusammen, und das Feld ist `UNION`, oder
       die Einträge sind Mitglieder. Diese Form ist nur zulässig, wenn sie für die Klasse nachgewiesen ist
       (`pairedClasses` in `SPEC-004`), sonst gilt `CAPABILITY_NOT_EVIDENCED`.
   - **Übrige Felder:** Alle anderen Felder folgen allein aus dem, was in den `externalKey` eingeht, nie aus der
     einzelnen Freigabe. Verschiedene Freigaben verlangen dort sonst Verschiedenes, und die BLF sperrte die Regel samt
     ihren Entzügen (`open-iam:SPEC-676` Nr. 2). Die Rangnummer folgt nicht aus der Kennung, steht aber je Ressource
     fest (`SPEC-129`).
   - **Hilfsobjekte:** Ein Hilfsobjekt, etwa eine Adressliste, trägt allein die Gegenseite genau einer Regel. Protokoll
     und Ports stehen in der Regel selbst. Seine Kennung leitet sich aus der Kennung dieser Regel ab.
   - **Stabil:** Derselbe Teil ergibt mit derselben Fassung der Abbildung dieselbe `ResourceRef`. Was in `keyFields`
     steht, was bestimmt, für wen die Regel gilt, und bei einem Wert je Regel Protokoll, Ports und ICMP-Angabe gehen in
     den `externalKey` ein; ein anderer Wert ist eine andere Ressource (LH-FA-13.a, Schritt 3). Der Bedarf ohne
     erlaubende Inhalte (LH-FA-05.a) und eine Schutzmaßnahme behalten die `ResourceRef` der Regel, die sie leeren oder
     sperren.
   - **Benannt:** Jeder erlaubende Inhalt steht in einem Feld oder Mitglied, das die Klasse als erlaubend deklariert.

   Gibt es für den Teil keine Klasse, etwa weil das Ziel nur eine Richtung verwaltet, oder ist eine Bedingung verletzt,
   gilt `RULE_NOT_MAPPABLE` (`SPEC-123`), und der Teil begründet keinen Bedarf. Die Bedingungen hängen nicht davon ab,
   welche anderen Freigaben es gibt; eine neue Freigabe kann deshalb keine bestehende verdrängen.
3. **Prüfen.** Für jeden Bedarf gilt die Prüfung nach LH-FA-13.a, Schritt 6. Eine Regel außerhalb des freigegebenen
   Umfangs wird damit nicht aufgezeichnet, und es folgt kein Schreibzugriff. Die BLF prüft vor jedem Schreiben erneut,
   dass jeder betroffene Teil zur Bindung gehört.
4. **Einrichten und lesen.** NET zeichnet die Bedarfe nach LH-FA-06.b auf. Eingerichtet ist eine Regel erst, wenn eine
   Lesung sie bestätigt hat (LH-FA-05.b).

**Ändern:** Ändert sich ein Wert, der in den `externalKey` eingeht, gehört der Bedarf zu einer anderen Regel. Aus der
bisherigen entfällt er nach LH-FA-06.b; sie bleibt, solange andere Bedarfe sie verlangen. Jede andere Änderung ändert
dieselbe Regel. Ist die Operation dafür nicht ausführbar, zeichnet NET eine Erweiterung nicht auf, und eine Verengung
eskaliert (`SPEC-047`).

Bei einem Wert je Regel entfällt mit einem Port allein dessen Regel; die übrigen bleiben unberührt. Wird ein Portbereich
enger, ist die engere Regel eine neue. Ruhen Erweiterungen, fällt die Kommunikation bis dahin aus; NET nennt das vorher
(LH-FA-06.b, „Unterbrechung zeigen“).

**Semantik des Ziels:** NET stützt sich allein auf Eigenschaften, die für die Bindung nachgewiesen sind (`SPEC-004`).
Der Wert im Netzwerkprofil genügt nicht.

| Eigenschaft | Nachgewiesen durch | Ohne Nachweis |
| --- | --- | --- |
| Operationen | `unprovenOperations` nennt sie nicht | Folge nach `SPEC-047`, „Aufzeichnen“ und „Gesicherter Entzug“ |
| Isolation | `ISOLATION_DEFAULT_DENY` | Keine Isolationsaussage; NET zeigt den Bereich als nicht nachweislich isoliert. Verlangt die Bindung sie, wird sie nicht freigegeben |
| Regelkombination | `COMBINATION_ADDITIVE`, `COMBINATION_PRIORITY` | Keine Freigabe der Bindung (`SPEC-003`, „Immer verlangt“) |
| Rückverkehr | `RETURN_TRAFFIC_STATEFUL` | Ein Bedarf mit `expectsReply = true` wird abgewiesen (LH-FA-02.b) |
| Bestehende Verbindungen | `CONNECTION_TERMINATION` | Keine Zusage, dass ein Entzug sie beendet |

Verlangt eine Bindung die Isolation ohne Nachweis, streicht NET die Fähigkeit nicht selbst. Eine berechtigte Person kann
die Bindung ohne sie vorlegen; die freigebende Person sieht dann, dass es für sie keine Isolationsaussage gibt.

**Drei getrennte Aussagen:** NET leitet keine aus einer anderen ab und zeigt sie nebeneinander.

| Aussage | Inhalt | Beleg |
| --- | --- | --- |
| Konfiguration verifiziert | Die verwalteten Regeln stehen im Ziel wie verlangt | Lesung der BLF (LH-FA-05.b) |
| Wirkung nachgewiesen | Was die Regeln nicht erlauben, sperrt das Ziel | Isolationsaussage zum Durchsetzungsort (LH-FA-09.c), an jedem Teil als `isolation` (`SPEC-117`) |
| Erreichbarkeit gemessen | Eine Verbindung kam zustande oder nicht | NET misst nicht und nimmt keine Messung entgegen. Es sagt das bei jedem Umsetzungsstand |

Auch die nachgewiesene Wirkung ist keine Messung an der einzelnen Regel. Sie folgt aus Nachweisen des Adapters für diese
Umgebung und dem gelesenen Bestand. Erlaubt eine fremde Regel weiteren Verkehr, bleibt die Konfiguration der eigenen
Regel verifiziert, die Wirkung aber nicht nachgewiesen.

**Bestehende Verbindungen:** Ein verifizierter Entzug sagt, dass die Regel fehlt oder enger ist. Dass bestehende
Verbindungen enden, sagt NET nur zu, wenn in dem Zeitpunkt, in dem es den Entzug als verifiziert liest, alle Bedingungen
gelten:

- Die geltende Fassung verlangt `CONNECTION_TERMINATION`, und der Nachweis dafür gilt.
- Die Umgebung ist belegt (LH-FA-13.a, Schritt 7).
- Das Ende ist durch die BLF belegt, nicht durch einen Nachweis des Betreibers (LH-FA-10.a).
- Ein Teil des Entzogenen wird von keinem lebenden Bedarf derselben Bindung mehr verlangt. Die Zusage gilt nur für ihn.

NET hält das Ergebnis je Bedarf fest, bei einer Verengung wie bei einem Entfall (`terminationPromised` in `SPEC-107`),
und zeigt es am Umsetzungsstand. Bis dahin sagt es, dass der Entzug offen ist. Vor einem
Widerruf, einer Verengung und einem Notfallentzug nennt es der entscheidenden Person jede Bindung ohne diese Zusage und
sagt, dass bestehende Verbindungen dort weiterlaufen können. Die Exposition endet trotzdem mit dem verifizierten Entzug:
Sie betrifft die Regel. Die Zusage gilt nur für Verbindungen, die dort keine Regel mehr erlaubt, und nur an diesem
Durchsetzungsort.

**Verlust einer Voraussetzung:** Weicht die Zielumgebung ab, läuft ein Nachweis ab oder wird in einer Bindung, die
Isolation verlangt, ein fremdes Objekt als `AFFECTS` beurteilt, nimmt NET die Isolationsaussage zurück und hält
Erweiterungen der Bindung zurück, bis eine andere Person die erneute Eignungsprüfung bestätigt (LH-FA-13.a, Schritte 7
und 8). Entzüge laufen weiter. Bestehende Regeln bleiben im Ziel, weil ihr Entfernen eine Entscheidung über die Freigabe
wäre. Ausgenommen sind Regeln, die auf `soleFamily` beruhen: Zählt die Angabe nicht mehr, erlauben sie mehr als die
Freigabe, und ihre Bedarfe entfallen (`SPEC-128`).

**Komplexität:** linear in der Zahl der Regeln, die der Teil ergibt, **Fehlermodi:** Ein abgewiesener Teil lässt andere
Teile derselben Freigabe unberührt; der Umsetzungsstand nennt seinen Code.

**Grenzen:**

- Ob ein Feld im Ziel bedeutet, was seine Rolle sagt (`SPEC-128`), kann NET nicht prüfen. Dafür steht der Adapter mit
  seinen Nachweisen ein.
- Routing, NAT, Load Balancing, TLS-Terminierung und Gateways verwaltet NET nicht. Übersetzt ein Gerät auf dem Weg
  Adressen, gilt die Regel für die Adressen am Durchsetzungsort (`addressSpace` in `SPEC-049`).

### LH-FA-08.a — Umgang mit Fremdbestand

**Eingabe:** eine fremde Ressource aus einem Bestandslauf. **Ausgabe:** eine Meldung. **Schritte:**

1. NET liest die Liste `findings` des Laufs (`open-iam:SPEC-679` Nr. 1). Jedes Objekt mit `NOT_OWN` oder `UNDETERMINED`
   zeigt es mit Bindung, Klasse, `externalKey`, Herkunft und Zeitpunkt der Beobachtung und ändert es nicht. Die Meldung
   nach LH-FA-10.b und das Audit nennen statt des `externalKey` die `objectId` (`SPEC-080`). Für `OWN` gilt LH-FA-05.a,
   verwaiste Ressource.
2. Objekte, die die BLF nicht einzeln nennt, meldet NET als Anzahl (`withheld`). Das betrifft geteilte Bereiche und
   Objekte, die einen Teil außerhalb der Bindung berühren oder deren Teile nicht bestimmbar sind.
3. Eine Übernahme bietet NET nicht an: Es ruft `adopt` nicht auf, und `ProvisioningAuthority` verweigert `ADOPT`.
4. Den Eigentumsnachweis eines im Ziel ersetzten Objekts gibt NET nicht auf: Es ruft `releaseOwnership` nicht auf, und
   `ProvisioningAuthority` verweigert `OWNERSHIP_RELEASE`. Das neue Objekt könnte danach nur eine Übernahme wieder
   verwalten. NET zeigt eine solche Ressource (`identityChanged`, `previousFoundElsewhere`) und eskaliert (LH-FA-10);
   der Betreiber klärt das Objekt im Ziel. Bei `identityUnproven` gilt LH-FA-05.a, verlorene Kennung.

**Komplexität:** linear in der Zahl der gelesenen Ressourcen, **Fehlermodi:** Aus einem unvollständigen Lauf folgt keine
Aussage über fehlende Ressourcen (LH-FA-09).

### LH-FA-09.a — Bestandslauf und Aktualität

**Eingabe:** eine `ACTIVE` Bindung und ein Anlass. **Ausgabe:** ein Lauf mit Zeitpunkt, Umfang und Vollständigkeit, dazu
die Abweichungen (LH-FA-09.b) und der Fremdbestand (LH-FA-08.a). **Schritte:**

1. **Anstoßen.** NET startet einen Lauf über `run` (`open-iam:SPEC-679` Nr. 1), sofern für die Bindung keiner läuft:
   - mindestens alle `NET_INVENTORY_INTERVAL` (`SPEC-081`), nach jeder Initialisierung und nach jeder Freigabe der
     Bindung;
   - auf Anforderung einer berechtigten Person;
   - nach jeder Entscheidung über eine Abweichung (LH-FA-09.b, Schritt 4);
   - wenn der Hinweis auf einen hängenden Adapter endet (LH-FA-05.a, „Verspätetes Senden“).

   Läuft schon einer, folgt danach ein weiterer. Mehrere Anlässe während eines Laufs ergeben zusammen einen.
2. **Umgebung lesen.** Zu jedem Lauf liest NET die Zielumgebung (LH-FA-13.a, Schritt 7).
3. **Auswerten.** NET führt je Lauf einen Datensatz (`SPEC-087`) und je gezeigtem, von der BLF nicht geführtem Objekt
   einen (`SPEC-080`). Es liest das Ergebnis mit `get` und `findings` und wertet es nur aus, wenn die Liste `AVAILABLE`
   ist und vollständig gelesen wurde.
   - Was ein Lauf zeigt, gilt auch bei `INCOMPLETE`. Ein gezeigtes Objekt bleibt geführt, bis ein ausgewerteter Lauf in
     `COMPLETE` es nicht mehr zeigt.
   - Was ein Lauf nicht zeigt, belegt nur ein ausgewerteter Lauf in `COMPLETE`. NET leitet aus einem fehlenden Objekt
     nie selbst ab, dass es gelöscht ist.
4. **Anzeigen.** NET zeigt je Bindung den Beginn des letzten vollständigen Laufs, den letzten Lauf mit Zustand und Code,
   den gelesenen Umfang (Klassen und Teile der Bindung) und die Zahl nicht einzeln genannter Objekte (`withheld`).

**Aktuell** ist der Bestand einer Bindung, wenn ihr letzter ausgewerteter Lauf in `COMPLETE` alle Bedingungen erfüllt:

- Er begann höchstens `NET_INVENTORY_MAX_AGE` (`SPEC-082`) vor der Anzeige.
- Fassung und `connectorVersion` waren bei seinem Beginn und bei der Auswertung die jetzt geltenden.
- Er begann, nachdem eine Initialisierung den Mandanten zuletzt als ungeprüft festgestellt hat (LH-FA-11.a), auch wenn
  der Mandant inzwischen geprüft ist. So zählt kein Lauf aus einer Sicherung.

Sonst zeigt NET den Bestand als veraltet und eskaliert einmal, bis er wieder aktuell war (LH-FA-10).

**Komplexität:** linear in der Zahl der gelesenen Objekte, **Fehlermodi:** Beginnt kein Lauf oder endet er `INCOMPLETE`,
zeigt NET den Code und versucht es mit dem nächsten Anlass erneut. Der letzte vollständige Lauf bleibt mit seinem
Zeitpunkt sichtbar.

**Grenze:** Ist für den Adapter `inventory = COMPLETE` nicht nachgewiesen, endet jeder Lauf `INCOMPLETE`
(`open-iam:SPEC-679` Nr. 1). Der Bestand einer solchen Bindung ist nie aktuell. Vor der Freigabe erkennt NET das nur,
wenn schon der `ConnectorDescriptor` etwas anderes als `COMPLETE` nennt; ob der Nachweis vorliegt, zeigt erst der Lauf
nach der Freigabe. NET sagt der freigebenden Person beides. Was zwischen zwei Läufen entsteht und wieder verschwindet,
sieht NET nicht.

### LH-FA-09.b — Umgang mit Abweichungen

**Eingabe:** eine Abweichung, die die BLF über `DriftHandler` vorlegt (`open-iam:SPEC-679` Nr. 1). **Ausgabe:** eine
Antwort und ein geführter Befund (`SPEC-079`). **Schritte:**

1. **Einstufen.** Jede Abweichung gilt als **öffnend**, außer jeder ihrer Unterschiede nimmt nach den Angaben der Klasse
   in der Bindung sicher nur Zugriff weg. Das sind allein:
   - ein fehlendes Mitglied bei `membersGrant = true` und `memberRemovalGrants = NEVER`;
   - ein Feld mit `grants = true`, `removalGrants = NEVER` und der Richtung `LESS`;
   - eine fehlende oder, obwohl aktiv verlangt, inaktive Ressource bei `absenceGrants = false`.

   Ein Feld mit `grants = false` ist also immer öffnend, weil es bestimmen kann, für wen eine Regel gilt (LH-FA-13.a,
   Schritt 3). Ebenso immer öffnend ist ein nicht deklarierter Inhalt (`undeclaredContent`). Eine öffnende Abweichung
   zeigt NET als offene Exposition und eskaliert sofort (LH-FA-10). Eine andere zeigt es als Störung, weil eine
   genehmigte Kommunikation fehlt.
2. **Festhalten.** NET liest seinen Bestand und schreibt den Befund, die Vorlage (`SPEC-114`) und seine Antwort in der
   Transaktion, die die BLF der Rückfrage übergibt (`open-iam:SPEC-446` Nr. 7 d)). Befund, Antwort und die Aufträge
   daraus gelten so gemeinsam oder gar nicht.
   - Die BLF kann die Rückfrage wiederholen oder verwerfen. NET bewirkt darin deshalb nichts außerhalb der Transaktion,
     ruft weder `execute` noch ein anderes System auf und wartet auf niemanden. Meldungen bildet es danach aus dem
     Bestand (LH-FA-10.b).
   - Einen Fehler der Datenhaltung fängt NET nicht ab. Bei einem Konflikt wiederholt die BLF die Rückfrage. Gelingt
     das nicht, fällt die Datenhaltung aus oder ist der Ausgang unbekannt, ist das keine Antwort: Der Lauf oder
     Auftrag endet wie bei jedem Ausfall, und die BLF legt erneut vor; nach einem unbekannten Ausgang kann der Befund
     schon bestehen. Wirft die Rückfrage aus einem anderen Grund, gilt `REPORT_ONLY`, und der Befund fehlt
     (`open-iam:SPEC-679` Nr. 1). Bis zur nächsten Vorlage gilt in beiden Fällen „Nicht vorgelegte Abweichung“.
   - War ein Befund einmal öffnend, bleibt er es bis zu seinem Ende, auch wenn eine spätere Vorlage weniger nennt: Die
     BLF legt nicht erneut vor, was sie nach einem gescheiterten `RESTORE` als hinzuzufügen führt.
3. **Antworten.** Es gilt der erste zutreffende Punkt:
   - Der Vergleich seit der letzten Initialisierung ist nicht abgeschlossen (LH-FA-11.a, Schritt 3): NET antwortet mit
     `REPORT_ONLY` und verbraucht keine Entscheidung, weil sein Stand aus einer Sicherung stammen kann.
   - Eine Entscheidung nach Schritt 4 gilt für die Vorlage: NET antwortet mit ihr.
   - Die Automatik der Bindung greift: NET antwortet mit `RESTRICT`. Dafür müssen `deviationMode = RESTRICT` gesetzt
     (`SPEC-004`), die Schreibverantwortung gültig, der Mandant geprüft, die Abweichung öffnend und das Entfernen des
     Zusätzlichen selbst nicht öffnend sein, und sie darf nicht allein in einem nicht deklarierten Inhalt bestehen. Sie
     entfernt nur, was niemand genehmigt hat, und stellt nichts wieder her.
   - Sonst antwortet NET mit `REPORT_ONLY`. Das ändert im Ziel nichts.
4. **Entscheiden.** Eine Person mit der Berechtigung `NET_DEVIATION_DECIDE` sieht den Befund mit Einstufung, betroffenen
   Freigaben und Folgen und wählt mit Begründung:
   - `RESTORE` stellt den Sollzustand ganz her. NET bietet es nur an, wenn es **zulässig** ist (unten), und weist darauf
     hin, dass jemand den Zugriff im Ziel absichtlich gesperrt haben kann.
   - `RESTRICT` entfernt nur das Zusätzliche. Kann das Entfernen selbst Zugriff öffnen, sagt NET das vorher.
   - Für eine Abweichung allein aus einem nicht deklarierten Inhalt bietet NET beide nicht an, siehe unten.
   - `REPORT_ONLY` lässt die Abweichung vorerst stehen und setzt für sie die Automatik aus. Befund und Exposition
     bleiben offen.
5. **Ausführen.** Nach `RESTORE` oder `RESTRICT` startet NET einen Lauf (LH-FA-09.a). Die BLF legt die Abweichung erneut
   vor, und NET antwortet nach Schritt 3. Was danach geschrieben wird, unterliegt allen Prüfungen und Ursachen zum
   Zurückhalten wie jeder andere Auftrag (`SPEC-037`). NET liest jede Ressource mit offenem Befund mindestens alle
   `NET_REMOVAL_CHECK_INTERVAL` (`SPEC-044`) und zeigt am Befund ihre offenen Aufträge mit Zustand oder dass keiner
   offen ist.
6. **Schließen.** Ein Befund endet, wenn NET die Ressource nach der letzten Vorlage liest und `ResourceView.inSync` wahr
   ist, oder mit dem verifizierten Löschen der Ressource. Dass ein Lauf ihn nicht mehr nennt, genügt nicht. Kann die BLF
   das Ende nicht mehr belegen (`NOT_MANAGED`, `SPEC-091`), bleibt ein öffnender Befund als Exposition offen, bis der
   Nachweis des Betreibers ihn schließt (LH-FA-10.a).

**Zulässig** ist `RESTORE`, wenn alle Bedingungen gelten; NET prüft sie beim Anbieten und erneut beim Antworten:

- Die Schreibverantwortung gilt (`SPEC-047`).
- Mindestens ein Bedarf ohne `protective` lebt an der Ressource, und jeder solche beruht auf einer geltenden Freigabe
  oder ist ein Bedarf ohne erlaubende Inhalte (LH-FA-05.a). Sonst kann `RESTORE` widerrufenen Zugriff wieder öffnen,
  weil die BLF ohne Bedarf bestätigte Inhalte weiter als verlangt führt (`open-iam:SPEC-677` Nr. 7 a)).
- Für keine dieser Freigaben steht eine Ableitung aus.

Lebt an der Ressource eine Schutzmaßnahme, fügt `RESTORE` nichts hinzu, sondern entfernt nur (`open-iam:SPEC-676` Nr.
3). NET sagt das vor der Entscheidung und nennt den Weg nach LH-FA-05.a.

**Geltung einer Entscheidung:** Sie gilt für dieselbe Ressource und `desiredVersion`, höchstens
`NET_DEVIATION_DECISION_MAX_AGE` (`SPEC-083`) lang und nur, solange die Vorlage kein Feld, keine Richtung, kein Mitglied
und keinen Unterschied nennt, die der Person nicht gezeigt wurden (`basis` in `SPEC-079`).


- `REPORT_ONLY` gilt für jede Vorlage innerhalb dieser Zeit. `RESTORE` und `RESTRICT` gelten für einen Bestandslauf:
  Legt die BLF dieselbe Abweichung darin erneut vor, weil ihre Transaktion gescheitert ist, antwortet NET gleich. Endet
  der Lauf, in dem NET geantwortet hat (`answeredIn`), in `COMPLETE` oder `INCOMPLETE`, sind sie verbraucht, auch ohne
  Wirkung. Der Befund bleibt dann offen, NET sagt das, und eine Person entscheidet neu.
- Trifft eine Bedingung nicht mehr zu oder ist `RESTORE` nicht mehr zulässig, verfällt die Entscheidung. NET antwortet
  nach dem nächsten Punkt aus Schritt 3, legt den Befund neu vor und eskaliert einen öffnenden erneut. Ebenso nach
  Ablauf von `REPORT_ONLY`.
- Entscheidet jemand über einen überholten Stand des Befunds, gilt `DEVIATION_CHANGED`.
- Feldwerte nennt `Drift` nicht. NET sagt der Person deshalb: `RESTORE` und `RESTRICT` entfernen, was bei der Ausführung
  im Ziel steht, auch wenn der Wert sich seit der Anzeige geändert hat. Nach `REPORT_ONLY` fällt eine weitere Öffnung im
  selben Feld bis zum Ablauf nicht auf.

**Nicht deklarierter Inhalt:** Trägt eine Regel im Ziel etwas, das ihre Klasse nicht deklariert, etwa eine zusätzliche
Bedingung, legt die BLF das als Abweichung vor, ohne Namen und Wert (`open-iam:SPEC-679` Nr. 1). Weder `RESTORE` noch
`RESTRICT` ändert ihn (`open-iam:SPEC-677` Nr. 7 d)); neben anderen Unterschieden wirken beide nur auf diese, und der
Befund bleibt offen. NET sagt das der entscheidenden Person und verlangt, dass der Betreiber den Inhalt im Ziel
entfernt. Bei einer Klasse mit `absenceGrants = false` und freigegebenem Löschen nennt es als zweiten Weg den Entzug der
ganzen Ressource (LH-FA-04.a), weil das Löschen den Inhalt mit entfernt, und sagt, welche Freigaben dann nicht mehr
wirken. Bei `absenceGrants = true` gibt es diesen Weg nicht: Der Entzug löscht dort nicht, der Inhalt bliebe, und nur
die genehmigte Kommunikation fiele weg. Nach `REPORT_ONLY` fällt ein weiterer nicht deklarierter Inhalt an derselben
Ressource bis zum Ablauf nicht auf.

**Wiederholung:** NET zählt je Ressource die Befunde, die in den letzten 24 Stunden begonnen haben; eine erneute Vorlage
desselben Befunds zählt nicht. Erreicht die Zahl `NET_DEVIATION_REPEAT_LIMIT` (`SPEC-085`), eskaliert NET mit dem
Hinweis, dass eine andere Verwaltung in denselben Bereich schreiben kann. Der Betreiber prüft dann die
Schreibverantwortung und entzieht sie, wenn sie nicht mehr stimmt; damit endet auch die Automatik. Bis dahin läuft sie
weiter, damit niemand sie durch Wiederholen abschalten kann.

**Nicht vorgelegte Abweichung:** Scheitert die Vorlage, kann der Befund fehlen (Schritt 2). Auch eine Ressource, die
einen Teil außerhalb der Bindung berührt (`FIELD_NOT_MANAGED`), legt die BLF nicht vor; `inSync` ist dann nur falsch.
NET liest deshalb nach jedem Lauf alle Ressourcen der Bindung. Für jede, die nicht `inSync` und nicht schon als offene
Exposition gezeigt ist (öffnender Befund oder LH-FA-05.a), gilt der erste zutreffende Punkt:

- **Belegt:** Ein Nachweis des Betreibers gilt für sie (LH-FA-10.a), und sie hat keinen offenen Auftrag. NET eröffnet
  keine neue Exposition.
- **Ungeklärt:** Einer ihrer offenen Aufträge nennt `FIELD_NOT_MANAGED`, oder der Lauf endete `COMPLETE`, und seit
  seinem Beginn wurde kein Befund zu ihr vorgelegt und kein Auftrag ist offen. NET zeigt sie als offene Exposition und
  eskaliert sofort. Ist `undeclaredContent` `UNDETERMINED`, nennt es das als möglichen Grund: Der Adapter konnte die
  Regel nicht ganz lesen oder das nicht belegen (LH-FA-13.a, Schritt 1). Eine andere Abweichung ist damit nicht
  ausgeschlossen.
- **Nicht beurteilbar:** sonst, etwa weil ein genehmigter Auftrag wartet, auch mit `NOT_PERSISTED` auf das dauerhafte
  Speichern, der Lauf unvollständig war oder eine Störung besteht. NET zeigt den Grund und den Hinweis, dass eine
  zusätzliche Öffnung nicht ausgeschlossen ist. Die Isolationsaussage ist höchstens `UNPROVEN`. Dauert der Zustand
  länger als `NET_INVENTORY_MAX_AGE`, eskaliert NET einmal.

Beides führt NET mit seinem Beginn (`SPEC-089`). Es endet, wenn die Ressource `inSync` ist oder ein öffnender Befund es
ersetzt. „Nicht beurteilbar“ kann zu „ungeklärt“ werden, umgekehrt nicht, auch wenn inzwischen ein Auftrag wartet. Der
nächste Lauf folgt nach dem gewöhnlichen Abstand.

**Abgrenzung:** Den Entzug einer Schutzmaßnahme setzt die BLF ohne Vorlage durch (`open-iam:SPEC-677` Nr. 7 f)). Für
eine fehlende Regel, deren Fehlen Zugriff öffnet, für eine verlorene Kennung und für eine verwaiste Ressource gilt
zusätzlich LH-FA-05.a. Ein fremdes Objekt ist keine Abweichung; NET ändert es nie (LH-FA-08.a). Eine Abweichung hält
andere Erweiterungen der Bindung nicht auf, weil sonst auch ihre eigene Wiederherstellung ruhte.

**Schutz der Angaben:** Namen von Mitgliedern führt NET nur im offenen Befund, zeigt sie nur Personen mit
`NET_DEVIATION_DECIDE` und entfernt sie mit dem Schließen. Audit, Logs und Metriken nennen Ressource, Einstufung, Zahl
der Unterschiede und Antwort. Die Aufbewahrung des übrigen Befunds richtet sich nach LH-QA-09, mindestens aber 24
Stunden für die Zählung.

**Komplexität:** linear in der Zahl der Unterschiede und, nach einem Lauf, der Ressourcen der Bindung, **Fehlermodi:**
Endet der Lauf nach einer Entscheidung, bevor die BLF die Abweichung vorgelegt hat, gilt die Entscheidung bis zu ihrem
Ablauf für den nächsten.

**Grenze:** Ändert `RESTRICT` ein Feld nicht, weil sein Wechsel nicht eindeutig einschränkt, bleibt der Befund offen.
NET bietet `RESTORE` an, wenn es zulässig ist; sonst sperrt der Betreiber den Zugriff im Ziel.

### LH-FA-09.c — Isolationsaussage

**Eingabe:** eine Bindung und ein Zeitpunkt. **Ausgabe:** ein Zustand je **Gegenstand** mit Gründen und dem Zeitpunkt
der ältesten benutzten Beobachtung.

**Gegenstand:** Worüber NET etwas sagt, hängt davon ab, woher die Isolation im Ziel kommt:

- **`removalMayExpose = false`** (`SPEC-001`): Das Ziel sperrt im ganzen Bereich auch ohne Regel. Der Gegenstand ist der
  Verwaltungsbereich.
- **`removalMayExpose = true`:** Ein Workload kann offen sein, solange ihn keine Regel auswählt. Gegenstand ist jede
  verwaltete Regel einer isolierenden Klasse mit ihrer Auswahl. Sie isoliert in den Richtungen, die ihr Bedarf nennt und
  der Nachweis für die Klasse belegt, und nur für die Adressfamilien, die er für die Klasse nennt (`isolatingClasses` in
  `SPEC-004`). Für den Bereich als Ganzes gibt es dann keine Isolationsaussage. NET sagt das und zeigt jedes bekannte
  Netzwerkobjekt im Bereich, für das eine solche Regel in einer Richtung oder Adressfamilie fehlt, für diese als nicht
  nachweislich isoliert.

NET bildet den Zustand getrennt für IPv4 und IPv6, bei jeder Anzeige neu, und speichert ihn nicht. Es gilt der erste
zutreffende Punkt:

1. **`BROKEN`:** In der Bindung ist ein öffnender Befund, ein fremdes Objekt mit der Beurteilung `AFFECTS` oder ein
   anderer Fall bekannt, den LH-FA-10.a als offene Exposition führt, auch eine ausstehende Ableitung.
2. **`UNPROVEN`:** Eine dieser Bedingungen fehlt:
   - Die Bindung verlangt `ISOLATION_DEFAULT_DENY`, und der Nachweis gilt und nennt die Adressfamilie, bei einer Regel
     auch für ihre Klasse (`SPEC-003`).
   - Die Umgebung ist belegt (LH-FA-13.a, Schritt 7), und der Mandant ist geprüft.
   - Der Nachweis, dass der Connector verlässlich liest, gilt: `findings` der Bindung enthält kein `CAPABILITY_MISSING`,
     und `unprovenOperations` nennt für keine Klasse jede freigegebene Operation (`SPEC-047`).
   - Der Bestand ist aktuell (LH-FA-09.a), und jede Ressource der Bindung ist `inSync`. Ist der Gegenstand eine Regel,
     besteht sie, und eine Lesung hat sie bestätigt.
   - `withheld` ist im letzten ausgewerteten Lauf in `COMPLETE` und in jedem danach ausgewerteten 0, und jedes geführte
     fremde Objekt hat eine geltende Beurteilung.
3. **`ASSESSED`:** Mindestens ein fremdes Objekt ist als `HARMLESS` beurteilt. Der Zustand ist kein Nachweis der
   Isolation: Er stützt sich insoweit auf das Urteil einer Person. NET zeigt Zahl und ältestes Datum der Beurteilungen
   und den Hinweis, dass eine spätere Änderung am Inhalt dieser Objekte nicht auffällt.
4. **`PROVEN`:** sonst. Fremde Objekte sind dann im gelesenen Bereich keine bekannt.

**Fremdes Objekt beurteilen:** Die BLF nennt von einem fremden Objekt nur Klasse, Kennung und Herkunft, nicht was es
erlaubt. Seine Wirkung ist deshalb unbekannt, bis eine Person mit `NET_DEVIATION_DECIDE` sie im Ziel geprüft und mit
Begründung festgehalten hat (`SPEC-080`).

- **`HARMLESS`** gilt höchstens `NET_FOREIGN_ASSESSMENT_MAX_AGE` (`SPEC-084`) und nur, solange Fassung, freigegebene
  Zielumgebung und Herkunft des Objekts dieselben sind und das Objekt ununterbrochen geführt ist. Nach einer
  Feststellung des Mandanten als ungeprüft gilt keine ältere mehr (LH-FA-11.a). Danach ist neu zu beurteilen.
- **`AFFECTS`** eskaliert sofort (LH-FA-10). Verlangt die Bindung `ISOLATION_DEFAULT_DENY`, ist damit eine Voraussetzung
  der Isolation entfallen (LH-FA-07): NET setzt `confirmationRequired` (`SPEC-004`), und es gilt die Umgebungssperre
  (LH-FA-13.a, Schritt 7).
- **Ende von `AFFECTS`:** Es endet nur durch eine neue Beurteilung, `HARMLESS` oder `GONE`. `GONE` setzt einen
  ausgewerteten Lauf in `COMPLETE` voraus, der das Objekt nicht mehr zeigt, obwohl die Bindung seine Klasse und seinen
  Teil noch liest; sonst den Nachweis des Betreibers, dass er das Ziel geprüft hat (LH-FA-10.a, „Nachweis des
  Betreibers“). In beiden Fällen hat die beurteilende Person geprüft, dass das Objekt auch im gespeicherten Stand des
  Ziels fehlt, soweit es einen führt, und hält das in der Begründung fest. Danach ruhen die Erweiterungen weiter, bis
  eine andere Person nach LH-FA-13.a, Schritt 8 bestätigt.

**Was die Aussage nicht sagt:** Sie betrifft allein die Konfiguration im Verwaltungsbereich der Bindung. Sie belegt
keine gemessene Erreichbarkeit, nichts über andere Bindungen oder Bereiche, nicht, dass eine Regel den gemeinten
Workload auswählt (dafür gilt seine Zuordnung nach LH-FA-01), und nicht, dass bestehende Verbindungen beendet sind. NET
nennt das bei jeder Anzeige.

**Komplexität:** linear in der Zahl der Ressourcen, Befunde, bekannten Netzwerkobjekte und fremden Objekte der Bindung,
**Fehlermodi:** Ist eine Angabe nicht lesbar, fehlt die Bedingung, und der Zustand ist höchstens `UNPROVEN`.

**Grenze:** Nicht deklarierte Inhalte einer eigenen Regel meldet die BLF, nicht aber eine andere Reihenfolge der Regeln,
den geänderten Inhalt eines Objekts, auf das eine Regel verweist, und ein geändertes Anmeldegeheimnis
(`open-iam:SPEC-678` Nr. 1). Deshalb verlangt `SPEC-003` für `ISOLATION_DEFAULT_DENY` weiter den Nachweis
`contentsObservable`. Weicht der gespeicherte Stand des Ziels erst ab, nachdem eine Regel dauerhaft bestätigt war,
meldet die BLF das nicht. Nach einem Neustart zeigt es ein Bestandslauf als Abweichung. In einem geteilten Bereich
(`coordinationRef`) nennt die BLF fremde Objekte nicht einzeln; solange dort eines steht, bleibt der Zustand `UNPROVEN`.

### LH-FA-10.a — Offene Exposition

**Eingabe:** der Stand der Freigaben, Bedarfe, Befunde und der BLF. **Ausgabe:** je betroffener Ressource oder je
betroffenem Objekt im Ziel ein Datensatz (`SPEC-091`), der den möglichen Zugriff zeigt, bis sein Ende belegt ist.
**Schritte:**

1. **Feststellen.** NET prüft mindestens alle `NET_ESCALATION_CHECK_INTERVAL` (`SPEC-094`), wo diese Spezifikation eine
   offene Exposition verlangt, und führt sie mit allen Ursachen und ihrem Beginn. Mehrere Ursachen an derselben
   Ressource ergeben eine Exposition. Bevor NET `DISCARD`, eine Stilllegung, eine Ablösung oder eine Fassung mit weniger
   Teilen an die BLF weitergibt, führt es die Prüfung für die betroffenen Ressourcen und Objekte sofort durch, weil die
   BLF danach nicht mehr belegt, was aus ihnen wird.
2. **Beenden.** Eine Exposition endet, wenn jede ihrer Ursachen auf einem dieser Wege geendet hat. Dass eine Angabe
   fehlt, eine Lesung scheitert oder die BLF die Ressource nicht mehr nennt, beendet nichts.
   - **Lesen:** Es trifft ein, was der Abschnitt der Ursache als Ende nennt, belegt durch eine Abfrage, die nach
     `raisedAt` der Ursache (`SPEC-091`) begonnen hat.
   - **Beurteilung:** Ein fremdes Objekt wird nach LH-FA-09.c mit `HARMLESS` oder `GONE` beurteilt.
   - **Nachweis des Betreibers** (unten), wo die BLF das Ende nicht mehr belegen kann.
3. **Zeigen.** Solange sie offen ist, meldet NET keinen erfolgreichen Entzug, und der Gesamtstatus der betroffenen
   Freigaben nennt sie.

**Nachweis des Betreibers:** Eine Person mit der Berechtigung `NET_EXPOSURE_CLEAR` hat das Ziel unabhängig vom Adapter
geprüft und hält fest, wann und mit welchem Ergebnis: Das Objekt fehlt, oder es erlaubt nichts mehr, was nicht
genehmigt ist. Das muss auch für den gespeicherten Stand gelten, zu dem das Ziel mit einem Neustart zurückkehrt, soweit
es einen führt (`persistedChecked` in `SPEC-091`). Eine zweite Person mit derselben Berechtigung bestätigt das.

- NET bietet ihn nur für die Ursache `NOT_MANAGED` an und für die Beurteilung `GONE`, wo LH-FA-09.c ihn verlangt; dort
  muss das Objekt fehlen. `NOT_MANAGED` umfasst alle Fälle, in denen die BLF das Ende nicht belegen kann (`SPEC-091`).
- Die Prüfung im Ziel beginnt nach `raisedAt` jeder Ursache und erst, wenn kein offener Aufruf mehr wirken kann: nach
  einer Stilllegung mit Rest, wenn `areaHeld` falsch ist (LH-FA-13.a), nach `DISCARD`, wenn die BLF an der Ressource
  keine Schreibsperre mehr nennt oder beide Personen unabhängig vom Adapter festgestellt haben, dass kein offener Aufruf
  mehr wirken kann (`lateEffectsExcluded` in `SPEC-091`). Ändert sich der Stand vor der Bestätigung, gilt
  `EXPOSURE_CHANGED`, und beide beginnen neu.
- Der Nachweis schließt auch einen offenen Befund zu der Ressource (LH-FA-09.b). Er **gilt**, bis NET nach `checkedAt`
  einen Bedarf an der Ressource erfasst, der keine Schutzmaßnahme ist (`SPEC-107`). So lange ist es allein kein Grund
  für eine neue Exposition, dass die BLF die Ressource weiter mit `inSync` falsch nennt. Jeder andere Umstand nach
  `checkedAt` eröffnet eine neue, etwa eine Vorlage nach LH-FA-09.b, ein offener Auftrag mit `FIELD_NOT_MANAGED`, eine
  verlorene Kennung oder ein danach begonnener Bestandslauf, der das Objekt zeigt. Gilt der Nachweis nicht mehr, wird
  die Ressource wie jede andere beurteilt.

**Grenze:** Hat nicht die BLF, sondern jemand im Ziel den Zugriff beendet, etwa einen nicht deklarierten Inhalt oder ein
nicht geführtes Objekt entfernt, belegen `inSync` und ein Bestandslauf nur den wirksamen Stand. Ob er gespeichert ist,
sagt die BLF dazu nicht. NET weist bei jeder solchen Exposition darauf hin, dass die Änderung im Ziel auch zu speichern
ist. Kehrt der Zugriff mit einem Neustart zurück, eröffnet der nächste Bestandslauf, der ihn zeigt, die Exposition neu.
Ein zurückgekehrtes fremdes Objekt führt NET dagegen zuerst ohne Beurteilung (LH-FA-09.c); bis zu ihr ist die Isolation
höchstens `UNPROVEN`.

**Risikoentscheidung:** Zwei verschiedene Personen mit der Berechtigung `NET_RISK_ACCEPT` können eine offene Exposition
für eine begrenzte Zeit tragen, höchstens `NET_RISK_DECISION_MAX_AGE` (`SPEC-097`). Die erste nennt Begründung und Ende,
die zweite bestätigt genau diese Angaben.

- Die Exposition bleibt offen. NET zeigt sie als „Risiko getragen“ mit beiden Personen, Begründung und Ende, zählt sie
  nie als Entzug und setzt den Entzug weiter fort. An der Isolationsaussage, an Sperren und am Zurückhalten ändert sich
  nichts. Allein die Erinnerungen nach LH-FA-10.b entfallen.
- Sie gilt nur für den Stand, der beiden gezeigt wurde. Sobald eine Ursache hinzukommt oder ihr `raisedAt` nach
  `proposedAt` liegt, verfällt sie. Sie verfällt auch mit ihrem Ende, und wenn eine Initialisierung den Mandanten danach
  als ungeprüft feststellt (LH-FA-11.a). NET eskaliert dann neu.
- Eine Person mit `NET_RISK_ACCEPT` nimmt sie allein zurück.

**Ablösung einer Bindung:** Expositionen gehen mit Beginn, Ursachen, Nachweisen und Risikoentscheidung auf die neue
Bindung über (LH-FA-13.b). Liest diese die Klasse eines nicht geführten Objekts nicht mehr, gilt für es `NOT_MANAGED`.

**Komplexität:** linear in der Zahl der Ressourcen mit offener Ursache, **Fehlermodi:** Ist der Stand der BLF nicht
lesbar, bleiben alle Expositionen offen, und NET zeigt den Zeitpunkt der letzten Lesung.

**Grenzen:** Ein Zugriff, der zwischen zwei Prüfungen entsteht und nachweislich endet, erscheint nicht als Exposition;
Entzug und Verifikation stehen trotzdem im Audit. Nach einem Restore, den NET nicht erkennt (LH-FA-11.a), kann eine
zurückgenommene Risikoentscheidung wieder gelten; die Exposition ist auch dann sichtbar.

### LH-FA-10.b — Eskalation

**Eingabe:** ein Anlass. **Ausgabe:** eine Meldung (`SPEC-092`), die über den Eskalationsweg zugestellt ist oder
sichtbar aussteht.

**Anlass** ist jeder Fall, für den diese Spezifikation verlangt, dass NET eskaliert, meldet, warnt oder benachrichtigt,
jede offene Exposition, jeder Auftrag in `QUARANTINED` und jede Überschreitung einer festgelegten Betriebsgrenze
(`SPEC-135`). Ein Anlass gehört zu genau einem Gegenstand, etwa einer Ressource, Bindung, Quelle oder Freigabe.

**Schritte:**

1. **Bilden.** Mindestens alle `NET_ESCALATION_CHECK_INTERVAL` bildet NET die Anlässe aus seinem Bestand; das ist
   gemeint, wo ein Abschnitt „sofort“ sagt. Zu einem einmaligen Ereignis wie einer abgewiesenen Lieferung legt es in der
   Transaktion des Vorgangs einen Vermerk an (`SPEC-105`); die Prüfung überführt ihn in eine Meldung und entfernt ihn in
   derselben Transaktion. Je Art und Gegenstand führt NET eine Meldung. Ändern sich Ursache, ihr `raisedAt`, Code oder
   Einstufung oder kommt ein gleiches Ereignis hinzu, schreibt NET sie fort und stellt sie erneut zu.
2. **Empfänger bestimmen.** Jede Meldung geht an die Betriebsstelle, die der Betreiber in der Komposition für den
   Mandanten eingetragen hat, sonst an die der Installation. Betrifft sie Freigaben, nennt sie deren verantwortliche
   Stellen (`responsible`), und der Eskalationsweg benachrichtigt auch diese. Ohne Betriebsstelle der Installation oder
   ohne Eskalationsweg wird Open NET nicht betriebsbereit.
3. **Zustellen.** NET ruft den Port `EscalationChannel` außerhalb jeder Transaktion auf. Zugestellt ist eine Meldung nur
   mit `ACCEPTED`. Nach `FAILED`, einer Ausnahme oder ohne Antwort innerhalb von `NET_ESCALATION_TIMEOUT` (`SPEC-106`)
   wiederholt NET sie mit derselben `deliveryId` alle `NET_ESCALATION_RETRY_INTERVAL` (`SPEC-095`), ohne Obergrenze und
   auch nach einem Neustart. Allein an der `deliveryId` erkennt der Empfänger eine Wiederholung. Nach Ablauf der Frist
   unterbricht NET den Aufruf. Endet er trotzdem nicht, beginnt NET für diesen Empfänger keinen weiteren, bis er endet
   oder die Instanz neu startet, und zeigt das als Fehler. Andere Empfänger beliefert es weiter.
4. **Erinnern.** Eine offene Exposition ohne geltende Risikoentscheidung stellt NET alle
   `NET_ESCALATION_REMINDER_INTERVAL` (`SPEC-096`) erneut zu. Andere Anlässe meldet NET je Stand einmal.
5. **Beenden.** Endet der Anlass, stellt NET das Ende zu und nennt, wodurch es belegt ist. Eine Risikoentscheidung ist
   kein Ende; NET meldet sie als solche. War die Meldung noch nie zugestellt, nennt die Zustellung Beginn und Ende. Ein
   einmaliges Ereignis endet mit seiner Zustellung.

**Gescheiterte Zustellung:** Die Betriebssicht zeigt jede nicht zugestellte Meldung mit Zahl der Versuche und letztem
Fehler, und eine Metrik zählt sie (`SPEC-102`). Am Anlass ändert sie nichts: Fristen laufen weiter, und eine Exposition
bleibt offen.

**Inhalt:** Art, Gegenstand mit Kennung, Bindung, Beginn, Code, Zahl der betroffenen Freigaben und ihre
verantwortlichen Stellen, dazu die verlangte Entscheidung. Adressen, `externalKey`, Namen von Mitgliedern, Begründungen
und Zwecke stehen nie darin; sie zeigt die Betriebssicht (LH-FA-10.c).

**Komplexität:** linear in der Zahl der Anlässe, **Fehlermodi:** Scheitert Schritt 1, wiederholt ihn die nächste
Prüfung; Vermerke bleiben bis dahin bestehen.

**Grenzen:** `ACCEPTED` heißt, dass der Weg die Meldung übernommen hat, nicht, dass jemand sie gelesen hat. Zwei
Instanzen können dieselbe Meldung doppelt zustellen. Für einen Mandanten, der nicht `ACTIVE` ist, erreicht NET seine
Datensätze nicht (`open-iam:SPEC-446` Nr. 7 a)) und stellt nichts zu.

### LH-FA-10.c — Betriebssicht und Betriebsentscheidungen

**Eingabe:** der Sicherheitskontext einer Person und eine Abfrage oder Entscheidung. **Ausgabe:** die Sicht auf den
Mandanten dieses Kontexts oder das Ergebnis der Entscheidung.

**Sicht:** Mit der Berechtigung `READ` zeigt NET für den eigenen Mandanten:

- je offenem Auftrag Ressource, Zustand, Code, Grund, Zahl der Versuche und Gründe des Zurückhaltens (LH-FA-05.a,
  „Lesen“), dazu Zahl und Alter der offenen Aufträge je Bindung;
- je offenem Auftrag seine Entstehung, den ersten Aufruf am Ziel und die bisherige Zeit dort. Während die BLF den
  Auftrag bearbeitet, fehlen die Aufrufe, die sie noch nicht gespeichert hat, auch beendete. „Ziel noch nicht
  aufgerufen“ sagt NET nur, wenn `firstTargetCallAt` leer und `timesComplete` wahr ist, und nennt dazu, dass ein erster
  Aufruf schon laufen oder beendet sein kann. Entstand der Auftrag vor `measuredFrom` (`SPEC-134`), sagt es das nicht,
  sondern dass seine Zeiten aus der Sicherung stammen und spätere Aufrufe fehlen können;
- auf Verlangen je Ressource die abgeschlossenen Aufträge mit Ergebnis und Zeiten, seitenweise über `orders`
  (`open-iam:SPEC-675` Nr. 5 f)). Darüber stehen der heutige Stand der Ressource nach LH-FA-05.a und jede offene
  Exposition; ein verifizierter Auftrag heißt nie „Zugriff beendet“, solange eine besteht. Ein Auftrag, der während des
  Blätterns entsteht, kann fehlen; ein neuer Durchgang zeigt ihn;
- je gesendeter Operation eines offenen Auftrags den letzten Ausgang aus `results` (`open-iam:SPEC-675` Nr. 5 f)):
  `APPLIED` heißt, dass das Ziel sie angenommen hat, nicht, dass sie verifiziert ist; `FAILED`, dass sie nachweislich
  nichts geändert hat; `UNKNOWN`, dass der Ausgang offen ist. Fehlt eine Operation, wurde sie nicht gesendet; ist
  `outcomeUnknown` wahr, sagt NET, dass eine gesendete fehlen kann;
- Abweichungen, Isolationsaussage und Alter des Bestands (LH-FA-09);
- offene Expositionen mit Beginn, Ursachen, letztem Fehler, verlangter Entscheidung und Risikoentscheidung;
- Meldungen mit dem Stand ihrer Zustellung;
- Rückstände: ausstehende Ableitungen, Löschvorgaben und Übertragungen in das Verengungsprotokoll;
- je Betriebsgrenze den Grenzwert oder „nicht festgelegt“ und den gemessenen Wert (`SPEC-135`).

Kann NET einen Stand nicht lesen, zeigt es das mit dem Zeitpunkt der letzten Lesung, nie eine leere Liste. Adressen,
`externalKey` und Begründungen zeigt es nur mit der zusätzlichen Berechtigung `NET_METADATA_READ`. Unberührt bleibt, was
ein Verfahren einer bestimmten Person zeigt, etwa die Vorlage eines Antrags oder einen Befund.

**Berechtigungen:** Für jede Operation, zu der die BLF `ProvisioningAuthority` fragt (`open-iam:SPEC-674` Nr. 3),
verlangt NET die gleichnamige Berechtigung; `ADOPT` und `OWNERSHIP_RELEASE` verweigert es immer (LH-FA-08.a). Wer welche
hat, entscheidet die Anwendung über die Autorisierung des BLF-Kerns. Die technische Identität von NET erhält nur
Operationen, die diese Spezifikation NET ohne Person zuschreibt, nie `ORDER_DECISION`, `ABSENCE_CONFIRM`,
`REMOVAL_CONFIRM`, `IDENTITY_DISCLOSE`, `BINDING_ABANDON` oder `RESTORE_RELEASE`.

**Entscheidung über einen Auftrag:** Eine Person mit der Berechtigung `ORDER_DECISION` setzt einen Auftrag in
`QUARANTINED` fort (`RESUME`) oder verwirft ihn (`DISCARD`).

1. NET prüft die Berechtigung. Fehlt sie, weist es mit `ACCESS_DENIED` ab, bevor es etwas über den Auftrag sagt, und
   auditiert den Versuch. Die BLF prüft sie über `ProvisioningAuthority` erneut.
2. NET liest den Auftrag und bietet nur an, was nach den folgenden Regeln zulässig ist. Eine andere Entscheidung weist
   es mit `ORDER_DECISION_NOT_OFFERED` ab.
3. NET ruft `decide` im Sicherheitskontext der Person auf, mit der `version`, die ihr gezeigt wurde
   (`open-iam:SPEC-677` Nr. 5). Hat sich der Auftrag geändert, weist die BLF ab, und NET zeigt den neuen Stand.
4. Bleibt die Antwort aus, wiederholt NET den Aufruf mit derselben `commandId`.

- **`RESUME`** ist bei jedem Code zulässig, solange die Bindung weder gesperrt noch stillgelegt ist. Für einen
  überholten Auftrag, dessen Sollversion nicht mehr die aktuelle der Ressource ist, gilt keine weitere Bedingung: Er
  endet dabei sofort als verworfen (`ORDER_SUPERSEDED`), ohne Zugriff auf das Ziel. Das gibt keinen Entzug auf; ein
  Aufruf mit unbekanntem Ausgang bleibt offen, bis er geklärt ist. Für einen Auftrag zur aktuellen Sollversion gilt bei
  `CAPABILITY_MISSING` zusätzlich `SPEC-047`, „Fortsetzen“, und bei einem erweiternden oder neutralen muss die
  Schreibverantwortung gelten. Ob seine Freigabe noch besteht, ist keine Bedingung: Die BLF prüft das vor jedem
  Schreiben und verwirft den Auftrag dann, statt ihn auszuführen (`open-iam:SPEC-677` Nr. 2 b) und c)). NET sagt der
  Person, wenn das zu erwarten ist.
- **`DISCARD`** ist allein bei einem Entzug nach LH-FA-05.a zulässig. Einen erweiternden oder neutralen Auftrag, der
  nicht mehr gewollt ist, beendet das Ende seiner Freigabe: NET verlangt danach `RESUME`, und die BLF verwirft ihn.
- **Entzug scheitert erneut:** Kein Code ist für die BLF ein Grund, `RESUME` abzuweisen. Besteht die Ursache fort, steht
  der Auftrag danach wieder in `QUARANTINED`, der Entzug bleibt geschuldet und die Exposition offen. NET nennt der
  Person die Ursache und bietet `RESUME` erneut an; nach ihrer Behebung läuft derselbe Entzug weiter. Lässt sie sich
  nicht beheben, bietet es an, den Entzug der ganzen Ressource anzuordnen (LH-FA-04.a). Es sagt dabei, welche gültigen
  Freigaben der Ressource dann ebenfalls nicht wirken und dass ihre Rückkehr eine genehmigte Aufhebung braucht.
  Scheitert auch das, eskaliert NET weiter; der Betreiber sperrt den Zugriff im Ziel, und als letzter Ausweg bleibt die
  Stilllegung mit Rest (LH-FA-13.a).
- **Wer entscheiden darf:** Ist die Identitätsverwaltung der BLF eingebunden, muss dem Principal eine aktive Person
  zugeordnet sein (`open-iam:SPEC-677` Nr. 5). Sonst weist die BLF `RESUME` und `DISCARD` ab
  (`IDENTITY_CONTEXT_MISSING`, `ACCESS_DENIED`), und der Auftrag bleibt unverändert.

`RESUME` meldet keinen Erfolg. Der Auftrag beginnt mit Lesen, und die Exposition bleibt offen, bis ihr Ende belegt ist.

**Komplexität:** linear in der Zahl der gezeigten Einträge, **Fehlermodi:** Codes der BLF reicht NET unverändert weiter.
Kann NET eine Rückfrage zu `ProvisioningAuthority` nicht beantworten, wirft es eine Ausnahme, und die BLF weist die
Operation mit `POLICY_UNAVAILABLE` ab (`open-iam:SPEC-674` Nr. 3).

### LH-FA-10.d — Auditnachweise

**Eingabe:** ein Vorgang, den diese Spezifikation auditiert, jede Abweisung und jeder Zustandswechsel eines eigenen
Datensatzes durch eine Entscheidung oder Frist. **Ausgabe:** ein Ereignis in der Audit-Kette des Mandanten und ein
Nachweis (`SPEC-093`). **Schritte:**

1. **Schreiben.** NET schreibt den Nachweis und übergibt das Ereignis über `ModuleWorkspace.audit` in der Transaktion
   des Vorgangs (`open-iam:SPEC-446` Nr. 7 c)). Eine Abweisung, die nichts ändert, erhält eine eigene Transaktion, und
   der Aufrufer erfährt ihren Code erst danach. Führt die BLF die Transaktion, belegt ihr Ereignis den Vorgang.
2. **Binden.** Das Ereignis trägt nur Kennungen und Codes. Seine `recordId` bildet NET aus dem Inhalt des Nachweises
   (`SPEC-093`). Weil die Kette der BLF das Ereignis gegen Änderung sichert, fällt auch eine Änderung oder ein Verlust
   des Nachweises auf.
3. **Verketten.** Jeder Nachweis trägt die Korrelation des Aufrufs und nennt die Nachweise, aus denen er folgt. Arbeit
   ohne Aufruf beginnt eine neue Korrelation und nennt ebenso ihren Auslöser.

**Entscheidungskette:** Zu einem ausgeführten Auftrag führen diese Nachweise, in dieser Folge:

| Glied | Nachweis nennt |
| --- | --- |
| Entscheidung | Antrag, Vorlage, Personen, Fassung der Politik und die genehmigte Version der Freigabe |
| Ableitung | Versionen der Freigaben, Regeln, Prioritäten und Zielabbildungen, Bindung mit Fassung, die erfassten und entfallenen Bedarfe, bei entfallenen mit ihrer Ressource |
| Erfassung | nach dem Commit: Ressourcen und Aufträge aus `RecordResult` (`open-iam:SPEC-676` Nr. 1) |
| Ausführung | Ereignisse der BLF zu Auftrag und Ressource (`open-iam:SPEC-679` Nr. 2) |
| Ergebnis | Ressource, Sollversion und Ergebnisart: verifiziert, in Quarantäne, verworfen (auch überholt) oder unbekannt |
| Entzug beendet | sobald ein Entzug nach LH-FA-05.a verifiziert ist: Bedarfe und Ressource und ob das Ende bestehender Verbindungen zugesagt ist (LH-FA-07.a); in `causedBy` die Ergebnisse der Aufträge, die ihn ausgeführt haben, soweit NET sie lesen konnte; NET hält sie vorher fest |

NET führt zu jedem Bedarf seine Ressource (`SPEC-107`). Fehlt die Angabe nach einem Abbruch, holt NET sie samt dem
Nachweis der Erfassung aus `ResourceView` nach, das die lebenden Bedarfe jeder Ressource nennt, spätestens bevor es den
Bedarf entfallen lässt. So nennt schon der Nachweis der Ableitung die Ressource eines Entzugs. Aufträge, die später zu
ihr entstehen, gehören über `resourceId` und Sollversion dazu.

Das Ergebnis eines Auftrags hält NET fest, sobald es seinen Zustand in `openOrders` oder `orders` liest:

- **Verifiziert** bei `VERIFIED`. Das gilt für die Sollversion des Auftrags; ob der Zugriff jetzt beendet ist, sagt
  allein LH-FA-05.a.
- **Verworfen** bei `DISCARDED`. Der Nachweis nennt den Code des Auftrags in `code`. Mit `ORDER_SUPERSEDED` ist der
  Auftrag überholt: Einen Entzug führt ein neuerer weiter, eine Erweiterung nur, wenn ihr Bedarf noch besteht.
- **In Quarantäne** bei `QUARANTINED`, je Eintritt einmal (`quarantined` in `SPEC-135`).
- **Unbekannt,** wenn ein vollständiger Durchlauf von `orders` den Auftrag nicht nennt oder die BLF die Ressource nicht
  kennt, etwa nach einem Restore. Für eine unbekannte Ressource antwortet sie mit `ACCESS_DENIED` wie bei fehlender
  Berechtigung. Über `READ` entscheidet NET selbst (`ProvisioningAuthority`), wird bei einer unbekannten Ressource aber
  nicht gefragt. Hat NET den Aufruf nicht selbst abgelehnt, heißt der Code deshalb, dass die BLF die Ressource nicht
  kennt.
- **Noch keines,** solange eine Lesung scheitert.

Eine Teilwirkung ergibt sich erst aus den Ergebnissen aller Ressourcen einer Freigabe (LH-FA-05.b).

**Scheitert das Audit,** scheitert der ganze Vorgang, weil beides in einer Transaktion steht. Eine Erweiterung wird dann
nicht wirksam. Eine Verengung wiederholt NET, wenn sie ohne Aufruf fällig war; sonst erhält der Aufrufer den Fehler und
wiederholt sie. Ein Ablauf gilt unabhängig davon, sobald sein Zeitpunkt erreicht ist (LH-FA-04.c).

**Inhalt:** Nachweise nennen Kennungen, Versionen, Codes, Personen als Principal und, wo ein Verfahren sie verlangt, die
Begründung. Sie enthalten keine Zugangsdaten, Adressen, `externalKey`, Namen von Mitgliedern oder Feldwerte. Logs und
Metriken nennen auch Personen und Begründungen nicht.

**Lesen:** Ereignisse liest eine Person mit `audit.read` über die BLF (`open-iam:SPEC-481`). Die Nachweise dazu zeigt
NET mit derselben Berechtigung und nur für den eigenen Mandanten, Begründungen nur mit `NET_METADATA_READ`.

**Prüfen:** NET rechnet beim Zeigen und auf Verlangen für einen Zeitraum nach, ob jedes eigene Ereignis der Kette,
dessen Nachweis noch aufzubewahren ist, seinen unveränderten Nachweis hat. Fehlt er oder weicht er ab, hält NET das je
Ereignis einmal als eigenen Vorgang mit dem Code `EVIDENCE_INVALID` fest, zeigt es und eskaliert (`SPEC-105`). Die Kette
selbst prüft die BLF nach jedem Aufbewahrungslauf, bei der Initialisierung mit `RestoreNotice` und wenn der Betreiber
`AuditVerifier` aufruft (`open-iam:SPEC-482` Nr. 2). Er richtet das regelmäßig ein; einen Befund daraus erhält er, nicht
NET.

**Aufbewahrung:** Wie lange Ereignisse bleiben, legt der Betreiber in der BLF fest (`open-iam:SPEC-123`). Für die
Nachweise trägt er `NET_EVIDENCE_RETENTION` (`SPEC-098`) ein, nicht kürzer als dort; ohne Eintrag entfernt NET keinen.
Versionen von Freigaben, Regeln und Zielabbildungen, die ein Nachweis nennt, bleiben so lange wie er. Abgelaufene
Nachweise entfernt NET und auditiert Zeitraum und Zahl. Geschlossene Expositionen, Befunde, Meldungen, entfallene
Bedarfe und aufgehobene Anordnungen entfernt es nach derselben Frist. Unabhängig vom Alter bleiben: die Nachweise, auf
denen eine nicht beendete Freigabe oder eine offene Exposition beruht, samt denen, die sie in `causedBy` nennen, und
eine durch Nachweis des Betreibers geschlossene Exposition, solange die BLF ihre Ressource führt. Mit einem Mandanten
entfernt der Löschlauf der BLF auch alle Datensätze von NET (`open-iam:SPEC-446` Nr. 3 i)).

**Komplexität:** konstant je Vorgang, beim Prüfen linear in der Zahl der Ereignisse, **Fehlermodi:** siehe „Scheitert
das Audit“.

**Grenzen:** Ereignisse seit dem letzten Prüfpunkt der Kette sind gegen jemanden mit Schreibzugriff auf die Datenbank
nicht gesichert (`open-iam:SPEC-123`). Das Lesen des Audits ist selbst kein Ereignis (`open-iam:SPEC-481` Nr. 6). Dass
eine Begründung keine Netzwerkdaten enthält, kann NET nicht prüfen; die Eingabe weist darauf hin.

### LH-FA-11.a — Abgleich mit Verengungen nach einem Restore

**Eingabe:** die Datenhaltung eines Mandanten und sein **Verengungsprotokoll**, das außerhalb des Restore-Bereichs in
der Ablage der BLF liegt (`SPEC-033`). **Ausgabe:** ein geprüfter Mandant oder zurückgehaltene Erweiterungen.

Eine **Verengung** ist:

- das vorzeitige Ende einer Freigabe;
- jede verengende Änderung einer Freigabe, Regel, Quelle, Grenze, Genehmigungspolitik, Priorität, Zielabbildung oder
  Zuordnung, auch die Sperre einer Zuordnung und eine Zuordnung, die mehrdeutig wird;
- das Ende eines Netzwerkobjekts und jede verengende Änderung der Kommunikation eines Dienstes (`SPEC-048`);
- eine Schutzmaßnahme (LH-FA-04.a);
- die Sperre oder Stilllegung einer Zielbindung durch NET, der Entzug ihrer Schreibverantwortung, die Freigabe oder
  Bestätigung jeder neuen Fassung (LH-FA-13.a, Schritt 9), jeder Beginn von `confirmationRequired` (`SPEC-004`) und jede
  Beurteilung eines fremden Objekts als `AFFECTS` (LH-FA-09.c).

Eine Änderung, die zugleich erweitert, etwa eine ausgetauschte Adresse, zählt mit, ebenso jede, bei der sich eine
Verengung nicht ausschließen lässt. Der Ablauf einer Freigabe oder Zuordnung zählt nicht, weil sein Zeitpunkt schon in
den Daten steht.

**Schritte:**

1. **Festhalten.** Jede Verengung schreibt in ihrer Transaktion einen Eintrag in die Datenhaltung. Sperrt NET eine
   Bindung, legt es sie still oder gibt es eine neue Fassung frei, führt die BLF die Transaktion. NET schreibt den
   Eintrag dann vorher in einer eigenen. Nach der Sperre (`blockBinding`) oder Stilllegung (`retireBinding`) vermerkt
   NET am Eintrag, dass sie vollzogen ist. Fehlt der Vermerk beim Start, etwa nach einem Abbruch oder einem Restore,
   holt NET sie nach. Eine Stilllegung mit Rest (`abandonBinding`, LH-FA-13.a) holt es nicht selbst nach, weil zwei
   Personen sie bestätigen. NET schreibt ihren Eintrag vor jedem Aufruf von `abandonBinding` und führt in der
   Datenhaltung, dass er diese Stilllegung meint. Liefert der Aufruf `false` oder weist die BLF ihn ab, ist der Eintrag
   ohne Wirkung erledigt. Fehlt die Antwort, bleibt er offen, bis eine Lesung `RETIRED` zeigt, derselbe Aufruf mit
   derselben `commandId` ein Ergebnis liefert oder die Sperre der Bindung aufgehoben ist. Mit der Sperre entfällt auch
   die erste Bestätigung, und ein später Aufruf wirkt nicht mehr. Eine Abweisung der Wiederholung erledigt ihn nicht,
   weil der erste Aufruf dann noch wirken kann, ebenso wenig die Antwort auf den Aufruf einer anderen Person oder mit
   anderer `commandId`, außer sie ist `true`. Die Sperre hebt eine neue Freigabe der Bindung auf; ein offener Eintrag
   zur Stilllegung mit Rest hält diese Freigabe nicht auf. Nach einem Restore ist er erledigt, wenn die Bindung nicht
   `RETIRED` ist. Die Sperre, die ihr vorausging, holt NET nach. Bis dahin ruhen die erweiternden Aufträge dieser
   Bindung (`SPEC-037`). Solange ein anderer Eintrag zu einer Sperre oder Stilllegung offen ist, gibt NET weder die
   Bindung noch ihre Ablösung frei. Vor jedem Versuch liest NET die Bindung. Der Eintrag ist ohne weiteren Aufruf
   erledigt, wenn sie schon `RETIRED` ist oder die BLF sie nicht kennt, wenn die BLF eine Stilllegung mit
   `BINDING_IN_USE` ablehnt oder wenn eine Person über ihn nach Schritt 5 entschieden hat. NET vermerkt das am Eintrag.
   Scheitert das Nachholen sonst, wiederholt NET es und eskaliert (LH-FA-10).
2. **Übertragen.** In derselben Transaktion übergibt NET den Eintrag der BLF (`record`, `SPEC-033`). Diese überträgt ihn
   nach dem Commit in das Protokoll und wiederholt das bis zum Erfolg (`open-iam:SPEC-1013` Nr. 4). Ob er angekommen
   ist, liest NET über `states`. Die Verengung wirkt unabhängig davon; einen Rückstand meldet NET.
3. **Vergleichen.** Nach jeder Initialisierung vergleicht NET je Mandant Datenhaltung und Protokoll, ebenso eine
   laufende Instanz, die eine jüngere Ursache `NET_START_CHECK` vorfindet (`SPEC-037`). NET liest zuerst die als
   übertragen geführten Einträge der Datenhaltung (`ARCHIVED`), dann das ganze Protokoll mit allen Seiten und zuletzt
   alle Einträge der Datenhaltung. Eine Übertragung durch eine andere laufende Instanz gilt so nicht als Abweichung.
   Eine gefundene Abweichung zählt erst, wenn ein danach begonnener zweiter Vergleich sie ebenfalls findet. Der Mandant
   ist **ungeprüft**, wenn eine Bedingung zutrifft:
   - Der Betreiber hat einen Restore angegeben (`RestoreNotice`), der für den Mandanten noch nicht bestätigt ist. Das
     gilt auch für einen Mandanten, der erst nach dem Restore angelegt wurde: Die BLF verwirft bei ihm nichts, sperrt
     ihn aber ebenso (`open-iam:SPEC-428` Nr. 6), und NET behandelt ihn wie jeden anderen. Vermeiden lässt sich das,
     wenn der Betreiber die Angabe entfernt, sobald der Vertrag es zulässt.
   - Das Protokoll enthält einen Eintrag, den die Datenhaltung nicht kennt.
   - Dem Protokoll fehlt ein Eintrag, den die Datenhaltung als übertragen führt.
   - Das Protokoll ist nicht lesbar (`UNREADABLE`), oder die Ablage ist abgeschaltet (`DISABLED`).
   - Der Betreiber hat angegeben, dass er im Protokoll einen Eintrag entfernt hat (`ArchiveRepairNotice`, `SPEC-134`),
     und die Angabe ist für den Mandanten noch nicht bestätigt.
   - Er war schon ungeprüft, und Schritt 5 steht noch aus. Den Zustand und seine Gründe führt NET dauerhaft
     (`SPEC-134`). Ist `UNREADABLE` der einzige Grund, genügt statt Schritt 5 ein späterer Vergleich ohne Befund, auch
     im laufenden Betrieb; bei jedem anderen genügt er nicht.
4. **Zurückhalten.** Ab jeder Initialisierung ruhen die erweiternden Aufträge aller Zielbindungen mit der Ursache
   `NET_START_CHECK` (`SPEC-037`). Ist der Mandant nach dem Vergleich ungeprüft, setzt NET `NET_RESTORE_UNCONFIRMED`,
   bevor es `NET_START_CHECK` beendet. Diese Ursache endet, wenn der Mandant durch Schritt 5 oder einen späteren
   Vergleich nach Schritt 3 geprüft ist. Entzüge laufen weiter. NET zeichnet Entscheidungen weiter auf, Bedarfe nach
   LH-FA-13.a, Schritt 6; ihre Erweiterungen warten. Eine gültige Freigabe, deren vorzeitiges Ende ein Eintrag dieser
   Installation belegt, beendet NET selbst nach LH-FA-05.a. Ein Eintrag mit fremder oder ohne `installationId` beendet
   nichts; über ihn entscheidet eine Person in Schritt 5.
5. **Prüfen und bestätigen.** NET legt einer berechtigten Person den Bestand des Mandanten vor, dazu jeden Eintrag, den
   die Datenhaltung nicht kennt, die verwaisten Ressourcen und den Hinweis, dass zuletzt nicht übertragene Verengungen
   fehlen können.
   - Zu jedem unbekannten Eintrag verengt oder beendet die Person das Objekt neu, oder sie behält den
     wiederhergestellten Umfang bei. Beibehalten ist eine Erweiterung und braucht die Genehmigung nach LH-FA-04.b, bei
     einer Zielbindung die Freigabe nach LH-FA-13.a.
   - Fehlt eine belegte Schutzmaßnahme im wiederhergestellten Stand, ordnet die Person sie neu an, auch für eine noch
     nicht vorhandene Ressource, oder sie hebt sie auf. Welche Ressource gemeint war, sagt der Eintrag nicht. Die
     Aufhebung braucht deshalb immer die Genehmigung nach LH-FA-04. NET weist darauf hin, dass die Sperre nur dann auch
     andere Regeln erfasst, wenn die Person die gesperrte Kommunikation mit angibt.
   - Ein unbekannter Eintrag mit `RULE` verlangt immer einen Entscheid, auch wenn die Datenhaltung das Objekt nicht
     enthält: Es kann ein Verbot gewesen sein (`SPEC-127`). Die Person legt es neu an, oder sie erklärt mit der
     Genehmigung nach LH-FA-04.b, dass nichts fehlt. Was es verbot, sagt der Eintrag nicht.
   - Nimmt die Person ein Objekt erneut außer Betrieb, zeigt NET vorher die Verbote, die es nennen, und was
     `heldMembers` (`SPEC-127`) festhalten würde. Sie kann Objekte, Adressen und Selektoren hinzufügen, die der
     wiederhergestellte Stand nicht mehr nennt. Das ist eine Verengung. Über Einträge mit `RULE` entscheidet sie vor
     denen mit `OBJECT`, weil ein neues Verbot kein Objekt nennen kann, das schon `RETIRED` ist.
   - Fehlt eine belegte Sperre einer Zuordnung (`ASSIGNMENT_BLOCK`) im wiederhergestellten Stand, setzt die Person sie
     neu, oder sie erklärt sie mit Bestätigung durch eine zweite Person für aufgehoben. Auch hier sagt der Eintrag
     nicht, welches Objekt gemeint war.
   - Ein unbekannter Eintrag zu einer Bindung verlangt immer einen Entscheid, auch wenn die Datenhaltung sie nicht
     kennt. Sie kann eine Bindung abgelöst haben, die der Restore zurückgebracht hat (LH-FA-13.b). Welche das war, sagt
     der Eintrag nicht. Die Person entscheidet dann für jede wiederhergestellte Bindung des Mandanten, ob die Verengung
     auch sie betrifft.
   - Über die Genehmigungspolitik ist immer zu entscheiden, auch ohne unbekannten Eintrag: Ein Antrag mit `POLICY` führt
     eine neue Fassung ein oder behält die wiederhergestellte bei (LH-FA-04.b, „Ungeprüfter Mandant“). Er entscheidet
     alle unbekannten Einträge mit `APPROVAL_POLICY`, die seine Vorlage nennt; für einen späteren ist ein weiterer
     nötig.
   - Ein unbekannter Eintrag mit `ASSIGNMENT` und `origin = PERSON` verlangt immer einen Entscheid, auch wenn die
     Datenhaltung die Zuordnung nicht enthält: Sie kann ein Objekt unter ein Verbot gestellt haben. Die Person trägt sie
     neu ein, oder sie erklärt mit der Genehmigung nach LH-FA-04.b, dass nichts fehlt.
   - Sonst ist kein eigener Entscheid nötig, wenn die Datenhaltung ein anderes Objekt nicht enthält, wenn NET die
     Freigabe nach Schritt 4 beendet hat oder wenn eine Quelle die Zuordnung oder das Objekt verengt hatte (`origin =
     SOURCE`) und die Quelle, die der Eintrag nennt (`sourceId`), nach dieser Initialisierung mit `mode = FULL`
     geliefert hat und diese Lieferung nach LH-FA-01.a, Schritt 2 gilt.
   - NET legt je Zielbindung die Objekte vor, die der Bestand der BLF nicht kennt (LH-FA-08.a). Über jedes mit `OWN`
     entscheidet die Person nach LH-FA-05.a.
   - Der Betreiber weist je Zielbindung nach, dass er im Ziel geprüft hat, was seit der Sicherung angelegt wurde. Ohne
     diesen Nachweis scheitert die Bestätigung. Die Liste der BLF hilft bei der Prüfung, ersetzt sie aber nicht: Sie
     nennt nichts aus Bindungen und Teilen, die der wiederhergestellte Stand nicht kennt, und in geteilten Bereichen nur
     eigene Objekte.
   - Eine noch nicht verbrauchte Genehmigung gilt nur weiter, wenn sie erteilt wurde, nachdem die letzte Initialisierung
     den Mandanten als ungeprüft festgestellt hat; jede ältere ist neu zu erteilen. Dasselbe gilt für Entscheidungen
     über Abweichungen, für Beurteilungen `HARMLESS` (LH-FA-09.b, LH-FA-09.c), für Risikoentscheidungen und für einen
     Nachweis des Betreibers, den die zweite Person noch nicht bestätigt hat (LH-FA-10.a). Jede Initialisierung setzt
     diesen Zeitpunkt neu. Bei einem angegebenen Restore erkennt NET ältere auch an `lastRestoreId` (`open-iam:SPEC-446`
     Nr. 7 e)).
   - Mit der Bestätigung des ganzen Bestands übernimmt NET in einer Transaktion die unbekannten Einträge als erledigt in
     die Datenhaltung, beendet den ungeprüften Zustand und auditiert das. In derselben Transaktion übergibt es der BLF
     jeden übernommenen mit der eigenen `installationId` und jeden, der dem Protokoll fehlt, mit derselben `entryId` und
     demselben Inhalt erneut; ein Doppel entsteht dadurch nicht (`open-iam:SPEC-1013` Nr. 2 a)). Einen fremden übergibt
     es nicht, weil die BLF ihn sonst mit der eigenen Kennung führte. Die Bestätigung scheitert, solange ein unbekannter
     Eintrag nicht entschieden ist, auch wenn er erst nach der Vorlage hinzukam, oder solange über die
     Genehmigungspolitik nicht entschieden ist. Andere Änderungen seit der Vorlage hindern sie nicht, weil jede ihr
     eigenes Verfahren durchläuft.
6. **Restore-Sperre.** `ProvisioningAuthority` erlaubt einer berechtigten Person die Freigabe (`RESTORE_RELEASE`,
   `open-iam:SPEC-680` Nr. 3) erst, wenn der Mandant geprüft ist. NET meldet der BLF keine Einschränkung als belegt
   (`RestrictionLedger`), damit kein erweiternder Auftrag vor dieser Freigabe läuft.
7. **Wartende Bindung.** Nach einem angegebenen Restore kann eine Bindung warten, weil Objekte unter einer anderen
   Konfiguration oder Umsetzung entstanden sein können (`open-iam:SPEC-675` Nr. 3 b)). Dann beginnt für sie auch kein
   Bestandslauf. Ist im Ziel geprüft, dass kein solches Objekt besteht, legt eine berechtigte Person die Bindung
   unverändert neu vor, und eine andere gibt sie frei. Erst danach zählt ein Bestandslauf für Schritt 5.

**Gesperrter Mandant:** Ist ein Mandant gesperrt, auch durch eine Löschvormerkung oder eine Person des Mandanten, ruhen
in der BLF alle seine Aufträge, auch Entzüge (`open-iam:SPEC-301` Nr. 6 a)). Ein kurz vorher freigegebener Aufruf kann
trotzdem noch wirken.

- NET kann seine Daten dann weder lesen noch schreiben. Es beendet keine Freigabe, liest das Protokoll nicht und kann
  offene Zugriffe weder zeigen noch eskalieren. Läuft eine Freigabe während der Sperre ab, bleibt ihr Zugriff im Ziel
  bestehen, ohne dass NET das meldet. Muss er enden, sperrt der Betreiber ihn im Ziel; die Anleitung für den Betreiber
  sagt das.
- Das Aufheben der Sperre gibt keine Erweiterung frei, die `NET_START_CHECK` zurückhält. Der Vergleich nach Schritt 3
  folgt danach, und die Ursache bleibt bis zu seinem Ende bestehen. Abläufe und Meldungen holt NET nach.

**Gelöschter Mandant:** Die BLF entfernt die Datensätze des Mandanten aus der Datenhaltung und vorher seine Einträge aus
dem Protokoll, auch solche anderer Installationen (`open-iam:SPEC-1013` Nr. 8). Vorher gilt er nicht als gelöscht. NET
hat dabei nichts zu tun. Bei abgeschalteter Ablage entfällt das: Der Mandant wird gelöscht, seine früher übertragenen
Einträge bleiben in der Ablage, und der Betreiber entfernt sie dort selbst (`open-iam:SPEC-411` Nr. 10).

**Komplexität:** linear in der Zahl aller Einträge des Mandanten, **Fehlermodi:**

- **Beim Start** ist die Ablage nicht erreichbar, oder eine ihrer Tabellen fehlt oder ist nicht lesbar: Die
  Initialisierung scheitert, und kein Auftrag läuft, auch kein Entzug (LH-FA-12.a). Der Betreiber stellt die Ablage her.
- **Danach** ist das Protokoll nicht lesbar: Die Installation arbeitet weiter, Entzüge laufen, der Mandant ist
  ungeprüft, und NET meldet den Zustand. Bestätigen lässt er sich nur mit lesbarem Protokoll. Schon ein einzelner
  Eintrag kann es unlesbar machen:
  - **Falsche Form:** Die BLF nennt ihn mit `entryId` in ihrem Log (`open-iam:SPEC-1013` Nr. 2 c)). Der Betreiber
    beendet alle Instanzen, sichert den Eintrag, entfernt ihn aus der Ablage und startet alle mit derselben
    `ArchiveRepairNotice` (`SPEC-134`). Eine noch laufende Instanz fände sonst nichts mehr und gäbe die Erweiterungen
    frei. Der Mandant ist dann ungeprüft, bis Schritt 5 abgeschlossen ist. Kennt die Datenhaltung den Eintrag als
    übertragen, übergibt NET ihn dabei neu. Einen, den sie nicht kennt, legt der Betreiber der entscheidenden Person
    vor; er kann der einzige Beleg eines nicht angegebenen Restores sein. Unterlässt der Betreiber die Angabe, kann NET
    das wie einen nicht angegebenen Restore nicht erkennen.
  - **Unbekannter Wert** (`SPEC-033`): NET nennt ihn mit `entryId` in seiner Meldung. Der Eintrag ist gültig und wird
    nicht entfernt. Der Betreiber setzt wieder eine Version von NET ein, die ihn kennt.
- **Abgeschaltet:** Mit abgeschalteter Ablage bleibt jeder Mandant ungeprüft, und seine Erweiterungen ruhen. NET meldet
  das. Auch nach dem Einschalten ist Schritt 5 nötig: Verengungen aus dieser Zeit standen nur in der Datenhaltung, und
  ein Restore kann sie unbemerkt entfernt haben. Für den Betrieb verlangt Open NET deshalb eine eingeschaltete Ablage,
  auch wenn die BLF ohne sie auskommt.
- **Endgültig verloren:** Der Betreiber richtet die Ablage nach der Anleitung der BLF neu ein; danach gilt Schritt 5.

**Grenzen:** Vor einem Restore beendet der Betreiber alle Instanzen. Danach bindet er keine ältere Version eines
Adapters ein, als zuvor lief (`open-iam:SPEC-675` Nr. 3 c)). Er muss jeden Restore angeben und die Ablage getrennt von
der Datenhaltung sichern. Einen nicht angegebenen Restore erkennt NET nur, wenn seit der Sicherung eine Verengung
übertragen wurde und das Protokoll nicht mit zurückgesetzt ist. Jede Installation braucht eine eigene Ablage, auch eine
Testinstallation aus einer Kopie der Datenhaltung. Eine Verengung, die beim Verlust der Datenhaltung noch nicht
übertragen war, fehlt im Protokoll. Einträge bleiben, bis der Mandant gelöscht wird; eine Frist gibt es nicht.

### LH-FA-12.a — Zusammensetzen einer Installation

**Eingabe:** die Bausteine, die die Anwendung verbindet. **Ausgabe:** eine betriebsbereite Installation oder ein Fehler
der Initialisierung, der das fehlende Teil nennt. **Schritte:**

1. **Verbinden.** Die Anwendung verbindet BLF-Kern, `blf-provisioning`, Datenhaltung, Open NET und die Adapter der Ziele
   (LH-FA-13.a, Schritt 1). NET liefert dafür Bausteine und sucht selbst nichts im Klassenpfad. Was NET braucht und was
   es für die BLF umsetzt, nennt `SPEC-124`. Ein Modul von Open IAM ist nicht darunter.
2. **Melden.** NET nimmt als `InitializationParticipant` an der Initialisierung teil (`open-iam:SPEC-428` Nr. 1), nennt
   mit `domainId()` seine Fachdomäne `net` und in `requiredPorts` jeden verlangten Baustein aus `SPEC-124` und jeden
   Vertrag, den NET selbst für die BLF umsetzt. Ist einer nicht gebunden, beendet die BLF die Initialisierung mit
   `PORT_NOT_CONFIGURED` und seinem Namen. Ein Vertrag, den NET umsetzt, zählt nur, wenn er für `net` gebunden ist, und
   ist je Fachdomäne höchstens einmal gebunden; sonst nennt der Fehler dazu `net` (`open-iam:SPEC-674` Nr. 3 h)). Die
   Ablage der BLF und ihre Tabellen prüft diese selbst (`open-iam:SPEC-411` Nr. 7, `open-iam:SPEC-1013` Nr. 7).
3. **Version prüfen.** In `validateConfiguration` vergleicht NET die Version, die `blf-provisioning-api` und `blf-api`
   im Klassenpfad angeben (`open-iam:SPEC-062`), mit der Spanne, gegen die dieses Release von NET geprüft ist. Liegt
   eine außerhalb oder fehlt die Angabe, scheitert die Initialisierung mit `PORT_NOT_CONFIGURED` und der `artifactId`.
   Die BLF prüft das für fremde Module nicht selbst (`open-iam:SPEC-428` Nr. 10).
4. **Einstellungen prüfen.** Ebenfalls dort prüft NET seine Angaben `installationId` (`SPEC-033`) und
   `ArchiveRepairNotice` (`SPEC-134`, falls vorhanden), die Betriebsstelle der Installation (LH-FA-10.b) und
   `OperatingLimits` (`SPEC-135`, falls vorhanden). Fehlt eine verlangte Angabe oder ist eine ungültig, scheitert die
   Initialisierung mit `INSTALLATION_CONFIGURATION_INVALID` und ihrem Namen.
5. **Beginnen.** Erst mit dem Startsignal nach `READY` nimmt NET Arbeit auf und beantwortet Aufrufe der Anwendung;
   vorher weist es sie mit `NOT_INITIALIZED` ab. Rückfragen der BLF nach `SPEC-124`, „Umgesetzt“ beantwortet es
   unabhängig davon immer, damit kein Entzug auf das Signal wartet.

**Nicht betriebsbereit:** Nach einem Fehler steht die Installation nicht auf `READY`; kein Aufruf wird bedient, und kein
Auftrag läuft. NET ersetzt einen fehlenden Baustein nicht und läuft nicht mit verringertem Umfang. Die Initialisierung
beenden dagegen nicht:

- **Kein Adapter** für einen Zieltyp oder ein abgewiesenes Netzwerkprofil: Seine Bindungen schreiben nicht, die übrigen
  arbeiten (LH-FA-13.a, Schritt 2).
- **Keine Quelle** von Zuordnungen: NET kann nichts Neues zuordnen (LH-FA-01.a).
- **Nicht lesbare Einträge im Verengungsprotokoll** oder eine abgeschaltete Ablage: Der Mandant gilt als ungeprüft, und
  Erweiterungen ruhen. Fehlt dagegen eine Tabelle der Ablage oder ist die Ablage nicht erreichbar, scheitert der Start
  (LH-FA-11.a).
- **Fehlende Zusage des Vertrags:** Ihre Folge steht in Abschnitt 6 unter „Fehlende Zusagen“.

**Ohne Open IAM:** Wer handelt, sagt der Sicherheitskontext der BLF, und was die Person darf, entscheidet deren
Autorisierung. Ob zwei Principals dieselbe Person sind, lässt sich ohne Identitätsverwaltung nicht erkennen (LH-FA-13.a,
„Zwei Personen“). NET sagt das bei jeder Genehmigung, die mehrere Personen verlangt.

**Mit Open IAM in einer Installation:** Beide teilen sich BLF-Kern, `blf-provisioning`, Datenhaltung, Mandanten und
Audit. Getrennt bleiben Datensätze, Bindungen, Aufträge, Restore-Sperren und Zurückhaltungen, weil die BLF sie je
Fachdomäne führt; NET trägt `net`.

- **Unabhängig:** Eine Störung an einem Ziel, eine gesperrte Bindung oder eine ausstehende Freigabe der einen Fachdomäne
  hält die andere nicht auf.
- **Gemeinsam betroffen:** Die Initialisierung gilt für alles zusammen. Ein fehlender Baustein von NET verhindert auch
  den Betrieb von IAM und umgekehrt. Ebenso wirken Sperre und Löschung eines Mandanten auf beide. Zwei Bindungen mit
  sich überschneidendem Verwaltungsbereich weist die BLF auch zwischen den Fachdomänen ab, außer mit gemeinsamer
  `coordinationRef` (LH-FA-13.a, „Verwaltungsbereich“).
- **Version:** Beide laufen mit derselben Version der BLF. Sie muss in der Spanne von NET und in der von IAM liegen.
- **Fachliche Kopplung:** NET liest keine Daten von IAM und ruft kein IAM-Modul auf. Soll eine Angabe aus IAM wirken,
  bringt die Anwendung sie über einen Vertrag von NET ein: Zugehörigkeiten als Quelle (`SPEC-050`), Anträge und
  Widerrufe über die Anwendungsports mit einem berechtigten Principal. Es gelten dieselben Prüfungen wie ohne IAM.
- **Kein stiller Durchgriff:** Verliert eine Person in IAM ihre Rechte, kann sie in NET nicht mehr entscheiden. Schon
  erteilte Freigaben bleiben. Sollen sie enden, veranlasst die Anwendung das ausdrücklich.

**Mehrere Prozesse:** Alle Prozesse an derselben Datenhaltung verwenden dieselbe Komposition. Einer ohne NET könnte
Aufträge von NET übernehmen, ohne sie ausführen zu können, und startet nicht, solange ein Eintrag des Löschprotokolls
NET verlangt (`open-iam:SPEC-428` Nr. 8). Wer beide Fachdomänen getrennt betreiben will, gibt ihnen getrennte
Installationen; dann erkennt die BLF keine Überschneidung zwischen ihnen, und es gilt allein der Nachweis der
Schreibverantwortung (LH-FA-08).

**Gleichzeitige Arbeit:** Jeder Prozess führt die zeitgesteuerte Arbeit von NET aus. Jede Änderung eines eigenen
Datensatzes nennt den Stand, den sie gelesen hat. Hat ihn inzwischen ein anderer Vorgang geändert, wird die Transaktion
ganz verworfen, und die Arbeit beginnt mit dem neuen Stand von vorn. Für die Entscheidung einer Person gilt dabei:

- Ein Widerruf, ein anderes Ende einer Freigabe und ein Notfallentzug werden immer von selbst wiederholt. Sie beenden
  den Zugriff auch auf dem neuen Stand.
- Eine andere Verengung stuft NET am neuen Stand neu ein, bei einer Berechtigung nach LH-FA-02.a, „Geänderte
  Berechtigung“, bei einer Regel, Quelle oder Grenze nach LH-FA-03.a. Ist sie auch dort eine reine Verengung, wird sie
  wiederholt. Sonst würde sie etwas zurückbringen, das eine andere Person gerade entzogen hat: Verengt eine auf Port 80
  und eine andere zugleich auf Port 443, setzt sich nur die erste durch. NET weist die zweite ab und zeigt den neuen
  Stand.
- Jede weitere Entscheidung weist NET ab und zeigt den neuen Stand. Dazu gehört die Bestätigung, dass eine Zuordnung
  endet, weil das Zugriff öffnen kann (LH-FA-01.a, „Ende einer Zuordnung“).

Scheitert eine Arbeit in einem Mandanten, laufen die übrigen Mandanten und Arbeiten weiter; die gescheiterte beginnt mit
ihrem nächsten Durchlauf erneut (`SPEC-151`).

**Keine zweite Auftragsmaschine:** NET führt Freigaben, leitet Bedarfe ab und entscheidet über Abweichungen. Reihenfolge
innerhalb einer Ressource, Wiederholung, Schreibsperre, Verifikation und Wiederaufnahme liegen allein in der BLF. Die
Stufen nach LH-FA-06.b ordnen nur, wann NET einen Bedarf aufzeichnet.

**Komplexität:** konstant je Initialisierung, **Fehlermodi:** Die Anwendung behebt den gemeldeten Fehler und ruft die
Initialisierung erneut auf.

**Grenze:** Bindet die Anwendung den `InitializationParticipant` von NET nicht, entfallen die Prüfungen der Schritte 2
bis 4, und die BLF wird trotzdem `READY`. NET erhält dann kein Startsignal: Es nimmt keine Arbeit auf und weist jeden
Aufruf ab. Schon erfasste Aufträge führt die BLF weiter aus, soweit sie nicht zurückgehalten sind. Fehlt dann auch
`ReleaseCheck`, schreibt sie nichts, auch keinen Entzug (`open-iam:SPEC-674` Nr. 3 h)).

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
   - **Einhaltung der Zeitgrenzen:** Der Consumer bindet nur einen Adapter ein, der `PTC-CT-28` für diese
     `connectorVersion` und die verwendete Konfiguration bestanden hat (LH-FA-05.a, „Verspätetes Senden“). Fehlt der
     Nachweis für eine Operation, gilt sie als nicht nachgewiesen, fehlt er für `read`, gilt das für jede
     (`open-iam:SPEC-678` Nr. 1). Die BLF sendet sie dann nicht, auch keinen Entzug; was daraus folgt, sagt `SPEC-047`.
     Fehlt er nur für `list`, weist das niemand ab.
   - **Eigene Grenzen:** Eine Grenze, die nur der Adapter kennt, etwa den Umfang seiner Rechte im Ziel, prüft er in
     jedem `apply` vor dem Schreiben erneut (`open-iam:SPEC-677` Nr. 5). Die BLF nimmt `RESUME` auch nach
     `PRIVILEGE_EXCEEDED` und `SCOPE_VIOLATION` an und verlässt sich auf diese Prüfung.
   - **Nicht deklarierte Inhalte:** Der Consumer bindet nur einen Adapter ein, der `PTC-CT-31` für diese
     `connectorVersion`, die verwendete Konfiguration und jede Klasse bestanden hat, die eine Bindung zum Schreiben
     freigibt. Ohne den Nachweis gilt `undeclaredContent` als `UNDETERMINED` (`open-iam:SPEC-678` Nr. 1). `inSync` wird
     dann für keine Regel der Klasse wahr: Nach dem ersten vollständigen Lauf gilt jede als ungeklärt und damit als
     offene Exposition (LH-FA-09.b), und die Isolationsaussage der Bindung ist `BROKEN`. Weder NET noch die BLF weist
     die Bindung deshalb ab.
   - **Leserecht:** Ein Ziel kann Felder und ganze Objekte, die das Konto nicht lesen darf, ohne Fehler und ohne Hinweis
     weglassen. Der Betreiber gibt deshalb dem Konto des Connectors und dem der Umgebungsabfrage (`probeSecrets`) volles
     Leserecht auf alles, wovon das Ergebnis abhängt. Beim Connector ist das der ganze Verwaltungsbereich und außerhalb
     davon das, was bestimmt, welche Teile eine Regel betrifft, etwa die Mitglieder einer Interfacegruppe; bei der
     Umgebungsabfrage alles, woraus sie die Werte in `environmentKeys` bildet. Der Adapter belegt das Leserecht bei
     jedem Lesen neu, auf einem der drei Wege aus `open-iam:SPEC-678` Nr. 1, „Belegtes Leserecht“. Ein Ziel, an dem
     keiner davon möglich ist, kann NET nicht verwalten.
     - **Folge beim Connector:** Ohne Beleg meldet er eine Regel als `UNREADABLE`, nie als fehlend, und einen Bestand
       nie als vollständig. Die BLF ändert die Regel dann nicht, auch nicht durch einen Entzug oder eine
       Schutzmaßnahme; der Auftrag geht nach `QUARANTINED`. NET zeigt den Zugriff als offen und eskaliert (LH-FA-05.a),
       und der Betreiber sperrt ihn im Ziel. Ist das Leserecht wieder belegt, gibt eine berechtigte Person jeden solchen
       Auftrag mit `RESUME` frei. Haben sich die Rechte nur während des Lesens geändert, wiederholt die BLF den Auftrag
       zuerst selbst (`RETRYABLE`).
     - **Nur nicht Deklariertes:** Fehlt der Beleg allein für Inhalte, die die Klasse nicht deklariert, bleibt das
       Ergebnis des Lesens bestehen, und ein Entzug läuft. `undeclaredContent` ist dann `PRESENT`, wenn der Adapter
       einen solchen Inhalt kennt, sonst `UNDETERMINED`, nie `NONE`. Für Angaben, die Kennung, Eigentum, Teile
       oder Aktivsein einer Regel belegen, gilt das nicht: Fehlt der Beleg dafür, ist die Regel `UNREADABLE`. Eine
       lesbar abgeschaltete Regel bleibt nicht deklarierter Inhalt, wenn die Klasse `DISABLE` nicht deklariert.
     - **Verlust vor dem Schreiben:** Geht der Beleg erst zwischen dem Lesen der BLF und dem Schreiben verloren, sendet
       der Connector ein Entfernen noch, soweit er es nicht aus dem Lesen bilden muss; bestätigt ist es damit nicht.
       Nennt `unguardedClasses` die Klasse, sendet er ohne Beleg für die betroffenen Teile nichts, auch keinen Entzug.
     - **Nachweis beim Connector:** Der Consumer bindet nur einen Adapter ein, der `PTC-CT-36` für diese
       `connectorVersion`, die verwendete Konfiguration und jede Klasse einer Bindung bestanden hat, auch für eine, die
       sie nur liest (`readClass` in `SPEC-004`). Fehlt er für eine davon, ist jeder Bestandslauf der Bindung
       unvollständig, und für eine nur gelesene Klasse zeigt die BLF das vor der Freigabe nicht an. Ohne ihn gilt jede
       Operation der Klasse als nicht nachgewiesen, und die BLF wertet jedes Lesen dieser Klasse als `UNREADABLE`
       (`CAPABILITY_MISSING`); was daraus folgt, sagt `SPEC-047`.
     - **Betroffene Teile:** Welche Teile eine Regel betrifft, ist nur bestimmt, wenn das Leserecht für jede Angabe
       belegt ist, aus der das folgt, auch an einem anderen Objekt, etwa einer Interfacegruppe (`open-iam:SPEC-678` Nr.
       1, „Teile und Leserecht“). Sonst ist die Regel `UNREADABLE`. Eine Anlage und jede andere Operation, für die der
       Connector die Teile bestimmen muss, weist er dann vor dem ersten Schreiben ab (`WRITE_LOCKED`). Der Consumer
       bindet nur einen Adapter ein, der `PTC-CT-14` für diese `connectorVersion`, die verwendete Konfiguration und jede
       Klasse einer Bindung bestanden hat. Fehlt er, laufen in einer Klasse, deren Teile in einem Feld stehen, allein
       Entzüge (`unguardedClasses`), in jeder anderen und in einem Bereich, der die ganze Zielinstanz umfasst, alles
       außer der Anlage (`SPEC-047`).
     - **Umgebungsabfrage:** Ohne Beleg liefert sie `UNREADABLE` statt Werten (`SPEC-002`). Die Umgebung gilt dann als
       nicht belegt.
     - **Eigene Prüfung:** Die Umgebungsabfrage gehört nicht zum Vertrag der BLF; die Fälle `environment-*` aus
       `SPEC-137` decken sie ab. Das Netzwerkprofil sagt mit `readAccessChecked`, dass der Adapter dort so verfährt
       (`SPEC-001`); sonst gibt NET ihn nicht an die BLF weiter (Schritt 2). Das Profil ist Selbstauskunft. Der Consumer
       bindet den Adapter deshalb nur ein, wenn er jeden anwendbaren davon für diese `connectorVersion` und die
       verwendete Konfiguration bestanden hat.
     - **Grenze:** Wird ein Leserecht während eines einzigen Lesens entzogen und wieder erteilt, kann der Adapter das
       übersehen.
   - **Dauerhaftes Speichern:** Der Connector nennt zu jedem Lesen, ob der gezeigte Stand einen Neustart des Ziels
     übersteht (`open-iam:SPEC-678` Nr. 1, „Dauerhaft gespeicherter Stand“).
     - **Nachweis:** Der Consumer bindet nur einen Adapter ein, der `PTC-CT-37` für diese `connectorVersion`, die
       verwendete Konfiguration und jede Klasse bestanden hat, die eine Bindung zum Schreiben freigibt. Ohne ihn gilt
       jeder Stand der Klasse als `UNDETERMINED`: Ihre Aufträge schreiben und wirken, werden aber nie `VERIFIED`, und
       jeder Entzug bleibt eine offene Exposition (LH-FA-05.a). Weder NET noch die BLF weist die Bindung deshalb ab.
     - **Ziel:** Speichert das Ziel eine Änderung nicht von selbst, richtet der Betreiber es vor der ersten Freigabe so
       ein, oder er speichert den Stand nach jeder Änderung selbst. Vorher prüft er, dass dabei keine fremde Änderung
       dauerhaft wird, die es nicht werden soll.
   - **Zeitgrenzen:** Der Consumer gibt je Adapter an, wie lange der Verbindungsaufbau und wie lange ein Zielaufruf
     höchstens dauert, bei Bedarf abweichend je Bindung (`timeouts` und `bindingTimeouts` in `open-iam:SPEC-678` Nr. 1).
     NET gibt die Werte unverändert an die BLF weiter und verwendet sie auch für die Umgebungsabfrage (`SPEC-002`).
   - Sie gelten ab dem Start und auf allen Instanzen gleich. Für eine Änderung beendet der Betreiber alle Instanzen und
     startet sie mit den neuen Werten (`open-iam:SPEC-675` Nr. 3 c)). Ist ein Wert nicht größer als null oder die Summe
     beider nicht kleiner als die Lease eines Auftrags, scheitert die Initialisierung der ganzen Installation
     (`INSTALLATION_CONFIGURATION_INVALID`), nicht nur die des Adapters.
   - **Absicherung der Verbindung:** Der Consumer gibt je Adapter die Vertrauensanker für TLS an und bei Bedarf je
     Bindung eigene Anker und begründete Abweichungen für TLS und SSH (`trustAnchors` und `bindingTransport` in
     `open-iam:SPEC-678` Nr. 1). Ist eine Angabe unzulässig, scheitert die Initialisierung der ganzen Installation
     (`TRANSPORT_CONFIGURATION_INVALID`). Die SSH-Schlüssel des Ziels oder die Stellen, die sie ausstellen, hinterlegt
     der Betreiber mit der Zuordnung der Zugangsdaten (`open-iam:SPEC-357` Nr. 2 b)). Ein neuer Schlüssel wirkt dort ab
     der nächsten Verbindung, ohne neue Freigabe der Bindung. Einen Schlüssel beim ersten Kontakt zu übernehmen, ist
     keinem Adapter erlaubt.
   - Andere Angaben zu TLS und andere Abweichungen gelten wie die Zeitgrenzen erst, wenn der Betreiber alle Instanzen
     beendet und mit den neuen Werten startet.
   - **Nachweis der Absicherung:** Der Adapter muss für diese `connectorVersion` und die verwendete Konfiguration
     `PTC-CT-29` für TLS und `PTC-CT-30` für SSH bestanden haben. Baut er keine Verbindung der einen Art auf, gilt der
     Fall dafür mit Grund als nicht anwendbar; dass sein Client etwas nicht prüfen kann, ist kein solcher Grund
     (`open-iam:SPEC-678` Nr. 1). Ob der Grund zutrifft, prüft der Consumer. Fehlt ein Nachweis, weist die BLF die
     Freigabe ab (`CAPABILITY_MISSING`), und für eine schon freigegebene Bindung ruft sie den Connector nicht auf, auch
     nicht zum Lesen oder für einen Entzug; was daraus folgt, sagt `SPEC-047`.
   - Für die Umgebungsabfrage des Adapters verlangt der Consumer dieselben Fälle, bezogen auf ihre Lesung. Weder NET
     noch die BLF weist sie ohne diese Nachweise ab. Womit sie ihre Verbindung absichert, fragt NET bei der BLF ab
     (`SPEC-002`).
2. **Profilprüfung.** NET prüft das Netzwerkprofil, bevor es den Connector an die BLF-Komposition weitergibt. Jede
   dieser Bedingungen muss gelten:
   - `netContractVersion` hat dieselbe Major-Version wie der NET-Portvertrag der Installation und keine höhere
     Minor-Version;
   - die laufende NET-Version liegt im Bereich `netCompatibility`;
   - `readAccessChecked` ist `true`. Sonst könnte die Umgebung zu Unrecht als belegt gelten.

   Fehlt das Profil oder gilt eine Bedingung nicht, gibt NET den Connector nicht an die BLF weiter. Für diesen
   `targetKind` gibt es dann in der BLF keinen Connector: Die Installation startet, aber keine Bindung des Zieltyps kann
   freigegeben werden, und eine schon `ACTIVE` Bindung schreibt nicht, auch keinen Entzug (`PORT_NOT_CONFIGURED`,
   `open-iam:SPEC-675` Nr. 3 b)). NET zeigt sie und ihre offenen Entzüge und eskaliert. Andere Adapter bleiben nutzbar.
3. **Bindung vorlegen.** NET legt die Bindung über `proposeBinding` (`open-iam:SPEC-675` Nr. 5) mit der Fachdomäne `net`
   vor und führt zu ihr den Bindungsnachweis (`SPEC-004`). Die `bindingId` vergibt NET in der Form nach
   `open-iam:SPEC-357` Nr. 2; sie enthält keine Angaben über Ziel oder Netz. Eine vorgelegte Bindung schreibt nicht.
   - Die Vorlage nennt den Verwaltungsbereich, die Klassen, den `configurationDigest` (`SPEC-018`) und
     `confirmationMaxAge = NET_ENVIRONMENT_MAX_AGE` (`SPEC-017`).
   - Zu ihr gehört der Nachweis des Betreibers, dass er für den Verwaltungsbereich exklusiv oder koordiniert schreibt,
     auch gegenüber anderen Installationen und externen Verwaltungsinstanzen (LH-FA-08).
   - NET gibt `absenceGrants` und `memberRemovalGrants` für jede Klasse und `removalGrants` für jedes Feld an, auch für
     eines ohne `grants`; keine dieser Angaben hat eine Voreinstellung (`open-iam:SPEC-675` Nr. 1). Kann das Entfernen
     einer Regel im Ziel Zugriff öffnen (`removalMayExpose` in `SPEC-001`), trägt die betroffene Klasse `absenceGrants =
     true`. Trägt es bei `removalMayExpose = true` keine Klasse aus `ruleClasses`, weist NET die Vorlage mit
     `REMOVAL_EFFECT_NOT_DECLARED` ab.
   - **Leer im Ziel:** Ob eine Regel ohne Einträge in einem Feld oder ohne Mitglieder mehr erlaubt als mit einem, etwa
     jede Gegenstelle, nennt der `ConnectorDescriptor` mit `whenEmpty` je Feld und `membersWhenEmpty`
     (`open-iam:SPEC-678` Nr. 2). Allein `NOT_UNRESTRICTED` schließt das aus; `UNKNOWN` zählt wie `UNRESTRICTED`.
     Schließt der Connector es nicht aus, gibt NET für das Feld oder die Mitglieder `LAST` an, gleich, welche
     Operationen die Klasse deklariert, und auch für ein Feld ohne `grants`. Ausgenommen ist ein Feld nach `partField`
     mit `written = false`. `ALWAYS` gibt NET nie an: Es ändert an einer bestehenden Regel nur die Gegenseite, also
     Felder mit `PEER` oder `PAIR` und die Mitglieder. Dort nennt jeder Eintrag, was die Regel erlaubt, und einen von
     mehreren zu entfernen engt sie ein. Ein Feld dieser Rollen, bei dem das anders ist, bietet der Adapter nicht an;
     das prüft `removal-effect` (`SPEC-137`).
     - Steht dort trotzdem `NEVER`, weist die BLF die Vorlage mit `SCHEMA_VALIDATION_FAILED` ab und nennt Klasse und
       Feld (`open-iam:SPEC-675` Nr. 5 a)).
     - Stützt sich `NEVER` auf ein `NOT_UNRESTRICTED`, das für diese Konfiguration nicht belegt ist, weist sie
       die Freigabe mit `CAPABILITY_MISSING` ab (`open-iam:SPEC-675` Nr. 5 b)). Belegt ist es durch `PTC-CT-01` oder
       dadurch, dass der Nachweis das Feld als nach der Anlage nicht änderbar nennt. NET zeigt beides der Person, die
       vorlegt oder freigibt.
   - **Leerbar:** Eine Klasse aus `ruleClasses` mit `absenceGrants = true` nimmt NET nur an, wenn eine Regel ohne
     erlaubende Inhalte nichts erlaubt und die BLF jede Regel der Klasse so leeren kann. Es gilt `presenceGrants =
     false`, kein Feld in `keyFields` trägt `grants`, und jedes andere Feld mit `grants` sowie die Mitglieder mit
     `membersGrant` tragen `NEVER`, was `NOT_UNRESTRICTED` voraussetzt. Die Klasse deklariert die Operationen, die sie
     leeren (`UPDATE`, `REMOVE_MEMBER`), und ihr Profil nennt `closedWhenEmpty` (`SPEC-001`). `NOT_UNRESTRICTED` allein
     genügt nicht, weil es auch gilt, wenn das Ziel ein Leeren abweist. Sonst weist NET die Vorlage mit
     `CAPABILITY_NOT_DECLARED` ab: Das Löschen und das Leeren könnten dort Zugriff öffnen, und ein Entzug hätte keinen
     sicheren Weg. Fehlt nur der Nachweis zu `closedWhenEmpty` (`SPEC-004`), scheitert die Eignungsprüfung mit
     `CAPABILITY_NOT_EVIDENCED`.
   - NET gibt `presenceGrants`, `membersGrant` und `grants` für jede Klasse und jedes Feld ausdrücklich an, weil ohne
     Angabe `true` gilt, auch für die Felder in `keyFields` und das Feld eines Eigentumsmarkers. Die Anlage einer Regel
     ohne erlaubende Inhalte ist **neutral** und läuft auch, während Erweiterungen der Bindung ruhen
     (`open-iam:SPEC-677` Nr. 1 b) und Nr. 6), wenn
     - die Klasse `presenceGrants = false` trägt, weil das Vorhandensein allein nichts erlaubt,
     - die Regel kein Feld mit `grants = true` setzt und
     - sie keine Mitglieder anlegt oder die Klasse `membersGrant = false` trägt.
   - NET gibt für jede Klasse `fullyManaged = true` an (`open-iam:SPEC-675` Nr. 1), weil es eine Regel nur als Ganzes
     verantworten kann. Ein nicht deklarierter Inhalt ist damit eine Abweichung (LH-FA-09.b).
   - Können Objekte einer Klasse im Ziel erlauben oder sperren, führt sie das Feld, das darüber entscheidet, mit
     `narrowToWide`, das Sperren zuerst (`open-iam:SPEC-675` Nr. 4 g)).
   - Ein Feld, das nur bestimmt, für wen eine Regel gilt, etwa die Auswahl des Workloads, trägt `grants = false`. NET
     legt es je Ressource fest und ändert es nie; eine andere Auswahl ist eine andere Ressource. Sonst könnte ein
     Wechsel als neutral laufen und dem bisherigen Workload die Isolation nehmen.
   - Die Zugangsdaten zum Schreiben ordnet allein der Betreiber zu (`DOMAIN_TARGET`, `open-iam:SPEC-357` Nr. 2 b)). NET
     kennt sie nicht. Ohne passende Zuordnung warten alle Aufträge der Bindung mit `BINDING_VIOLATION`; NET zeigt das.
     Die Zuordnung muss schon vor Schritt 4 bestehen, weil NET die Zielumgebung sonst nicht liest (`SPEC-002`).
4. **Eignungsprüfung.** NET liest die Zielumgebung über die Umgebungsabfrage und prüft jede verlangte Fähigkeit nach
   `SPEC-003`. Ein Nachweis zählt nur, wenn er auf die eingebundene `connectorId` und `connectorVersion`, die eben
   gelesene Zielumgebung und den `configurationDigest` der Vorlage lautet. Für die Garantien des
   `ConnectorDescriptor` gilt die gleiche Regel nach `open-iam:SPEC-678` Nr. 2; die Nachweise dazu übergibt der
   Consumer der BLF-Komposition.
5. **Freigabe.** Erst nach bestandener Eignungsprüfung und mit gültigem Nachweis der Schreibverantwortung, sonst
   `WRITE_RESPONSIBILITY_NOT_EVIDENCED`, ruft NET `approveBinding` im Sicherheitskontext der freigebenden Person auf.
   Die BLF prüft dabei die Überschneidung (`BINDING_OVERLAP`), das Vier-Augen-Prinzip, die eingebundene
   Connector-Identität und -Version und deren Nachweise für den `configurationDigest` (`open-iam:SPEC-675` Nr. 5 b)).
   - Verlangt die Bindung `ISOLATION_DEFAULT_DENY`, zeigt NET der freigebenden Person `openingKinds` und jede verlangte
     Adressfamilie, für die der Nachweis der Isolation nicht gilt. Für diese gibt es keine Isolationsaussage.
   - NET sagt der freigebenden Person, wenn der `ConnectorDescriptor` für `inventory` nicht `COMPLETE` nennt, und sonst,
     dass erst der erste Bestandslauf den Nachweis dafür zeigt. Ohne ihn gibt es für die Bindung keine Isolationsaussage
     (LH-FA-09.a).
   - NET sagt der freigebenden Person, dass erst das Lesen nach der Freigabe zeigt, ob `PTC-CT-31` für jede Klasse
     nachgewiesen ist, und was sonst daraus folgt (Schritt 1).
   - NET sagt der freigebenden Person, dass erst der erste Auftrag zeigt, ob das Ziel Änderungen dauerhaft speichert und
     der Connector das belegt, und dass ein Entzug sonst offen bleibt (Schritt 1).
   - NET zeigt der freigebenden Person die Klassen in `unguardedClasses`. Dort laufen nur Entzüge, und ein Entzug kann
     einen fremden Bereich treffen, der unmittelbar vorher hinzukam. Kann der Connector dort die betroffenen Teile nicht
     bestimmen, läuft auch kein Entzug (Schritt 1).
   - Die geprüfte Fassung und die dabei gelesene Zielumgebung stehen vor dem Aufruf als `proposed` im Bindungsnachweis.
     Ist die Lesung älter als `NET_ENVIRONMENT_MAX_AGE` oder der Bindungsnachweis inzwischen geändert, wiederholt NET
     zuerst Schritt 4.
   - Zuerst vermerkt NET in `proposed` die laufende Freigabe (`approval` in `SPEC-004`). Damit ruhen die erweiternden
     Aufträge (`NET_APPROVAL_PENDING`). Steht diese Ursache in der BLF, ruft es `approveBinding` mit `bindingVersion`
     als `expectedVersion` auf. Zu einem Vermerk gehört genau ein Aufruf; solange er steht, weist NET jede weitere
     Freigabe dieser Bindung ab.
   - **Übernahme.** Nach der Freigabe macht NET `proposed` zu `current` und löscht den Vermerk. Ob
     `confirmationRequired` danach gesetzt ist, sagt `SPEC-004`: Eine Abweichung, die erst nach dem Vermerk festgestellt
     wurde, bleibt so zu bestätigen. Erhält die aufrufende Instanz eine Abweisung, löscht sie nur den Vermerk. Ein
     technischer Fehler ohne Ergebnis ist keine Abweisung.
   - **Offener Vermerk.** Bleibt die Antwort aus, etwa nach einem Abbruch, liest NET die Bindung und vergleicht
     `approvedVersion` mit `bindingVersion` (`open-iam:SPEC-675` Nr. 5 f)). Sind sie gleich, ist die Freigabe erteilt,
     und NET holt die Übernahme nach. Ist `approvedVersion` kleiner oder leer und führt die BLF die Vorlage mit diesem
     Stand nicht mehr, ist sie nicht erteilt, und NET löscht den Vermerk. Größer kann es nicht sein, weil NET bis zur
     Klärung nichts anderes freigibt. Führt die BLF die Vorlage noch, kann der Aufruf noch wirken. Der Vermerk bleibt
     dann, und NET zeigt die Freigabe als nicht abgeschlossen, bis eine berechtigte Person die Bindung neu vorlegt.
   - Eine neue Vorlage ersetzt in der BLF die bisherige, deren Stand danach nicht mehr freigegeben werden kann. Steht
     ein Vermerk, klärt NET ihn nach dieser Vorlage durch Lesen und schreibt erst dann die neue Fassung in `proposed`.
   - Solange ein Vermerk steht, bestätigt NET keine Umgebung dieser Bindung.
   - Vor dem Ende des Vergleichs nach LH-FA-11.a, Schritt 3 gibt NET keine Bindung frei.
   - NET zeigt der freigebenden Person auch `unprovenOperations`: je Klasse die freigegebenen Operationen, deren
     Nachweis fehlt (`open-iam:SPEC-675` Nr. 3), etwa weil der Adapter für eine Anlage `PTC-CT-14`, `PTC-CT-22` oder
     `PTC-CT-24`, für eine Änderung `PTC-CT-23` oder für irgendeine Operation `PTC-CT-28` nicht bestanden hat. Fehlt
     `PTC-CT-28` für `read`, nennt die Liste jede freigegebene Operation; fehlt `PTC-CT-36` für eine Klasse, jede dieser
     Klasse. Eine Erweiterung läuft damit erst nach einer neuen Fassung, ein Entzug erst, wenn der Nachweis vorliegt.
     Ohne `PTC-CT-29` oder `PTC-CT-30` gelingt keine Freigabe (Schritt 1). Ist der Entzug einer Klasse nicht gesichert
     (`SPEC-047`), sei es mangels Nachweis oder wegen ihrer Deklaration, nennt NET die fehlende Bedingung und sagt der
     freigebenden Person, dass nach der Freigabe alle Erweiterungen der Bindung ruhen (`NET_REMOVAL_NOT_EVIDENCED`) und
     welcher bestehende Zugriff sich nicht beenden lässt. Liegt es an der Deklaration, hilft kein Nachweis; nötig ist
     eine andere Bindung mit anders zugeschnittenen Klassen, bei bestehenden Ressourcen als Ablösung (LH-FA-13.b), weil
     eine neue Fassung die Klassen nicht ändern kann. Stimmt die Liste bei der Freigabe nicht mehr, weist die BLF sie
     mit `CAPABILITY_MISSING` ab, und die Bindung ist neu vorzulegen. Fehlt ein Nachweis der Absicherung, ist der Code
     derselbe, und eine neue Vorlage hilft nicht; NET nennt der Person beide Ursachen.
   - Die Freigabe löscht die letzte Bestätigung der Umgebung in der BLF. NET liest die Zielumgebung danach erneut und
     bestätigt sie nach Schritt 7; bis dahin ruhen die erweiternden Aufträge.
   - Hat sich `connectorId`, `connectorVersion` oder der `configurationDigest` geändert, stößt NET danach einen
     Bestandslauf an. Bis die neue Umsetzung ein Objekt einmal gezeigt hat, belegt ein fehlender Treffer nicht, dass es
     fehlt (`open-iam:SPEC-675` Nr. 5 b)); NET zeigt betroffene Entzüge als offen (LH-FA-05.a, ungeklärtes Fehlen).
6. **Betrieb.** Aufträge adressieren Zielressourcen über `ResourceRef` (`open-iam:SPEC-675` Nr. 2). Gleiche
   `externalKey` in verschiedenen Bindungen ohne gemeinsame `coordinationRef` bezeichnen verschiedene Ressourcen; bei
   gemeinsamer `coordinationRef` trägt der Koordinationsnachweis nach LH-FA-08 die Zuordnung.
   - **Prüfung eines Bedarfs.** Bevor NET einen Bedarf aufzeichnet, prüft es ihn gegen die geltende Fassung der Bindung
     (`current` in `SPEC-004`) und das Netzwerkprofil. Jeder Teil, den er nennt, muss zur geltenden Fassung gehören,
     sonst gilt `PARTS_NOT_COVERED`. Er darf nur Fähigkeiten nutzen, die die Bindung verlangt und die damit nachgewiesen
     sind; ein IPv6-Bedarf braucht also `ADDRESS_FAMILY_IPV6` in `requiredCapabilities`. Sonst gilt
     `CAPABILITY_NOT_EVIDENCED`, ebenso für einen Bedarf, den `SPEC-047`, „Aufzeichnen“ ausschließt. Trifft eine
     Einschränkung des Profils zu (`SPEC-001`), gilt `PARAMETER_NOT_SUPPORTED`. In allen Fällen zeichnet NET den Bedarf
     nicht auf und holt ihn nach `SPEC-047`, „Nachholen“ nach.
   - **Entfernen.** Endet der letzte Bedarf einer Ressource durch Entzug, Ablauf oder ausbleibende Rezertifizierung,
     erteilt NET die Löschvorgabe nach LH-FA-05.a. Die Ressourcenklassen von NET tragen dafür `onLastDemand = REMOVE`
     und ein freigegebenes `DELETE`. Den Vollständigkeitsbeleg stellt NET durch den Aufbau aus seinem eigenen Bestand
     her (`open-iam:SPEC-676` Nr. 1 a)).
   - **Verengen.** NET bildet eine Verengung so ab, dass die BLF sie als einschränkend ausführt: Es entfernt einzelne
     Einträge eines Felds mit `UNION` oder wechselt auf einen Wert, der in `narrowToWide` vor dem bisherigen steht
     (`open-iam:SPEC-677` Nr. 1 a)). Beim letzten Eintrag eines Felds mit `LAST` ist
     auch das Entfernen eine Erweiterung und wartet, solange Erweiterungen ruhen; muss der Zugriff sofort enden, hilft
     der Notfallentzug der ganzen Regel (LH-FA-04.a). Auch ein anderer ausgetauschter Wert ist eine Erweiterung: Hält
     eine Sperre sie auf, bleibt der weitere Wert wirksam. Für Werte im `externalKey`, etwa einen engeren Portbereich,
     gilt LH-FA-07.a, „Ändern“.
   - **Ändern.** Für die Reihenfolge und die Prüfung jeder Änderung gilt LH-FA-06.b.
7. **Neubewertung der Zielumgebung.** NET liest die Zielumgebung jeder `ACTIVE` Bindung nach jedem Prozessstart, bei
   jedem Bestands- und Driftlauf (LH-FA-09) und so oft, dass die letzte Lesung nie älter als
   `NET_ENVIRONMENT_MAX_AGE` wird. Die Umgebung ist **belegt**, wenn alle Bedingungen gelten:
   - Die letzte Lesung war erfolgreich, begann nach der letzten Initialisierung und ist nicht älter als
     `NET_ENVIRONMENT_MAX_AGE`.
   - Sie stimmt mit der freigegebenen Zielumgebung überein.
   - Es steht keine Bestätigung nach Schritt 8 aus (`confirmationRequired` in `SPEC-004`).

   Vor jeder Lesung liest NET die Bindung mit `accessId` und `peerTrust` (`open-iam:SPEC-675` Nr. 5 f)). Ist `accessId`
   leer, gilt in dieser Instanz derzeit keine Zuordnung des Betreibers, etwa nach einem Start oder Restore, nach dem
   Entfernen der Zuordnung oder bei gesperrtem Mandanten; den Grund nennt die Sicht nicht. NET wertet `peerTrust` nur
   aus, wenn auch `peerSecurity` die Angaben zur Verbindung geliefert hat; in jedem anderen Fall gilt `SPEC-002`,
   „Zuordnung fehlt“. Hat sich ein Wert dann gegenüber dem zuletzt festgehaltenen geändert (`peerTrust` in `SPEC-004`),
   darf sich das Ziel seither mit einem anderen Schlüssel oder Zertifikat ausweisen. NET auditiert das, meldet es der
   Betriebsstelle und hält den neuen Wert in derselben Transaktion fest. Eine Bestätigung nach Schritt 8 verlangt es
   dafür nicht: Den Wechsel hat der Betreiber hinterlegt, und ob dahinter dieselbe Umgebung liegt, prüft die folgende
   Lesung.

   Ist die Umgebung nicht belegt, gilt die **Umgebungssperre** der Bindung:
   - NET nimmt die Isolationsaussage der Bindung zurück (LH-FA-07): Sie ist höchstens `UNPROVEN` (LH-FA-09.c). Angezeigt
     wird sie mit dem Zeitpunkt der letzten Lesung.
   - Bei einer Abweichung und einem abgelaufenen Nachweis wird sofort kein erweiternder Schreibaufruf mehr freigegeben,
     auch keiner aus einer Driftkorrektur. Ist die Umgebung nur nicht lesbar, gilt das spätestens, wenn die letzte
     Bestätigung älter als `NET_ENVIRONMENT_MAX_AGE` ist. Entzüge, verengende Korrekturen und die neutrale Anlage einer
     Regel ohne erlaubende Inhalte (Schritt 3) laufen weiter. Aufhalten und Fortsetzen der Aufträge ist Aufgabe der BLF
     (`open-iam:SPEC-677` Nr. 6): Jede übereinstimmende Lesung meldet NET mit `confirmEnvironment` und ihrem Beginn als
     `observedAt`; bleibt sie länger als `confirmationMaxAge` aus, hält die BLF von selbst auf. Für Abweichung und
     abgelaufenen Nachweis setzt NET die Ursache nach `SPEC-037`.
   - NET zeichnet genehmigte Bedarfe und Entzüge weiter auf. `ReleaseCheck` (`open-iam:SPEC-674` Nr. 3 b)) antwortet
     allein nach der fachlichen Freigabe (LH-FA-04.c, „Rückfrage der BLF“), weil er für eine ganze Sollversion gilt und
     sonst auch deren Entzüge verwürfe.
   - Die BLF-Bindung bleibt `ACTIVE`.
8. **Ende der Umgebungssperre.** War die Umgebung nur nicht lesbar oder die Lesung zu alt, endet die Sperre mit der
   nächsten Lesung, die mit der freigegebenen Zielumgebung übereinstimmt. Eine festgestellte Abweichung und ein
   abgelaufener Nachweis (`validUntil` in `SPEC-004`) setzen `confirmationRequired` und damit die Ursache
   `NET_ENVIRONMENT_UNCONFIRMED`. Beides endet nur durch eine neue Eignungsprüfung nach Schritt 4 und eine auditierte
   Bestätigung, auch wenn eine spätere Lesung scheitert oder wieder der freigegebenen Umgebung entspricht. Es bestätigt
   eine berechtigte Person, die nicht selbst die neuen Nachweise vorgelegt hat und nicht in `reassessedBy` steht
   (`SPEC-004`, LH-FA-09.c), sonst `FOUR_EYES_VIOLATION`. Mit der Bestätigung gilt die dabei geprüfte Umgebung als
   freigegeben. `proposed` übernimmt sie nur, wenn dort keine `bindingVersion` steht (Schritt 9).
9. **Neue Fassung einer Bindung.** Eine andere Bindungskonfiguration (`SPEC-018`) oder andere Teile des
   Verwaltungsbereichs legt eine berechtigte Person als neue Fassung derselben Bindung vor (`open-iam:SPEC-675` Nr. 5
   a)). Sie durchläuft die Schritte 3 bis 5 und wird von einer anderen Person freigegeben. Bis dahin gilt allein die
   bisherige Fassung.
   - Eine andere Konfiguration verlangt zusätzlich den Nachweis, dass der Adapter mit ihr die bisher angelegten Objekte
     wiederfindet (`PTC-CT-08`), sonst `CAPABILITY_MISSING`.
   - Ein Teil lässt sich nur entfernen, wenn ihn keine Ressource mit lebendem Bedarf und keine offene berührt, sonst
     `BINDING_IN_USE`. Auch eine Schutzmaßnahme zählt als lebender Bedarf. NET zeigt vorher, welche Freigaben und
     Anordnungen daran hängen. `leftParts` nutzt NET nicht, weil danach Regeln ohne Verwaltung im Ziel stehen blieben.
   - Ändern sich allein `requiredCapabilities`, `writeResponsibility`, `probeSecrets` oder `deviationMode`, ändert sich
     in der BLF nichts. NET führt die Änderung dann als `proposed` ohne `bindingVersion`, prüft nach Schritt 4 und
     übernimmt sie allein mit einer Bestätigung nach Schritt 8 durch eine andere Person, die diese Änderung ausdrücklich
     nennt. Eine Fassung mit `bindingVersion` übernimmt allein die Freigabe nach Schritt 5. Solange ein Vermerk nach
     Schritt 5 steht, weist NET eine solche Änderung ab. Bestätigung und Übernahme sind eine Transaktion; nach einem
     Abbruch ist nichts nachzuholen.
   - Entzieht der Betreiber die Schreibverantwortung, streicht NET sie sofort aus `current` und `proposed`, auch während
     ein Vermerk steht. Danach ruhen die erweiternden Aufträge (`NET_WRITE_RESPONSIBILITY_MISSING`), bis ein neuer
     Nachweis bestätigt ist. Was NET bis dahin noch ausführt, sagt `SPEC-047`, „Ohne Schreibverantwortung“. Eine schon
     beauftragte neutrale Anlage kann noch wirken. Soll auch das enden, etwa weil eine andere Verwaltung den Bereich
     übernimmt, sperrt eine berechtigte Person die Bindung oder legt sie still.

**Stilllegung:** NET legt eine Bindung über `retireBinding` still, wenn kein Bedarf mehr lebt, kein Entzug offen ist
(`open-iam:SPEC-675` Nr. 7 e)) und keine Anordnung an ihr mehr gilt, auch keine noch nicht wirksame (`SPEC-109`). Sonst
wüsste eine spätere Bindung am selben Bereich nichts von ihr. NET zeigt solche Anordnungen; eine berechtigte Person hebt
sie vorher nach LH-FA-04.a auf. Können offene Entzüge nicht mehr laufen, etwa weil es den Adapter nicht mehr gibt,
bietet NET als letzten Ausweg die **Stilllegung mit Rest** über `abandonBinding` an (`open-iam:SPEC-675` Nr. 7 f)).
Dabei kann Zugriff im Ziel bestehen bleiben.

- **Voraussetzung:** Kein Bedarf lebt mehr, auch keine Schutzmaßnahme, keine Anordnung gilt mehr (`SPEC-109`), keine
  Nachfolgerin ist vorgelegt, und eine berechtigte Person hat die Bindung gesperrt. Bei `WRITE_LOCKED` wartet NET, bis
  kein Auftrag der Bindung mehr läuft und die Restore-Sperre freigegeben ist.
- **Adapter nicht brauchbar:** NET bietet die Stilllegung nur an, wenn `connectorCode` aus `bindingRemainder` nennt,
  warum der Adapter für diese Bindung nicht brauchbar ist. Solange die Angabe leer ist, könnte ein Entzug noch laufen,
  gleich in welchem Zustand sein Auftrag steht; einen in `QUARANTINED` oder einen, der auf ein nicht gesichertes Ziel
  oder auf das dauerhafte Speichern wartet, würde die BLF trotzdem verwerfen, ebenso eine zurückgehaltene Entfernung,
  die immer Zugriff öffnet (`open-iam:SPEC-675` Nr. 7 f)).
- **Adapter noch brauchbar:** Ist das Ziel dauerhaft weg, wartet ein Entzug ohne Ende hinter einem Aufruf mit
  ungeklärtem Ausgang oder kann der Adapter das dauerhafte Speichern nie belegen, nimmt der Betreiber die Zuordnung der
  Zugangsdaten dieser Bindung zurück (`open-iam:SPEC-357` Nr. 2 b)). Danach nennt `connectorCode` `BINDING_VIOLATION`,
  und kein Entzug gilt mehr als ausführbar. Das geht vor und nach der Sperre.
- **Behebbarer Grund:** NET zeigt den Grund und weist darauf hin, dass die Entzüge nach seiner Behebung noch laufen
  können. Dazu wird die Sperre durch eine neue Freigabe aufgehoben, und wartende Entzüge in `QUARANTINED` werden mit
  `RESUME` fortgesetzt. Beide Personen bestätigen ausdrücklich, dass der Grund nicht zu beheben ist, nach einer
  Rücknahme der Zuordnung, dass deren Anlass weiter besteht.
- NET zeigt den Rest aus `bindingRemainder` und je offener Ressource den Zugriff, der bestehen bleiben kann. Zwei
  verschiedene Personen mit der Berechtigung `BINDING_ABANDON` bestätigen genau diesen Rest. Ändert er sich dazwischen,
  beginnt die Bestätigung neu.
- `lateEffectsExcluded` setzt NET nur, wenn beide Personen unabhängig vom Adapter festgestellt haben, dass kein offener
  Aufruf im Ziel mehr wirken kann. Ohne diese Angabe bleibt der Bereich belegt, solange `areaHeld` wahr ist; eine neue
  Bindung darin ist `BINDING_OVERLAP`. Zwei verschiedene Personen können die Feststellung auch nach der Stilllegung
  treffen; dann gibt die BLF den Bereich frei. NET bietet das an, solange `areaHeld` wahr ist, und nennt `areaUntil`,
  wenn ein Ende feststeht.
- Danach führt NET jeden dieser Zugriffe in seinem Bestand weiter als offene Exposition und eskaliert, bis der Betreiber
  nachweist, dass er das Ziel bereinigt hat (LH-FA-10.a, „Nachweis des Betreibers“). Die BLF liest es nicht mehr.

**Zwei Personen:** Verlangt die BLF zwei Personen, vergleicht sie sie selbst. Ist eine Identitätsverwaltung eingebunden,
zählen Personen, sonst die Principals (`open-iam:SPEC-675` Nr. 5, `open-iam:SPEC-348` Nr. 5). NET wendet auf seine
eigenen Prüfungen mit `FOUR_EYES_VIOLATION` denselben Maßstab an.

**Mehrere Adapter und Instanzen:** Eine Installation bindet Adapter verschiedener `targetKind` nebeneinander ein. Ein
Adapter bedient mehrere Zielsysteminstanzen über je eigene Bindungen.

**Fehlermodi:** Abweisungen von NET tragen die Codes aus §4, Abweisungen durch `approveBinding` die der BLF. Eine
verlangte Fähigkeit wird nicht durch eine andere Ausprägung ersetzt.

**Verwaltungsbereich:** Er ist der BLF-`BindingScope`, eine abschließende Liste benannter Teile (`parts`,
`open-iam:SPEC-675` Nr. 3):

- Ein Teil ist ein im Ziel benannter Bereich, etwa ein Namespace, eine nftables-Tabelle oder ein Interface. Muster sind
  nicht vorgesehen; ein neuer Namespace verlangt eine neue Fassung (Schritt 9). Umfasst die Bindung mehrere Teile, nennt
  jede Klasse mit `partField` das Feld mit den betroffenen Teilen.
- Geschrieben wird nur, wenn jeder Teil, den eine Regel betrifft, zur Bindung gehört. Das gilt auch für einen Entzug.
  Hängt eine Regel über eine Gruppe an Ports oder Interfaces, müssen alle dazugehören; notfalls ist der Bereich die
  ganze Zielinstanz (Art `target`). Weist die BLF einen Entzug deshalb ab, zeigt NET die Exposition und eskaliert.
- Setzen zwei Bereiche ihre Regeln an derselben Stelle durch, etwa zwei nftables-Tabellen mit Hooks an denselben
  Interfaces, gibt der Betreiber die Bereiche in seiner Zuordnung als überschneidend an (`open-iam:SPEC-675` Nr. 3 a)).
  Beide Bindungen brauchen dann eine gemeinsame `coordinationRef`.
- Ohne Aussage des Betreibers, dass zwei Teile getrennt sind, gelten sie als überschneidend.
- Mandanten sollten sich keinen Teil teilen: Von dem, was in einem geteilten Bereich nach einem Restore unbekannt ist,
  nennt die BLF nur eigene Objekte, und NET entfernt auch diese nicht (LH-FA-05.a).
- Der Adapter schreibt nur in den Teilen der Bindung. Was darin einstellbar ist, etwa die Hooks einer Tabelle, gehört in
  die Bindungskonfiguration (`SPEC-018`).

**Grenzen:**

- Zwei Zugangspunkte desselben Ziels erkennt die BLF nur anhand der Zuordnung, die der Betreiber in der Komposition
  angibt; ist die Abgrenzung nicht sicher bestimmbar, verweigert sie die Freigabe (`open-iam:SPEC-675` Nr. 3 a)).
- Andere Installationen erkennt das Framework nicht. Dafür steht allein der Nachweis der Schreibverantwortung aus
  Schritt 3, dessen Richtigkeit der Betreiber verantwortet.
- NET erhält die Zugangsdaten zum Schreiben nicht und kann deshalb nicht prüfen, dass die der Umgebungsabfrage andere
  sind. Das verantwortet der Betreiber.
- Eine Änderung der Zielumgebung bleibt höchstens für `NET_ENVIRONMENT_MAX_AGE` unerkannt; in dieser Zeit kann eine
  Erweiterung ins Ziel gelangen.
- Was für die Abbildung von Vorgaben auf Klassen und `externalKey` gilt, sagt LH-FA-07.a.

### LH-FA-13.b — Aktualisierung und Wechsel eines Adapters

Das Verfahren gilt für eine neue Version des eingebundenen Adapters, für die Rückkehr zu einer früheren Version und für
einen anderen Adapter desselben `targetKind`. Kommt er mit unveränderten Ressourcenklassen aus, bleibt die Bindung
bestehen. Braucht er andere Klassen, Felder oder `keyFields`, tritt eine neue Bindung an ihre Stelle (Ablösung, unten).
Die Sperre und die Prüfung vor jedem Schreibaufruf liegen in der BLF; NET prüft die Eignung und führt durch die erneute
Freigabe.

**Eingabe:** eine Komposition, in der sich `connectorId` oder `connectorVersion` des Adapters eines `targetKind`
geändert hat, und Eignungsnachweise für diese Umsetzung. **Ausgabe:** je betroffener Bindung der BLF-Zustand `ACTIVE`
mit der neuen Umsetzung oder eine fortbestehende Versionssperre. **Schritte:**

1. **Austausch.** Der Betreiber beendet alle Instanzen der Installation und startet sie mit der neuen Komposition
   (`open-iam:SPEC-675` Nr. 3 c)). Der Adapter durchläuft die Profilprüfung aus LH-FA-13.a, Schritt 2. Allein
   aktualisierbar ist ein Adapter nur, wenn er mit der installierten Version von `blf-provisioning-api` auskommt. Der
   Build des Consumers legt diese Version fest und scheitert, wenn der neue Adapter eine höhere verlangt; dann geht
   dem Adapterwechsel ein eigener Versionswechsel des Frameworks voraus.
2. **Versionssperre.** Bei der Initialisierung sperrt die BLF jede `ACTIVE` Bindung, deren freigegebene `connectorId`
   oder `connectorVersion` von der eingebundenen abweicht, mit `BLOCKED` und `CONNECTOR_VERSION_CHANGED`
   (`open-iam:SPEC-675` Nr. 3 b)). NET ruft dafür kein `blockBinding` auf: Das wäre eine manuelle Sperre, die nur über
   `BINDING_REOPEN` endet. Bindungen anderer Zieltypen bleiben `ACTIVE`.
3. **Bestandsaufnahme vor der Freigabe.** NET stellt je gesperrter Bindung die offenen Aufträge, Schreibsperren und
   unbekannten Ausgänge sowie die Ressourcen und Eigentumsnachweise zusammen und legt sie den Personen aus Schritt 4
   vor. Es liest sie über `binding` und `bindingResources` (`open-iam:SPEC-675` Nr. 5 f)). Dabei wird nichts aufgehoben
   und nicht ins Ziel geschrieben.
4. **Erneute Vorlage und Freigabe.** Eine berechtigte Person legt dieselbe Bindung über `proposeBinding` erneut vor, mit
   unveränderter `bindingId`, unverändertem Ziel, unveränderten Klassen und unveränderter `coordinationRef`. Danach
   folgen Eignungsprüfung und Freigabe aus LH-FA-13.a, Schritte 4 und 5, durch eine andere Person. Nachweise der vorigen
   Umsetzung zählen nicht. Bei anderer `connectorId` oder anderem `configurationDigest` muss belegt sein, dass die neue
   Umsetzung die Objekte der bisherigen wiederfindet (`PTC-CT-08`), sonst weist die BLF die Freigabe mit
   `CAPABILITY_MISSING` ab. Eine andere `connectorVersion` allein verlangt das nicht. Dort sichert die BLF die
   bisherigen Objekte: Ein fehlender Treffer zählt erst nach LH-FA-13.a, Schritt 5 als Fehlen, und einen Entzug sendet
   sie auch dann, wenn die neue Version den Inhalt nicht zeigt (`open-iam:SPEC-677` Nr. 4). Ressourcen, Aufträge,
   Eigentumsnachweise und Schreibsperren bleiben der Bindung zugeordnet (`open-iam:SPEC-675` Nr. 5).
5. **Klärung unbekannter Ausgänge.** Die Freigabe der Bindung ist keine Schreibfreigabe für eine Ressource mit
   Schreibsperre. Deren Sperre endet erst unter der wieder `ACTIVE` Bindung, wenn die Nachweise der früheren und der
   neuen Umsetzung die sichere Fortsetzung gemeinsam tragen (`open-iam:SPEC-677` Nr. 3). Ein Entzug läuft trotz der
   Sperre, wenn der Adapter `PTC-CT-15` bestanden hat. Die übrigen Ressourcen der Bindung sind nicht betroffen.
6. **Fortsetzung.** Vor dem ersten Schreibaufruf gleicht die BLF jede Ressource mit der neuen Umsetzung ab
   (`open-iam:SPEC-675` Nr. 5 b)). Aufträge, die wegen der Versionssperre `QUARANTINED` sind, laufen erst nach einer
   berechtigten Entscheidung `RESUME` weiter (`open-iam:SPEC-677` Nr. 5).

**Ablösung:** Bei geänderten Klassen legt eine berechtigte Person eine neue Bindung am selben Ziel mit denselben Teilen
und derselben `coordinationRef` vor, die in `replaces` die bisherige nennt (`open-iam:SPEC-675` Nr. 7). Vorher gilt
Schritt 3, danach LH-FA-13.a, Schritte 4 und 5. Zwei Bedingungen prüft die BLF zusätzlich (`open-iam:SPEC-675`
Nr. 7 b)): Der Nachweis `PTC-CT-08` gilt für die bisherige und die neue Umsetzung, sonst `CAPABILITY_MISSING`. Und der
Betreiber hat der neuen Bindung vorher Zugangsdaten zugeordnet, wenn die bisherige welche hatte, sonst
`BINDING_VIOLATION`.

- Eigene Zeitgrenzen und eigene Angaben der bisherigen Bindung zu TLS und SSH gelten für die neue nicht
  (`open-iam:SPEC-678` Nr. 1). Hat die bisherige einen Eintrag in `bindingTimeouts` oder `bindingTransport`, sagt NET
  das bei der Vorlage. Der Betreiber trägt dann einen für die neue `bindingId` ein und startet alle Instanzen neu
  (LH-FA-13.a, Schritt 1), bevor sie freigegeben wird; sonst gelten für sie die Werte des Adapters oder die
  Voreinstellung. Auch die SSH-Schlüssel hinterlegt er für die neue Bindung.
- Mit der Freigabe wird die bisherige `RETIRED`. Ressourcen, Bedarfe, Eigentum, Aufträge und Sperren gehen auf die neue
  über, `resourceId` bleibt.
- Hat eine geänderte Klasse noch eine offene Ressource, ist die Freigabe `BINDING_IN_USE`. Ein strengeres
  `removalGrants` oder `memberRemovalGrants` in der Folge `NEVER`, `LAST`, `ALWAYS` zählt dabei nicht als Änderung
  (`open-iam:SPEC-675` Nr. 7 b)). `BINDING_IN_USE` gilt ebenso, wenn ein Bedarf in einem Feld mehrere Einträge verlangt,
  das in der neuen Klasse `EXCLUSIVE` ist, und wenn die neue Klasse den Entzug einer lebenden Schutzmaßnahme nicht
  ausdrücken kann. NET zeigt, was offen ist.
- Entzieht eine geltende Schutzmaßnahme einzelne Einträge und trägt ihr Feld oder tragen die Mitglieder in der neuen
  Klasse nicht mehr `NEVER`, ändert NET sie in der Transaktion, in der es die Freigabe übernimmt, auf die ganze
  Ressource (LH-FA-04.a). Das zeigt es vor der Freigabe, weil es andere Freigaben derselben Regel treffen kann.
- NET führt den Bindungsnachweis der neuen Bindung neu und überträgt keine Nachweise. Einträge des Verengungsprotokolls
  zur bisherigen Bindung gelten für die neue mit. Die Ursachen für das Zurückhalten gehen mit über; NET gleicht sie
  danach ab (`SPEC-037`).
- Für jeden Teil, für den an der bisherigen Bindung eine Zielabbildung gilt, braucht die neue vor der Freigabe eine
  passende (`SPEC-126`, „Ablösung“).
- In der Transaktion, in der NET die Freigabe übernimmt, schreibt es die bisherige `bindingId` überall in die neue um,
  wo der eigene Bestand sie nennt: in Zuordnungen und dem `scope` ihrer Quellen (`SPEC-049`, `SPEC-050`), in `limits`
  von Berechtigungen (`SPEC-051`), in Zielabbildungen nach `SPEC-126`, „Ablösung“, in Kundenregeln nach `SPEC-127`,
  „Ablösung“ und in deren `heldMembers`. Der Zugriff wächst dadurch nicht, weil Ziel und Teile gleich bleiben. Steht
  derselbe Wert am selben Objekt schon gemeldet mit der neuen, bleibt nur eine Zuordnung, und die andere endet in dieser
  Transaktion. Führen Personen sie, bleibt nach `SPEC-049` die neu eingetragene, außer sie ist abgelaufen oder an der
  umgeschriebenen steht ein Verlangen nach dem Ende. Sonst bleibt die umgeschriebene mit ihren Fristen und diesem
  Verlangen. Sperren gelten für die verbleibende weiter. Nennt eine Quelle in einer Lieferung noch die bisherige
  `bindingId`, liest NET sie als die neue.
- In derselben Transaktion ordnet es erfasste Bedarfe (`SPEC-107`), Rangnummern (`SPEC-129`), Anordnungen (`SPEC-109`),
  offene Befunde (`SPEC-079`), Ressourcen ohne belegten Stand (`SPEC-089`), nicht geführte Objekte mit ihrer Beurteilung
  (`SPEC-080`), Expositionen (`SPEC-091`) und nicht beendete Meldungen (`SPEC-092`) der neuen Bindung zu. Es übernimmt
  dabei `reassessedBy`. Ob dort `confirmationRequired` gesetzt ist, sagt `SPEC-004`; ein als `AFFECTS` beurteiltes
  Objekt zählt auch, wenn die neue Bindung seine Klasse nicht mehr liest. `HARMLESS` ist neu zu beurteilen.
  Bestandsläufe der bisherigen Bindung zählen für die neue nicht.

**Entzüge während der Sperre:** Auch einschränkende Aufträge schreiben während der Versionssperre nicht; danach gilt für
sie Schritt 6. NET erkennt blockierte Entzüge am Stand der Ressource (`bindingResources` mit `openOnly`), nicht an
einzelnen Codes, weil der Code vom vorrangigen Sperrgrund abhängt (`open-iam:SPEC-677` Nr. 2 a)). Eine Schutzmaßnahme
meldet die BLF zusätzlich mit `PROTECTIVE_MEASURE_BLOCKED`.

**Fehlermodi:** Scheitert Schritt 1, gilt LH-FA-13.a, Schritt 2: Die Bindungen dieses Zieltyps schreiben nicht, andere
Adapter und Fachdomänen laufen weiter. Nach einem Adapterwechsel hilft die Rückkehr zur bisherigen Adapterversion. Hat
ein Wechsel der NET-Version den Adapter ausgeschlossen, hilft nur ein kompatibler Adapter oder die Rückkehr zur
bisherigen NET-Version. Kehrt dieselbe Umsetzung zurück, schreiben die Bindungen ohne neue Freigabe weiter. Scheitert
Schritt 4, bleibt die Versionssperre der betroffenen Bindung bestehen. Besteht daneben ein anderer Sperrgrund, etwa eine
manuelle Sperre oder `BINDING_OVERLAP`, muss auch er behoben sein, bevor die BLF freigibt.

**Falsche Angabe zum Leeren:** Schließt ein neuer Adapter das Öffnen für ein Feld oder, wo die Klasse welche hat, für
die Mitglieder nicht mehr aus, obwohl die Klasse dort `NEVER` trägt (LH-FA-13.a, Schritt 3, „Leer im Ziel“), kann ein
Entzug öffnen. NET vergleicht das beim Start mit jeder Bindung des Zieltyps, nennt die betroffenen mit ihren Regeln und
eskaliert sofort. Eine erneute Vorlage weist die BLF ab, und die Versionssperre bleibt; ein offener Entzug erscheint wie
sonst als Exposition (`REMOVAL_OPEN`). Nennt der Adapter weiter `NOT_UNRESTRICTED`, zeigt aber `PTC-CT-01` das
Gegenteil, gilt dasselbe. NET sieht dann nur, dass die Freigabe mit `CAPABILITY_MISSING` scheitert; es weist die
freigebende Person darauf hin, dass sie den Grund im Testbericht nachsieht, und eskaliert.

Ein neuer Adapter kann bei einer Klasse aus `ruleClasses` mit `absenceGrants = true` auch `closedWhenEmpty` nicht mehr
nennen, oder der Nachweis dazu fehlt für seine Version (`SPEC-004`). Dann ist offen, ob sich der letzte Zugriff noch
entziehen lässt. NET stellt auch das beim Start fest, nennt und eskaliert die betroffenen Bindungen ebenso und weist
ihre erneute Vorlage oder die Eignung ab (LH-FA-13.a, Schritt 3, „Leerbar“).

Zur bisherigen Version kehrt der Betreiber in keinem dieser Fälle zurück, auch nicht nach „Fehlermodi“: Dort kann der
nächste Entzug öffnen oder scheitern, während Erweiterungen weiterlaufen. Nennt der neue Adapter nur `UNKNOWN` oder
fehlt nur der Nachweis, gilt das, bis geklärt ist, wie sich das Ziel verhält. Drei Wege bleiben:

- **Ablösen** durch eine Bindung mit `LAST` an dieser Stelle, auch während Ressourcen offen sind. Fehlt
  `closedWhenEmpty` oder sein Nachweis, hilft das nicht. In den übrigen Fällen geht es bei `absenceGrants = false`
  immer, bei `true` nur, wenn ein Feld ohne `grants` betroffen ist, weil „Leerbar“ für die übrigen und für Mitglieder
  `NEVER` verlangt. Den noch offenen Entzug eines letzten Eintrags führt die BLF danach für eine Schutzmaßnahme nicht
  mehr aus; NET stellt sie auf die ganze Ressource um. Ohne Schutzmaßnahme kommt er bei `absenceGrants = false` nicht
  vor, weil mit dem letzten gewöhnlichen Bedarf die ganze Ressource endet. Bei `absenceGrants = true` kann das Leeren
  des betroffenen Felds warten, solange Erweiterungen ruhen. Das hält keinen Zugriff offen, weil die Felder mit `grants`
  und die Mitglieder unabhängig davon geleert werden.
- **Adapter berichtigen:** Eine weitere Version setzt ein leeres Feld im Ziel so um, dass es nichts erlaubt, nennt
  `NOT_UNRESTRICTED` und belegt es mit `PTC-CT-01`. War die Angabe nur `UNKNOWN` und verhält sich das Ziel schon so,
  genügt eine Version mit der belegten Angabe. Bei `closedWhenEmpty` nennt und belegt die weitere Version es wieder;
  fehlte nur der Nachweis, genügt es, ihn für die vorhandene Version nachzuholen. Ist die Ablösung nicht möglich, ist
  das der einzige Weg, die Bindung zu behalten.
- **Mit Rest stilllegen** (LH-FA-13.a), wenn keiner davon möglich ist. Vorher sperrt der Betreiber den Zugriff im Ziel,
  eine berechtigte Person sperrt die Bindung, und alle Freigaben und Anordnungen an ihr enden. Danach lässt NET vor der
  ersten Bestätigung des Rests auch Bedarfe ohne erlaubende Inhalte entfallen, ohne Löschvorgabe und ohne Genehmigung
  nach LH-FA-04.b. Das öffnet nichts: Unter beiden Sperren schreibt die BLF nicht, und die Regel bleibt im Ziel.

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
  ruleClasses: List<RuleClass>, addressFamilies: Set<IPV4 | IPV6>, ruleCombination: Set<ADDITIVE | PRIORITY>,
  priorityRange: IntRange?, portRanges: Boolean, isolation: NONE | DEFAULT_DENY_IN_SCOPE,
  returnTraffic: STATEFUL | STATELESS | UNSUPPORTED,
  existingConnections: TERMINATED | NOT_TERMINATED | TARGET_DEPENDENT,
  removalMayExpose: Boolean, readAccessChecked: Boolean, environmentKeys: List<Text>,
  unobservedPrerequisites: List<UnobservedPrerequisite>, restrictions: List<Restriction>
}
RuleClass {
  class: Text, kind: RULE | HELPER, directions: Set<INGRESS | EGRESS>, addressFamilies: Set<IPV4 | IPV6>,
  roles: Map<Text, FieldRole>, membersRole: (PEER | PAIR)?, fixed: Map<Text, Text>, options: List<OptionDecl>,
  attachmentKey: Text?, priorityUnique: Boolean, pairedEntries: Boolean, closedWhenEmpty: Boolean
}
OptionDecl { field: Text, values: Set<Text>?, default: Text? }
UnobservedPrerequisite { name: Text, capabilities: Set<Capability> }
Restriction {
  unsupported: PORT_RANGE | SOURCE_PORT | ANY_PORT | ADDRESS_RANGE | ANY_ADDRESS | PROTOCOL_PARAMETER | DYNAMIC_TARGET,
  protocol: Text?, addressFamily: (IPV4 | IPV6)?, direction: (INGRESS | EGRESS)?
}
```

- `targetKind` ist derselbe Wert wie im `ConnectorDescriptor`, etwa `k8s` oder `nftables`.
- `netContractVersion` hat die Form `Major.Minor` und nennt den NET-Portvertrag, gegen den der Adapter gebaut ist.
- `netCompatibility` ist ein Versionsbereich der NET-Bibliothek, etwa `>=1.2.0 <2.0.0`.
- `ruleClasses` nennt die Klassen, mit denen der Adapter Netzwerkzugriffsregeln verwaltet, auch Hilfsobjekte, die eine
  Regel braucht, etwa Adresslisten. Andere Klassen kann eine Bindung nur lesen (LH-FA-07.a, Schritt 1). `roles` sagt je
  Feld, was es bedeutet; `FieldRole` ist eine Rolle aus `SPEC-128`. `fixed` nennt den Wert jedes Felds mit `FIXED`,
  `options` jedes Feld mit `OPTION` mit den zulässigen Werten und einer Voreinstellung. Fehlt `values`, gilt für Text
  „Freier Text“ aus `SPEC-128`, sonst jeder Wert vom Typ des Felds. `attachmentKey` steht bei einem Feld mit
  `ATTACHMENT`. Fehlt der Wert für einen Teil in der Bindungskonfiguration, ist er dort nicht abbildbar
  (`RULE_NOT_MAPPABLE`). `priorityUnique` sagt, ob ein Rang in einem Teil nur einmal vorkommen darf. Dann weist der
  Adapter eine Anlage auf einer belegten Nummer ab und überschreibt nie, was dort steht. `pairedEntries` ist `true`,
  wenn jeder Eintrag einer Regel Gegenseite, Protokoll und Ports zusammen trägt. Kann die Regel andere Kombinationen
  ihrer Werte erlauben oder ist das nicht sicher, ist es `false`. `closedWhenEmpty` ist `true`, wenn sich jede Regel der
  Klasse im Ziel auf „keine erlaubenden Inhalte“ bringen lässt und danach nichts erlaubt; ist das nicht sicher, `false`.
  Ob ein einzelnes leeres Feld unbeschränkt wirkt, nennt allein der `ConnectorDescriptor` (LH-FA-13.a, Schritt 3, „Leer
  im Ziel“).
- `ruleCombination` nennt jede Art, in der Regeln in einem Verwaltungsbereich zusammenwirken können, auch eigene mit
  fremden.
- `existingConnections` weist das Verhalten des Ziels beim Entzug aus und ist keine Zusage; `TARGET_DEPENDENT` heißt,
  dass das Verhalten von Zielkonfiguration oder Umgebung abhängt und je Bindung nachgewiesen wird.
- `environmentKeys` nennt, was ein Nachweis an die Zielumgebung bindet: die Komponenten mit ihrer Version, etwa
  `kernel` und `nftables` oder `kubernetes` und `cni`, und jede Voraussetzung, von der eine deklarierte Fähigkeit
  abhängt, mit ihrem Zustand, soweit der Adapter ihn lesen kann.
- `unobservedPrerequisites` nennt Voraussetzungen, deren Zustand der Adapter im Ziel nicht lesen kann, etwa ob das
  Netzwerk-Plugin eines Clusters die Regeln durchsetzt, und die Fähigkeiten (`SPEC-003`), die davon abhängen. Eine
  solche Fähigkeit braucht einen Nachweis für genau diese Bindung mit Ablaufzeit (`SPEC-004`).
- `removalMayExpose` ist `true`, wenn das Entfernen einer verwalteten Regel im Ziel Zugriff öffnen kann, etwa weil ein
  Workload nur isoliert ist, solange ihn eine Regel auswählt. Kann der Adapter das nicht ausschließen, gilt `true`. Bei
  welcher Klasse das so ist, geben die Klassen der Bindung mit `absenceGrants` an (LH-FA-13.a, Schritt 3).
- `readAccessChecked` ist `true`, wenn der Adapter das Leserecht auch in der Umgebungsabfrage belegt und ohne Beleg so
  verfährt, wie LH-FA-13.a, Schritt 1, „Leserecht“ verlangt. Fehlt die Angabe, gilt `false`, und NET bindet den Adapter
  nicht ein (Schritt 2).
- `restrictions` nennt Parameterformen, die das Ziel nicht darstellen kann. Eine Einschränkung trifft auf eine Vorgabe
  zu, wenn diese die Form `unsupported` verwendet und alle gesetzten Felder `protocol`, `addressFamily` und `direction`
  übereinstimmen; ein nicht gesetztes Feld gilt für jeden Wert. „Keine Portbereiche bei SCTP“ ist
  `{ unsupported: PORT_RANGE, protocol: "sctp" }`. `protocol` ist der Protokollname in Kleinbuchstaben.
- Eine Grenze, die `Restriction` nicht ausdrücken kann, weist der Connector vor dem Schreiben ab
  (`open-iam:SPEC-678` Nr. 1); er schwächt die Vorgabe nicht ab.

### SPEC-002 — Umgebungsabfrage

Liefert der Adapter. Sie liest allein und schreibt nie ins Ziel.

```text
NetworkEnvironmentProbe {
  environment(session: EnvironmentSession): EnvironmentResult
}
EnvironmentSession { tenantId: TenantId, target: TargetRef, scope: BindingScope, config: BindingConfig?,
                     secrets: SecretRef, timeouts: ConnectorTimeouts,
                     transport: TransportSecurity, ssh: SshSecurity }
EnvironmentResult = READ { values: Map<Text, Text> } | UNREADABLE { code: ErrorCode }
```

`TargetRef` und `BindingScope` sind die der BLF (`open-iam:SPEC-675` Nr. 3), `ConnectorTimeouts` ist der Typ aus
`open-iam:SPEC-678` Nr. 1, `BindingConfig` steht in `SPEC-018`. NET bildet die `EnvironmentSession` aus der Bindung und
`probeSecrets` des Bindungsnachweises (`SPEC-004`), auch für eine noch nicht freigegebene Bindung. Die `TargetSession`
der BLF mit den Schreibzugangsdaten erhält die Umgebungsabfrage nie (`open-iam:SPEC-674` Nr. 1 a)).

**Zeitgrenze:** `timeouts` trägt die Werte, die für die Bindung gelten (LH-FA-13.a, Schritt 1). Jeder Verbindungsaufbau
endet innerhalb von `connect`, jeder Zielaufruf danach innerhalb von `request`; die Grenze beginnt nicht neu, wenn ein
Teil der Antwort eintrifft. Läuft sie ab, liefert der Adapter `UNREADABLE`. Eine Lesung aus mehreren Aufrufen dauert
insgesamt höchstens `NET_ENVIRONMENT_READ_TIMEOUT` (`SPEC-078`). Liefert der Adapter bis dahin nichts, wertet NET sie
selbst als `UNREADABLE` und verwirft eine spätere Antwort.

**Absicherung:** Unmittelbar vor jeder Lesung liest NET die Bindung und ruft danach `peerSecurity` auf
(`open-iam:SPEC-675` Nr. 5 g)). Das Ergebnis enthält `transport` und `ssh` mit denselben Schlüsseln, Vertrauensankern
und Abweichungen, die für den Connector der Bindung gelten, auch vor der ersten Freigabe. NET bewahrt es nicht über die
Lesung hinaus auf.

- Für jede Verbindung der Umgebungsabfrage gelten dieselben Regeln wie für den Connector (`open-iam:SPEC-678` Nr. 1,
  „TLS je Ziel“ und „SSH je Ziel“); die Anmeldung geschieht mit `probeSecrets`. Der Adapter verbindet sich dabei allein
  mit Host und Port aus `target.endpoint`; `clientContext` prüft nur den Host. Am Ende der Lesung schließt er jede
  Verbindung.
- Der Adapter ruft `clientContext` für jede neue Verbindung erneut auf und verwendet einen `SSLContext` nicht für eine
  weitere, weil ein schon gelieferter weiter gilt, auch wenn der Betreiber die Gegenstelle entfernt hat. Nimmt sein
  Client keinen `SSLContext` an, setzt er Profil und `settings` selbst durch und verbindet sich nur, wenn
  `clientContext` für diese Gegenstelle unmittelbar davor gelungen ist.
- Der Adapter liefert `UNREADABLE` mit `TRANSPORT_NOT_SECURED` in denselben Fällen wie der Connector: Die Prüfung weist
  die Gegenstelle ab, es gibt kein gemeinsames Verfahren oder keinen zulässigen Weg der Anmeldung. Ein nicht
  erreichbares Ziel gehört nicht dazu.
- Scheitert eine Frage an `transport` oder `ssh` mit einer anderen Ausnahme, weil die BLF ihren Stand nicht lesen kann,
  baut der Adapter die Verbindung nicht auf und liefert `UNREADABLE` mit `TARGET_ENVIRONMENT_UNREADABLE`.

**Zuordnung fehlt:** `accessId` ist leer, `findings` nennt `PORT_NOT_CONFIGURED`, oder `peerSecurity` liefert nichts.
Diese Instanz kann das Ziel nicht lesen. Dasselbe gilt, wenn das Lesen der Bindung oder `peerSecurity` scheitert.

- Es findet keine Lesung statt: `lastReading`, `peerTrust` und `securityFailure` bleiben, wie sie sind, damit die
  Instanz den Stand einer anderen nicht überschreibt. Sie versucht es mindestens alle `NET_HOLD_RECONCILE_INTERVAL`
  erneut.
- Eine Eignungsprüfung scheitert mit `PORT_NOT_CONFIGURED`, wenn `findings` es nennt, sonst mit `BINDING_VIOLATION`;
  scheitert schon das Lesen bei der BLF, mit `TARGET_ENVIRONMENT_UNREADABLE`.
- Ist die letzte Lesung einer freigegebenen Bindung deshalb älter als `NET_ENVIRONMENT_MAX_AGE` oder gibt es so lange
  nach der ersten Freigabe noch keine, eskaliert NET mit `TARGET_ENVIRONMENT_UNREADABLE`, bis wieder eine Lesung
  stattfindet. Die Meldung sagt, dass die Zuordnung fehlen, nicht passen oder nicht lesbar sein kann.
- Ohne Zuordnung oder Connector schreibt auch die BLF nicht; liegt beides vor, ruhen Erweiterungen nach einem Start noch
  bis zur nächsten Lesung.
- Endet eine begonnene Lesung mit `TRANSPORT_NOT_SECURED`, ruft NET `peerSecurity` erneut auf. Liefert es nichts, gilt
  die Zuordnung nicht mehr; NET verwirft das Ergebnis, und es gilt dieser Absatz. Scheitert der Aufruf, bleibt das
  Ergebnis der Lesung bestehen.

Endet eine Lesung sonst mit `TRANSPORT_NOT_SECURED`, auch bei einer Eignungsprüfung vor der ersten Freigabe, hält NET
das in `securityFailure` fest (`SPEC-004`). Solange der Wert steht, ist das ein Anlass zur Eskalation (LH-FA-10.b). Er
endet erst mit einer später begonnenen Lesung, die das Ziel über eine gesicherte Verbindung gelesen und `READ` geliefert
hat, nicht schon, weil eine Lesung aus einem anderen Grund scheitert.

Kann der Adapter nicht belegen, dass das Konto aus `probeSecrets` alles lesen darf, woraus er die Werte bildet, liefert
er `UNREADABLE` mit `TARGET_ENVIRONMENT_UNREADABLE`, nie einen Wert, dem etwas fehlen kann (LH-FA-13.a, Schritt 1,
„Leserecht“).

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

**Immer verlangt:** Gibt eine Bindung eine Operation frei, verlangt sie zu jedem Wert in `ruleCombination` die passende
Fähigkeit, auch wenn die Vorlage sie nicht nennt; NET nimmt sie in `requiredCapabilities` auf. Ohne diese Semantik ließe
sich keine Änderung prüfen (LH-FA-06.b).
Ist `ruleCombination` leer, gilt `CAPABILITY_NOT_DECLARED`.

**Bestehende Verbindungen:** Ein Nachweis zu `CONNECTION_TERMINATION` zählt nur, wenn `terminatingOperations`
(`SPEC-004`) für jede Klasse der Bindung, in der eine Operation freigegeben ist, jede davon aus `DELETE`, `UPDATE`,
`REMOVE_MEMBER` und `DISABLE` nennt. Bei `TARGET_DEPENDENT` muss er zusätzlich die `bindingId` der Bindung
tragen.

Ein Nachweis zu `ISOLATION_DEFAULT_DENY` zählt nur mit `isolation` (`SPEC-004`), und nur, wenn alle Bedingungen gelten:

- **Inhalte beobachtbar:** `contentsObservable` ist `true`. Der Nachweis belegt damit, dass jeder Inhalt, der an einem
  Objekt der verwalteten Klassen Zugriff erweitern oder die Auswahl ändern kann, in einem deklarierten Feld oder
  Mitglied steht und eine Änderung daran als Abweichung erscheint. `PTC-CT-31` allein belegt das nicht, weil er
  Reihenfolge, verwiesene Objekte und Anmeldegeheimnisse nicht erfasst. Das Feld nach `partField` mit `written = false`
  ist nie eine Abweichung (`open-iam:SPEC-675` Nr. 1). Erreicht ein Objekt darüber weitere Teile, muss die Klasse das
  Merkmal, von dem die Teile abhängen, zusätzlich als gewöhnliches Feld führen; sonst ist `contentsObservable` `false`.
- **Öffnende Arten bekannt:** `openingKinds` nennt jede Art von Objekt, die im Ziel Zugriff in den Bereich öffnen kann,
  auch eine bereichsübergreifende. Dazu zählt, was über die Zugehörigkeit zu einem Merkmal bestimmt, etwa die Mitglieder
  einer Interfacegruppe, an der eine Regel hängt. Jede Art ist als Klasse der Bindung angegeben (`readClass`) oder als
  Schlüssel in `environmentKeys` des Profils (`environmentKey`). Die Liste nennt mindestens jede Klasse der Bindung, die
  `presenceGrants`, `membersGrant` oder ein Feld mit `grants` trägt; sonst zählt der Nachweis nicht.
- **Vollständigkeit begründet:** `completenessSource` ist nicht leer. Es nennt das Dokument, das begründet, dass
  `openingKinds` keine Art und `contentsObservable` keinen Inhalt auslässt (`SPEC-137`).
- **Isolierende Klassen bekannt:** Bei `removalMayExpose = true` nennt `isolatingClasses` mindestens eine Klasse der
  Bindung mit `absenceGrants = true`. Je Klasse nennt es die Richtungen, in denen eine ihrer Regeln isolieren kann, und
  allein die Adressfamilien, in denen jede ihrer Regeln in diesen Richtungen isoliert.
- **Adressfamilien:** `addressFamilies` des Nachweises nennt mindestens eine; er gilt nur für die genannten. Bei
  `removalMayExpose = true` gilt für eine Regel zusätzlich die Angabe ihrer Klasse.

### SPEC-004 — Bindungsnachweis

Führt NET je BLF-Bindung; die Bindung selbst ist das BLF-`TargetBinding`.

```text
NetBindingRecord {
  bindingId: Text, targetKind: Text, current: BindingRevision?, proposed: BindingRevision?,
  lastReading: EnvironmentReading?, confirmationRequired: Boolean, reassessedBy: Set<PrincipalRef>,
  unsecuredClasses: Set<Text>, peerTrust: PeerTrust?,
  securityFailure: SecurityFailure?, version: Long
}
BindingRevision {
  connectorId: Text, connectorVersion: Text, scope: BindingScope, configDigest: Text?,
  requiredCapabilities: Set<Capability>, probeSecrets: SecretRef, writeResponsibility: WriteResponsibility?,
  approvedEnvironment: Map<Text, Text>?, evidence: List<Evidence>,
  deviationMode: REPORT | RESTRICT, bindingVersion: Long?, approval: PendingApproval?
}
PendingApproval { approvedBy: PrincipalRef, newDeviation: Boolean }
EnvironmentReading { startedAt: Instant, result: MATCH | DEVIATION | UNREADABLE, code: ErrorCode? }
SecurityFailure { since: Instant, lastStartedAt: Instant }
WriteResponsibility { mode: EXCLUSIVE | COORDINATED, target: TargetRef, scope: BindingScope, configDigest: Text?,
                      coordinationRef: Text?, reservedBands: List<(part: Text, band: IntRange)>, source: Text }
Evidence { capability: Capability, connectorId: Text, connectorVersion: Text, targetEnvironment: Map<Text, Text>,
           configDigest: Text?, bindingId: Text?, validUntil: Instant?, isolation: IsolationEvidence?,
           terminatingOperations: Map<Text, Set<Operation>>, pairedClasses: Set<Text>, closedClasses: Set<Text>,
           soleFamily: Boolean, source: Text }
IsolationEvidence { contentsObservable: Boolean, completenessSource: Text, openingKinds: List<OpeningKind>,
                    isolatingClasses: List<IsolatingClass>, addressFamilies: Set<IPV4 | IPV6> }
OpeningKind { name: Text, readClass: Text?, environmentKey: Text? }
IsolatingClass { class: Text, directions: Set<INGRESS | EGRESS>, addressFamilies: Set<IPV4 | IPV6> }
```

- `current` gehört zur geltenden Fassung der Bindung, `proposed` zur vorgelegten. Bedarfe, Lesungen und die
  Umgebungssperre richten sich allein nach `current`; vor der ersten Freigabe fehlt es. Eignungsprüfung und Freigabe
  gelten `proposed`, die Bestätigung nach LH-FA-13.a, Schritt 8 gilt `current` und einer Änderung in `proposed` ohne
  `bindingVersion`.
- `connectorId`, `connectorVersion`, `scope` und `configDigest` hält NET fest, um nach einem Abbruch die freigegebene
  Fassung wiederzuerkennen und die bisherige Umsetzung zu kennen. Maßgeblich für jedes Schreiben ist das
  BLF-`TargetBinding`.
- `bindingVersion` ist der Stand der Vorlage in der BLF. In `proposed` fehlt er, wenn die Änderung allein NET betrifft
  (LH-FA-13.a, Schritt 9).
- `approval` steht nur in `proposed` mit `bindingVersion` und nur, während eine Freigabe durch die BLF läuft oder
  ungeklärt ist. `newDeviation` beginnt mit `false` und wird `true`, wenn danach eine Lesung von `approvedEnvironment`
  in `proposed` abweicht oder ein Nachweis in `proposed` abläuft.
- `deviationMode` sagt, ob NET auf eine Abweichung, die Zugriff öffnen kann, ohne Entscheidung im Einzelfall mit
  `RESTRICT` antwortet (LH-FA-09.b, Schritt 3). Ohne Angabe gilt `REPORT`. Die Person, die die Fassung freigibt oder
  bestätigt, sieht den Wert.
- `Capability` ist ein Wert aus `SPEC-003`.
- `probeSecrets` verweist auf eine eigene technische Identität, die im Ziel nur lesen darf, nie auf die
  Schreibidentität, die der Betreiber der Bindung zuordnet. Die Rechte der Identitäten im Ziel vergibt der Betreiber.
- `writeResponsibility` gilt nur, wenn `target` und `scope` denen der Bindung gleichen, `configDigest` dem
  `configurationDigest` der geprüften Fassung und bei `COORDINATED` auch `coordinationRef`. `reservedBands` nennt je
  Teil die Rangnummern, die der Betreiber dieser Bindung zusagt (`SPEC-129`). `source` nennt das Nachweisdokument des
  Betreibers.
- `approvedEnvironment` ist in `proposed` die bei der Eignungsprüfung gelesene Umgebung und in `current` die
  freigegebene. Eine Bestätigung setzt sie in `current` neu (LH-FA-13.a, Schritt 8).
- `lastReading` ist das Ergebnis der zuletzt **begonnenen** Lesung gegen `approvedEnvironment` in `current`; das
  Ergebnis einer früher begonnenen überschreibt es nicht. `code` steht genau bei `UNREADABLE` und nennt den Grund.
  `DEVIATION` setzt `confirmationRequired` in derselben Transaktion, gleich welche Lesung zuletzt begann.
- `peerTrust` ist der zuletzt gelesene Wert aus `open-iam:SPEC-675` Nr. 5 f). Fehlt er, hält NET den ersten gelesenen
  ohne Meldung fest, nie einen aus dem Fall „Zuordnung fehlt“ (`SPEC-002`).
- `securityFailure` steht, solange die Verbindung der Umgebungsabfrage nicht gesichert zustande kam (`SPEC-002`).
  `since` ist der Beginn der ersten, `lastStartedAt` der Beginn der letzten so gescheiterten Lesung. Es gilt für die
  Bindung als Ganzes, auch ohne `current`. Mit der Stilllegung der Bindung entfällt es.
- `unsecuredClasses` nennt die Klassen der geltenden Fassung ohne gesicherten Entzug (`SPEC-047`). NET
  bestimmt sie bei jeder Übernahme einer Freigabe in derselben Transaktion, nach jedem Start und bei jedem Abgleich nach
  `SPEC-037` aus der gelesenen Bindung.
- `confirmationRequired` beginnt mit einer Abweichung der Umgebung, einem abgelaufenen Nachweis oder sobald zugleich
  `current` `ISOLATION_DEFAULT_DENY` verlangt und ein fremdes Objekt der Bindung als `AFFECTS` beurteilt ist
  (`SPEC-080`), gleich, was davon zuletzt eintritt. Solange beides gilt, löscht eine Bestätigung es nicht, auch keine,
  mit der NET eine Änderung nach LH-FA-13.a, Schritt 9 übernimmt; sonst löscht sie es. Verlangt `current` die Isolation
  nicht, hat `AFFECTS` darauf keinen Einfluss. Nach der Übernahme einer Freigabe, auch bei einer Ablösung, ist es genau
  dann gesetzt, wenn eine Bedingung gilt:
  - `newDeviation` ist `true`.
  - Die übernommene Fassung verlangt `ISOLATION_DEFAULT_DENY`, und ein Objekt der Bindung ist als `AFFECTS` beurteilt.
  - `reassessedBy` ist nicht leer.
- `reassessedBy` nennt jede Person, die ein als `AFFECTS` beurteiltes Objekt der Bindung mit `HARMLESS` oder `GONE` neu
  beurteilt hat, während `confirmationRequired` gesetzt war. Eine Bestätigung nach LH-FA-13.a, Schritt 8 leert es in
  ihrer Transaktion; keine der genannten Personen darf sie erteilen. Haben mehrere Personen neu beurteilt, bestätigt
  also eine weitere; so prüft niemand die eigene Beurteilung.
- Jede Änderung am Bindungsnachweis nutzt den erwarteten Stand `version` und erhöht ihn. Eine Freigabe oder Bestätigung
  auf einem überholten Stand scheitert, damit sie keine neuere Abweichung überdeckt.
- Ein `Evidence`-Eintrag zählt bei einer Eignungsprüfung nur, wenn `connectorId` und `connectorVersion` textgleich mit
  denen der eingebundenen Umsetzung sind, `targetEnvironment` gleich der eben gelesenen Zielumgebung und `configDigest`
  gleich dem `configurationDigest` der geprüften Fassung ist. Hängt die Fähigkeit von einer nicht lesbaren Voraussetzung
  ab (`unobservedPrerequisites`), muss er zusätzlich `bindingId` der Bindung und ein nicht abgelaufenes `validUntil`
  tragen. `isolation` steht nur bei `ISOLATION_DEFAULT_DENY`; ohne die Bedingungen aus `SPEC-003` zählt der Eintrag
  nicht. `terminatingOperations` nennt bei `CONNECTION_TERMINATION` je Klasse die Operationen, bei denen das Ende
  bestehender Verbindungen gezeigt ist, und ist sonst leer. `pairedClasses` nennt bei `COMBINATION_ADDITIVE` und
  `COMBINATION_PRIORITY` die Klassen, für die `pairedEntries` gezeigt ist. Es zählt nur, wenn jeder dieser Nachweise der
  Bindung die Klasse nennt und das Profil dasselbe sagt. Verwendet die geltende Zielabbildung für eine Klasse Paare und
  fehlt das, scheitert die Eignungsprüfung mit `CAPABILITY_NOT_EVIDENCED`; die Form wechselt NET nie selbst.
  `closedClasses` nennt bei denselben Fähigkeiten die Klassen, für die `closedWhenEmpty` gezeigt ist, und zählt nach
  derselben Regel. Verlangt wird es für jede Klasse aus `ruleClasses` mit `absenceGrants = true`. `soleFamily` ist nur
  bei `ADDRESS_FAMILY_IPV4` und `ADDRESS_FAMILY_IPV6` `true` und belegt, dass am Ziel keine andere Adressfamilie
  vorkommt (`SPEC-128`). Die Angabe zählt nur, wenn `environmentKeys` den Stand der Adressfamilien nennt oder der
  Nachweis `bindingId` und `validUntil` trägt. Weicht dieser Stand ab oder läuft der Nachweis ab, zählt sie sofort nicht
  mehr, auch für bestehende Regeln. `source` nennt den Bericht des Testkits (`SPEC-137`) und, wo er nicht genügt, das
  Nachweisdokument.

### SPEC-015 — zurückgezogen

Das Aufhalten erweiternder Aufträge bei nicht belegter Zielumgebung ist Aufgabe der BLF (`open-iam:SPEC-677` Nr. 6).

### SPEC-018 — Bindungskonfiguration

Produktspezifische Einstellungen einer Bindung, die weder Ziel, Bereich noch Zugangsdaten sind, etwa die Ketten und
Hooks einer Tabelle.

```text
BindingConfig { digest: Text, content: Bytes }
BindingConfigSource { load(tenantId: TenantId, digest: Text): BindingConfig? }
```

- `content` ist ein JSON-Objekt mit Textwerten in der kanonischen Form nach RFC 8785, in UTF-8. `digest` ist der
  SHA-256-Wert über genau diese Bytes, als 64 Hexadezimalzeichen in Kleinschreibung, und steht als `configurationDigest`
  in der Bindung (`open-iam:SPEC-675` Nr. 3 b)). Liest der Adapter keine Konfiguration, fehlt der Wert.
- Die Schlüssel legt der Adapter in seiner Dokumentation fest. Einen unbekannten Schlüssel oder ungültigen Wert weist er
  ab. Zieladresse, Zugangsdaten, Teile, Klassen und Operationen stehen nie darin; sie nimmt der Connector allein aus der
  `TargetSession` und dem Auftrag (`open-iam:SPEC-674` Nr. 1 a)).
- `BindingConfigSource` setzt NET um. Der Consumer übergibt sie dem Connector beim Zusammensetzen der Installation. Der
  Connector lädt je Session die Konfiguration unter dem `configurationDigest` der Bindung, prüft den SHA-256-Wert und
  greift ohne gültige Konfiguration nicht auf das Ziel zu (`open-iam:SPEC-678` Nr. 1).
- NET speichert eine Konfiguration unveränderlich. Es behält sie, solange eine geltende oder vorgelegte Fassung einer
  nicht stillgelegten Bindung, eine offene Schreibsperre oder eine aufbewahrte Sicherung sie nennt.

### SPEC-033 — Eintrag des Verengungsprotokolls

Derselbe Eintrag steht in der Datenhaltung und im Protokoll außerhalb des Restore-Bereichs. Das Protokoll sind die
Einträge der Fachdomäne `net` in der Ablage der BLF (`open-iam:SPEC-1013`).

```text
NarrowingEntry {
  entryId: UUID, installationId: Text?, tenantId: TenantId, objectId: Text,
  kind: GRANT | APPROVAL_POLICY | RULE | PRIORITY | MAPPING | OBJECT | ASSIGNMENT | ASSIGNMENT_BLOCK | PROTECTIVE_MEASURE | BINDING,
  effect: ENDED | NARROWED, origin: PERSON | SOURCE | SYSTEM, sourceId: Text?,
  occurredAt: Instant
}
```

- **Übergabe:** NET schreibt seinen Datensatz und übergibt den Eintrag in derselben Transaktion mit
  `ModuleWorkspace.restrictions.record`. `entryId`, `occurredAt`, `objectId` und `kind` gehen unverändert über,
  `effect`, `origin` und `sourceId` stehen in `codes` unter `EFFECT`, `ORIGIN` und `SOURCE_ID`; ohne `sourceId` fehlt
  der Schlüssel. Beim Lesen bildet NET daraus denselben Eintrag. Kennt es einen Wert in `kind` oder `codes` nicht, etwa
  nach der Rückkehr zu einer älteren Version von NET, gilt das Protokoll des Mandanten als nicht lesbar.
- **Stand:** Ob ein Eintrag übertragen ist, sagt allein `restrictions.states`; einen eigenen Vermerk darüber führt NET
  nicht. `restrictions.list` liefert alle Einträge des Mandanten, auch die anderer Installationen, oder `UNREADABLE`,
  nie eine verkürzte Liste. NET liest ohne `since`.
- `entryId` vergibt NET einmalig. Allein daran erkennt es, ob ein Eintrag bekannt ist; Versionen von Objekten taugen
  dafür nicht, weil sie nach einem Restore erneut vergeben werden.
- `installationId` ist die Kennung, die der Betreiber für die Installation vergibt; ein Restore ändert sie nicht. In das
  Protokoll schreibt sie die BLF aus ihrer Angabe `INSTALLATION_ID` (`open-iam:SPEC-354`); fehlt diese, bleibt das Feld
  dort leer. Der Betreiber gibt sie der BLF und NET mit demselben Wert an. Weichen sie ab, gleicht er NETs Angabe an die
  der BLF an, weil deren Kennung schon in Audit-Ketten und Einträgen stehen kann. NET kann das beim Start nicht prüfen.
  Trägt im Protokoll ein Eintrag, den diese Instanz seit ihrem Start übergeben hat, eine andere oder keine, meldet NET
  `INSTALLATION_CONFIGURATION_INVALID` und eskaliert. Die Meldung endet mit dem nächsten Start; besteht der Fehler fort,
  entsteht sie mit dem nächsten übertragenen Eintrag neu. Ein Eintrag ohne Kennung gilt als fremd.
- NETs Angabe `installationId`, jede `sourceId` und jede `objectId`, die keine UUID ist, bestehen aus 1 bis 64 Zeichen
  `[A-Za-z0-9_-]`, wie eine `bindingId` (`open-iam:SPEC-357` Nr. 2). NET weist eine Quelle mit einer anderen Kennung
  schon beim Anlegen mit `SCHEMA_VALIDATION_FAILED` ab, eine Kundenregel, Rangfolge oder Zielabbildung mit
  `RULE_INVALID`. Fehlt NETs Angabe `installationId` oder hat sie eine andere Form, wird Open NET nicht betriebsbereit.
  Bei einer Grenze ist `objectId` ihre `limitsId` (`SPEC-052`), bei der Genehmigungspolitik die Kennung des Mandanten.
- `objectId` ist die Kennung des verengten Objekts, bei `BINDING` die `bindingId`, auch wenn ein fremdes Objekt in ihr
  als `AFFECTS` beurteilt wurde (LH-FA-09.c, `effect = NARROWED`), bei `PROTECTIVE_MEASURE` die Kennung der Anordnung
  (LH-FA-04.a), die nichts über die Ressource verrät.
- `effect = ENDED` mit `kind = GRANT` belegt das vorzeitige Ende einer Freigabe.
- `PRIORITY` ist die Rangfolge (`SPEC-127`), `MAPPING` eine Zielabbildung (`SPEC-126`).
- `kind = RULE` steht auch bei einer Quelle (`SPEC-050`) und einer Grenze (`SPEC-052`), `APPROVAL_POLICY` bei jeder
  neuen Fassung der Genehmigungspolitik (`SPEC-063`).
- `kind = OBJECT` ist ein Netzwerkobjekt. `ASSIGNMENT_BLOCK` ist die Sperre einer Zuordnung (`SPEC-049`), `objectId` ist
  dann die `blockId`.
- `origin = SOURCE` steht nur bei einer Zuordnung oder einem Objekt, das eine Lieferung einer vertrauenswürdigen Quelle
  verengt hat. Hat eine Person sie in Open NET verengt, gilt `PERSON`. `sourceId` steht nur bei `SOURCE` und nennt die
  Quelle, deren Lieferung die Verengung ausgelöst hat, auch wenn die verengte Zuordnung eine andere führt.
- Der Eintrag enthält weder Netzwerkdaten noch Angaben zu Personen (LH-QA-09).
- Der Datensatz von NET führt zusätzlich, ob eine Sperre oder Stilllegung vollzogen ist, bei einer Stilllegung auch, ob
  sie mit Rest erfolgt (LH-FA-11.a, Schritt 1). Er bleibt wie der Eintrag im Protokoll, bis der Mandant gelöscht wird.
  Das Protokoll wird nur ergänzt.

### SPEC-134 — Prüfzustand eines Mandanten

```text
TenantCheck {
  tenantId: TenantId, lastUncheckedAt: Instant?,
  reasons: Set<RESTORE | REPAIR | UNKNOWN_ENTRY | MISSING_ENTRY | UNREADABLE | DISABLED>,
  openRepairId: Text?, confirmedRepairId: Text?, openRestoreId: Text?, confirmedRestoreId: Text?,
  measuredFrom: Instant?, version: Long
}
ArchiveRepairNotice { repairId: Text, tenants: Set<TenantId> }
```

- `TenantCheck` ist ein Datensatz je Mandant in der Datenhaltung. Solange `reasons` nicht leer ist, ist der Mandant
  ungeprüft. Jeder Vergleich nach LH-FA-11.a, Schritt 3 ergänzt die Gründe, die er findet, und entfernt keinen außer
  `UNREADABLE`.
- `lastUncheckedAt` ist der Zeitpunkt der letzten Initialisierung, die den Mandanten als ungeprüft festgestellt hat. Die
  Bestätigung nach Schritt 5 leert `reasons`; `lastUncheckedAt` bleibt, weil ältere Genehmigungen und Beurteilungen
  daran gemessen werden (LH-FA-11.a, Schritt 5).
- `measuredFrom` ist der Zeitpunkt, zu dem NET zuletzt einen Restore feststellte: Eine neue `openRestoreId` kam hinzu,
  oder `UNKNOWN_ENTRY` trat neu in `reasons`, auch bei einem schon ungeprüften Mandanten. Die Betriebsgrenzen zählen
  keinen Vorgang ab einem früheren (`SPEC-135`).
- **Angaben des Betreibers:** Weicht `confirmedRepairId` von der `repairId` einer Angabe ab, die den Mandanten nennt,
  setzt NET mit dem Grund `REPAIR` auch `openRepairId`. Ebenso verfährt es bei einem angegebenen Restore mit `RESTORE`,
  `openRestoreId` und `confirmedRestoreId`. Die Bestätigung übernimmt beide offenen Kennungen als bestätigt. Ein
  Neustart mit derselben Angabe macht den Mandanten deshalb nicht erneut ungeprüft, und jede Instanz kann die
  Bestätigung entgegennehmen.
- **Zugleich:** Die Bestätigung nennt die `version` der Vorlage. Kam seither ein Grund oder eine offene Kennung hinzu,
  scheitert sie, und NET legt den Bestand neu vor.
- `DISABLED` gilt bei abgeschalteter Ablage auch für einen Mandanten, der erst im laufenden Betrieb entsteht: NET setzt
  den Grund und `lastUncheckedAt` in der Transaktion, die seinen ersten eigenen Datensatz schreibt. So bleibt er nach
  dem Einschalten ungeprüft.
- `ArchiveRepairNotice` gibt der Betreiber NET beim Zusammensetzen an, wenn er einen Eintrag aus der Ablage entfernt
  hat. `repairId` besteht aus 1 bis 64 Zeichen `[A-Za-z0-9_-]` und ist für jede Reparatur neu; `tenants` ist nicht leer.
  Sonst gilt LH-FA-12.a, Schritt 4. Einen Mandanten, den die Installation nicht kennt, meldet NET als Fehler der Angabe
  und eskaliert. Nach dem Start zeigt die Betriebssicht, bei welchen Mandanten `REPAIR` gesetzt ist. Ist die Bestätigung
  erteilt, entfernt der Betreiber die Angabe.

### SPEC-037 — Ursachen für das Zurückhalten

NET hält erweiternde Aufträge je Bindung über `holdExtensions` und `releaseExtensions` zurück (`open-iam:SPEC-677` Nr.
6). Jede Ursache wirkt für sich; endet eine, wirken die anderen weiter. Zurückgehalten ist allein der Schreibaufruf:
Zeigt das Ziel beim Lesen davor schon alles, was der Auftrag trägt, und ist das dauerhaft gespeichert, wird er
`VERIFIED`, ohne zu schreiben.

| Ursache | Beginnt | Endet |
| --- | --- | --- |
| `NET_START_CHECK` | bei jeder Initialisierung, für jede Bindung | wenn dieselbe Instanz seit ihrer letzten Initialisierung und nach dem Zeitpunkt der Ursache den Vergleich nach LH-FA-11.a, Schritt 3 begonnen und abgeschlossen hat, eine von ihr danach begonnene Umgebungslesung `MATCH` oder `DEVIATION` ergab, sie die Bindung danach gelesen hat und jede daraus folgende Ursache gesetzt ist |
| `NET_RESTORE_UNCONFIRMED` | wenn der Mandant ungeprüft ist | wenn er geprüft ist (LH-FA-11.a, Schritte 3 und 5) |
| `NET_ENVIRONMENT_UNCONFIRMED` | mit `confirmationRequired` (`SPEC-004`) | wenn `confirmationRequired` gelöscht ist |
| `NET_APPROVAL_PENDING` | mit `approval` in `proposed` (`SPEC-004`) | wenn `approval` gelöscht oder die Fassung übernommen ist |
| `NET_WRITE_RESPONSIBILITY_MISSING` | wenn `current` keine gültige `writeResponsibility` hat | wenn sie wieder gilt |
| `NET_REMOVAL_NOT_EVIDENCED` | wenn `unsecuredClasses` nicht leer ist (`SPEC-004`) | wenn sie leer ist |
| `NET_BINDING_LOCK_PENDING` | wenn eine eingetragene Sperre oder Stilllegung nicht vollzogen ist | wenn sie vollzogen oder der Eintrag erledigt ist (LH-FA-11.a, Schritt 1) |
| `NET_DERIVATION_PENDING` | wenn an einer Freigabe, einer Zuordnung, einem Objekt, einer Kundenregel, der Rangfolge oder einer Zielabbildung mit Bedarfen in der Bindung `derivationPending` gesetzt ist | wenn der Vermerk an keiner davon mehr steht |

- `NET_START_CHECK` nennt NET über `InitializationHoldCheck` (`open-iam:SPEC-674` Nr. 3 e)). So ruht jede Erweiterung,
  bevor die BLF nach dem Start Aufträge bearbeitet. Vergleich und Lesung zählen nur, wenn die beendende Instanz sie im
  laufenden Prozess ausgeführt hat; was die Datenhaltung darüber führt, kann aus einer Sicherung stammen.
- Findet eine laufende Instanz `NET_START_CHECK` mit einem Zeitpunkt nach dem Beginn ihres letzten Vergleichs,
  wiederholt sie Vergleich und Umgebungslesung und beendet die Ursache danach. So bleibt sie nicht stehen, wenn die
  Instanz ausfällt, bei deren Start sie gesetzt wurde.
- Setzt die BLF `INITIALIZATION_CHECK_FAILED`, behandelt NET diese Ursache wie `NET_START_CHECK`.
- **Der Stand von NET führt.** Jede Ursache außer `NET_START_CHECK` folgt allein aus dem festgeschriebenen Stand von
  NET. NET schreibt zuerst seinen Stand fest und gleicht danach die Ursachen der Bindung in der BLF an, auch wenn eine
  Ursache beginnt. Einen anderen Weg, eine Ursache zu setzen oder zu beenden, gibt es nicht.
- **Abgleich:** NET liest seinen Stand, danach die Bindung mit `ExtensionHold.version`. Eine geänderte Liste
  `unsecuredClasses` schreibt es nur gegen die zuerst gelesene `version` des Bindungsnachweises fest; hat sich diese
  geändert, beginnt es neu. Danach liest es seinen Stand erneut. Es setzt zuerst alle fehlenden Ursachen und beendet
  erst dann andere. So folgt auf das Ende von `NET_APPROVAL_PENDING` keine Lücke. Eine begründete Ursache, die in der
  BLF fehlt, setzt es; eine unbegründete beendet es mit der gelesenen `version`. Beginnt eine Ursache mit einer Änderung
  des Stands, setzt NET sie unmittelbar danach auch dann, wenn die BLF sie schon führt: Das erhöht `version`, und ein
  gleichzeitiges Beenden mit dem älteren Stand scheitert. Nach dem Beenden liest es seinen Stand erneut und setzt die
  Ursache wieder, wenn sie inzwischen begründet ist. Nach einem Fehler beginnt der Abgleich mit dem Lesen neu.
  `NET_START_CHECK` beendet er nur, wenn die Bedingung aus der Tabelle in dieser Instanz erfüllt ist.
- Der Abgleich läuft nach jeder Änderung des Stands, nach dem Start und für jede Bindung mindestens alle
  `NET_HOLD_RECONCILE_INTERVAL`. Bindungen in `RETIRED` nimmt er aus. Schreibt NET vor einem Abbruch nur seinen Stand
  fest, wirkt die Ursache spätestens nach dieser Zeit oder ab dem nächsten Start.
- Ist der Mandant ungeprüft, setzt NET `NET_RESTORE_UNCONFIRMED` auch für eine neu vorgelegte Bindung, und zwar vor
  ihrer Freigabe.

### SPEC-047 — Ausführbarkeit, gesicherter Entzug und Nachholen

Die übrigen Abschnitte verweisen auf diese Regeln.

**Ausführbar** ist eine Operation in einer Klasse, wenn alle Bedingungen gelten:

- Die Klasse deklariert sie mit `released`.
- `unprovenOperations` der geltenden Fassung nennt sie für die Klasse nicht.
- `findings` der Bindung enthält kein `CAPABILITY_MISSING` (`open-iam:SPEC-675` Nr. 5 f)). Der Befund sagt nicht, welche
  Operation betroffen ist; er gilt deshalb für jede Klasse der Bindung.
- Legt sie etwas an oder fügt sie etwas hinzu, nennt `unguardedClasses` die Klasse nicht (`open-iam:SPEC-677` Nr. 2 e)).

**Gesicherter Entzug:** Der Entzug einer Klasse ist gesichert, wenn NET jeden Zugriff, den sie herstellt, beenden kann.

| Klasse | Der Entzug ist gesichert, wenn |
| --- | --- |
| `absenceGrants = false` | `DELETE` ausführbar ist, dazu `UPDATE`, wenn ein Feld mit `PEER` oder `PAIR` außerhalb von `keyFields` besteht, und `REMOVE_MEMBER`, wenn sie `membersGrant` trägt |
| `absenceGrants = true` | sie leerbar ist (LH-FA-13.a, Schritt 3) und sich leeren lässt: `UPDATE` ist ausführbar, wenn sie ein Feld mit `grants` außerhalb von `keyFields` hat; trägt sie `membersGrant`, ist `memberRemovalGrants = NEVER` und `REMOVE_MEMBER` ausführbar |

- Werte in `keyFields` ändert NET an einer Ressource nie; ein anderer Wert ist eine andere Ressource.
- Fehlt der Nachweis der Zeitgrenze (`PTC-CT-28`) für `read` oder ein Nachweis der Absicherung (`PTC-CT-29`,
  `PTC-CT-30`), ist keine Operation ausführbar und der Entzug keiner Klasse gesichert.
- Ohne Nachweis der Absicherung liest die BLF auch nicht: Es beginnt kein Bestandslauf, und Aufträge warten in
  `RETRYABLE` mit `CAPABILITY_MISSING`, nie in `QUARANTINED` (`open-iam:SPEC-677` Nr. 2 a)). Sie laufen ohne `RESUME`
  und ohne neue Fassung weiter, sobald die Installation mit dem Nachweis neu gestartet ist. Bis dahin sperrt der
  Betreiber einen Zugriff, der enden muss, im Ziel.
- Fehlt der Nachweis des Leserechts (`PTC-CT-36`) für eine Klasse, ist keine ihrer Operationen ausführbar und ihr Entzug
  nicht gesichert. Kein Entzug der Klasse gilt als verifiziert, und jeder Bestandslauf der Bindung ist unvollständig;
  die Isolationsaussage ist dann sofort höchstens `UNPROVEN` (LH-FA-09.c).
- NET führt die Klassen ohne gesicherten Entzug in `unsecuredClasses` (`SPEC-004`). Ist die Liste nicht leer, ruhen auch
  schon aufgezeichnete Erweiterungen der Bindung (`NET_REMOVAL_NOT_EVIDENCED`, `SPEC-037`), und NET eskaliert, wenn in
  einer dieser Klassen Zugriff besteht. Feiner als je Bindung lässt sich nicht zurückhalten.

**Aufzeichnen:**

- Einen erweiternden Bedarf zeichnet NET nur auf, wenn die Operation, die ihn umsetzt, ausführbar und der Entzug der
  Klasse gesichert ist. So entsteht kein Zugriff, den NET nicht beenden kann.
- Entzüge, Verengungen und Bedarfe ohne erlaubende Inhalte zeichnet NET unabhängig davon auf; für die letzten gilt
  außerdem „Ohne Schreibverantwortung“. Laufen sie nicht, eskaliert NET.

**Isolation:** Fehlt eine Regel, deren Fehlen Zugriff öffnet (LH-FA-05.a), kann NET sie wiederherstellen, wenn `CREATE`
ausführbar ist, `findings` der Bindung leer ist und die Schreibverantwortung gilt.

- Ruhen die Erweiterungen der Bindung (`SPEC-037`), gilt das nur für eine Regel, deren Anlage neutral ist (LH-FA-13.a,
  Schritt 3); eine andere wartet in `HELD`. NET bietet dann an, den Entzug der ganzen Ressource anzuordnen (LH-FA-04.a),
  wenn die Regel ohne erlaubende Inhalte neutral angelegt würde. Es sagt dabei, dass die Freigaben der Ressource nicht
  wirken, solange die Anordnung gilt.
- Unter einer Schutzmaßnahme gilt dasselbe Angebot (LH-FA-05.a).

**Ohne Schreibverantwortung** entzieht und verengt NET nur:

- Es zeichnet keinen Bedarf auf, der eine Ressource anlegt oder ihr etwas hinzufügt, auch keinen ohne erlaubende
  Inhalte; für erweiternde und neutrale Aufträge zur aktuellen Sollversion verlangt es kein `RESUME`. Die Abweisung
  trägt `WRITE_RESPONSIBILITY_NOT_EVIDENCED`. Ein Bedarf ohne erlaubende Inhalte, der den Inhalt einer bestehenden
  Ressource ersetzt, ist eine Verengung und erlaubt.
- Eine Abweichung beantwortet es höchstens mit `RESTRICT` (`open-iam:SPEC-677` Nr. 7 d)), nie mit `RESTORE`. `RESTRICT`
  ändert ein Feld ohne `UNION` nur, wenn der verlangte Wert in `narrowToWide` vor dem gelesenen steht. Was danach vom
  Sollzustand abweicht und Zugriff öffnet, auch eine fehlende Regel, bleibt eine offene Exposition; NET sagt das der
  entscheidenden Person und eskaliert. Ohne Entscheidung einer Person antwortet es allein mit `REPORT_ONLY` (LH-FA-09.b,
  Schritt 3).

**Nachholen:** Bei jedem Abgleich nach `SPEC-037` und nach jedem Start prüft NET jede gültige Freigabe und jede geltende
Anordnung, zu der ein Bedarf nicht aufgezeichnet oder ein Teil nicht abbildbar ist, gleich aus welchem Grund. Es leitet
sie neu ab und zeichnet nach LH-FA-06.b auf, was jetzt zulässig ist. Bis dahin erscheint sie mit dem Code der Abweisung
als nicht umgesetzt. Eine erneute Genehmigung ist nicht nötig, und nach einem Abbruch geht keine verloren.

**Fortsetzen:** Endet ein Auftrag mit `CAPABILITY_MISSING` in `QUARANTINED`, läuft er nicht von selbst weiter. NET zeigt
ihn und verlangt `RESUME` (`open-iam:SPEC-677` Nr. 5), für einen überholten sofort (LH-FA-10.c), sonst:

- für einen erweiternden oder neutralen Auftrag, sobald seine Operation ausführbar ist und die Schreibverantwortung
  gilt. Nennt die geltende Fassung sie in `unprovenOperations` oder die Klasse in `unguardedClasses`, ist dafür zuerst
  eine neue Fassung nötig; NET sagt das.
- für einen Entzug, sobald der Nachweis vorliegt, auch ohne neue Fassung. Solange `unprovenOperations` die Operation
  nennt oder `findings` aus einem anderen Grund `CAPABILITY_MISSING` enthält, sieht NET das nicht; es bietet `RESUME`
  dann nach jedem Start und auf Verlangen der berechtigten Person an.

### SPEC-048 — Netzwerkobjekt

```text
NetworkObject {
  objectId: UUID, tenantId: TenantId, kind: ENDPOINT | WORKLOAD | SERVICE | ZONE, name: Text, environment: Text?,
  extent: (HOST | NETWORK)?, enforcement: (MANAGED | EXTERNAL)?, traffic: List<Traffic>, sourceId: Text?,
  externalKey: Text?, state: ACTIVE | RETIRED, derivationPending: Boolean, version: Long
}
```

- `objectId` vergibt NET einmalig. Sie ist die Kennung des Objekts; `name` ist eine Anzeige und darf sich ändern.
- `environment` ist die Umgebung, etwa `production`. Fehlt sie, darf das Objekt in jeder Umgebung stehen, etwa ein
  gemeinsam genutzter Dienst; das ist eine ausdrückliche Angabe beim Anlegen.
- `extent` steht nur bei `ENDPOINT`. `HOST` ist ein einzelner Teilnehmer, `NETWORK` ein Adressbereich, dessen Teilnehmer
  NET nicht einzeln kennt.
- `enforcement` steht nur bei `ENDPOINT` und `WORKLOAD`. `MANAGED` heißt, dass Open NET an diesem Objekt Regeln
  durchsetzt, `EXTERNAL`, dass es das nicht tut. Fehlt einem Objekt mit `MANAGED` der Durchsetzungsort, ist das ein
  Fehler und wird nicht als `EXTERNAL` gelesen. Ein Wechsel auf `EXTERNAL` ist erst möglich, wenn an dem Objekt kein
  Bedarf mehr lebt.
- `traffic` steht nur bei `SERVICE` und nennt die Kommunikation, die der Dienst anbietet (`SPEC-051`). Eine berechtigte
  Person ändert es allein; eine Weitung wirkt auf keine bestehende Berechtigung. NET bewahrt alle Versionen des Dienstes
  seit der ältesten auf, die eine nicht beendete Berechtigung nennt.
- `derivationPending` ist gesetzt, solange eine Verengung des Objekts noch nicht abgeleitet ist (LH-FA-01.b).
- `sourceId` und `externalKey` stehen nur bei einem Objekt, das eine Quelle angelegt hat (`SPEC-050`).
- `RETIRED` ist endgültig; eine berechtigte Person darf es allein setzen. Alle Zuordnungen, in denen das Objekt
  `subject` oder `container` ist, sind damit unwirksam (`BLOCKED`), auch solche, die eine Quelle noch liefert. Jede
  Berechtigung, die das Objekt als Quelle oder Ziel nennt, verliert ihre Bedarfe. Eine Angabe einer Person, die ein
  solches Objekt nennt, weist NET mit `ASSIGNMENT_INVALID` ab.
- `environment`, `extent` und `kind` ändern sich nach dem Anlegen nicht.
- Die Zielbindung ist ebenfalls ein typisiertes Objekt des Mandanten. Ihre Kennung ist `bindingId`, ihre Daten stehen in
  `SPEC-004` und im `TargetBinding` der BLF.

### SPEC-049 — Zuordnung

```text
Assignment {
  assignmentId: UUID, tenantId: TenantId, subject: UUID, value: AssignmentValue, origin: SOURCE | PERSON,
  sourceId: Text?, enteredBy: PrincipalRef?, confirmedBy: PrincipalRef?, observedAt: Instant, validFrom: Instant,
  validUntil: Instant?, expiredAt: Instant?, endRequestedBy: PrincipalRef?, endConfirmedBy: PrincipalRef?,
  endWithdrawnBy: PrincipalRef?, endWithdrawalConfirmedBy: PrincipalRef?,
  endedAt: Instant?, leadLostAt: Instant?, unconfirmed: Boolean, derivationPending: Boolean, version: Long
}
AssignmentValue = ADDRESS { addressSpace: Text, range: AddressRange }
                | SELECTOR { bindingId: Text, part: Text, labels: Map<Text, Text>, selects: Set<UUID>? }
                | MEMBER { container: UUID }
                | PLACEMENT { bindingId: Text, part: Text, addressSpace: Text }
AddressRange { address: Text, prefixLength: Int }
AssignmentBlock {
  blockId: UUID, tenantId: TenantId, target: BlockTarget, kind: ADDRESS | SELECTOR | MEMBER | PLACEMENT,
  addresses: List<(addressSpace: Text, range: AddressRange)>, container: UUID?, blockedBy: PrincipalRef,
  liftedBy: PrincipalRef?, liftConfirmedBy: PrincipalRef?, version: Long
}
BlockTarget = OBJECT { objectId: UUID } | EXTERNAL { sourceId: Text, externalKey: Text }
```

| Art | Zulässig für `subject` | Bedeutung |
| --- | --- | --- |
| `ADDRESS` | `ENDPOINT` | Adresse oder Netz des Endpunkts |
| `SELECTOR` | `WORKLOAD` | Merkmale, an denen das Ziel den Workload erkennt |
| `MEMBER` | `ENDPOINT` in `WORKLOAD`, `SERVICE` oder `ZONE`; `WORKLOAD` in `SERVICE` oder `ZONE`; `SERVICE` in `ZONE` | Zugehörigkeit |
| `PLACEMENT` | `ENDPOINT`, `WORKLOAD`, `SERVICE` | Bindung und Teil, an denen Regeln für das Objekt durchgesetzt werden |

**Zustand:** Nur eine Zuordnung in `EFFECTIVE` begründet einen Bedarf. Der erste zutreffende Zustand gilt:

| Zustand | Wenn |
| --- | --- |
| `ENDED` | `endedAt` gesetzt ist |
| `PENDING` | `validFrom` noch nicht erreicht ist oder bei `origin = PERSON` `confirmedBy` fehlt |
| `EXPIRED` | `expiredAt` gesetzt ist oder die Frist nach LH-FA-01.b, Schritt 1 abgelaufen ist |
| `BLOCKED` | eine nicht aufgehobene Sperre sie trifft, `endRequestedBy`, `leadLostAt`, `unconfirmed` oder `derivationPending` gesetzt ist, ihr `subject` oder `container` `RETIRED` ist oder ihre Quelle den Wert nicht mehr nennen darf |
| `AMBIGUOUS` | sie nach „Eindeutig“ mehrdeutig ist |
| `EFFECTIVE` | keiner der übrigen zutrifft |

- `expiredAt` setzt NET, wenn es den Ablauf feststellt. Nur eine spätere Lieferung, die den Wert bestätigt, löscht es.
  Bei `origin = PERSON` bleibt es; dort ersetzt eine neue Angabe die abgelaufene („Ein Wert, eine Zuordnung“).
- `validFrom` ist bei einer Quelle das `observedAt` der Lieferung, die den Wert zuerst nannte.
- **Führung:** Zuordnungen einer Art zu einem Objekt führt entweder genau eine Quelle, oder Personen führen sie. Ein
  Wechsel ist eine Änderung der Quelle nach `SPEC-050`. Verliert eine Quelle die Führung oder ihre Zulassung oder geht
  die Führung von Personen an eine Quelle, setzt NET an den bisherigen Zuordnungen `leadLostAt`. Es wird nie gelöscht,
  auch nicht, wenn die Führung zurückkehrt. Sperren bleiben.
- **Ein Wert, eine Zuordnung:** Zu einem Wert an einem Objekt gibt es höchstens eine gemeldete Zuordnung. Eine Angabe in
  `PENDING` steht daneben und ändert an ihr nichts. Nennt der jetzt Führende einen Wert zulässig, zu dem es eine mit
  `leadLostAt` gibt, endet diese, und in derselben Transaktion entsteht eine neue mit seiner Herkunft und Frist. Führen
  Personen, ersetzt eine neue Angabe die bisherige zum selben Wert, gleich in welchem Zustand diese ist, sobald die neue
  bestätigt und ihr `validFrom` erreicht ist. Ist `endRequestedBy` gesetzt, entsteht keine neue, bis über das Verlangen
  entschieden ist.

**Gemeldet** ist jede Zuordnung, die weder `ENDED` noch `PENDING` ist, also auch eine abgelaufene, gesperrte oder
mehrdeutige. Wo eine Zuordnung verhindert, dass eine andere wirkt, zählt jede gemeldete, nicht nur die wirksame: bei der
Eindeutigkeit, beim geerbten Ort und beim geteilten Endpunkt. Ein Hindernis verschwindet so nur mit dem Ende der
Zuordnung.

**Eindeutig:** Verglichen werden gemeldete Zuordnungen des Mandanten. Mehrdeutig sind:

- `ADDRESS`: zwei Endpunkte mit `extent = HOST` mit derselben Adresse im selben `addressSpace`. Beide sind mehrdeutig;
  NET wählt keinen aus.
- `SELECTOR`: zwei Workloads im selben Teil einer Bindung, deren Selektoren dasselbe Objekt treffen können.
  Ausgeschlossen ist das nur, wenn beide in einem gemeinsamen Schlüssel verschiedene Werte verlangen. Beide sind
  mehrdeutig.
- `SELECTOR`: einer, dessen `selects` fehlt oder etwas anderes enthält als genau das eigene `subject`. Die Quelle nennt
  darin alle ihr bekannten Workloads, die der Selektor im Ziel trifft.

**Sperre:** Sie trifft alle jetzigen und künftigen Zuordnungen ihrer Art an ihrem Objekt. Nennt sie `addresses`, trifft
sie nur Adressen und Netze, die sich mit diesen überschneiden; nennt sie `container`, nur diese Zugehörigkeit. Für ein
Objekt, das eine Quelle angelegt hat, nennt sie `EXTERNAL` und gilt für jedes Objekt, das die Quelle unter diesem
`externalKey` anlegt. Nimmt eine Person ein solches Objekt außer Betrieb, setzt NET zugleich eine Sperre seiner
Zugehörigkeiten mit diesem `externalKey`.

**Weitere Regeln:**

- **Mehrere Werte:** Ein Endpunkt kann mehrere Adressen haben, ein Objekt mehrere eigene `PLACEMENT`. Jeder Ort setzt
  die Regel dann durch.
- **Geerbter Ort:** Ist einem Workload oder Endpunkt kein eigenes `PLACEMENT` gemeldet, erhält er das des Workloads und,
  wenn auch dort keines gemeldet ist, das der Dienste, zu denen er gehört. Es zählt jede gemeldete Zugehörigkeit. Alle
  Orte eines Workloads oder Dienstes gelten dabei zusammen. Verglichen werden nur Workloads oder Dienste derselben
  Stufe, denen ein Ort gemeldet ist. Sind es nicht bei allen dieselben Orte oder ist eine der benutzten Zuordnungen
  nicht wirksam, hat dieses eine Objekt keinen wirksamen Ort; die Zuordnungen der Dienste bleiben wirksam.
- **Gemeinsame Adresse:** Teilen sich mehrere Workloads eine Adresse, etwa hinter NAT, ist ihr Endpunkt Mitglied jedes
  dieser Workloads. Wann eine Freigabe ihn nutzt, sagt LH-FA-02.b, Schritt 3.
- **Netz:** Ein Endpunkt mit `extent = NETWORK` darf Adressen anderer Endpunkte enthalten und macht sie nicht
  mehrdeutig.
- **`addressSpace`** nennt den Bereich, in dem eine Adresse nur einmal vorkommt, etwa ein Netz eines Cloud-Kontos. Der
  Name gilt je Mandant. `PLACEMENT` nennt den `addressSpace`, dessen Adressen an diesem Ort gelten; eine Regel dort
  enthält nur Adressen daraus. Ein Endpunkt, der aus mehreren solchen Bereichen erreichbar ist, etwa ein Netz im
  Internet, trägt je Bereich eine eigene Adresse, so wie sie dort sichtbar ist.
- **Schreibweise:** `address` ist eine IPv4- oder IPv6-Adresse in Normalform (IPv6 nach RFC 5952). NET weist ab:
  gesetzte Bits hinter `prefixLength`, führende Nullen bei IPv4, IPv4 in IPv6 abgebildet, Adressen mit Zonenangabe,
  Loopback und die unbestimmte Adresse als einzelne Adresse. Bei `HOST` ist `prefixLength` 32 oder 128.
- **DNS:** Eine Quelle, die Namen auflöst, liefert die Ergebnisse als `ADDRESS`. Für sie gilt derselbe
  Verwaltungsbereich; ein neues Ergebnis außerhalb wird nicht übernommen.

**Grenze:** Nutzen zwei Mandanten dasselbe Netz, erkennt NET nicht, dass eine Adresse vom einen zum anderen übergeht.
Sie wirkt dort, bis die Quelle des ersten sie nicht mehr nennt oder ihre Frist abläuft. Den Bestand des anderen
Mandanten zeigt NET nicht.

### SPEC-050 — Quelle und Lieferung von Zuordnungen

```text
AssignmentSource {
  sourceId: Text, tenantId: TenantId, principal: PrincipalRef, scope: AssignmentScope, maxAge: Duration, version: Long
}
AssignmentScope {
  leads: Set<(subject: UUID, kind: ADDRESS | SELECTOR | MEMBER | PLACEMENT)>, creates: Map<Text, ObjectTemplate>,
  addresses: Map<Text, List<AddressRange>>, parts: Set<(bindingId: Text, part: Text, addressSpace: Text)>,
  labelKeys: Set<Text>, containers: Set<UUID>
}
ObjectTemplate {
  kind: ENDPOINT | WORKLOAD, environment: Text?, enforcement: MANAGED | EXTERNAL, container: UUID
}
SourceState { sourceId: Text, lastSequence: Long, lastObservedAt: Instant, fullRequiredFrom: Instant? }
AssignmentDelivery {
  sourceId: Text, sequence: Long, observedAt: Instant, mode: FULL | CHANGES, entries: List<DeliveryEntry>
}
DeliveryEntry {
  subject: SubjectRef, kind: ADDRESS | SELECTOR | MEMBER | PLACEMENT,
  values: List<(value: AssignmentValue, validUntil: Instant?)>
}
SubjectRef = OBJECT { objectId: UUID } | EXTERNAL { externalKey: Text, template: Text }
DeliveryResult = ACCEPTED { rejected: List<(subject: SubjectRef, code: ErrorCode)> } | FULL_REQUIRED
               | REJECTED { code: ErrorCode }
```

- `sourceId` hat die Form nach `SPEC-033`.
- `scope` ist der bestätigte Verwaltungsbereich der Quelle: welche Objekte und Arten sie führt und welche Werte sie
  nennen darf, je `addressSpace` die Adressen, dazu die Orte, die Schlüssel von Selektoren und die Dienste, Zonen und
  Workloads, denen sie etwas zuordnen darf. Je Objekt und Art gibt es höchstens eine führende Quelle; NET weist eine
  Fassung ab, die das verletzt.
- **Anlegen:** `creates` erlaubt einer Quelle, Endpunkte oder Workloads nach einer benannten Vorgabe anzulegen, etwa die
  laufenden Instanzen eines Workloads. Endpunkte haben dann `extent = HOST`.
  - Sie führt für diese Objekte alle Arten in den Grenzen von `scope`. Jedes ist immer Mitglied von `container` und kann
    nicht selbst Quelle oder Ziel einer Berechtigung sein.
  - Die Quelle nennt es mit einem eigenen `externalKey` und dem Namen der Vorgabe; NET vergibt die `objectId`. In einer
    Lieferung steht der `externalKey` überall dort, wo die Quelle ein solches Objekt meint.
  - Ein unbekannter Name ist `ASSIGNMENT_OUT_OF_SCOPE`. Der Name einer gestrichenen Vorgabe wird nicht neu vergeben. Ein
    `externalKey` behält die Vorgabe, mit der das Objekt entstand; eine andere ist `ASSIGNMENT_INVALID`, solange diese
    zugelassen ist. Ist sie entfallen, beendet die Quelle das bisherige Objekt, indem sie den `externalKey` in einer
    Lieferung mit `mode = FULL` mit einer zugelassenen Vorgabe nennt. In einer Transaktion endet das bisherige, und das
    neue entsteht mit allen gelieferten Werten. Weist NET dabei einen Wert ab, der am bisherigen gemeldet ist,
    unterbleibt der Wechsel: Das bisherige bleibt `RETIRED`, seine Zuordnungen stehen weiter im Weg, und NET eskaliert
    das. Eine Lieferung mit `CHANGES` bewirkt keinen Wechsel, sondern verlangt eine vollständige (LH-FA-01.a, Schritt
    2).
  - Das Objekt wird `RETIRED`, wenn eine Lieferung mit `mode = FULL` es nicht mehr nennt, wenn eine mit `CHANGES` für
    seine Zugehörigkeit keine Werte mehr nennt oder wenn seine Vorgabe entfällt. In den ersten beiden Fällen und beim
    Wechsel der Vorgabe enden die Zuordnungen, die diese Quelle führt und in denen es `subject` oder `container` ist.
    Zuordnungen, die ein anderer führt, sind unwirksam, weil das Objekt `RETIRED` ist, und stehen weiter im Weg, bis er
    sie beendet. Erst wenn die Quelle es so beendet hat, entsteht unter demselben `externalKey` ein neues Objekt; bis
    dahin meint er das bisherige, auch wenn es `RETIRED` ist.
- **Erweiterung:** Quelle, `scope` und `maxAge` sind eine Regel nach LH-FA-03.a. Jede neue Quelle, jeder Wechsel von
  `principal` und jede Fassung, die mehr zulässt als die geltende, auch ein längeres `maxAge`, ist eine Erweiterung.
- `maxAge` hat keinen Default; ohne die Angabe ist die Quelle nicht zugelassen.
- `sequence` steigt je Lieferung um eins. Beginnt eine Quelle ihre Zählung neu, setzt eine berechtigte Person
  `lastSequence` zurück; NET setzt dabei `fullRequiredFrom`.
- `observedAt` ist der Zeitpunkt, zu dem die Quelle ihren Stand gelesen hat. Liegt er mehr als
  `NET_SOURCE_CLOCK_TOLERANCE` (`SPEC-054`) in der Zukunft, gilt `ASSIGNMENT_INVALID` für die ganze Lieferung. Liegt er
  weniger weit in der Zukunft, zählt der Zeitpunkt des Eingangs.
- **Bestätigen:** `mode = FULL` nennt alle Zuordnungen, die die Quelle führt. `mode = CHANGES` nennt nur Objekte und
  Arten, deren Werte sich geändert haben, diese aber mit allen Werten. Beide bestätigen jede Zuordnung der Quelle, die
  nach der Lieferung weder beendet noch `unconfirmed` ist; ein abgewiesener Wert verlängert also keine Frist. Ist
  `fullRequiredFrom` gesetzt, gilt LH-FA-01.a, Schritt 2. Eine Lieferung mit `CHANGES` ohne Einträge bestätigt so den
  Stand.

### SPEC-051 — Kommunikationsberechtigung

Die Angaben zu Antrag, Genehmigung und Rezertifizierung stehen in `SPEC-064` und `SPEC-065`.

```text
CommunicationPermission {
  permissionId: UUID, tenantId: TenantId, from: Peer, to: Peer, communication: Communication, environment: Text,
  expectsReply: Boolean, validFrom: Instant, validUntil: Instant?, version: Long
}
Peer {
  object: UUID, membership: FIXED | FOLLOW, limits: MemberLimits?, approvedExtent: Extent?, followedMembers: Set<UUID>
}
Extent {
  members: Set<UUID>, sharedWith: Set<UUID>,
  networks: List<(endpoint: UUID, addressSpace: Text, range: AddressRange)>
}
MemberLimits { addresses: Map<Text, List<AddressRange>>?, parts: Set<(bindingId: Text, part: Text)>, maxMembers: Int }
Communication = SERVICE { serviceVersion: Long } | EXPLICIT { traffic: List<Traffic> }
Traffic {
  addressFamilies: Set<IPV4 | IPV6>, protocol: Text, sourcePorts: Ports, destinationPorts: Ports?,
  icmp: List<(type: Int, code: Int?)>?
}
Ports = ANY | LIST { ranges: List<PortRange> }
PortRange { first: Int, last: Int }
```

- `membership` gilt für Dienste und Zonen. `FIXED` ist die Vorgabe, wenn nichts anderes angegeben ist.
- `Extent` ist der Umfang einer Seite. `members` nennt die Workloads und Endpunkte, die `object` selbst sind oder ihm
  unmittelbar oder über einen Dienst zugeordnet sind; ein Endpunkt, der nur über einen Workload dazugehört, steht nicht
  darin. `sharedWith` nennt die übrigen Workloads, zu denen ein Endpunkt dieser Seite gehört, `networks` die
  Adressbereiche der Endpunkte mit `extent = NETWORK`. `approvedExtent` ist der genehmigte Umfang; vor der Genehmigung
  fehlt er.
- Bei einem Workload zählen seine Endpunkte mit `extent = HOST` nach LH-FA-02.b, Schritte 2 und 3 mit, auch später
  hinzugekommene; seine Kennung ist die genehmigte Grenze.
- `limits` ist bei `FOLLOW` Pflicht und sonst leer; `followedMembers` füllt NET, nie der Antrag. Ob ein Mitglied darin
  liegt, hängt davon ab, ob `addresses` angegeben ist:
  - **Mit `addresses`:** Es ist selbst ein Endpunkt oder hat mindestens einen. Jeder gemeldete Endpunkt hat mindestens
    eine wirksame Adresse, und jede nicht beendete Adresse liegt in `addresses`, auch eine abgelaufene, mehrdeutige oder
    gesperrte. Alle seine Durchsetzungsorte und Selektoren liegen in `parts`.
  - **Ohne `addresses`:** Es hat mindestens einen wirksamen Selektor, und alle seine Selektoren und Durchsetzungsorte
    liegen in `parts`. Ein Mitglied ohne Selektor liegt nie darin. Für Mitglieder nach `limits` zählen dann nur
    Selektoren, nie Adressen, und von einem Netz zählt nur, was in `approvedExtent.networks` liegt. NET zeigt vor der
    Genehmigung, dass die Adressen unbegrenzt sind.
- `SERVICE` ist nur zulässig, wenn `to` ein Dienst ist, und meint dessen `traffic` in der genannten Version. Was davon
  gilt, sagt LH-FA-02.b, Schritt 4.
- `addressFamilies` ist nicht leer. Eine Berechtigung für IPv4 gilt nie für IPv6 und umgekehrt.
- `protocol` ist der Name in Kleinbuchstaben wie in `SPEC-001`: `tcp`, `udp`, `sctp`, `icmp`, `icmpv6`, `any` oder `ip-`
  mit der Protokollnummer, etwa `ip-47`. Für ein Protokoll mit Namen ist die Nummer unzulässig.
- `validUntil` fehlt nur, wenn die Genehmigungspolitik unbefristete Berechtigungen zulässt (`SPEC-063`).
- `from` und `to` nennen nicht dasselbe Objekt, außer bei einer Zone oder einem Dienst. Dort gilt die Berechtigung
  zwischen verschiedenen Mitgliedern.

| Protokoll | `sourcePorts` | `destinationPorts` | `icmp` |
| --- | --- | --- | --- |
| `tcp`, `udp`, `sctp` | `ANY`, wenn nicht angegeben | Pflicht | unzulässig |
| `icmp`, nur `IPV4`; `icmpv6`, nur `IPV6` | `ANY` | unzulässig | Pflicht; ohne `code` sind alle Codes des Typs gemeint |
| `any`, `ip-<Nummer>` | `ANY` | unzulässig | unzulässig |

Ports liegen zwischen 1 und 65535, `first` ist nicht größer als `last`, und eine Liste ist nicht leer. `type` und `code`
liegen zwischen 0 und 255.

### SPEC-052 — Grenzen für weite Angaben

```text
CommunicationLimits {
  limitsId: UUID, tenantId: TenantId, environment: Text?, anyAddress: Boolean, anyPort: Boolean, anyProtocol: Boolean,
  maxPortsPerRange: Int, maxSinglePorts: Int, minPrefixIpv4: Int, minPrefixIpv6: Int, followMembers: Boolean,
  version: Long
}
```

- `limitsId` vergibt NET mit der ersten Fassung einer Umgebung; jede weitere behält sie.
- Ohne eine geltende Fassung ist keine weite Angabe zulässig: keine beliebige Adresse, kein beliebiger Port, kein
  beliebiges Protokoll, `maxPortsPerRange = 1`, `maxSinglePorts` gleich `NET_SINGLE_PORT_LIMIT` (`SPEC-077`),
  `minPrefixIpv4 = 32`, `minPrefixIpv6 = 128` und `followMembers = false`.
- Eine Fassung mit `environment` gilt allein für diese Umgebung und ersetzt dort die ohne.
- `maxPortsPerRange` gilt je Bereich in Normalform (LH-FA-02.a, Schritt 3). Aneinandergrenzende Bereiche umgehen die
  Grenze deshalb nicht. Einzeln genannte Ports sind bis `NET_SINGLE_PORT_LIMIT` keine weite Angabe; mehr sind nur bis
  `maxSinglePorts` zulässig.
- `minPrefixIpv4` und `minPrefixIpv6` gelten für jedes Netz in einer Berechtigung und in `limits`. Eine beliebige
  Adresse regelt allein `anyAddress`.
- Kundenregeln können die Grenzen mit einem Verbot (`SPEC-127`) enger, aber nicht weiter fassen.

### SPEC-126 — Zielabbildung

```text
TargetMapping {
  mappingId: Text, tenantId: TenantId, targetKind: Text, targets: Set<(bindingId: Text, part: Text)>,
  entries: List<MappingEntry>, state: ACTIVE | RETIRED, derivationPending: Boolean, version: Long
}
MappingEntry {
  direction: INGRESS | EGRESS, addressFamily: IPV4 | IPV6, class: Text, form: SINGLE_VALUE | PAIRS,
  helperClass: Text?, options: Map<Text, Text>, band: IntRange?
}
```

- `targets` nennt die Durchsetzungsorte, für die sie gilt. Jeden Ort nennt höchstens eine geltende Abbildung, sonst gilt
  `RULE_CONFLICT`. An einem Ort ohne Abbildung entsteht keine Regel (`RULE_NOT_MAPPABLE`).
- `entries` nennt je Richtung und Adressfamilie höchstens einen Eintrag. Ohne Eintrag gilt für diesen Teil
  `RULE_NOT_MAPPABLE`.
- `class` ist eine Klasse der Bindung, die das Netzwerkprofil in `ruleClasses` mit `kind = RULE` und mit dieser Richtung
  und Familie nennt. `form` sind die beiden Formen aus LH-FA-07.a, Schritt 2: `PAIRS` verlangt die Rolle `PAIR`,
  `SINGLE_VALUE` die Rolle `PEER` oder `PEER_REFERENCE`.
- `helperClass` steht genau dann, wenn die Klasse die Rolle `PEER_REFERENCE` hat, und nennt eine Klasse mit `kind =
  HELPER`.
- `options` setzt Werte für Felder mit der Rolle `OPTION` (`SPEC-128`). Jedes solche Feld, dessen `OptionDecl` keinen
  `default` nennt, braucht einen Wert. Ein anderes Feld kann eine Abbildung nicht setzen.
- `band` ist der Rangbereich (`SPEC-129`). Er ist Pflicht, wenn die Klasse die Rolle `PRIORITY` hat, und sonst
  unzulässig. Er liegt in `priorityRange` des Netzwerkprofils.
- **Größerer Bereich:** Jeder Ort und jeder Eintrag, der hinzukommt, ist eine Erweiterung nach LH-FA-03.a, auch wenn
  sich dadurch jetzt kein Zugriff ändert.
- **Ende:** `RETIRED` ist endgültig. An ihren Orten entfallen danach alle Bedarfe, die Zugriff erlauben. NET zeigt das
  in der Vorschau.
- **Neue Fassung einer Bindung:** Trägt ihre Vorlage eine Klasse, Operation oder Form nicht mehr, die eine geltende
  Abbildung dort verwendet, nennt NET das vor der Freigabe mit den betroffenen Freigaben. Eine Fassung oder Ablösung,
  deren `reservedBands` einen verwendeten Rangbereich oder eine vergebene Nummer nicht mehr deckt, gibt es nicht frei
  (`WRITE_RESPONSIBILITY_NOT_EVIDENCED`). Zuerst braucht es eine Abbildung oder Regel mit einem anderen Bereich, und die
  bisherigen Nummern müssen frei sein. Ein Wechsel läuft deshalb über eine Fassung, deren `reservedBands` beide Bereiche
  nennt.
- **Ablösung (LH-FA-13.b):** Solange eine Bindung noch nicht freigegeben ist, hat ihr Ort keine Bedarfe, und eine
  Abbildung, die ihn nennt, wirkt nicht.
  - **Ohne eigene Abbildung:** Nennt keine Abbildung den Ort der neuen Bindung und passt die geltende auch zu ihr,
    ersetzt NET mit der Übernahme in `targets` die bisherige `bindingId`. Das ist keine Erweiterung, weil Ziel und Teile
    gleich bleiben.
  - **Mit eigener Abbildung:** Passt die geltende nicht, braucht die neue Bindung vorher eine eigene. Sie nennt nur Orte
    dieser einen Bindung und nur solche, an denen bisher dieselbe Abbildung gilt; sonst gilt `RULE_INVALID`. NET prüft
    sie nach LH-FA-03.b, Schritt 2 gegen `proposed`. Vorschau und Genehmigung nach LH-FA-03.a gelten wie sonst; die
    Vorschau rechnet so, als wäre die Bindung schon übernommen. Mit der Übernahme streicht NET die bisherige Bindung aus
    der alten Abbildung. Für andere Bindungen gilt diese weiter.
  - **Nicht mehr als bisher:** An den übernommenen Orten verwendet NET aus der neuen Abbildung nur Einträge für
    Richtungen und Adressfamilien, die die bisherige in diesem Zeitpunkt noch nennt. Ein weiterer Eintrag gilt nur, wenn
    schon die Genehmigung ihn als hinzukommend gegenüber der damals geltenden Abbildung dieses Orts nannte. Eine
    Verengung kurz vor der Übernahme bleibt so erhalten. Die übrigen Einträge streicht NET.
  - **Vor der Freigabe:** In der Transaktion, die den Vermerk `approval` setzt (LH-FA-13.a, Schritt 5), prüft NET für
    jeden Ort, an dem bisher eine Abbildung gilt, dass eine eigene oder die bisherige mit Klassen, Formen, Nachweisen
    und `reservedBands` zum jetzigen `proposed` zusammenpasst. Sonst gibt es die Bindung nicht frei und nennt den Grund.

### SPEC-127 — Kundenregel und Rangfolge

```text
CustomerRule {
  ruleId: Text, tenantId: TenantId, name: Text, when: RuleCondition, effect: RuleEffect, heldMembers: List<HeldMembers>,
  state: ACTIVE | RETIRED, derivationPending: Boolean, version: Long
}
RuleEffect = FORBID | SET { options: Map<Text, Text>, band: IntRange? }
HeldMembers {
  via: UUID, retired: UUID, members: Set<UUID>, addresses: List<(addressSpace: Text, range: AddressRange)>,
  selectors: List<(bindingId: Text, part: Text, labels: Map<Text, Text>)>
}
RuleCondition {
  environments: Set<Text>?, from: Set<UUID>?, to: Set<UUID>?, traffic: List<Traffic>?,
  targetKind: Text?, targets: Set<(bindingId: Text, part: Text)>?, direction: (INGRESS | EGRESS)?
}
RuleOrder { orderId: Text, tenantId: TenantId, ruleIds: List<Text>, derivationPending: Boolean, version: Long }
```

- **Bedingung:** Ein Teil muss jede genannte Angabe erfüllen; eine fehlende schränkt nicht ein, eine leere Menge ist
  unzulässig. `from` und `to` nennen Objekte (`SPEC-048`), gemeint sind sie mit allem, was ihnen gemeldet zugeordnet
  ist. `traffic` hat die Form aus `SPEC-051`. Eine Bedingung ohne jede Angabe trifft alles und ist zulässig; NET weist
  darauf hin.
- `targetKind`, `targets` und `direction` stehen nur bei `SET`; dort ist `targetKind` Pflicht. Ein Verbot gilt der
  Kommunikation und wirkt an beiden Seiten.
- `options` und `band` prüft NET gegen jede Klasse, die eine geltende Abbildung für `targetKind` an den genannten Orten
  verwendet. Kennt eine Klasse eine Angabe nicht oder liegt `band` außerhalb dessen, was `SPEC-126` zulässt, gilt
  `RULE_INVALID`. Dieselbe Prüfung gilt umgekehrt für eine neue Zielabbildung gegen alle geltenden Regeln mit `SET`.
  Passt eine Regel nach einer neuen Adapterversion nicht mehr, nennt NET sie vor der Freigabe der Bindung; bis zu einer
  passenden Fassung gilt für den Teil `RULE_NOT_MAPPABLE`. `SET` nennt mindestens eine Angabe.
- `ruleIds` nennt jede Regel höchstens einmal, die frühere geht vor. Sie darf Regeln nennen, die es noch nicht gibt; so
  kommt eine Regel, die einer anderen widerspricht, erst in die Rangfolge und gilt danach. Je Mandant gibt es eine
  Rangfolge. Eine Fassung, die einen entschiedenen Widerspruch wieder öffnet, gilt nicht (`RULE_CONFLICT`).
- **Erweiterung:** Entfällt ein Verbot oder wird es enger, ist das eine Erweiterung nach LH-FA-03.a, auch wenn es jetzt
  nichts aufhält. Ein neues oder weiteres Verbot ist eine Verengung und steht mit `kind = RULE` und `effect = NARROWED`
  im Verengungsprotokoll (`SPEC-033`). Stellt eine neue oder geänderte Zuordnung ein Objekt unter ein Verbot, ist sie
  eine Verengung und steht ebenso dort, mit `kind = ASSIGNMENT`, auch wenn das Verbot jetzt nichts aufhält. `SET` und
  Rangfolge erweitern keinen Zugriff, außer die Vorschau zeigt es.
- `RETIRED` ist endgültig. `ruleId`, `mappingId` und `orderId` haben die Form nach `SPEC-033`, sind zusammen je Mandant
  eindeutig und werden nicht neu vergeben.
- **Ablösung (LH-FA-13.b):** Eine Regel mit `SET` darf in `targets` eine vorgelegte Bindung vorher nennen; NET prüft sie
  dann gegen deren `proposed`. Mit der Übernahme gilt:
  - Nennt eine Regel mit `SET` die neue Bindung selbst, streicht NET dort die bisherige aus jeder anderen Regel mit
    `SET`, die mindestens eine gleiche Angabe setzt, statt sie umzuschreiben. Dasselbe gilt für eine Regel, deren
    Angaben die neuen Klassen nicht kennen oder nicht zulassen, etwa ein `band` außerhalb von `priorityRange`. Bleibt
    ihr kein Ort, wird sie `RETIRED`.
  - Eine Regel ohne `targets` gilt an der neuen Bindung nur für die Angaben, die deren Klassen kennen und zulassen. Für
    die übrigen gilt dort, was die Abbildung nennt. Insoweit weist NET auch die neue Abbildung nicht mit `RULE_INVALID`
    ab.
  - Die Vorschau der neuen Abbildung und die einer Regel, die die neue Bindung vorher nennt, nennen jede andere Regel,
    die dort ganz oder zum Teil nicht mehr gilt, mit den betroffenen Angaben. Gibt es keine von beiden, nennt NET sie
    der Person, die die neue Bindung freigibt.
- **Objekte in Bedingungen:** `from` und `to` nennen kein Objekt, das eine Quelle angelegt hat; gemeint ist dann sein
  `container`. Wird ein Objekt `RETIRED`, das ein geltendes Verbot nennt oder das einem genannten gemeldet zugeordnet
  oder in dessen `heldMembers` festgehalten ist, hält NET in derselben Transaktion in `heldMembers` fest, was zu ihm
  gehört: `via` das Objekt, das das Verbot nennt, `members` die Objekte, die ihm unmittelbar oder über andere gemeldet
  zugeordnet sind. Seine eigenen gemeldeten Werte stehen nur dann in `addresses` und `selectors`, wenn das Verbot es
  selbst nennt. Ein Objekt, das eine Quelle angelegt hat, wird nicht festgehalten und steht nicht in `members`; seine
  Adresse kann bald einem anderen gehören. Das Verbot trifft all das weiter, bis eine Fassung `via` nicht mehr nennt,
  also eine genehmigte Erweiterung. Ein festgehaltenes Mitglied zählt mit allem, was ihm jetzt oder später gemeldet
  zugeordnet ist, auch wenn seine Zugehörigkeit zum Objekt endet. NET zeigt solche Verbote.
  - `heldMembers` füllt allein NET, nie der Antrag; ergänzen lässt es sich nur nach LH-FA-11.a, Schritt 5. Jede Fassung
    übernimmt unverändert alle Einträge, deren `via` sie weiter nennt. Dass ein schon genanntes Objekt `RETIRED` ist,
    macht ein Verbot nicht ungültig; eines neu zu nennen, weist NET mit `RULE_INVALID` ab.
  - Eine Regel mit `SET` trifft für das Objekt nichts mehr.
  - Endet eine Zugehörigkeit zu einem Objekt in `ACTIVE` nach LH-FA-01.a, trifft ein Verbot das bisherige Mitglied nicht
    mehr. Führt eine Person die Zuordnung, zeigt NET ihr das vorher.

### SPEC-128 — Rollen, Schreibweise und Kennung

**Rollen:** Das Netzwerkprofil ordnet jedem Feld einer Klasse aus `ruleClasses` und ihren Mitgliedern genau eine Rolle
zu. Damit sagt der Adapter, was ein Feld bedeutet; die Zielabbildung kann das nicht ändern.

| Rolle | Inhalt, den NET einsetzt | Schreibweise |
| --- | --- | --- |
| `SUBJECT` | Die Seite, an der die Regel durchgesetzt wird, genau eine Adresse oder ein Selektor | Adresse oder Selektor |
| `PEER` | Die Gegenseite | Adresse oder Selektor |
| `PAIR` | Gegenseite, Protokoll und Ports zusammen | JSON-Objekt mit `peer`, `protocol`, `sourcePorts`, `destinationPorts` und `icmp`, soweit vorhanden |
| `PEER_REFERENCE` | Verweis auf das Hilfsobjekt | Dessen `externalKey` |
| `PROTOCOL` | Protokoll | Name nach `SPEC-051` |
| `SOURCE_PORTS`, `DESTINATION_PORTS` | Eine Angabe | `443`, `8000-8010` oder `any` |
| `ICMP` | Ein Typ mit Code | `8/0`, ohne Code `8/any`, bei anderem Protokoll `none` |
| `DIRECTION`, `ADDRESS_FAMILY` | Richtung, Adressfamilie | `ingress`, `egress`; `ipv4`, `ipv6` |
| `PART` | Name des Teils | Wie in der Bindung |
| `PRIORITY` | Rangnummer (`SPEC-129`) | Ganze Zahl |
| `NAME` | Name der Regel im Ziel, wenn die Klasse ihn als Feld führt | Der eigene `externalKey` |
| `ATTACHMENT` | Merkmal, über das eine Regel an einem Teil hängt, etwa eine Interfacegruppe (`SPEC-003`) | Wert unter `<attachmentKey>.<Teil>` der Bindungskonfiguration (`SPEC-018`), je Teil ein anderer, sonst gilt `RULE_NOT_MAPPABLE` |
| `FIXED` | Wert, den das Profil nennt, etwa die Aktion „erlauben“ | Nach Profil |
| `OPTION` | Zusatzangabe des Kunden | Nach `OptionDecl` |

- **Adresse:** `10.0.0.0/8` in der Schreibweise nach `SPEC-049`, immer mit Länge; die ganze Familie ist `0.0.0.0/0` oder
  `::/0`. **Selektor:** das JSON-Objekt `{"labels":{…}}`. Jedes JSON-Objekt steht in der Form nach RFC 8785.
- **Freier Text** in einer Zusatzangabe hat höchstens 128 Zeichen aus `A-Z`, `a-z`, `0-9`, Leerzeichen und `._:/-`,
  sonst gilt `RULE_INVALID`. Zeilenumbrüche, Anführungszeichen und Klammern sind damit ausgeschlossen. Der Adapter
  übergibt ihn dem Ziel allein als Wert, nie als Teil einer Anweisung. Er bietet kein Feld als `OPTION` an, dessen
  Inhalt das Ziel ausführt oder auswertet.
- Der Adapter übersetzt diese Schreibweise in die des Ziels, ohne die Bedeutung zu ändern, und liest sie so zurück.
  „Beliebig“ steht immer ausdrücklich da. Leer lässt NET nur `PEER`, `PAIR` und `PEER_REFERENCE`, und zwar für „nichts
  erlaubt“ (LH-FA-05.a). Der Adapter setzt die leere Menge um (`open-iam:SPEC-678` Nr. 1). Es zählt, was die ganze Regel
  danach im Ziel bewirkt: Lässt er bei Kubernetes den Eintrag der Regelliste weg, erlaubt sie nichts, auch wenn eine
  leere Gegenseite in einem Eintrag „alle“ hieße. Kann er „nichts erlaubt“ so nicht erreichen, ist `closedWhenEmpty`
  `false`, und NET nimmt die Klasse bei `absenceGrants = true` nicht an.
- **Vollständig:** Eine Klasse mit `kind = RULE` hat `SUBJECT`, dazu entweder `PAIR` oder `PROTOCOL` und genau eine von
  `PEER` und `PEER_REFERENCE`. Fehlt ihr eine andere Rolle, muss die Angabe auf andere Weise feststehen:
  - **Richtung:** `directions` der Klasse nennt nur diese eine.
  - **Teil:** Der Verwaltungsbereich der Bindung hat nur diesen einen. Hat er mehrere, ist die Rolle `PART` Pflicht; ein
    Feld nach `partField` trägt immer sie.
  - **Adressfamilie:** `addressFamilies` der Klasse nennt nur diese eine, und die Regel wirkt nur für sie. Oder eine der
    beiden Seiten steht mit einer Adresse da. Bei zwei Selektoren gilt der Absatz unten.
  - **Ports und ICMP-Angabe:** Der Teil verlangt dort „beliebig“, oder das Protokoll kennt sie nicht.

  Sonst gilt `RULE_NOT_MAPPABLE`. Eine Klasse mit `kind = HELPER` hat allein `PEER`, `PART`, `NAME`, `FIXED` und
  `OPTION`; für `OPTION` gilt dort der `default`.
- **Erlaubend:** Nur `PEER`, `PAIR` und `PEER_REFERENCE` tragen `grants = true`, bei Mitgliedern `membersGrant`, und sie
  tragen es immer. Der Verweis zählt dazu, weil erst er die Gegenstellen des Hilfsobjekts erlaubt; ohne `grants` liefe
  die Anlage der Regel als neutral, auch während Erweiterungen ruhen. Der Wert des Verweises steht je Regel fest. Jede
  andere Rolle steht in der Kennung oder je Ressource fest und ändert sich an einer Regel nie. Ein Feld ohne Rolle, ein
  erlaubendes Feld mit anderer Rolle oder ein Feld, dessen `OPTION` den Zugriff beeinflussen kann, ist unzulässig. Was
  NET davon an Klassen und Profil erkennt, weist es bei der Vorlage der Bindung mit `CAPABILITY_NOT_DECLARED` ab; für
  die übrige Aussage steht der Adapter ein.
- **Bedarfe:** Ein Bedarf nennt alle Einträge der Freigabe, die dieselbe Regel ergeben, ob sie in Mitgliedern oder in
  einem Feld mit `UNION` stehen. In einem Feld mit `EXCLUSIVE` steht genau ein Wert (`open-iam:SPEC-675` Nr. 1). Jeder
  Bedarf, der eine Kommunikation erlaubt, nennt in Klassen mit `PEER` oder `PAIR` mindestens einen Eintrag der
  Gegenseite. Fällt einer von mehreren Bedarfen weg, wird sie deshalb nicht leer. Reihenfolge und Wiederholung sagen
  nichts; kommt es im Ziel auf die Reihenfolge an, ist die Klasse nicht abbildbar.

**Adressfamilie bei Selektoren:** Hat die Klasse keine Rolle `ADDRESS_FAMILY`, nennt `addressFamilies` beide und stehen
auf beiden Seiten Selektoren, erlaubt die Regel beide Familien. NET bildet sie nur, wenn dieselbe Freigabe beide
Familien mit gleicher Gegenseite, gleichem Protokoll und gleichen Ports nennt, beide an diesem Ort auflösbar sind und
weder ein Verbot (LH-FA-03.b) noch eine Anordnung (LH-FA-04.a) einen der beiden Teile trifft, oder wenn der Nachweis der
verlangten Familie `soleFamily = true` nennt (`SPEC-004`). Sonst gilt `RULE_NOT_MAPPABLE`. Beide Teile ergeben dann
dieselbe Regel; endet einer oder zählt `soleFamily` nicht mehr, entfallen ihre Bedarfe, und der Zugriff erscheint bis
zum verifizierten Entzug als offene Exposition. NET eskaliert vorher, wenn der Nachweis innerhalb von
`NET_RECERTIFICATION_NOTICE` (`SPEC-069`) abläuft.

**Kennung:** `externalKey` ist `net-` und die ersten 40 Hexadezimalzeichen in Kleinschreibung des SHA-256-Werts über ein
JSON-Objekt nach RFC 8785. Es nennt die Klasse, die Form, den Rangbereich und den Wert jeder Rolle außer `PEER`, `PAIR`,
`PEER_REFERENCE`, `NAME` und `PRIORITY`, dazu Richtung und Adressfamilie, bei beiden Familien `both`. Bei `PAIRS` stehen
Protokoll und Ports nur in den Einträgen. Ist das Feld mit `PEER` weder `UNION` noch in den Mitgliedern, geht auch sein
Wert ein; jede Gegenseite ergibt dann eine eigene Regel.

- Beim Hilfsobjekt ist es der Wert über seine Klasse und den `externalKey` seiner Regel.
- Die `bindingId` geht nicht ein, damit eine Ablösung mit gleichen Klassen die Kennung behält. Auch Versionen gehen
  nicht ein: Eine neue Fassung mit demselben Ergebnis ergibt dieselbe Regel.
- NET speichert neben der Ressource das JSON-Objekt. Ergibt ein anderes dieselbe Kennung, gilt `RULE_NOT_MAPPABLE`.
- Die Kennung verrät nichts über das Netz. Das JSON-Objekt gehört zu den Netzwerkmetadaten (`SPEC-107`).

### SPEC-129 — Rangnummer

```text
PriorityNumber { tenantId: TenantId, bindingId: Text, part: Text, number: Int, resource: ResourceRef?, band: IntRange,
                 blocked: Boolean }
```

Gilt für Klassen mit der Rolle `PRIORITY`. Wie das Ziel gleiche Ränge behandelt, sagt `priorityUnique` in `SPEC-001`.

- `band` nennt den Bereich, aus dem NET die Nummer nimmt, Grenzen eingeschlossen. Mit `priorityUnique = false` ist es
  immer die erste Nummer des Bereichs, und es entsteht kein Datensatz.
- Mit `priorityUnique = true` vergibt NET mit dem ersten Bedarf der Regel die kleinste freie Nummer und behält sie,
  solange die Ressource besteht. Frei wird sie, wenn das Löschen verifiziert ist oder die Regel nie an die BLF übergeben
  wurde. Zwei Ableitungen vergeben nie dieselbe; die zweite beginnt neu.
- **Reserviert:** Welche Nummern fremde Regeln tragen, kann NET nicht lesen (`open-iam:SPEC-679` Nr. 1). Bei
  `priorityUnique = true` liegt `band` deshalb in einem Bereich, den der Betreiber an diesem Teil allein dieser Bindung
  zusagt (`reservedBands` in `SPEC-004`), sonst gilt `RULE_INVALID`. Bindungen mit gemeinsamer `coordinationRef`
  erhalten getrennte Bereiche, außer eine löst die andere ab.
- **Kollision:** Weist das Ziel eine Anlage ab, weil die Nummer belegt ist, etwa durch eine eigene Regel, die nach einem
  Restore niemand mehr führt, steht der Auftrag in `RECONCILING` oder `QUARANTINED`. Ist an der Ressource kein Aufruf
  offen und zeigt eine spätere Lesung die eigene Regel nicht, hat er nicht gewirkt. Dann kann eine berechtigte Person
  eine neue Nummer verlangen. NET zeichnet die Bedarfe der Regel in einer Transaktion mit der neuen auf; die
  gescheiterte Anlage gilt damit für LH-FA-06.b, Schritt 5 als abgeschlossen. Die bisherige Nummer führt es mit `blocked
  = true` und ohne `resource` weiter und vergibt sie nicht, bis eine berechtigte Person sie freigibt. Ist der Ausgang
  der Anlage ungeklärt, gilt zuerst LH-FA-06.a.
- Alle Bedarfe einer Regel tragen dieselbe Nummer. Bei einer Ablösung gehen die Datensätze mit umgeschriebener
  `resource` auf die neue Bindung über (LH-FA-13.b).
- Ist keine frei, gilt `RULE_NOT_MAPPABLE`, und NET eskaliert. Es weicht nicht in einen anderen Bereich aus.
- Die Nummer hat nichts mit `priority` eines Bedarfs in der BLF zu tun. Diese vergibt allein NET, und nur für
  Schutzmaßnahmen (LH-FA-04.a).

### SPEC-063 — Genehmigungspolitik

```text
ApprovalPolicy { tenantId: TenantId, rules: List<ApprovalRule>, version: Long }
ApprovalRule {
  ruleId: Text, match: ApprovalMatch, approvers: List<ApproverGroup>, maxValidity: Duration?,
  unlimitedAllowed: Boolean, recertifyEvery: Duration
}
ApprovalMatch { subjects: Set<SubjectKind>?, environments: Set<Text>?, objects: Set<UUID>?, wideOnly: Boolean }
ApproverGroup { authority: Text, count: Int }
SubjectKind = PERMISSION | RULE | SOURCE | LIMITS | MEASURE_LIFT | RESTORED_SCOPE | OPENING
```

- **Treffen:** Eine Regel trifft einen Antrag, wenn jede angegebene Bedingung zutrifft; eine fehlende schränkt nicht
  ein. `objects` trifft, wenn Quelle, Ziel oder ein Mitglied des Umfangs das Objekt ist oder ihm gemeldet zugeordnet ist
  (`SPEC-049`). `wideOnly` trifft nur eine weite Angabe nach LH-FA-02.a. Eine Rezertifizierung trifft dieselben Regeln
  wie ein Antrag auf ihre Berechtigung.
- **Andere Gegenstände:** Bei allem außer `PERMISSION` treffen `environments` und `objects`, sobald eine betroffene
  Freigabe, der Gegenstand selbst oder die betroffene Ressource sie erfüllt. Lässt sich das nicht ausschließen, treffen
  sie, ebenso immer `wideOnly`. Eine Quelle oder Grenze ohne bestimmte Umgebung trifft so jede Regel für ihre Art.
- **Zusammenführen:** Treffen mehrere Regeln, gelten alle zugleich: je `authority` die höchste `count`, die kürzeste
  `maxValidity` und die kürzeste `recertifyEvery`. `maxValidity` zählt ab dem späteren Zeitpunkt aus Prüfung und
  `validFrom` bis `validUntil`. Unbefristet ist eine Berechtigung nur zulässig, wenn alle treffenden Regeln
  `unlimitedAllowed` setzen und keine eine `maxValidity` nennt.
- **Ohne treffende Regel** genehmigt eine Person mit der Berechtigung `NET_GRANT_APPROVE`. Bei allem außer `PERMISSION`
  ersetzt nur eine Regel ohne `environments`, `objects` und `wideOnly` diese Vorgabe; jede andere kommt zu ihr hinzu.
  Für die Fristen gelten `NET_GRANT_MAX_VALIDITY` (`SPEC-067`) und `NET_RECERTIFICATION_INTERVAL` (`SPEC-068`). Nennt
  keine treffende Regel eine `maxValidity` und ist die Berechtigung nicht unbefristet zulässig, gilt ebenfalls
  `SPEC-067`.
- **Ohne Genehmigung:** Eine Regel mit leeren `approvers` verlangt niemanden. Das wirkt nur bei `PERMISSION` ohne weite
  Angabe und nur, wenn alle treffenden Regeln leer sind. Verlangen die treffenden Regeln in einem anderen Fall
  niemanden, genehmigt eine Person mit `NET_GRANT_APPROVE`.
- **`authority`** ist der Name einer Berechtigung, die die Anwendung ihren Personen zuteilt; NET prüft sie über die
  Autorisierung des BLF-Kerns. NET führt keine Personen und keine Rollen.
- **Änderung der Politik:** Jede Fassung, auch eine strengere, braucht einen Antrag und eine andere Person mit der
  Berechtigung `NET_POLICY_APPROVE`. Das gilt auch, wenn nach einem Restore eine Fassung beibehalten werden soll. Diese
  Anforderung steht fest und lässt sich durch keine Regel ändern. So kann eine Politik sich nicht selbst schwächen und
  niemanden dauerhaft aussperren. Vorher zeigt NET, welche offenen Anträge und Freigaben die Fassung anders behandelt.
  Für jede Freigabe mit `FOLLOW`, bei der sie neue Mitglieder ausschließen kann, eröffnet NET mit dem Wirksamwerden eine
  Rezertifizierung; `recertifyBy` bleibt dabei unverändert.
- **Wirkung:** Eine neue Fassung gilt für jede Entscheidung, die danach wirksam wird, auch in offenen Anträgen.
  Bestehende Freigaben behalten `validUntil` und `recertifyBy` bis zu ihrer nächsten Entscheidung.
- Form und Werte prüft NET vor dem Antrag, sonst `APPROVAL_POLICY_INVALID`: Eine Fassung besteht wie in LH-FA-03.b,
  Schritt 1 allein aus Daten, ein unbekanntes Feld wird abgewiesen, `count` ist mindestens 1, Zeitspannen sind positiv,
  `ruleId` ist eindeutig.

### SPEC-064 — Antrag

```text
ApprovalRequest {
  requestId: UUID, tenantId: TenantId, subject: ApprovalSubject, purpose: Text, responsible: Text,
  requestedBy: PrincipalRef?, contributors: Set<PrincipalRef>, openedAt: Instant, presentation: Presentation,
  decisions: List<ApprovalDecision>, state: OPEN | APPROVED | REJECTED | WITHDRAWN | EXPIRED | SUPERSEDED | INVALID,
  closedAt: Instant?, closedWith: ErrorCode?, version: Long
}
ApprovalSubject = PERMISSION { permissionId: UUID, version: Long } | RECERTIFICATION { permissionId: UUID }
                | RULE { objectId: Text, version: Long } | SOURCE { sourceId: Text, version: Long }
                | LIMITS { environment: Text?, version: Long } | POLICY { version: Long }
                | MEASURE_LIFT { measureId: UUID } | RESTORED_SCOPE { entryId: UUID } | OPENING { resource: Text }
Presentation {
  presentationId: UUID, presentedAt: Instant, baseVersion: Long?, policyVersion: Long?,
  approvers: List<ApproverGroup>, content: Text
}
ApprovalDecision {
  decidedBy: PrincipalRef, authority: Text, presentationId: UUID, decision: APPROVE | REJECT, reason: Text?,
  decidedAt: Instant, withdrawnAt: Instant?
}
```

- `requestedBy` fehlt nur bei einer `RECERTIFICATION`, die NET selbst eröffnet hat. Wer dort nicht bestätigen darf, sagt
  LH-FA-04.d, Schritt 3.
- `RULE` ist eine Regel, Priorität oder Zielabbildung (LH-FA-03.a), `MEASURE_LIFT` die Aufhebung einer Schutzmaßnahme
  (LH-FA-04.a), `RESTORED_SCOPE` ein beibehaltener Umfang nach einem Restore (LH-FA-11.a), außer bei der Politik selbst,
  die immer `POLICY` ist, und `OPENING` eine Öffnung nach LH-FA-05.a, „Entfernen, das Zugriff öffnet“ oder „Verwaiste
  Ressource“.
- `responsible` nennt die verantwortliche Stelle mit einer Kennung der Anwendung. Sie erhält Benachrichtigungen; Rechte
  folgen daraus nicht.
- `content` ist die vollständige Vorlage in fester Schreibweise. `baseVersion` ist die geltende Version, mit der sie
  verglichen hat; bei etwas Neuem fehlt sie.
- `reason` ist bei `REJECT` Pflicht. `closedAt` ist der Zeitpunkt der Transaktion, die den Antrag schließt, bei
  `APPROVED` also der des Wirksamwerdens, auch ohne genehmigende Person. `closedWith` steht nur bei `INVALID`.
- `SUPERSEDED` ist ein Antrag, dessen Freigabe geendet hat. Ein geschlossener Antrag öffnet nicht wieder; eine
  Entscheidung darüber scheitert mit `APPROVAL_REQUEST_CLOSED`.
- Vorlage und Entscheidungen bleiben nach dem Schließen erhalten. Der Zugriff darauf und ihre Aufbewahrung richten sich
  nach LH-QA-09.

### SPEC-065 — Freigabe

```text
Grant {
  permissionId: UUID, tenantId: TenantId, approvedVersion: Long, requestId: UUID, approvedBy: List<ApproverGroup>,
  purpose: Text, responsible: Text, recertifyBy: Instant, endedAt: Instant?, endReason: EndReason?, endedBy: PrincipalRef?,
  derivationPending: Boolean, version: Long
}
EndReason = REVOKED | EMERGENCY | EXPIRED | RECERTIFICATION_REJECTED | RECERTIFICATION_MISSED
          | NARROWING_EVIDENCED
```

- Eine Freigabe ist die genehmigte Kommunikationsberechtigung (`SPEC-051`). Je Berechtigung gibt es höchstens eine;
  `approvedVersion` nennt die Version, die gilt. `requestId` ist der Antrag, der sie genehmigt hat; eine Verengung
  ändert `approvedVersion`, nicht `requestId`.
- `approvedBy` nennt je `authority`, wie viele Personen zuletzt genehmigt oder rezertifiziert haben. Eine bestätigte
  Rezertifizierung ersetzt es.
- `recertifyBy` ist bei einer neuen Freigabe der spätere Zeitpunkt aus Wirksamwerden und `validFrom`, zuzüglich
  `recertifyEvery` der Politik. Wann es sich danach ändert, sagen LH-FA-04.c, „Änderung“ und LH-FA-04.d, Schritt 4. Es
  steht auch, wenn `validUntil` früher liegt.
- `NARROWING_EVIDENCED` ist ein Ende, das NET nach einem Restore aus dem Verengungsprotokoll übernimmt (LH-FA-11.a,
  Schritt 4).
- `endedBy` fehlt, wenn NET die Freigabe selbst beendet. `EXPIRED` und `RECERTIFICATION_MISSED` sind ein Ablauf; die
  übrigen Gründe sind ein vorzeitiges Ende im Sinne von LH-FA-11.a.
- `responsible` ändert eine berechtigte Person, ohne dass das eine Erweiterung ist.

### SPEC-079 — Befund einer Abweichung

```text
Deviation {
  deviationId: UUID, tenantId: TenantId, bindingId: Text, resourceId: UUID, desiredVersion: Long,
  shown: DeviationContent, mayExpose: Boolean, firstSeenAt: Instant, lastSeenAt: Instant,
  decision: DeviationDecision?, lastAnswer: RESTORE | RESTRICT | REPORT_ONLY, closedAt: Instant?, version: Long
}
DeviationContent {
  fields: List<DeviationField>, missingMembers: Set<Text>, additionalMembers: Set<Text>,
  presenceDiffers: Boolean, activeDiffers: Boolean, undeclaredContent: Boolean
}
DeviationField { field: Text, direction: LESS | MORE | BOTH | UNKNOWN }
DeviationDecision {
  answer: RESTORE | RESTRICT | REPORT_ONLY, basis: DeviationContent, decidedBy: PrincipalRef, decidedAt: Instant,
  reason: Text, answeredIn: Text?, usedAt: Instant?
}
```

- `DeviationContent` übernimmt die Angaben aus `Drift` der BLF (`open-iam:SPEC-679` Nr. 1) unverändert in eigene Typen.
- Je Ressource ist höchstens ein Befund offen. Legt die BLF sie erneut vor, ersetzt NET `shown`, `desiredVersion` und
  `lastSeenAt`; `firstSeenAt` bleibt. `mayExpose` wechselt nur von `false` auf `true` (LH-FA-09.b, Schritt 2).
- `version` steigt, wenn sich `shown`, `desiredVersion`, `mayExpose`, `decision` oder `closedAt` ändert. Eine
  unveränderte erneute Vorlage erhöht sie nicht.
- Eine Entscheidung nennt die `version`, die der Person gezeigt wurde. `basis` hält deren `shown` fest und ändert sich
  danach nicht. `answeredIn` ist die `commandId` des Laufs (`SPEC-087`), in dem NET zuerst mit ihr geantwortet hat; je
  Bindung läuft höchstens einer (LH-FA-09.a). `Drift` nennt den Lauf nicht; NET ordnet eine Vorlage dem Lauf zu, der für
  die Bindung gerade offen ist. Ist keiner offen, ist die Entscheidung mit der Antwort verbraucht. `usedAt` steht nur
  bei `RESTORE` und `RESTRICT`, sobald sie verbraucht ist. Wie lange eine Entscheidung gilt, sagt LH-FA-09.b. Eine
  verfallene entfernt NET.
- Mit `closedAt` leert NET `missingMembers` und `additionalMembers`, auch in `basis`.
- Jede Entscheidung und Schließung auditiert NET in ihrer Transaktion (LH-FA-10). Vorlage und Antwort auditiert die BLF
  (`open-iam:SPEC-679` Nr. 2).

### SPEC-114 — Vorlage einer Abweichung

```text
DeviationReport {
  reportId: UUID, tenantId: TenantId, deviationId: UUID, desiredVersion: Long, deviationVersion: Long,
  answer: RESTORE | RESTRICT | REPORT_ONLY, reportedAt: Instant
}
```

- NET legt je Vorlage einen neuen Datensatz an, in derselben Transaktion wie die Änderung am Befund (LH-FA-09.b,
  Schritt 2), und ändert ihn danach nicht.
- `deviationVersion` ist die `version` des Befunds nach dieser Vorlage. Was vorgelegt wurde, steht allein im Befund.
- Der Datensatz ist nur eine Aufzeichnung. NET leitet aus ihm keine Antwort ab und erkennt daran keine Wiederholung:
  `Drift` nennt keinen Lauf und kein Merkmal dafür. Jede Vorlage beantwortet es neu nach LH-FA-09.b, Schritt 3. Hat die
  BLF den Ausgang der Transaktion nicht erfahren und legt erneut vor, entsteht ein weiterer Datensatz.
- `answer` ist die Antwort von NET, nicht ihre Wirkung; diese zeigt erst der Auftrag.
- Die Aufbewahrung ist die des Befunds (LH-FA-09.b, „Schutz der Angaben“).

### SPEC-080 — Nicht geführtes Objekt und seine Beurteilung

```text
UnmanagedObject {
  objectId: UUID, tenantId: TenantId, bindingId: Text, resource: ResourceRef, ownership: OWN | NOT_OWN | UNDETERMINED,
  firstSeenAt: Instant, lastSeenAt: Instant, assessment: ForeignAssessment?, version: Long
}
ForeignAssessment {
  verdict: HARMLESS | AFFECTS, ownership: NOT_OWN | UNDETERMINED, reason: Text, assessedBy: PrincipalRef,
  assessedAt: Instant,
  bindingVersion: Long, environment: Map<Text, Text>
}
```

- `objectId` vergibt NET. Sie bleibt, solange der Datensatz besteht.
- NET legt den Datensatz an, sobald ein ausgewerteter Lauf das Objekt zeigt, und entfernt ihn, wenn ein ausgewerteter
  Lauf in `COMPLETE` es nicht mehr zeigt oder die BLF es inzwischen führt. Liest die Bindung Klasse oder Teil des
  Objekts nicht mehr, gilt dasselbe. Trägt er `AFFECTS`, bleibt er in jedem Fall, bis eine Person ihn mit der
  Beurteilung `GONE` entfernt (LH-FA-09.c).
- Eine Beurteilung gibt es nur bei `NOT_OWN` und `UNDETERMINED`. Sie hält die Herkunft fest, unter der sie entstand. Für
  `OWN` gilt LH-FA-05.a, „Verwaiste Ressource“.
- Eine neue Beurteilung ersetzt die bisherige; das Audit hält beide mit Person und Begründung, auch `GONE`.
- `externalKey` in `resource` gehört zu den Netzwerkmetadaten nach LH-QA-09 und steht nicht im Audit.

### SPEC-087 — Bestandslauf

```text
InventoryRecord {
  tenantId: TenantId, bindingId: Text, commandId: Text, runId: UUID?, bindingVersion: Long, connectorVersion: Text,
  startedAt: Instant?, state: REQUESTED | REJECTED | RUNNING | COMPLETE | INCOMPLETE, evaluatedAt: Instant?,
  drifts: Int?, withheld: Int?, code: ErrorCode?
}
```

- NET legt den Datensatz mit `commandId`, Fassung und `connectorVersion` an, bevor es `run` aufruft, und wiederholt nach
  einem Abbruch denselben Aufruf.
- `startedAt`, `drifts` und `code` übernimmt es aus `InventoryRun`, `withheld` aus einer Liste in `AVAILABLE`.
- `evaluatedAt` steht, wenn die ganze Liste gelesen und in einer Transaktion nach `SPEC-080` übernommen ist. Ein Lauf,
  dessen Liste vorher entfiel (`EXPIRED`), bleibt ohne Auswertung und belegt nichts.
- Weist die BLF schon `run` ab, wird der Datensatz `REJECTED` mit dem Code der Abweisung. Er gilt nicht als laufend; der
  nächste Anlass beginnt einen neuen.
- NET behält je Bindung mindestens den letzten Lauf, den letzten ausgewerteten in `COMPLETE` und jeden danach
  ausgewerteten.

### SPEC-089 — Ressource ohne belegten Stand

```text
UnconfirmedResource {
  tenantId: TenantId, bindingId: Text, resourceId: UUID, state: UNEXPLAINED | INDETERMINATE, since: Instant,
  runId: UUID, code: ErrorCode?
}
```

- `UNEXPLAINED` ist „ungeklärt“, `INDETERMINATE` „nicht beurteilbar“ nach LH-FA-09.b. Je Ressource besteht höchstens ein
  Datensatz.
- `since` bleibt über weitere Läufe und Neustarts bestehen und beginnt nur beim Wechsel zu `UNEXPLAINED` neu. `runId`
  ist der Lauf der letzten Einstufung.
- NET entfernt den Datensatz mit dem Ende des Zustands und ordnet ihn bei einer Ablösung wie einen offenen Befund der
  neuen Bindung zu (LH-FA-13.b).

### SPEC-091 — Offene Exposition

```text
Exposure {
  exposureId: UUID, tenantId: TenantId, bindingId: Text, subject: ExposureSubject, causes: List<ExposureCause>,
  grants: Set<UUID>, since: Instant, clearance: TargetClearance?, risk: RiskDecision?,
  closedAt: Instant?, closedBy: ClosedBy?, version: Long
}
ClosedBy = READING | ASSESSMENT | CLEARANCE
ExposureSubject = RESOURCE { resourceId: UUID } | OBJECT { objectId: UUID, resource: ResourceRef }
ExposureCause {
  kind: CauseKind, since: Instant, raisedAt: Instant, desiredVersion: Long?, code: ErrorCode?, reasonCode: Text?
}
CauseKind = REMOVAL_OPEN | DERIVATION_PENDING | ISOLATION_MISSING | IDENTITY_LOST | ORPHANED | DEVIATION
          | UNEXPLAINED | FOREIGN_OBJECT | NOT_MANAGED
TargetClearance {
  result: ABSENT | NOTHING_UNAPPROVED, checkedAt: Instant, lateEffectsExcluded: Boolean,
  persistedChecked: Boolean,
  statedBy: PrincipalRef, statedAt: Instant, confirmedBy: PrincipalRef?, confirmedAt: Instant?
}
RiskDecision {
  reason: Text, until: Instant, proposedBy: PrincipalRef, proposedAt: Instant,
  confirmedBy: PrincipalRef?, confirmedAt: Instant?
}
```

- Je Bindung und `subject` ist höchstens eine Exposition offen. `OBJECT` steht nur, wenn die BLF keine `resourceId`
  nennt, also bei einem nicht geführten Objekt (`SPEC-080`).
- Die Ursachen sind:

  | `kind` | Fall |
  | --- | --- |
  | `REMOVAL_OPEN` | Entzug, Verengung oder Löschvorgabe ist nicht verifiziert (LH-FA-05.a), auch nach einem Ablauf |
  | `DERIVATION_PENDING` | Ableitung steht aus (LH-FA-01.b, LH-FA-04.c) |
  | `ISOLATION_MISSING` | Fehlende Regel, deren Fehlen Zugriff öffnet (LH-FA-05.a) |
  | `IDENTITY_LOST` | Verlorene Kennung (LH-FA-05.a) |
  | `ORPHANED` | Verwaiste Ressource, auch ein Objekt mit `OWN` (LH-FA-05.a) |
  | `DEVIATION` | Öffnender Befund (LH-FA-09.b) |
  | `UNEXPLAINED` | Ungeklärte Ressource (LH-FA-09.b) |
  | `FOREIGN_OBJECT` | Fremdes Objekt mit `AFFECTS` (LH-FA-09.c) |
  | `NOT_MANAGED` | Die BLF kann das Ende nicht mehr belegen |

- `NOT_MANAGED` tritt an die Stelle der bestehenden Ursachen, wenn die BLF ihr Ende nicht belegen kann:
  - Eine Entscheidung hat den Entzug aufgegeben (`DISCARD` nach LH-FA-05.a, Stilllegung mit Rest).
  - Die BLF führt die Ressource nicht mehr, ohne dass ihr Löschen verifiziert ist.
  - Für ein nicht geführtes Objekt mit `OWN` ist kein Lauf in `COMPLETE` zu erwarten, der sein Fehlen zeigt: Die Bindung
    ist `RETIRED`, liest Klasse oder Teil nicht mehr, oder seit `raisedAt` der Ursache endeten `NET_INVENTORY_MAX_AGE`
    lang alle Läufe ohne `COMPLETE`. Warum, muss NET dafür nicht wissen; die BLF nennt für einen fehlenden Nachweis und
    eine nicht lesbare Seite denselben Code. Allein in diesem letzten Fall gilt nach einem ausgewerteten Lauf in
    `COMPLETE` wieder `ORPHANED`, oder die Exposition endet, wenn er das Objekt nicht mehr zeigt, obwohl die Bindung
    seine Klasse und seinen Teil liest.

  Lebt an der Ressource wieder ein Bedarf ohne `protective`, endet es auch, sobald `inSync` wahr ist. Ursachen, die nach
  ihm entstehen, stehen neben ihm. Bei einem Objekt mit `AFFECTS` bleibt `FOREIGN_OBJECT`; dort gilt `GONE`.
- `since` ist der früheste Beginn einer Ursache und bleibt, wenn sie wechselt.
- `raisedAt` ist der Zeitpunkt der Uhr von NET, zu dem es die Ursache zuerst festgestellt hat oder zuletzt feststellte,
  dass der mögliche Zugriff ein anderer sein kann. Das ist jeder neue Umstand, nicht nur ein neuer Zustand der
  Ressource: eine neue Sollversion, neue Unterschiede im Befund, eine weitere betroffene Freigabe, jede weitere
  Verengung oder jedes Ende einer Freigabe oder Zuordnung, auch solange die Ableitung aussteht, und jede neue
  Beurteilung `AFFECTS`. Eine Prüfung ohne neuen Umstand ändert ihn nicht.
- `clearance` und `risk` gelten erst mit `confirmedBy`; beide Personen sind verschieden, sonst `FOUR_EYES_VIOLATION`
  (LH-FA-13.a, „Zwei Personen“). `checkedAt` liegt nach `raisedAt` jeder Ursache.
- `persistedChecked` sagt, dass die Prüfung auch den gespeicherten Stand des Ziels umfasst oder das Ziel keinen führt,
  der abweichen kann. Ohne `true` nimmt NET den Nachweis nicht an.
- `until` liegt höchstens `NET_RISK_DECISION_MAX_AGE` nach `confirmedAt` der Risikoentscheidung.
- Eine verfallene oder zurückgenommene Risikoentscheidung entfernt NET. Der Auditnachweis der Entscheidung nennt in
  `facts` ihr Ende und die gezeigten Ursachen, in `versions` die Freigaben.

### SPEC-092 — Meldung und Eskalationsweg

```text
Escalation {
  messageId: UUID, tenantId: TenantId, kind: Text, subjectId: Text, bindingId: Text?, code: ErrorCode?,
  since: Instant, occurrences: Int, grants: Int, responsible: Set<Text>, requiredDecision: Text?,
  limit: Long?, measured: Long?,
  state: OPEN | RISK_ACCEPTED | ENDED, endedAt: Instant?, endedBy: Text?, changedAt: Instant, deliveryId: UUID,
  deliveredId: UUID?, deliveredAt: Instant?, attempts: Int, lastError: Text?, nextAttemptAt: Instant?
}
EscalationChannel { deliver(recipient: Text, message: EscalationMessage): DeliveryResult }
DeliveryResult = ACCEPTED | FAILED { code: Text }
```

- `EscalationMessage` trägt die Felder von `Escalation` ohne die der Zustellung, also bis einschließlich `deliveryId`.
- Je `kind` und `subjectId` ist höchstens eine Meldung nicht beendet. `kind` benennt den Fall in Großbuchstaben,
  `subjectId` ist eine Kennung von NET oder der BLF, nie ein Name aus dem Ziel.
- Mit jeder Änderung und jeder Erinnerung vergibt NET eine neue zufällige `deliveryId` und setzt `changedAt`. So
  wiederholt auch ein Restore keine für einen anderen Inhalt. Zugestellt ist die Meldung, wenn `deliveredId` gleich
  `deliveryId` ist. Eine ältere, nicht zugestellte Fassung holt NET nicht nach.
- `limit` und `measured` stehen nur bei einer Überschreitung nach `SPEC-135`, als Zahl oder in Sekunden; bei mehreren
  Vermerken ist `measured` der größte Wert. Ändert sich allein `measured`, stellt NET die Meldung nicht erneut zu.
- `attempts` zählt die Versuche mit der geltenden `deliveryId`. `lastError` ist der Code des Weges, nie sein Text.
- `recipient` ist die Betriebsstelle nach LH-FA-10.b, Schritt 2. Die Anwendung setzt `EscalationChannel` um.

### SPEC-093 — Auditnachweis

```text
AuditEvidence {
  evidenceId: UUID, tenantId: TenantId, recordType: Text, transition: Text, outcome: EXECUTED | REJECTED,
  code: ErrorCode?, subjectId: Text, actor: PrincipalRef, at: Instant, correlationId: Text, causedBy: List<UUID>,
  versions: List<VersionRef>, bindingId: Text?, bindingVersion: Long?, demands: List<DemandRef>,
  resources: List<ResourceVersion>, orders: List<UUID>, result: ResultKind?, reason: Text?, facts: Map<Text, Text>,
  nonce: UUID
}
VersionRef { kind: Text, objectId: Text, version: Long }
DemandRef { demandId: UUID, resourceId: UUID? }
ResourceVersion { resourceId: UUID, desiredVersion: Long? }
ResultKind = VERIFIED | QUARANTINED | DISCARDED | UNKNOWN
```

- `evidenceId` ist eine UUID der Version 8 (RFC 9562) aus den ersten 122 Bits des SHA-256 über alle übrigen Felder in
  der kanonischen Form nach RFC 8785. Leere Felder fehlen darin. `nonce` ist zufällig und macht gleiche Vorgänge
  unterscheidbar.
- Das Ereignis der BLF (`ModuleAuditEvent`, `open-iam:SPEC-446` Nr. 7) übernimmt `actor`, `correlationId`, `recordType`,
  `transition`, `outcome` und `code`; seine `recordId` ist `evidenceId`.
- Ein Nachweis wird nie geändert. Was danach folgt, steht in einem neuen, der ihn in `causedBy` nennt.
- `versions` nennt jede Version einer Freigabe, Regel, Priorität, Zielabbildung oder Politik, auf der der Vorgang
  beruht.
- `facts` nennt weitere Angaben, die ein Abschnitt für den Vorgang verlangt, allein als Codes, Zahlen, Zeitpunkte und
  Kennungen: beim Entfernen abgelaufener Nachweise Zeitraum und Zahl, bei `EVIDENCE_INVALID` die Kennung des
  Ereignisses.

### SPEC-105 — Vermerk zu einem einmaligen Ereignis

```text
PendingNotice { evidenceId: UUID, tenantId: TenantId, kind: Text, subjectId: Text, bindingId: Text?, code: ErrorCode?,
                limit: Long?, measured: Long? }
```

- Er entsteht mit dem Auditnachweis, wenn ein Abschnitt zu dem Vorgang eine Eskalation oder Meldung verlangt und kein
  eigener Datensatz den Anlass führt.
- Die Prüfung nach LH-FA-10.b entfernt ihn in der Transaktion, in der sie die Meldung anlegt oder fortschreibt. So geht
  keiner verloren, und zwei Instanzen zählen keinen doppelt.

### SPEC-107 — Erfasster Bedarf

```text
RecordedDemand {
  demandId: UUID, tenantId: TenantId, bindingId: Text, resourceId: UUID?, source: SourceObject,
  resource: ResourceRef, desired: DesiredState, priority: Int?,
  kind: GRANTING | WITHOUT_ACCESS | ABSENT | PROTECTIVE, versions: List<VersionRef>, measures: List<MeasurePart>,
  retention: Retention?, lockSeenAt: Instant?, effectPossible: Boolean, recordedAt: Instant, changedAt: Instant,
  endedAt: Instant?, terminationPromised: Boolean?
}
Retention { since: Instant, replacedBy: List<UUID>, replacementMissing: Boolean }
MeasurePart { measureId: UUID, desired: DesiredState }
```

- NET legt ihn in der Transaktion an, in der es den Bedarf der BLF übergibt. `source`, `resource`, `desired` und
  `priority` sind der Inhalt dieser Übergabe in eigenen Typen. Beim Aufbau (LH-FA-05.a, „Vollständigkeitsbeleg“)
  übergibt NET ihn unverändert, auch wenn eine neue Ableitung heute etwas anderes ergäbe.
- `kind` ist `WITHOUT_ACCESS` bei einem Bedarf ohne erlaubende Inhalte, `ABSENT` bei dem zu einem verwaisten Objekt ohne
  `resourceId` (LH-FA-05.a), `PROTECTIVE` bei einer Schutzmaßnahme.
- `versions` nennt die Freigaben und Regeln, aus denen er folgt (`SPEC-093`), und ist bei `ABSENT` leer. `measures`
  nennt jede Anordnung, die der Bedarf umsetzt, mit dem, was sie für sich verlangt, bei `PROTECTIVE` und auch bei
  `WITHOUT_ACCESS`, wenn er statt einer Schutzmaßnahme steht (LH-FA-04.a). Hebt eine Person eine Anordnung auf, bildet
  NET den Bedarf aus den übrigen neu; er entfällt erst mit der letzten, bei `WITHOUT_ACCESS` nur nach LH-FA-05.a,
  „Entfernen, das Zugriff öffnet“.
- Übergibt NET denselben Bedarf mit neuem Inhalt, ersetzt es diesen, `kind`, `versions`, `measures` und `changedAt` in
  derselben Transaktion. Die früheren Versionen nennt der Auditnachweis.
- `retention` steht nur bei einem Bedarf, den NET behält, bis sein Ersatz verifiziert ist (LH-FA-06.b, Schritt 2).
  `replacedBy` nennt die aufgezeichneten Bedarfe, die ihn ersetzen; `replacementMissing` ist `true`, solange einer davon
  abgewiesen oder noch nicht aufgezeichnet ist. Jede Ableitung bestimmt beide neu, `since` bleibt. `versions` nennt dann
  die Freigaben, die seinen Inhalt weiter decken.
- `effectPossible` sagt, dass ein noch nicht verifizierter erlaubender Bedarf schon ganz oder zum Teil wirken kann. NET
  setzt es, wenn eine Lesung an seiner Ressource einen erweiternden Auftrag zeigt, dessen `results` eine Operation mit
  `APPLIED` oder `UNKNOWN` nennt oder der `outcomeUnknown` oder `NOT_PERSISTED` trägt, gleich in welchem Zustand, und
  wenn es einen erlaubenden Bedarf an dieser Ressource ersetzt, ändert oder verwirft. Das unterbleibt nur, wenn der
  bisherige weder verifiziert war noch das Feld trug und eine Lesung unmittelbar vor der Transaktion seinen erweiternden
  Auftrag in `PENDING` oder `HELD` mit `attempts` 0 und ohne `results` zeigt. Einen Aufruf, der erst danach beginnt,
  erfasst das Feld nicht. Löst eine andere Änderung an der Ressource eine neue Sollversion aus, setzt es das Feld auch
  an jedem dort schon verifizierten erlaubenden Bedarf. Es bleibt bei `RESUME`, `DISCARD` und einer neuen Sollversion
  bestehen und entfällt erst, wenn eine spätere Lesung die Ressource mit `inSync` zeigt.
- `lockSeenAt` ist der Beginn der ersten Lesung, die an seiner Ressource eine Schreibsperre gezeigt hat, und entfällt
  mit der ersten, die keine mehr zeigt. Alle Bedarfe einer Ressource tragen denselben Wert; ein neuer übernimmt ihn,
  auch von einem Bedarf, der in derselben Transaktion entfällt. Hat die Ressource keinen Bedarf mehr, eskaliert der
  offene Entzug (`SPEC-046`).
- `resourceId` trägt NET nach dem Commit aus `RecordResult` oder `ResourceView` ein (LH-FA-10.d).
- Bei einer Ablösung wechselt nur `bindingId`. `resource` und `desired` behalten den Bezug der letzten Übergabe, und NET
  übergibt sie so; die BLF übersetzt sie auf die Nachfolgerin (`open-iam:SPEC-675` Nr. 7 d)). Die nächste neue Ableitung
  schreibt sie in der Form der neuen Bindung.
- `endedAt` steht mit dem Entfall. Zugleich leert NET `desired`, auch in `measures`.
- `terminationPromised` gilt dem letzten Entzug aus diesem Bedarf, einer Verengung oder dem Entfall, und sagt, ob damit
  auch bestehende Verbindungen enden (LH-FA-07.a). NET setzt es, sobald der Entzug nach LH-FA-05.a verifiziert ist,
  zusammen mit dem Nachweis „Entzug beendet“ (LH-FA-10.d). Dass ein Auftrag `VERIFIED` ist, genügt dafür allein beim
  Löschen. Beginnt ein neuer Entzug oder ist der bisherige wieder offen, leert NET es. Endet die Exposition durch einen
  Nachweis des Betreibers, ist es `false`.
- `resource` und `desired` sind Netzwerkmetadaten; sie zu zeigen, verlangt `NET_METADATA_READ` (LH-FA-10.c).

### SPEC-117 — Umsetzungsstand

```text
ImplementationStatus {
  permissionId: UUID, approvedVersion: Long, implementation: Implementation, code: ErrorCode?,
  removal: NONE | OPEN | FAILED, exposures: List<UUID>, parts: List<PartStatus>, unmanagedSides: List<UUID>,
  connections: List<ConnectionStatement>, readAt: Instant?
}
ConnectionStatement { bindingId: Text, lastRemoval: NONE | OPEN | PROMISED | NOT_PROMISED, onRemoval: Boolean }
Implementation = ENDED | NOT_YET_VALID | UNKNOWN | VERIFIED | PARTIAL | PENDING | NOT_IMPLEMENTED
PartStatus {
  objectIds: List<UUID>, direction: INGRESS | EGRESS, addressFamily: IPV4 | IPV6, bindingId: Text?, part: Text?,
  state: UNKNOWN | VERIFIED | BLOCKED | PENDING | REJECTED, partlyEffective: YES | POSSIBLE | NO,
  code: ErrorCode?, reasonCode: Text?, missing: List<MissingPiece>, demandIds: List<UUID>, resourceIds: List<UUID>,
  shared: Boolean, waitsFor: List<WaitCause>, isolation: BROKEN | UNPROVEN | ASSESSED | PROVEN
}
WaitCause { resourceId: UUID, since: Instant, ownChange: Boolean }
MissingPiece { objectId: UUID, reason: REJECTED | DERIVATION_PENDING | WAITING | MEASURE, code: ErrorCode? }
```

- NET bildet ihn nach LH-FA-05.b bei jeder Anzeige und speichert ihn nicht.
- `readAt` ist der älteste Zeitpunkt, zu dem eine der gezeigten Ressourcen gelesen wurde.
- `code` am Gesamtstatus steht nur, wenn `parts` leer ist, und nennt dann den Code der Auflösung. Er fehlt, wenn NET
  keine der beiden Seiten verwaltet.
- `objectIds` nennt die durchsetzenden Netzwerkobjekte des Teils, bei einer Zone ihre Mitglieder an diesem Ort.
- `missing` nennt, was von dem Teil nicht aufgezeichnet ist: `REJECTED` mit dem Code der Auflösung oder Abweisung,
  `DERIVATION_PENDING` bei ausstehender Ableitung, `WAITING` bei einer wartenden Stufe und `MEASURE`, wenn eine
  Schutzmaßnahme den Bedarf ersetzt oder aufhält. `objectId` ist das Objekt, um das es geht, auch das der Gegenseite.
- `exposures` nennt die offenen Expositionen der Freigabe (`SPEC-091`).
- `isolation` ist die Isolationsaussage (LH-FA-09.c) für Richtung und Adressfamilie des Teils. Ist ihr Gegenstand der
  Verwaltungsbereich, gilt dessen Zustand. Sind es Regeln, zählen alle, die eines der `objectIds` in dieser Richtung und
  Familie isolieren; es gilt der Zustand, der in LH-FA-09.c zuerst steht. Fehlt einem Objekt eine solche Regel oder dem
  Teil die Bindung, ist es `UNPROVEN`, außer ein anderer Zustand ist `BROKEN`.
- `connections` nennt jede Bindung, in der die Freigabe einen Bedarf hat oder hatte. `lastRemoval` fasst deren Bedarfe
  zusammen: `OPEN`, wenn ein Entzug weder verifiziert noch durch einen Nachweis des Betreibers beendet ist, sonst
  `NOT_PROMISED`, wenn `terminationPromised` an einem `false` ist, sonst `PROMISED`, wenn es an einem `true` ist, sonst
  `NONE`. `onRemoval` sagt, ob ein Entzug jetzt das Ende bestehender Verbindungen zusagte.
- `bindingId` und `part` fehlen, wenn kein Durchsetzungsort feststeht. `unmanagedSides` nennt Objekte mit
  `enforcement = EXTERNAL`.
- `shared` ist `true`, wenn an einer der Ressourcen Bedarfe anderer Freigaben leben. `waitsFor` nennt die Ressourcen,
  auf deren Änderung der Teil wartet (LH-FA-06.b); `since` ist der Zeitpunkt, zu dem NET diese Änderung aufgezeichnet
  hat. Gehört die Änderung nicht zu dieser Freigabe, ist `ownChange` `false`, und NET nennt keine Angaben zu der
  anderen.
- Er enthält keine Adressen und keinen `externalKey`. Fremde Freigaben nennt er nicht.

### SPEC-109 — Anordnung einer Schutzmaßnahme

```text
ProtectiveMeasure {
  measureId: UUID, tenantId: TenantId, bindingId: Text, resource: ResourceRef, desired: DesiredState,
  blocked: List<BlockedTraffic>, leftOpen: List<LeftOpen>, orderedBy: PrincipalRef, orderedAt: Instant,
  reason: Text?, liftedBy: PrincipalRef?,
  liftedAt: Instant?, version: Long
}
BlockedTraffic { objects: List<BlockedSide>, direction: INGRESS | EGRESS, peers: List<BlockedSide>, traffic: Traffic }
LeftOpen { resource: ResourceRef, traffic: BlockedTraffic }
BlockedSide { objectId: UUID?, endpointIds: List<UUID>, values: List<Text> }
```

- `blocked` nennt die Kommunikation, die der gesperrte Inhalt bei der Anordnung erlaubte: `objects` die Seite, für die
  die Regel gilt, `peers` die Gegenseite, `traffic` Protokoll, Ports und ICMP-Angabe (`SPEC-051`). Eine Seite nennt das
  Objekt, seine Endpunkte nach LH-FA-02.b, Schritt 2 und die Adressbereiche oder Selektoren.
- **Überschneidung:** Zwei Angaben überschneiden sich, wenn Richtung, beide Seiten und `traffic` es tun. Zwei Seiten tun
  es, wenn sie dasselbe Objekt nennen, einen gemeinsamen Endpunkt haben oder ihre Werte sich überschneiden. Werte
  vergleicht NET nur innerhalb derselben Bindung oder, bei Adressen, im selben `addressSpace`; Objekte und Endpunkte in
  jeder Bindung des Mandanten. Ein Wechsel des Durchsetzungsorts hebt die Sperre damit nicht auf. NET löst das Objekt
  bei jedem Vergleich neu auf und nimmt die bei der Anordnung festgehaltenen Endpunkte dazu. Ein Wechsel der Adresse
  hebt die Sperre deshalb nicht auf. Kann NET eine Überschneidung nicht ausschließen, etwa bei Selektoren, gilt sie.
- Bei einer Ressource, die es noch nicht gibt, kann die anordnende Person die gesperrte Kommunikation selbst angeben.
  Sonst ist `blocked` leer, bis eine Freigabe die Ressource verlangt; dann trägt NET deren Inhalt ein. NET sagt der
  Person, dass bis dahin nur diese eine Regel gesperrt ist.

- NET legt sie mit der Anordnung an (LH-FA-04.a, Schritt 1), auch für eine Ressource, die es noch nicht gibt.
  `measureId` ist ihre zufällige Kennung, `reason` die Begründung, wenn die Person eine angibt.
- Sie gilt bis `liftedAt`. Der Bedarf, der sie umsetzt, nennt sie in `measures` (`SPEC-107`); fehlt er, holt NET ihn
  nach (`SPEC-047`, „Nachholen“), außer solange die Anordnung nach LH-FA-04.a, „Noch nicht vorhandene Ressource“ noch
  nicht wirksam ist.
- Bei jeder Ablösung schreibt NET `resource`, `desired` und die Ressourcen in `leftOpen` jeder geltenden Anordnung nach
  `replaces` selbst in die Form der neuen Bindung um (`open-iam:SPEC-675` Nr. 7), weil es an ihnen erkennt, ob eine
  spätere Freigabe dieselbe Ressource verlangt. Kann es eine nicht eindeutig umschreiben, zeigt es sie vor der Freigabe
  der neuen Bindung und gibt diese erst frei, wenn eine Person die neue Form bestätigt hat oder die Anordnung nach
  LH-FA-04.a aufgehoben ist. Mit der Übernahme der Freigabe trägt NET die bestätigte Form in dieselbe Anordnung ein;
  `measureId` bleibt, und eine zweite entsteht nicht. Weist die BLF die Freigabe ab, weil die neue Klasse den Entzug
  nicht ausdrücken kann (LH-FA-13.b), bleibt nur die Aufhebung.
- `leftOpen` nennt den Inhalt anderer Regeln, den die anordnende Person bestehen ließ (LH-FA-04.a, Schritt 6). NET
  streicht einen Eintrag, sobald kein Bedarf ihn an dieser Ressource mehr verlangt.
- `resource`, `desired`, `blocked` und `leftOpen` sind Netzwerkmetadaten wie in `SPEC-107`. Für aufgehobene Anordnungen
  gilt die Aufbewahrung nach LH-FA-10.d.

### SPEC-124 — Bausteine einer Installation

**Verlangt.** `requiredPorts` nennt jeden dieser Bausteine mit dem Namen aus der ersten Spalte:

| Baustein | Von | Wofür |
| --- | --- | --- |
| `ModuleWorkspace` | BLF-Kern, gebunden an die Schemaressource von NET und mit `restrictions` an die Fachdomäne `net` | Eigene Datensätze, Audit und Verengungsprotokoll (`SPEC-033`) |
| `DomainProvisioningPort` | `blf-provisioning` | Bindungen, Ressourcen, Zurückhalten, Löschvorgaben |
| `DesiredStateRecorder` | `blf-provisioning` | Bedarfe erfassen, eine Instanz je Vorgang (unten) |
| `DomainInventoryPort` | `blf-provisioning` | Bestandsläufe (LH-FA-09.a) |
| `ProvisioningOrderDecisionPort` | `blf-provisioning` | `RESUME` und `DISCARD` (LH-FA-10.c) |
| `ProvisioningRestorePort` | `blf-provisioning` | Freigabe der Restore-Sperre (LH-FA-11.a) |
| `EscalationChannel` | Anwendung | Eskalationsweg (`SPEC-092`) |
| `AuditQueryPort` | `blf-security` | Ereignisse der Audit-Kette lesen (LH-FA-10.d) |

**Verengungsprotokoll.** Fehlt `restrictions` am `ModuleWorkspace`, weist NET es beim Zusammensetzen als Programmfehler
ab. Die Anwendung bindet dafür am BLF-Kern den Port `DomainRestrictionArchive`; fehlt er, scheitert die Initialisierung
mit `PORT_NOT_CONFIGURED`, außer die Ablage ist abgeschaltet (`open-iam:SPEC-1013` Nr. 1). Der Betreiber legt in der
Ablage die Tabelle `blf_archive_domain_restriction` an, trennt die Ablage von der Datenhaltung und gibt
`INSTALLATION_ID` an.

**Erfassung je Vorgang.** Die BLF erkennt an der gebundenen Instanz, was ein Aufruf belegt (`open-iam:SPEC-676` Nr. 1).
NET verlangt deshalb drei und weist beim Zusammensetzen eine fehlende als Programmfehler ab, vor der Initialisierung:

| Instanz | Vorgang | Vertrag |
| --- | --- | --- |
| Aufbau | Alle Bedarfe eines Mandanten (LH-FA-05.a, „Vollständigkeitsbeleg“) | `open-iam:SPEC-676` Nr. 1 a) (1) |
| Nachermittlung | Alle Bedarfe einzelner Ressourcen, etwa bei `removalWithheld` | `open-iam:SPEC-676` Nr. 1 a) (2) |
| Reguläre Änderung | Jede Aufzeichnung nach LH-FA-05.a und LH-FA-06.b | `open-iam:SPEC-676` Nr. 1 b) |

Eine Instanz für unvollständige Ermittlungen (`open-iam:SPEC-676` Nr. 1 c)) verwendet NET nicht. Scheitert eine
Ableitung, vermerkt es `derivationPending` und übergibt nichts; der Vollständigkeitsbeleg bleibt so bestehen.
Ob die Anwendung zwei Instanzen vertauscht hat, kann NET nicht erkennen.

**Umgesetzt.** NET gibt der Anwendung diese Umsetzungen für die Fachdomäne `net` zusammen heraus; sie bindet sie an
`blf-provisioning`: `ProvisioningAuthority`, `ReleaseCheck`, `InitializationHoldCheck` (`open-iam:SPEC-674` Nr. 3) und
`DriftHandler` (`open-iam:SPEC-679` Nr. 1), dazu den `InitializationParticipant` an den BLF-Kern. Die ersten vier nennt
`requiredPorts` ebenfalls; `InitializationHoldCheck` ist mit `restrictions` für die BLF Pflicht (`open-iam:SPEC-1013`
Nr. 5).

- `RestoreHold`, `RestrictionLedger`, `AttemptValues` und einen eigenen `OrderStore` setzt NET nicht um. Es gelten die
  Regeln der BLF ohne diese Verträge.
- `ConnectorAdmission` setzt NET ebenfalls nicht um. Will der Betreiber einzelne Connectoren sperren, bindet die
  Anwendung für `net` eine eigene Umsetzung (`open-iam:SPEC-674` Nr. 3 g)). Ohne sie ist jeder Connector zugelassen, und
  die Gründe `CONNECTOR_NOT_ADMITTED` und `ADMISSION_UNAVAILABLE` (LH-FA-05.a) kommen nicht vor.
- Die Schemaressource von NET liegt unter `META-INF/open-iam/schema/open-net-core.yaml`. Ihre Tabellen heißen
  `ext_net_<name>` und sind mandantengebunden (`open-iam:SPEC-446` Nr. 2).
- `ObservabilityPort` (`open-iam:SPEC-455`) ist kein verlangter Baustein. Ohne ihn entfallen Metriken und Spans
  (Abschnitt 5).
- Quellen von Zuordnungen (`SPEC-050`) und Adapter sind keine verlangten Bausteine. Ohne sie startet NET, kann aber
  nichts zuordnen oder nichts schreiben.

### SPEC-112 — zurückgezogen

Die Absicherung für die Umgebungsabfrage liefert die BLF (`SPEC-002`).

### SPEC-135 — Betriebsgrenzen und Lastprofil

Führt LH-QA-08 aus. Die Werte legt der Auftraggeber vor der Abnahme fest; dieser Abschnitt sagt, was gemessen wird. Die
Werte für ein Release von Open NET stehen in `SPEC-157`.

```text
OperatingLimits {
  derivation: Duration?, expiryDetection: Duration?, removalStart: Duration?,
  backlogCount: Int?, backlogAge: Duration?, driftDetection: Duration?
}
MeasureStart {
  tenantId: TenantId, kind: DERIVATION | REMOVAL | ORDER, subjectId: Text, bindingId: Text?, resourceId: UUID?,
  since: Instant, interrupted: Boolean, quarantined: Boolean
}
```

| Grenze | Beginn | Ende | Gegenstand |
| --- | --- | --- | --- |
| `derivation` | Auslöser | Commit, mit dem die Ableitung berechnet und alles aufgezeichnet ist, was nicht auf ein Ziel wartet (LH-FA-06.b) | Mandant |
| `expiryDetection` | Früherer Zeitpunkt aus `validUntil` und `recertifyBy` | Commit, der `endedAt` setzt | Mandant |
| `removalStart` | Auslöser | Commit, der den Entzug aufzeichnet; folgt darauf eine Löschvorgabe, die auf kein Ziel wartet, deren Erteilung (LH-FA-05.a, Schritt 3) | Mandant |
| `backlogCount` | — | Zahl der offenen Aufträge zum Zeitpunkt der Prüfung | Bindung |
| `backlogAge` | `createdAt` des Auftrags | `closedAt` des Auftrags | Bindung |
| `driftDetection` | Beginn des letzten ausgewerteten Laufs in `COMPLETE` mit geltender Fassung und `connectorVersion` (LH-FA-09.a) | Zeitpunkt der Prüfung | Bindung |

**Auslöser** ist bei einem Aufruf oder einer Lieferung der Zeitpunkt, zu dem NET sie annimmt, bei einer genehmigten
Änderung der Aufruf der letzten Genehmigung. Bei einem Ablauf und bei einem erreichten `validFrom` ist es der Commit
oder die Prüfung, mit der NET das erkennt; wie spät es den Ablauf einer Freigabe erkennt, misst `expiryDetection`. Holt
NET einen abgewiesenen Bedarf nach (`SPEC-047`), ist es das Ereignis, das ihn zulässig macht.

**Warten auf ein Ziel** gehört zu keiner Grenze je Mandant. Darauf warten eine Löschvorgabe, die ein verifiziertes
Löschen oder einen Eigentumsnachweis voraussetzt (LH-FA-04.a, Schritt 3, LH-FA-06.b, Schritt 3), und eine Stufe, die
eine frühere abwartet (LH-FA-06.b, Schritte 3 und 5). Endet das Warten, ist die Lesung der Auslöser, die es zeigt. Die
Betriebssicht zeigt solche Vorgänge mit ihrem Grund.

**Anfang festhalten:** Schließt die Transaktion des Auslösers den Vorgang nicht ab, legt sie einen `MeasureStart` an:

- `DERIVATION` steht mit `derivationPending`; `subjectId` ist das Objekt mit diesem Vermerk. Er zählt auch für
  `removalStart`, wenn aus dem Auslöser ein Entzug folgen kann. Die Ableitung entfernt ihn in ihrer Transaktion.
- `REMOVAL` steht, solange eine Löschvorgabe fehlt, die auf kein Ziel wartet; `subjectId` ist die Ressource. Er
  entfällt, sobald sie erteilt ist.
- `ORDER` legt NET für jeden Auftrag aus `RecordResult` an. Dazu liest es unmittelbar nach der Übergabe die dort
  genannten Ressourcen mit `openOrders` und `orders`. `subjectId` ist der Auftrag, `resourceId` seine Ressource, die
  hier nie fehlt, und `since` sein `createdAt`.
  - **Nur einmal:** NET legt ihn nur an, wenn kein Nachweis das Ergebnis „verifiziert“, „verworfen“ oder „unbekannt“ zu
    dem Auftrag nennt, und prüft das in derselben Transaktion. So zählt auch bei mehreren Prozessen keiner doppelt.
  - **Nachholen:** Fehlt der Datensatz nach einem Abbruch oder einer gescheiterten Lesung, holt NET ihn anhand des
    Nachweises der Erfassung nach (LH-FA-10.d).
  - **Von der BLF angelegte Aufträge:** Für sie entsteht er mit der ersten Lesung, die sie zeigt. Damit kein schneller
    fehlt, liest NET die Ressource auch mit `orders`: nach jeder Löschvorgabe, bei jeder Lesung eines offenen Entzugs
    und bei der, die ihn als beendet zeigt. Dasselbe gilt für eine Abweichung, die die BLF nach `RESTORE` oder
    `RESTRICT` beseitigt (LH-FA-09.b). NET nimmt jeden Auftrag auf, der mindestens die Sollversion des Entzugs oder der
    Abweichung hat.
  - **Unterbrechung:** `interrupted` wird `true`, sobald eine Lesung den Auftrag zurückgehalten, wartend
    (`waitingSince`) oder in `QUARANTINED` zeigt.
  - **Quarantäne:** `quarantined` wird `true` in der Transaktion, die das Ergebnis „in Quarantäne“ festhält, und wieder
    `false` mit `RESUME` oder einer Lesung in einem anderen Zustand. So entsteht je Eintritt ein Nachweis.
  - **Ende:** Steht der Auftrag nicht mehr in `openOrders`, liest NET ihn mit `orders`. In derselben Transaktion hält es
    das Ergebnis fest (LH-FA-10.d) und entfernt den Datensatz, auch beim Ergebnis „unbekannt“.
- Je `kind` und `subjectId` gibt es höchstens einen; ein vorhandener behält `since`. So messen alle Prozesse und jeder
  Neustart dasselbe. Bricht ein Vorgang vor seinem ersten Commit ab, ist nichts angenommen, und ein wiederholter Aufruf
  misst neu.
- **Stillstand** zählt bei `expiryDetection` mit: Lief NET beim Ablauf einer Freigabe nicht, bestand der Zugriff
  trotzdem weiter.
- **Restore:** Als Beginn gilt der spätere Zeitpunkt aus dem gespeicherten und `measuredFrom` (`SPEC-134`), auch nach
  der Bestätigung. Kein `MeasureStart` wird deshalb entfernt; ein ausstehender Vorgang bleibt ausstehend.

**`driftDetection` ohne Lauf:** Gibt es keinen solchen Lauf, zählt NET ab der Übernahme der geltenden Fassung. Eine
Bindung ohne vollständigen Lauf überschreitet die Grenze also irgendwann. Der Wert ist eine Obergrenze: So lange kann
eine Abweichung unerkannt sein.

**Angabe:** Der Betreiber gibt `OperatingLimits` beim Zusammensetzen an (LH-FA-12.a, Schritt 4). Jeder Wert ist größer
als 0. Zulässig ist `expiryDetection` ab dem Doppelten von `NET_GRANT_CHECK_INTERVAL` und `driftDetection` ab dem
Doppelten von `NET_INVENTORY_INTERVAL`, damit Abstand und Dauer eines Durchlaufs hineinpassen. Wie lange ein Zugriff
nach dem Ablauf einer Freigabe höchstens weiterbesteht, bis sein Entzug beginnt, ist die Summe aus `expiryDetection` und
`removalStart`.

**Ohne Angabe** misst NET trotzdem, meldet aber keine Überschreitung. Die Betriebssicht zeigt die Grenze als nicht
festgelegt. Ob eine Installation produktiv gehen darf, entscheidet der Betreiber mit seinem Nachweis; NET prüft ihn
nicht.

**Überschreitung:** NET vergleicht mindestens alle `NET_ESCALATION_CHECK_INTERVAL`.

- **Laufend:** Je Grenze und Gegenstand gilt der größte Wert aller laufenden Vorgänge. Liegt er über der Grenze, ist das
  ein Anlass nach LH-FA-10.b mit der Art `LIMIT_` und dem Namen der Grenze, etwa `LIMIT_REMOVAL_START`. Er endet, wenn
  kein laufender Vorgang mehr darüber liegt, auch weil keiner mehr läuft.
- **Abgeschlossen:** Lag ein Vorgang beim Abschluss über `derivation`, `expiryDetection` oder `removalStart`, vermerkt
  NET das in dessen Transaktion als einmaliges Ereignis (`SPEC-105`) mit derselben Art und dem Zusatz `_LATE`.
- Grenze und Messwert stehen in der Meldung (`SPEC-092`). An keinem Vorgang ändert eine Überschreitung etwas.

**Offene Aufträge** enthalten auch solche, die auf ein Ziel warten. Zu beiden Werten nennt die Betriebssicht deshalb
getrennt, wie viele davon zurückgehalten sind (`holds`), auf das Ziel warten, einen Aufruf mit unklarem Ausgang haben
oder in `QUARANTINED` stehen.

**Externe Zieloperationen:** Die Zeiten je Auftrag nennt die BLF (`open-iam:SPEC-674` Nr. 3, „Zeiten eines Auftrags“).

- **Durchlaufzeit** ist die Zeit von `createdAt` bis `closedAt` (`SPEC-147`), getrennt nach `interrupted`. Sie enthält
  auch das Warten in der BLF. Einen Auftrag, der vor `measuredFrom` (`SPEC-134`) entstand, misst NET nicht, weil die
  Zeit bis zum Restore darin steckt.
- **Zeit am Ziel** ist `targetTime` (`SPEC-159`): die Dauer aller lesenden und schreibenden Aufrufe des Connectors für
  den Auftrag, auch der gescheiterten. Was der Connector dabei selbst tut, zählt mit; ein „Aufruf am Ziel“ ist hier
  immer der Aufruf des Connectors. NET misst sie nur, wenn `timesComplete` wahr ist und der Auftrag nicht vor
  `measuredFrom` entstand. Sonst ist sie eine Untergrenze; die Betriebssicht zeigt sie als unvollständig. Dass Aufrufe
  nach einer Sicherung fehlen, sagt `timesComplete` nicht.
- **Beginn des Entzugs** bleibt für `removalStart` seine Aufzeichnung, nicht `firstTargetCallAt`: Die Grenze misst, was
  ohne das Ziel geschieht. Die ganze Zeit eines Auftrags danach, mit Warten und Ausführung, misst `backlogAge`.
- **Uhren:** Die Zeitpunkte stammen von den Instanzen, die sie setzen, und weichen um den Unterschied ihrer Uhren
  voneinander ab. Eine negative Dauer zählt als 0. `targetTime` ist davon nicht betroffen.

**Lastprofil:** Es ist keine Einstellung, sondern Teil des Nachweises. Es nennt die Zahl der Mandanten, Endpunkte,
Freigaben, Kundenregeln, Bindungen und Regeln je Bindung, die Zahl der gleichzeitig betriebenen Adapter und
Zielsysteminstanzen, Änderungen je Zeit an Zuordnungen und Freigaben mit Dauer der Dauer- und Spitzenlast, die Zahl der
Freigaben, die zugleich ablaufen, und die Zahl der Prozesse.

**Nachweis:** Der Lasttest läuft gegen das simulierte Ziel (`SPEC-136`) mit dem festgelegten Profil, einmal ungestört
und einmal, während ein Teil der Zielinstanzen ausfällt.

- Er läuft mit der Uhr des Systems und dauert mindestens drei Abstände `NET_INVENTORY_INTERVAL`, damit jede Bindung
  mehrere Bestandsläufe durchläuft. Dass eine Überschreitung gemeldet wird und wieder endet, prüft je Grenze ein eigener
  Fall mit gestellter Zeit.
- Er weist je Grenze den größten Wert aus, getrennt davon die Dauer der Zielaufrufe aus der Aufzeichnung des simulierten
  Ziels, unabhängig von der Angabe der BLF, und je Ausfall Ziel, Beginn und Ende.
- Eingehalten ist eine Grenze, wenn kein Gegenstand sie überschreitet. Im Lauf mit Ausfall sind allein `backlogCount`,
  `backlogAge` und `driftDetection` der Bindungen ausgenommen, deren Ziel ausfällt. Die Grenzen je Mandant gelten auch
  dann, weil keine davon auf ein Ziel wartet.
- **Für ein Release** gelten Profil und Grenzwerte aus `SPEC-157`. Die Versionshinweise nennen beide mit den Messwerten.
  Ohne den Nachweis gibt es kein Release (`SPEC-139`).
- **Für eine Installation** legt deren Auftraggeber eigene Werte fest und weist sie dort nach.

### SPEC-136 — Simuliertes Netzwerkziel

Führt LH-QA-07 aus. Das Ziel gehört zu `open-net-testing`, hat einen Adapter mit Connector, Netzwerkprofil und
Umgebungsabfrage und führt seinen Zustand im Speicher. Es ist für Tests bestimmt und belegt keine Durchsetzung von
Paketen.

**Beschreibung wählbar:** Der Test legt Netzwerkprofil, `ConnectorDescriptor` und die isolierenden Klassen mit Richtung
und Adressfamilie fest (`isolatingClasses` in `SPEC-004`). So lässt sich jede Fähigkeit aus `SPEC-003` auch weglassen
und jede Angabe zum Öffnen durch Entfernen oder Leeren setzen.

**Auswertung:** `allows(flow)` sagt, ob der aktuelle Zustand eine Kommunikation erlaubt. `flow` nennt Teil, Richtung,
Quelle, Ziel, Adressfamilie, Protokoll und dazu Ports oder ICMP-Typ und -Code. Bei `ADDITIVE` ist erlaubt, was
irgendeine Regel erlaubt; bei `PRIORITY` entscheidet die treffende Regel mit dem höchsten Rang. Trifft keine, gilt bei
fester Isolation des Bereichs „untersagt“, ohne Isolation „erlaubt“. Bei `removalMayExpose = true` ist ein Workload nur
isoliert, solange ihn eine Regel einer isolierenden Klasse in dieser Richtung und Adressfamilie auswählt; ohne eine
solche Regel ist erlaubt, was keine treffende Regel untersagt. Je Feld und für die Mitglieder gibt der Test vor, ob leer
„jeder Wert“ oder „keiner“ heißt, unabhängig von der Angabe im `ConnectorDescriptor`. So lässt sich auch eine falsche
Angabe prüfen. `connect(flow)` baut eine Verbindung auf, wenn sie erlaubt ist; ob Antworten durchkommen und ob sie nach
einer Änderung endet, folgt aus `returnTraffic` und `existingConnections`. Das gilt hier als Testkommunikation im Sinn
von `SPEC-137`. Die Auswertung verwendet weder Sollzustand noch Code aus `open-net-core`. Ein Test legt seine erwarteten
Ergebnisse selbst fest, nie aus der Ableitung, die er prüft.

**Steuerbar** ist je Bindung und Aufruf:

| Eingriff | Wirkung |
| --- | --- |
| Fremdbestand | Objekte ohne Kennzeichen von NET, auch mit überlappenden Adressen und Ports, anlegen, ändern und entfernen |
| Abweichung | Eigene Objekte ändern, entfernen, verschieben, deaktivieren oder mit nicht deklarierten Inhalten versehen |
| Verzögerte Sichtbarkeit | Eine Änderung wirkt, erscheint beim Lesen aber erst nach einer gewählten Zeit |
| Verspätete Wirkung | Ein Aufruf endet ohne Antwort und wirkt später oder nie |
| Teilwirkung | Von mehreren Operationen eines Aufrufs wirkt eine gewählte Auswahl |
| Fehler | Verstummen, Abweisung, nicht gesicherte Verbindung oder Ausfall, für eine gewählte Zahl von Aufrufen |
| Rechte | Je Identität Lesen und Schreiben; das Leserecht auf Feld, Mitglied, Objekt oder die eigenen Rechte entziehen, auch zwischen zwei Aufrufen, mit und ohne Hinweis des Ziels |
| Gleichzeitige Änderung | Eine fremde Änderung zwischen Lesen und Schreiben eines Auftrags |
| Neustart | Nicht dauerhaft gespeicherte Änderungen gehen verloren |
| Umgebung | Werte aus `environmentKeys` ändern oder nicht lesbar machen |

Der Adapter baut keine Netzwerkverbindung auf; „nicht gesicherte Verbindung“ ist ein vorgegebenes Ergebnis.
Vertragsfälle zu TLS und SSH treffen auf ihn nicht zu (`PTC-CT-29`, `PTC-CT-30`). In den Vertrags- und Ablauffällen gibt
der Test die Zeit vor, und kein Fall wartet auf die Uhr des Systems. Allein der Lasttest nach `SPEC-135` läuft mit ihr
und stellt je Aufruf eine Dauer des Ziels ein. Das Ziel zeichnet jeden Aufruf mit Bindung und Identität auf, damit ein
Test auch belegt, dass ein Zugriff ausblieb.

### SPEC-137 — Vertragsfälle für Adapter

Führt LH-QA-07 und LH-RB-04 aus. Ein Adapterprojekt führt zwei Kataloge gegen sein echtes Ziel aus: die Fälle der BLF
(`open-iam:SPEC-682` Nr. 2) und diese aus dem Testkit von NET. NET wiederholt keinen Fall der BLF; zum Connector prüft
es allein die Netzwerksemantik, die der Vertrag der BLF nicht kennt. Das simulierte Ziel besteht in jedem Release von
NET jeden Fall beider Kataloge, der auf es zutrifft.

| Fall | Belegt |
| --- | --- |
| `profile-valid` | Das Netzwerkprofil besteht die Prüfung nach LH-FA-13.a, Schritt 2 und nennt nur Klassen und Felder, die der `ConnectorDescriptor` desselben `targetKind` kennt |
| `environment-values` | Die Umgebungsabfrage liefert genau `environmentKeys`; eine geänderte Voraussetzung ändert ihren Wert |
| `environment-read-right` | Dem Konto aus `probeSecrets` ist ein Wert oder, wo es sie gibt, sind die Regeln der eigenen Rolle verborgen: `UNREADABLE`, nie ein unvollständiger Wert |
| `environment-timeout` | Das Ziel verstummt beim Verbindungsaufbau, vor und mitten in der Antwort oder sendet ohne Ende weiter: Der Aufruf endet innerhalb seiner Grenze mit `UNREADABLE` |
| `environment-transport` | Die Umgebungsabfrage weist dieselben Gegenstellen ab wie der Connector in `PTC-CT-29` und `PTC-CT-30`, mit `TRANSPORT_NOT_SECURED`, und ruft `clientContext` für jede Verbindung neu auf |
| `environment-read-only` | Eine Umgebungsabfrage ändert im Ziel nichts, und mit der Identität aus `probeSecrets` weist das Ziel jede Schreiboperation ab |
| `configuration-rejected` | Einen unbekannten Schlüssel und einen ungültigen Wert weist der Connector bei `read`, `list` und `apply` ab, ohne auf das Ziel zuzugreifen (`SPEC-018`) |
| `environment-configuration` | Fehlende Konfiguration, falscher SHA-256-Wert, unbekannter Schlüssel und ungültiger Wert führen auch in der Umgebungsabfrage zu keinem Zugriff auf das Ziel (`SPEC-018`) |
| `restriction-rejected` | Jede Form aus `restrictions` und jede weitere nicht darstellbare wird vor dem Schreiben abgewiesen, nie abgeschwächt |
| `rule-exact` | Je Klasse, Richtung, Adressfamilie und Form einer Regel ist genau das Verlangte erlaubt: Testkommunikation knapp innerhalb gelingt, knapp außerhalb nicht |
| `combination` | Überlappende eigene und fremde Regeln wirken so zusammen, wie `ruleCombination` sagt, bei `PRIORITY` auch mit gleichem Rang |
| `paired-entries` | Eine Regel mit zwei Einträgen erlaubt keine Mischung aus Gegenseite, Protokoll und Ports, wenn `pairedEntries` gilt |
| `priority-taken` | Eine Anlage auf einer belegten Rangnummer wird abgewiesen, und das bestehende Objekt bleibt gleich, wenn `priorityUnique` gilt |
| `isolation` | Im Verwaltungsbereich ist nicht erlaubte Kommunikation untersagt, je Richtung und Adressfamilie des Nachweises; jede Art aus `openingKinds` hebt das sichtbar auf |
| `removal-effect` | Das Löschen jeder Regel und das Entfernen eines von mehreren Einträgen oder Mitgliedern öffnet Zugriff nur, wo es genannt ist: das Löschen bei `absenceGrants = true`, das Entfernen eines von mehreren nie. Das Leeren prüfen `PTC-CT-01` und `empty-closed` |
| `empty-closed` | Je Klasse mit `closedWhenEmpty`: Eine Regel mit erlaubenden Inhalten lässt sich leeren, das Ziel nimmt es an, `read` zeigt sie leer, und danach ist über sie nichts erlaubt; bei `absenceGrants = true` bleibt der Workload isoliert |
| `return-traffic` | Antworten einer erlaubten Verbindung verhalten sich, wie `returnTraffic` sagt |
| `existing-connections` | Eine bestehende Verbindung endet bei jeder Operation aus `terminatingOperations` |
| `environment-no-secrets` | Werte, Fehler und Logs der Umgebungsabfrage enthalten keine Zugangsdaten |

- **Echte Kommunikation:** Die Fälle von `rule-exact` bis `existing-connections`, außer `priority-taken`, senden
  erlaubte und untersagte Testkommunikation durch das Ziel. Eine gelesene Konfiguration genügt dort nicht. Was eine
  Verbindung aufbaut und beobachtet, stellt das Adapterprojekt bereit.
- **Nicht anwendbar** ist ein Fall nur, wenn es seinen Gegenstand am Adapter nicht gibt: `environment-transport` ohne
  Netzverbindung zum Ziel, `configuration-rejected` und `environment-configuration` ohne Konfiguration,
  `environment-timeout` ohne Aufruf, der warten kann, `restriction-rejected`, wenn das Ziel jede Form darstellt,
  `priority-taken`, `paired-entries` und `empty-closed` ohne die genannte Angabe im Profil. Er steht einem Nachweis
  nicht im Weg. Jeder andere Fall ist immer anwendbar, soweit die Fähigkeit deklariert ist.
- **Umfang:** Eine nicht deklarierte Fähigkeit braucht keinen Fall. Ist ein Fall zu einer deklarierten nicht ausführbar
  oder nicht bestanden, gilt sie als nicht nachgewiesen, und kein `Evidence`-Eintrag nennt sie.
- **Bericht:** Je Lauf nennt das Testkit `connectorId`, `connectorVersion`, `configDigest`, bei einem Lauf am Ziel einer
  bestimmten Bindung auch deren `bindingId`, die gelesene Zielumgebung, die Version von NET, den Zeitpunkt und je Fall
  bestanden, nicht bestanden, nicht ausgeführt oder nicht anwendbar, bei den letzten beiden mit Grund. `source` in
  `Evidence` verweist auf ihn. Er belegt nichts für eine andere Version, Konfiguration oder Umgebung und, wo `SPEC-004`
  eine `bindingId` verlangt, nichts für eine andere Bindung.

| Fähigkeit | Fälle für den Nachweis |
| --- | --- |
| `ADDRESS_FAMILY_IPV4`, `ADDRESS_FAMILY_IPV6`, `PORT_RANGES` | `rule-exact` |
| `COMBINATION_ADDITIVE`, `COMBINATION_PRIORITY` | `combination`, `rule-exact`, `removal-effect`, je nach Profil `paired-entries`, `priority-taken` und `empty-closed` |
| `ISOLATION_DEFAULT_DENY` | `isolation`, `removal-effect`, `combination` |
| `RETURN_TRAFFIC_STATEFUL` | `return-traffic` |
| `CONNECTION_TERMINATION` | `existing-connections` |

Die übrigen Fälle gehören zu jedem Nachweis. `soleFamily`, `contentsObservable` und die Vollständigkeit von
`openingKinds` belegt kein Fall allein: Ein Test findet nur Arten, die er kennt. Für `soleFamily` nennt `source`
zusätzlich die Begründung, für die beiden anderen `completenessSource` (`SPEC-004`) ein Dokument, das begründet, warum
nichts fehlt, etwa anhand aller Objektarten des Ziels in dieser Version. Ohne `completenessSource` zählt der Nachweis zu
`ISOLATION_DEFAULT_DENY` nicht (`SPEC-003`); NET zeigt die Angabe der freigebenden Person, den Inhalt prüfen kann es
nicht.

### SPEC-138 — Nachweise des Frameworks

Je Release weist NET die Qualitätsanforderungen mit diesen Fällen nach, ohne IAM und ohne Produktadapter, gegen das
simulierte Ziel. Jeder Fall prüft auch, dass im Ziel nichts Unzulässiges ankam.

| Anforderung | Festgelegt in | Fälle |
| --- | --- | --- |
| LH-QA-01 | LH-FA-03.a, LH-FA-03.b, `SPEC-063` | Kundenregel, Rangfolge, Zielabbildung und Genehmigungspolitik je mit Skript, unbekanntem Feld, Ausdruck und falschem Typ: `RULE_INVALID` oder `APPROVAL_POLICY_INVALID`, keine Ausführung, kein Auftrag; Text, der wie ein Ausdruck aussieht, bleibt ein Wert |
| LH-QA-02 | LH-FA-10.c, LH-FA-13.a, `SPEC-002`, `SPEC-004`, `SPEC-140` | Jede Operation der Anwendungsports mit fremdem Mandanten, ohne Berechtigung und ohne Kontext: abgewiesen, ohne zu sagen, ob es den Gegenstand gibt; nicht gesicherte Verbindung: kein Zugriff; eingestreute Zugangsdaten und Adressen erscheinen in keinem Log, Audit, Fehler, Span und keiner Metrik |
| LH-QA-03 | LH-FA-05.a, LH-FA-06.a, LH-FA-06.b, LH-FA-11.a, LH-FA-12.a, `SPEC-037` | Abbruch vor und nach jedem Commit und während eines Zielaufrufs, danach Neustart; zwei Prozesse mit derselben Arbeit; verlorene Lease; verspätete Wirkung; verzögerte Sichtbarkeit; Teilwirkung; Restore vor eine Verengung: nie ein Erfolg ohne Verifikation, nie ein nicht genehmigter Zugriff, der nicht als Exposition erscheint |
| LH-QA-04 | LH-FA-12.a | Kein Modul hängt von IAM ab, `open-net-core` von keinem Adapter und keinem Zielclient, kein Modul in einem Zyklus; je ein eingebauter Verstoß lässt die Prüfung scheitern; eine Anwendung ohne IAM setzt Open NET zusammen und führt eine Freigabe bis zur Verifikation und zum Entzug |
| LH-QA-05 | `SPEC-139` | Anwendung und Adapterprojekt mit Maven und Gradle allein aus den veröffentlichten Artefakten; Vergleich der öffentlichen API mit dem vorigen Release; POM, Lizenzangabe, Prüfsumme, Signatur und SBOM je Artefakt vorhanden, gültig und zueinander passend |
| LH-QA-06 | LH-FA-10.b, LH-FA-10.c, Abschnitt 5 | Erfolgreicher Auftrag, Wiederholung, Quarantäne, zurückgehaltener Auftrag und Abweichung: in Betriebssicht und Metriken je unterscheidbar |
| LH-QA-07 | `SPEC-136`, `SPEC-137` | Ingress, Egress, Isolation, überlappende Regeln, gemeinsame Bedarfe, Fremdbestand, Entzug, Drift, Zeitüberschreitung, Teilwirkung, Verifikation; jede Fähigkeit einmal ohne Nachweis: keine Freigabe; ein neuer Adapter, der ein Öffnen durch Leeren nicht mehr ausschließt: Eskalation beim Start, kein Schreibaufruf, Ablösung bei offener Schutzmaßnahme entzieht die ganze Regel; ein Ziel, das ein Leeren abweist: Klasse mit `absenceGrants` nicht angenommen |
| LH-QA-08 | `SPEC-135` | Last- und Ausfalltest; je Grenze eine Überschreitung mit Meldung und Ende; Zeit am Ziel getrennt von der Durchlaufzeit; Auftrag mit unvollständigen Zeiten: nicht in `SPEC-159`, in der Betriebssicht so bezeichnet; Auftrag aus einer Sicherung: in keiner der beiden Verteilungen; Löschauftrag, der zwischen zwei Lesungen endet, und Neustart vor der Lesung des Endzustands: Ergebnis und Zeiten vorhanden, kein `MeasureStart` bleibt |
| LH-QA-09 | LH-FA-10.c, LH-FA-10.d | Nachweis geändert und gelöscht: `EVIDENCE_INVALID`; Lesen ohne `audit.read` und aus fremdem Mandanten: abgewiesen; Metadaten ohne `NET_METADATA_READ`: verborgen; abgelaufene Nachweise entfernt, noch benötigte behalten; Auftrag eines Entzugs `VERIFIED`, `inSync` falsch: Ergebnis festgehalten, kein Nachweis „Entzug beendet“, Exposition offen |

Ein nicht ausgeführter Fall gilt als nicht bestanden. Produktive Freigaben brauchen zusätzlich die Nachweise des
Adapterprojekts (`SPEC-137`) und die der Installation (`SPEC-135`).

### SPEC-139 — Veröffentlichung

Führt LH-QA-05 aus.

- **Eine Version:** Alle Module von NET tragen dieselbe Version nach SemVer 2.0 und erscheinen zusammen. `open-net-bom`
  nennt sie. Vor 1.0 darf eine Minor-Version brechen, wenn die Versionshinweise das nennen; ab 1.0 nur eine
  Major-Version.
- **Öffentlich** sind `open-net-api`, `open-net-adapter-api`, `open-net-domain`, `open-net-testing` und die Bausteine,
  die `open-net-core` der Anwendung nach `SPEC-124` gibt. Zum Vertrag gehören auch Fehlercodes, Werte von `kind` in
  Meldungen, Namen und Merkmale der Metriken, Logfelder, Einstellungen und das Verhalten, das diese Spezifikation
  zusagt. Alles andere ist als intern gekennzeichnet und kann sich jederzeit ändern.
- **Adaptervertrag:** `netContractVersion` zählt eigenständig. Ihre Major-Version steigt, wenn ein vorhandener Adapter
  unverändert nicht mehr passt, ihre Minor-Version bei jeder Ergänzung.
- **BLF:** Jedes Release nennt die Spanne von `blf-api` und `blf-provisioning-api`, gegen die es geprüft ist, in den
  Versionshinweisen und prüft sie beim Start (LH-FA-12.a, Schritt 3).
- **Eigene Datensätze:** Ein Release liest die Datensätze des vorigen Releases. Kann es das nicht, ist das ein Bruch,
  und die Versionshinweise nennen den Weg. Die Regeln der BLF zum Ändern einer Schemaressource gelten unverändert
  (`open-iam:SPEC-446` Nr. 2).
- **Unveränderlich:** Eine veröffentlichte Version wird nie ersetzt. Ein Fehler führt zu einer neuen Version.
- **Beigaben:** Jedes JAR erscheint mit Quellen, Dokumentation jeder öffentlichen Deklaration, Prüfsumme, Signatur und
  einer SBOM, die sich auf genau dieses JAR bezieht; das Release zusätzlich mit einer SBOM über alle Artefakte. Das POM
  nennt Lizenz (MIT), Quelle und jede Abhängigkeit mit Version. So kann der Betreiber Herkunft und Integrität prüfen
  (LH-QA-02).
- **Vor der Veröffentlichung** müssen alle Fälle aus `SPEC-138` bestanden, die SBOM vollständig und die Lizenzen der
  Abhängigkeiten mit MIT vereinbar sein. Das schließt festgelegte und eingehaltene Grenzwerte nach `SPEC-135` ein. Fehlt
  etwas davon, erscheint das Release nicht.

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

| ID | Konstante | Default | Bedeutung |
| --- | --- | --- | --- |
| `SPEC-017` | `NET_ENVIRONMENT_MAX_AGE` | 15 min | Höchstalter der letzten Umgebungslesung (LH-FA-13.a, Schritt 7) |
| `SPEC-043` | `NET_HOLD_RECONCILE_INTERVAL` | 1 min | Höchstabstand zwischen zwei Abgleichen der Ursachen einer Bindung (`SPEC-037`) |
| `SPEC-044` | `NET_REMOVAL_CHECK_INTERVAL` | 1 min | Höchstabstand zwischen zwei Lesungen der Ressourcen mit offenem Entzug (LH-FA-05.a), offenem Befund (LH-FA-09.b), nicht verifiziertem Bedarf oder Schreibsperre (LH-FA-06.a) und zwischen zwei Prüfungen wartender Stufen (LH-FA-06.b) |
| `SPEC-046` | `NET_REMOVAL_ESCALATION_AGE` | 10 min | Alter, ab dem NET einen nicht verifizierten Entzug eskaliert (LH-FA-05.a), ebenso einen behaltenen Bedarf ohne verifizierten Ersatz und eine nicht abgeschlossene Änderung, auf die andere an einem geordneten Ort warten (LH-FA-06.b) |
| `SPEC-118` | `NET_WRITE_LOCK_ESCALATION_AGE` | 30 min | Dauer seit der ersten Lesung, ab der NET eine Schreibsperre nach unklarem Ausgang eskaliert (LH-FA-06.a) |
| `SPEC-053` | `NET_ASSIGNMENT_CHECK_INTERVAL` | 1 min | Höchstabstand zwischen zwei Prüfungen auf abgelaufene Zuordnungen (LH-FA-01.b) |
| `SPEC-054` | `NET_SOURCE_CLOCK_TOLERANCE` | 1 min | Zulässiger Vorlauf der Uhr einer Quelle (`SPEC-050`) |
| `SPEC-066` | `NET_APPROVAL_REQUEST_MAX_AGE` | 14 d | Höchstalter eines offenen Antrags, außer einer Rezertifizierung (LH-FA-04.b) |
| `SPEC-067` | `NET_GRANT_MAX_VALIDITY` | 365 d | Höchstdauer einer Freigabe ohne eigene Vorgabe der Politik (`SPEC-063`) |
| `SPEC-068` | `NET_RECERTIFICATION_INTERVAL` | 180 d | Frist zur Rezertifizierung ohne treffende Regel der Politik (`SPEC-063`) |
| `SPEC-069` | `NET_RECERTIFICATION_NOTICE` | 14 d | Vorlauf, mit dem NET eine Rezertifizierung ankündigt (LH-FA-04.d) und den Ablauf eines Nachweises mit `soleFamily` meldet (`SPEC-128`) |
| `SPEC-070` | `NET_GRANT_CHECK_INTERVAL` | 1 min | Höchstabstand zwischen zwei Prüfungen auf abgelaufene Freigaben (LH-FA-04.c) |
| `SPEC-077` | `NET_SINGLE_PORT_LIMIT` | 16 | Zahl einzelner Zielports, ab deren Überschreiten sie eine weite Angabe sind (LH-FA-02.a) |
| `SPEC-078` | `NET_ENVIRONMENT_READ_TIMEOUT` | 5 min | Höchstdauer einer Umgebungslesung mit allen ihren Zielaufrufen (`SPEC-002`) |
| `SPEC-081` | `NET_INVENTORY_INTERVAL` | 1 h | Höchstabstand zwischen zwei Bestandsläufen einer Bindung (LH-FA-09.a) |
| `SPEC-082` | `NET_INVENTORY_MAX_AGE` | 3 h | Höchstalter des letzten vollständigen Laufs, ab dessen Überschreiten der Bestand veraltet ist (LH-FA-09.a); auch die Dauer, nach der NET eine nicht beurteilbare Ressource eskaliert (LH-FA-09.b) |
| `SPEC-083` | `NET_DEVIATION_DECISION_MAX_AGE` | 24 h | Höchstdauer, für die eine Entscheidung über eine Abweichung gilt (LH-FA-09.b) |
| `SPEC-084` | `NET_FOREIGN_ASSESSMENT_MAX_AGE` | 90 d | Höchstdauer der Beurteilung `HARMLESS` (LH-FA-09.c) |
| `SPEC-085` | `NET_DEVIATION_REPEAT_LIMIT` | 3 | Zahl der in 24 Stunden begonnenen Befunde an einer Ressource, ab der NET auf eine andere Verwaltung hinweist (LH-FA-09.b) |
| `SPEC-094` | `NET_ESCALATION_CHECK_INTERVAL` | 1 min | Höchstabstand zwischen zwei Prüfungen auf offene Expositionen und Anlässe (LH-FA-10.a, LH-FA-10.b) |
| `SPEC-095` | `NET_ESCALATION_RETRY_INTERVAL` | 5 min | Abstand zwischen zwei Versuchen, eine Meldung zuzustellen (LH-FA-10.b) |
| `SPEC-096` | `NET_ESCALATION_REMINDER_INTERVAL` | 24 h | Abstand der Erinnerungen an eine offene Exposition (LH-FA-10.b) |
| `SPEC-097` | `NET_RISK_DECISION_MAX_AGE` | 90 d | Höchstdauer einer Risikoentscheidung (LH-FA-10.a) |
| `SPEC-098` | `NET_EVIDENCE_RETENTION` | keine Entfernung | Aufbewahrung der Auditnachweise und geschlossener Betriebsdatensätze, vom Betreiber festzulegen (LH-FA-10.d) |
| `SPEC-106` | `NET_ESCALATION_TIMEOUT` | 30 s | Höchstdauer eines Zustellversuchs (LH-FA-10.b) |

### SPEC-157 — Grenzwerte und Lastprofil für ein Release

Der Auftraggeber hat diese Werte für den Nachweis der lokalen Verarbeitung festgelegt (LH-QA-08, `SPEC-135`). Sie sind
geschätzt und keine Voreinstellung von `OperatingLimits`: Eine Installation legt eigene fest.

| Grenze | Wert |
| --- | --- |
| `expiryDetection` | 2 min |
| `derivation` | 30 s |
| `removalStart` | 30 s |
| `backlogCount` | 500 |
| `backlogAge` | 10 min |
| `driftDetection` | 3 h |

| Größe im Lastprofil | Wert |
| --- | --- |
| Mandanten | 10 |
| Endpunkte | 10.000 |
| Freigaben | 5.000 |
| Kundenregeln | 200 |
| Bindungen | 20 mit je bis zu 500 Regeln |
| Adapter und Zielsysteminstanzen | 3 und 20 |
| Prozesse | 2 |
| Dauerlast | 1 Änderung je Sekunde an Zuordnungen und Freigaben über den ganzen Lauf |
| Spitzenlast | 10 Änderungen je Sekunde für 10 min |
| Zugleich ablaufende Freigaben | 500 |

Mandanten, Endpunkte, Freigaben und Kundenregeln zählen über die ganze Installation. Welcher Teil der Ziele ausfällt und
wie lange ein Zielaufruf dauert, nennt der Nachweis.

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
| `SPEC-008` | `CAPABILITY_NOT_EVIDENCED` | Kein passender `Evidence`-Eintrag; ein Bedarf, den `SPEC-047`, „Aufzeichnen“ ausschließt | Keine Freigabe, Bedarf nicht aufzeichnen |
| `SPEC-009` | *zurückgezogen* | Gemeldet als `CONNECTOR_VERSION_CHANGED` der BLF (`open-iam:SPEC-681`) | — |
| `SPEC-010` | `TARGET_ENVIRONMENT_CHANGED` | Zielumgebung weicht von der freigegebenen ab | Umgebungssperre bis zur Bestätigung |
| `SPEC-011` | `TARGET_ENVIRONMENT_UNREADABLE` | Zielumgebung nicht lesbar | Keine Freigabe, Umgebungssperre |
| `SPEC-013` | `WRITE_RESPONSIBILITY_NOT_EVIDENCED` | `writeResponsibility` fehlt oder gilt nicht | Keine Freigabe; in einer geltenden Bindung nur Entzüge und Verengungen aufzeichnen (`SPEC-047`) |
| `SPEC-014` | `PARAMETER_NOT_SUPPORTED` | Eine `Restriction` trifft auf die Vorgabe zu | Bedarf nicht aufzeichnen |
| `SPEC-016` | *zurückgezogen* | Die Zugangsdaten zum Schreiben kennt allein der Betreiber (LH-FA-13.a, Schritt 3) | — |
| `SPEC-019` | *zurückgezogen* | Den Fall trägt der BLF-Vertrag; siehe `SPEC-038` | — |
| `SPEC-025` | *zurückgezogen* | Geänderte Klassen trägt die Ablösung (LH-FA-13.b) | — |
| `SPEC-038` | `REMOVAL_EFFECT_NOT_DECLARED` | `removalMayExpose = true`, aber keine Klasse aus `ruleClasses` trägt `absenceGrants = true` | Keine Vorlage |
| `SPEC-040` | *zurückgezogen* | Eine neue `connectorVersion` sichert die BLF ab (LH-FA-13.b, Schritt 4) | — |
| `SPEC-041` | `PARTS_NOT_COVERED` | Bedarf nennt einen Teil außerhalb der geltenden Fassung | Bedarf nicht aufzeichnen |
| `SPEC-119` | `CHANGE_NOT_SAFE` | Eine Änderung hätte einen Zustand mit nicht genehmigtem Zugriff, oder NET kann das nicht ausschließen (LH-FA-06.b) | Nur Entzüge aufzeichnen, übrige Bedarfe nachholen |
| `SPEC-123` | `RULE_NOT_MAPPABLE` | Die Zielabbildung ergibt für einen Teil keine Regel oder keine, die LH-FA-07.a, Schritt 2 erfüllt | Teil nicht ableiten; ein aufgezeichneter Bedarf, den die geltende Abbildung nicht mehr ergibt, entfällt |
| `SPEC-130` | `RULE_INVALID` | Fassung einer Zielabbildung, Kundenregel oder Rangfolge verstößt gegen ihre Form oder gegen Profil und Klassen (LH-FA-03.b, Schritte 1 und 2) | Fassung abweisen, geltende bleibt |
| `SPEC-131` | `RULE_CONFLICT` | Zwei Regeln oder Abbildungen widersprechen sich, und die Rangfolge entscheidet nicht (LH-FA-03.b, `SPEC-126`) | Fassung abweisen, geltende bleibt |
| `SPEC-132` | `RULE_FORBIDS` | Ein Verbot trifft den Teil (LH-FA-03.b) | Teil nicht ableiten, bestehender Bedarf entfällt |
| `SPEC-055` | `ASSIGNMENT_SOURCE_NOT_TRUSTED` | Lieferung nicht von der hinterlegten Identität oder für einen anderen Mandanten | Lieferung ganz abweisen |
| `SPEC-056` | `ASSIGNMENT_DELIVERY_OUTDATED` | Lieferung älter als die letzte abgeschlossene | Lieferung ganz abweisen |
| `SPEC-057` | `ASSIGNMENT_INVALID` | Wert oder Form verstößt gegen `SPEC-049` oder `SPEC-050` | Wert abweisen (LH-FA-01.a, Schritt 3); bei ungültigem `observedAt` Lieferung ganz abweisen |
| `SPEC-058` | `ASSIGNMENT_OUT_OF_SCOPE` | Wert oder Objekt außerhalb des bestätigten Verwaltungsbereichs der Quelle | Wert abweisen (LH-FA-01.a, Schritt 3) |
| `SPEC-059` | `ASSIGNMENT_NOT_EFFECTIVE` | Für einen Teil einer Berechtigung fehlt eine Zuordnung in `EFFECTIVE`; der Zustand steht dabei | Teil nicht ableiten, bestehender Bedarf entfällt |
| `SPEC-060` | `COMMUNICATION_INVALID` | Berechtigung verstößt gegen `SPEC-051` | Berechtigung nicht speichern |
| `SPEC-061` | `COMMUNICATION_LIMIT_EXCEEDED` | Weite Angabe außerhalb der Grenzen (`SPEC-052`) | Berechtigung nicht speichern; bei verengten Grenzen Bedarfe entfallen lassen |
| `SPEC-062` | `RESOLUTION_LIMIT_EXCEEDED` | Mitglied, Endpunkt oder Teil eines Netzes außerhalb von `approvedExtent`, `limits` oder der Umgebung, oder Mitglied, das eine nicht erteilte Genehmigung nötig macht oder während der Sperre eines ungeprüften Mandanten hinzukommt (LH-FA-02.b, Schritt 2) | Diesen Teil nicht ableiten |
| `SPEC-071` | `APPROVAL_NOT_AUTHORIZED` | Person hat die Berechtigung ihrer Gruppe nicht (`SPEC-063`) | Entscheidung abweisen |
| `SPEC-072` | `APPROVAL_STALE` | Geltende Version, Anforderung oder Wirkung passt nicht mehr zur Vorlage (LH-FA-04.b, Schritt 6) | Nichts wirksam machen, neu vorlegen |
| `SPEC-073` | `APPROVAL_REQUEST_CLOSED` | Entscheidung über einen geschlossenen Antrag | Entscheidung abweisen |
| `SPEC-074` | `APPROVAL_POLICY_INVALID` | Fassung der Politik verstößt gegen `SPEC-063` | Fassung nicht zum Antrag annehmen |
| `SPEC-075` | `GRANT_VALIDITY_EXCEEDED` | Gültigkeit länger, als die Politik zulässt, oder unzulässig unbefristet | Antrag abweisen |
| `SPEC-076` | `GRANT_ENDED` | Änderung oder Rezertifizierung einer beendeten Freigabe | Antrag abweisen |
| `SPEC-086` | `DEVIATION_CHANGED` | Entscheidung nennt nicht den aktuellen Stand des Befunds (`SPEC-079`) | Entscheidung abweisen, Befund neu vorlegen |
| `SPEC-099` | `EXPOSURE_CHANGED` | Nachweis oder Risikoentscheidung nennt nicht den aktuellen Stand der Exposition (`SPEC-091`) | Abweisen, Stand neu vorlegen |
| `SPEC-100` | `ORDER_DECISION_NOT_OFFERED` | `RESUME` oder `DISCARD` ist für den Auftrag nicht zulässig (LH-FA-10.c) | Entscheidung abweisen, nicht an die BLF geben |
| `SPEC-101` | `EVIDENCE_INVALID` | Zu einem Ereignis der Audit-Kette fehlt der Nachweis, oder er passt nicht zur `recordId` (LH-FA-10.d) | Anzeigen und eskalieren |
| `SPEC-111` | *zurückgezogen* | Umgebungsabfrage und Connector beziehen ihre Angaben aus derselben Quelle (`SPEC-002`) | — |

### SPEC-140 — Logeinträge

NET schreibt Logeinträge über `ObservabilityPort` (`open-iam:SPEC-455`). `message` ist ein fester Text ohne Werte.

| Feld | Inhalt | Wann |
| --- | --- | --- |
| `correlation_id` | Korrelation des Aufrufs oder der Arbeit (LH-FA-10.d, Schritt 3) | immer |
| `tenant_id` | Mandant | wenn der Vorgang einen hat |
| `operation`, `result` | Name des Vorgangs und sein Ausgang | immer |
| `duration_ms` | Dauer | bei abgeschlossenen Vorgängen |
| `code` | Fehlercode | bei Abweisung und Fehler |
| `binding_id`, `resource_id`, `order_id`, `grant_id` | Kennungen von NET und BLF | soweit betroffen |
| `target_kind`, `connector_version` | Zieltyp und Adapterversion | bei Einbindung und Umgebungsabfrage |
| `error` | Typ einer Ausnahme, nie ihr Text | bei einer Ausnahme |

- **Nie enthalten** sind Zugangsdaten, Token, Adressen, Ports, `externalKey`, Namen aus dem Ziel, Feldwerte, Personen
  und Begründungen, auch nicht als Text einer Ausnahme. Den Text einer fremden Ausnahme, etwa aus einem Adapter oder
  einer Quelle, übernimmt NET nicht; es nennt nur ihren Typ. Dasselbe gilt für Fehlerantworten und die
  Textform (`toString`) der Eingaben und Datensätze.
- **Stufen:** `ERROR` für einen Fehler, den ohne Eingriff niemand behebt, `WARN` für jede Abweisung, Wiederholung und
  Eskalation, `INFO` für Start, Freigabe einer Bindung und Ende eines Bestandslaufs, `DEBUG` für den Rest.
- **Kein Ersatz:** Ein Logeintrag ersetzt weder Audit noch Meldung. Geht er verloren, fehlt keine Aussage, die diese
  Spezifikation verlangt.

## 5. Metriken und Tracing-Felder

<!-- 
Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).
-->

NET liefert Metriken und Spans über `ObservabilityPort` (`open-iam:SPEC-455`); den Adapter dazu bindet die Anwendung.
Ohne ihn entfallen beide, und Logeinträge gehen an `System.Logger`. Am Verhalten von NET ändert sich nichts, auch nicht,
wenn der Empfänger ausfällt. Die Präfixe `blf.` und `iam.` verwendet NET nicht.

Metriken nennen weder Mandant, Person noch Kennungen aus dem Ziel oder von NET; je Mandant zeigt die Werte die
Betriebssicht (LH-FA-10.c). Jedes Merkmal hat eine feste Menge von Werten, `target_kind` die der eingebundenen Adapter.

| ID | Metrik | Bedeutung | Merkmale |
| --- | --- | --- | --- |
| `SPEC-102` | `net.escalation.undelivered` | Zahl nicht zugestellter Meldungen (LH-FA-10.b) | `kind` |
| `SPEC-103` | `net.exposure.open` | Zahl offener Expositionen, auch mit Risikoentscheidung (LH-FA-10.a) | `cause`, `risk_accepted` |
| `SPEC-104` | `net.exposure.oldest_age` | Alter der ältesten offenen Exposition in Sekunden | `cause` |
| `SPEC-141` | `net.order.open` | Zahl offener Aufträge | `target_kind`, `state`, `order_kind` |
| `SPEC-142` | `net.order.oldest_age` | Alter des ältesten offenen Auftrags in Sekunden (`SPEC-135`) | `target_kind`, `state`, `order_kind` |
| `SPEC-143` | `net.derivation.pending` | Zahl der ausstehenden Ableitungen und Löschvorgaben (LH-FA-10.c, „Rückstände“) | `pending_kind` |
| `SPEC-144` | `net.derivation.duration` | Verteilung der Dauer einer Ableitung in Sekunden (`SPEC-135`) | — |
| `SPEC-145` | `net.grant.expiry_delay` | Verteilung der Zeit bis zur Erkennung einer abgelaufenen Freigabe in Sekunden (`SPEC-135`) | — |
| `SPEC-146` | `net.removal.start_delay` | Verteilung der Zeit bis zur Übergabe eines Entzugs in Sekunden (`SPEC-135`) | — |
| `SPEC-147` | `net.target.duration` | Verteilung der Durchlaufzeit eines Auftrags in Sekunden (`SPEC-135`, „Externe Zieloperationen“) | `target_kind`, `order_kind`, `result`, `interrupted` |
| `SPEC-159` | `net.target.call_time` | Verteilung der Zeit am Ziel je abgeschlossenem Auftrag in Sekunden, allein aus vollständigen Zeiten (`SPEC-135`, „Externe Zieloperationen“) | `target_kind`, `order_kind`, `result` |
| `SPEC-148` | `net.deviation.open` | Zahl nicht entschiedener Abweichungen (LH-FA-09.b) | `target_kind` |
| `SPEC-149` | `net.inventory.oldest_age` | Größter Wert von `driftDetection` über alle Bindungen in Sekunden (`SPEC-135`) | `target_kind` |
| `SPEC-150` | `net.limit.exceeded` | Zahl der Gegenstände über einer Betriebsgrenze (`SPEC-135`) | `limit` |
| `SPEC-151` | `net.work.failed` | Zahl der gescheiterten Durchläufe zeitgesteuerter Arbeit, ohne die nach LH-FA-12.a, „Gleichzeitige Arbeit“ wiederholten | `work`, `code` |
| `SPEC-152` | `net.reading.age` | Zeit seit der letzten Ermittlung der Momentwerte in Sekunden | — |
| `SPEC-156` | `net.reading.tenants_failed` | Zahl der Mandanten, deren Stand die letzte Ermittlung nicht lesen konnte | — |

- **Werte der Merkmale:** `state` und `order_kind` sind `state` und `kind` des Auftrags in der BLF (`open-iam:SPEC-675`
  Nr. 5 f)), `kind` die Art der Meldung (`SPEC-092`), `cause` ein `CauseKind` (`SPEC-091`), `result` ein `ResultKind`
  (`SPEC-093`), bei `SPEC-147` und `SPEC-159` allein `VERIFIED` oder `DISCARDED`, `limit` der Name der Grenze
  (`SPEC-135`), `code` ein Fehlercode. `pending_kind` ist `DERIVATION` oder `REMOVAL_ORDER`, `work` der feste Name der
  Arbeit; `risk_accepted` und `interrupted` sind `true` oder `false`.
- **Momentwerte** sind alle Zahlen und Alter außer `SPEC-151`, das ein Zähler ist. NET ermittelt sie mindestens alle
  `NET_ESCALATION_CHECK_INTERVAL` über alle Mandanten in `ACTIVE`; ein Abruf liest nur das letzte Ergebnis. Alter zählen
  bis zum Abruf weiter. Kann NET einen Mandanten nicht lesen, geht dessen letzter Stand ein, und `SPEC-156` zählt ihn;
  die übrigen ermittelt es neu. Kommt keine Ermittlung zustande, bleibt das letzte Ergebnis stehen, und `SPEC-152`
  steigt. Ohne erste Ermittlung liefert NET keinen Wert, nie 0.
- Arbeiten mehrere Prozesse, meldet jeder denselben Bestand. Momentwerte dürfen deshalb nicht über Prozesse summiert
  werden; Verteilungen und Zähler meldet nur der Prozess, der den Vorgang ausführt.

**Spans** (`SPEC-153`): Je Aufruf der Anwendungsports, je Ableitung, Umgebungsabfrage, Zustellung einer Meldung und
Durchlauf zeitgesteuerter Arbeit entsteht ein Span `net.<vorgang>` mit `correlation_id`, `tenant_id`, `operation` und
`result`. Er gehört zum laufenden Trace des Aufrufers; Arbeit ohne Aufruf beginnt einen neuen. Für Inhalte gilt
`SPEC-140`.

## 6. Externe Verträge

| ID | System | Version | Vertrag |
| --- | --- | --- | --- |
| `SPEC-012` | `blf-provisioning-api` | open-iam `5628359d7` | `open-iam:SPEC-674` bis `open-iam:SPEC-682` |
| `SPEC-039` | `blf-api` | open-iam `5628359d7` | `open-iam:SPEC-062` (Versionsangabe), `open-iam:SPEC-1013` und `open-iam:SPEC-411` (Ablage außerhalb der Datenhaltung), `open-iam:SPEC-354` (Kennung der Installation), `open-iam:SPEC-301` (gesperrter Mandant), `open-iam:SPEC-253` (Typen), `open-iam:SPEC-348` (Personen), `open-iam:SPEC-357` (Zuordnung des Betreibers), `open-iam:SPEC-428` (Initialisierung), `open-iam:SPEC-446` (Datensätze), `open-iam:SPEC-119` (Entscheidung über Aufträge, verlorene Lease), `open-iam:SPEC-267` und `open-iam:SPEC-1005` (Absicherung der Verbindung), `open-iam:SPEC-1008` (Metrik der verlorenen Lease), `open-iam:SPEC-455` (Telemetrie), `open-iam:SPEC-123`, `open-iam:SPEC-481`, `open-iam:SPEC-482` (Audit) |

Der Vertrag ist spezifiziert, aber noch nicht als Artefakt veröffentlicht. Der Stand ist der open-iam-Commit, gegen den
diese Spezifikation geschrieben ist; Nummern und Abschnitte der zitierten Kennungen gelten für diesen Stand. Ein
neuerer Stand wird vor Übernahme gegen alle `open-iam:`-Zitate dieser Datei gehalten. Bis zur Veröffentlichung kann NET
keinen Auftrag über einen Adapter ausführen (LH-RB-02).

**Eigene Datensätze.** NET führt sie über `ModuleWorkspace` in eigenen Tabellen und schreibt sie in derselben
Transaktion wie die Bedarfe (`open-iam:SPEC-446` Nr. 7). Einen anderen Weg zur Datenhaltung nutzt es nicht.

**Fehlende Zusagen.** Fehlt dem Vertrag eine Fähigkeit, steht sie hier mit der Folge bis zu ihrer Zusage; NET ersetzt
sie nicht durch eine eigene Auftragslogik (LH-FA-12). Am genannten Stand fehlt keine.

**Erfüllte Zusagen.** Der Vertrag trägt diese Fähigkeiten am genannten Stand.

| ID | Fähigkeit | Getragen durch |
| --- | --- | --- |
| `SPEC-020` | Bindung lesen; Ressourcen, Sperren und Aufträge je Bindung auflisten | `open-iam:SPEC-675` Nr. 5 f) |
| `SPEC-021` | Wechsel des Connectors mit geänderten Klassen | `open-iam:SPEC-675` Nr. 7 |
| `SPEC-022` | Start der Installation ohne den Connector einer `ACTIVE` Bindung | `open-iam:SPEC-675` Nr. 3 b) |
| `SPEC-023` | Erweiternde Aufträge je Bindung zurückhalten und fortsetzen, mit mehreren unabhängigen Gründen | `open-iam:SPEC-677` Nr. 6 |
| `SPEC-024` | Entfernen als erweiternd einstufen; Regel ohne offene Zwischenphase ersetzen | `open-iam:SPEC-675` Nr. 1, `open-iam:SPEC-677` Nr. 1 |
| `SPEC-026` | Eigene Datensätze einer externen Fachdomäne in der Transaktion der Bedarfe | `open-iam:SPEC-446` Nr. 7 |
| `SPEC-027` | Verwaltungsbereich aus mehreren Teilen | `open-iam:SPEC-675` Nr. 3 |
| `SPEC-028` | Prüfwert der freigegebenen Bindungskonfiguration | `open-iam:SPEC-675` Nr. 3 b), `open-iam:SPEC-678` Nr. 1 |
| `SPEC-029` | Vertragsmodul der eigenen Fachdomäne als erlaubte Abhängigkeit eines Connectors | `open-iam:SPEC-674` Nr. 1 a) |
| `SPEC-030` | Ablage der BLF außerhalb des Restore-Bereichs auch für Einträge externer Fachdomänen, ohne dass ein Lesefehler nach dem Start andere aufhält | `open-iam:SPEC-1013`, `open-iam:SPEC-446` Nr. 7 f) |
| `SPEC-031` | Löschauftrag aus einer nachträglich erteilten Löschvorgabe | `open-iam:SPEC-675` Nr. 2 c) |
| `SPEC-032` | Erweiternde Aufträge ab dem Start zurückhalten, auch ohne `RestoreNotice` | `open-iam:SPEC-674` Nr. 3 e), `open-iam:SPEC-677` Nr. 6 f) |
| `SPEC-034` | Eigene Objekte im Ziel, die der Bestand der BLF nicht kennt, einzeln nennen und entfernen, außer in geteilten Bereichen | `open-iam:SPEC-679` Nr. 1, `open-iam:SPEC-675` Nr. 4 d) |
| `SPEC-035` | Stilllegung einer Bindung | `open-iam:SPEC-675` Nr. 7 e) |
| `SPEC-036` | Bedarf, der nur deaktiviert oder einzelne Einträge entzieht | `open-iam:SPEC-675` Nr. 2 |
| `SPEC-042` | Schutz der bisherigen Objekte bei der Freigabe einer neuen `connectorVersion` | `open-iam:SPEC-675` Nr. 5 b), `open-iam:SPEC-677` Nr. 4 |
| `SPEC-045` | Grund des Adapters, Zahl der Versuche und Beginn des Wartens in der Lesesicht eines offenen Auftrags | `open-iam:SPEC-675` Nr. 5 f) |
| `SPEC-088` | Meldung, dass eine geführte Ressource Inhalte trägt, die ihre Klasse nicht deklariert | `open-iam:SPEC-678` Nr. 1, `open-iam:SPEC-679` Nr. 1 |
| `SPEC-090` | Eigene Datensätze in der Rückfrage zu einer Abweichung in der übergebenen Transaktion lesen und schreiben | `open-iam:SPEC-446` Nr. 7 d), `open-iam:SPEC-679` Nr. 1 |
| `SPEC-108` | `RESUME` bei jedem Code und für einen überholten Auftrag | `open-iam:SPEC-677` Nr. 5 |
| `SPEC-110` | Geltende Absicherung für TLS und SSH einer Bindung für eine eigene lesende Verbindung der Fachdomäne | `open-iam:SPEC-675` Nr. 5 g) |
| `SPEC-113` | Abweisung eines Connectors ohne `PTC-CT-29` oder `PTC-CT-30` | `open-iam:SPEC-678` Nr. 1 |
| `SPEC-115` | Vertragsfall dafür, dass ein verschwiegener betroffener Teil vor einer Anlage als nicht bestimmbar gilt | `open-iam:SPEC-678` Nr. 1, `open-iam:SPEC-682` (`PTC-CT-14`) |
| `SPEC-116` | Auftrag erst `VERIFIED`, wenn belegt ist, dass die Änderung einen Neustart des Ziels übersteht | `open-iam:SPEC-677` Nr. 4, `open-iam:SPEC-678` Nr. 1 |
| `SPEC-120` | Ohne Antwort auf eine Rückfrage wartet der Auftrag, statt verworfen zu werden, und kein Zähler steigt | `open-iam:SPEC-677` Nr. 2 h) |
| `SPEC-121` | Ergebnisse je Operation eines offenen Auftrags lesen (`results`, `outcomeUnknown`) | `open-iam:SPEC-675` Nr. 5 f) |
| `SPEC-122` | Einträge eines gelöschten Mandanten aus der Ablage entfernen | `open-iam:SPEC-1013` Nr. 8 |
| `SPEC-125` | Fehlende Bindung eines verlangten Vertrags je Fachdomäne bei der Initialisierung melden | `open-iam:SPEC-428` Nr. 1, `open-iam:SPEC-674` Nr. 3 h) |
| `SPEC-133` | Einheitliche Form für mehrere Einträge desselben Felds, in `absentEntries` und in `fields` eines Bedarfs | `open-iam:SPEC-675` Nr. 1 und Nr. 2 |
| `SPEC-155` | Je Auftrag Entstehung, erster Aufruf des Connectors, Ende und Zeit am Ziel; abgeschlossene Aufträge je Ressource lesen | `open-iam:SPEC-674` Nr. 3, `open-iam:SPEC-675` Nr. 5 f) |
| `SPEC-158` | Angabe des Connectors, ob ein leeres Feld oder eine leere Mitgliedermenge im Ziel unbeschränkt wirkt, und Abweisung einer Klasse, die dem widerspricht | `open-iam:SPEC-678` Nr. 2, `open-iam:SPEC-675` Nr. 5 a) und b) |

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
| 2026-12-23 | Umgebungssperre, Schreibverantwortung und auswertbare Einschränkungen ergänzt   |
| 2026-12-23 | Bindungskonfiguration, geteilte Bereiche und fehlende BLF-Zusagen ausgewiesen   |
| 2026-12-23 | Fehlende Zusage für eigene Datensätze ausgewiesen (`SPEC-026`)                  |
| 2026-12-23 | Vorschau, Notfallentzug, Entfall, Fremdbestand und Restore-Abgleich festgelegt  |
| 2026-12-23 | Abgleich auf alle Verengungen erweitert, ein `container` je Bindung             |
| 2026-12-23 | Restore-Prüfung je Mandant mit Verengungsprotokoll, ausstehender Entfall        |
| 2026-12-23 | Schutzmaßnahmen und Bindungen in der Restore-Prüfung, Vergleich ohne Fehlalarm  |
| 2026-12-23 | Löschvorgabe nach der Schutzmaßnahme, Prüfung des Ziels nach einem Restore      |
| 2026-12-23 | Abgleich mit dem BLF-Vertrag: Zurückhalten, Teile, Fassungen, Ablösung          |
| 2026-12-23 | Bindungsnachweis je Fassung, Abgleich der Ursachen, Schutz beim Notfallentzug   |
| 2026-12-23 | Freigabe über `approvedVersion`, Entzug einzelner Inhalte, gescheiterte Entzüge |
| 2026-12-23 | Nicht nachgewiesene Operationen, ungeklärtes Fehlen, Frist für offene Entzüge   |
| 2026-12-23 | Kein Zugriff ohne nachgewiesenen Entzug, fehlende Regel als offene Exposition   |
| 2026-12-23 | Gesicherter Entzug je Klasse, eigene Ursache zum Zurückhalten                   |
| 2026-12-23 | Abgewiesene Bedarfe nachholen, Isolation trotz ruhender Erweiterungen           |
| 2026-12-23 | Voraussetzungen der neutralen Anlage, Grenzen des Entzugs zur Isolation         |
| 2026-12-23 | Ausführbarkeit, gesicherter Entzug und Nachholen an einer Stelle (`SPEC-047`)   |
| 2026-12-23 | Ursache offener Aufträge, verlorene Kennung, Stilllegung mit Rest               |
| 2026-12-24 | Zuordnungen, ihre Quellen, Prüfung und Auflösung von Berechtigungen           |
| 2026-12-24 | Antrag, Genehmigungspolitik, Geltung und Rezertifizierung von Freigaben         |
| 2026-12-24 | Zeitgrenzen je Adapter und Bindung, Abgleich mit dem Stand des BLF-Vertrags     |
| 2026-12-24 | Bestandsläufe, Umgang mit Abweichungen und Isolationsaussage                  |
| 2026-12-24 | Offene Exposition, Eskalation, Betriebssicht und Auditnachweise                 |
| 2026-12-24 | Schreiben und Entziehen nur mit Nachweis der Zeitgrenze                         |
| 2026-12-24 | Absicherung der Verbindung je Bindung, Verwerfen ohne Verlust eines Entzugs     |
| 2026-12-24 | Nicht deklarierte Inhalte, Befund in der Rückfrage, `RESUME` ohne Abweisung     |
| 2026-12-24 | Absicherung der Umgebungsabfrage aus der BLF, Folge fehlender Nachweise dazu    |
| 2026-12-24 | Belegtes Leserecht des Connectors durch die BLF, eigene Regel für den Rest      |
| 2026-12-25 | Entzug erst mit dauerhaft gespeicherter Wirkung beendet, betroffene Teile belegt  |
| 2026-12-25 | Umsetzungsstand, unklarer Ausgang und Änderung in Stufen                       |
| 2026-12-25 | Umsetzung als Regel im Ziel, Zusammensetzen einer Installation                |
| 2026-12-25 | Zielabbildung, Kundenregeln und Rangfolge, Rollen der Felder im Netzwerkprofil   |
| 2026-12-25 | Verengungsprotokoll in der Ablage der BLF, Teilwirkung je Operation, Störung der Rückfrage |
| 2026-12-25 | Mehrere Einträge je Feld, Entzug ohne Öffnung |
| 2026-12-25 | Betriebsgrenzen, simuliertes Ziel, Vertragsfälle, Nachweise, Veröffentlichung, Telemetrie |
| 2026-12-25 | Grenzwerte und Lastprofil für ein Release |
| 2026-12-25 | Wirkung leerer Felder aus der Angabe des Connectors |
| 2026-12-26 | Zeiten und Endzustand abgeschlossener Aufträge aus der Lesesicht der BLF |
