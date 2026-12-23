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

### LH-FA-03.a — Vorschau vor der Aktivierung einer Regel

**Eingabe:** eine geprüfte neue Version einer Regel, Priorität oder Zielabbildung und die genehmigten Freigaben, auch
die noch nicht gültigen. **Ausgabe:** die aktivierte Version oder eine Abweisung. **Schritte:**

1. NET leitet mit der geltenden und mit der neuen Version ab, welchen Zugriff jede Freigabe für sich allein begründet,
   und dazu den zusammengeführten Sollzustand. Es zeichnet nichts davon auf.
2. Es vergleicht beide Ableitungen und nennt die betroffenen Freigaben und jede Erweiterung. Eine Erweiterung liegt vor,
   wenn der Zugriff einer einzelnen Freigabe oder der zusammengeführte Sollzustand wächst, auch wenn eine andere
   Freigabe den neuen Bereich schon abdeckt.
3. Ohne Erweiterung wird die Version aktiviert. Mit Erweiterung braucht sie die dafür vorgeschriebene Genehmigung.
4. Haben sich Freigaben oder Zuordnungen seit Schritt 1 geändert, beginnt das Verfahren vor der Aktivierung neu.

**Komplexität:** linear in der Zahl der betroffenen Freigaben, **Fehlermodi:** Ist die Wirkung nicht bestimmbar, wird
die Version nicht aktiviert.

### LH-FA-04.a — Notfallentzug

**Eingabe:** eine Freigabe oder Ressource und die Anordnung einer dafür berechtigten Person. **Ausgabe:** die beendete
Freigabe und eine Schutzmaßnahme. **Schritte:**

1. NET prüft die Berechtigung, gibt der Anordnung eine zufällige Kennung und auditiert sie. Eine Anordnung kann auch
   eine Ressource nennen, die es noch nicht gibt.
2. Es beendet die Freigabe, lässt deren Bedarfe entfallen und erfasst in derselben Transaktion einen Bedarf mit
   `protective = true` (`open-iam:SPEC-676` Nr. 3), auch wenn für die Ressource ein Konflikt besteht. Seine `priority`
   liegt über der jedes anderen Bedarfs; Kundenregeln können diesen Wert nicht vergeben. Je Ressource führt NET
   höchstens einen solchen Bedarf und fasst mehrere Anordnungen darin zusammen.
3. Unmittelbar nach dieser Transaktion erteilt NET für jede Ressource, die ganz entfernt werden soll, die Löschvorgabe
   über `releaseRemoval` (`SPEC-031`). Eine früher erteilte genügt nicht. Scheitert der Aufruf oder bricht NET vorher
   ab, wiederholt es ihn, auch nach einem Neustart, bis er gelungen ist. Eine Einschränkung einzelner Inhalte braucht
   keine Löschvorgabe.
4. Der Zugriff gilt als offen, bis der Entzug verifiziert ist. Hält die BLF die Schutzmaßnahme auf, eskaliert NET
   (LH-FA-10).
5. Eine Anordnung gilt, bis eine berechtigte Person sie aufhebt. Verlangt eine gültige Freigabe, was die Anordnung
   einschränkt, ist die Aufhebung eine Erweiterung und braucht die Genehmigung nach LH-FA-04. Bei jeder neuen Freigabe
   für die Ressource zeigt NET, dass die Schutzmaßnahme sie aufhält.

**Komplexität:** linear in der Zahl der betroffenen Ressourcen, **Fehlermodi:** Ohne Berechtigung ändert sich nichts.

### LH-FA-05.a — Aufzeichnen und Entfall von Bedarfen

**Eingabe:** eine geänderte, beendete oder neue Freigabe. **Ausgabe:** erfasste und entfallene Bedarfe. **Schritte:**

1. NET leitet die Bedarfe ab und prüft jeden nach LH-FA-13.a, Schritt 6. Ein abgewiesener Bedarf wird nicht
   aufgezeichnet. Die Genehmigung bleibt bestehen, und der Gesamtstatus weist sie als nicht umgesetzt aus.
2. Verliert eine Ressource ihren letzten Bedarf, erteilt NET zuerst die Löschvorgabe über `releaseRemoval` in einer
   eigenen Transaktion. Sie wirkt nicht, solange ein Bedarf die Ressource verlangt.
3. NET zeichnet die fachliche Änderung, die neuen und die entfallenen Bedarfe in einer Transaktion auf. Ein Entzug wird
   auch aufgezeichnet, wenn ein anderer Bedarf derselben Ableitung abgewiesen wurde. Änderungen an derselben Ressource
   laufen nacheinander. Stellt sich erst hier heraus, dass eine Ressource ohne Löschvorgabe ihren letzten Bedarf
   verliert, etwa weil eine zweite Freigabe gleichzeitig endet, bricht NET die Transaktion ab und beginnt mit Schritt 2.

**Ausstehender Entfall:** Kann NET die Löschvorgabe nicht erteilen, weil sie scheitert oder die BLF vor dem Ende der
Initialisierung noch keine Aufrufe annimmt (`open-iam:SPEC-428` Nr. 2), endet die Freigabe trotzdem sofort.
`ReleaseCheck` bestätigt sie nicht mehr. Der Entfall des letzten Bedarfs steht dann aus: NET übergibt ihn der BLF noch
nicht, zeigt den Zugriff als offene Exposition und wiederholt die Schritte 2 und 3, bis beide gelungen sind.

**Vollständigkeitsbeleg:** Nach der ersten Inbetriebnahme und nach jeder unvollständigen Ermittlung übergibt NET alle
Bedarfe eines Mandanten in einer Transaktion. Bis dahin hält die BLF Entfernungen zurück (`open-iam:SPEC-676` Nr. 1 a)
und e)); NET zeigt sie als offen.

- Übergeben werden alle Bedarfe, die NET aufgezeichnet und nicht als entfallen übergeben hat, dazu die nachgewiesenen
  Entfälle. Das schließt Schutzmaßnahmen, ausstehende Entfälle und Bedarfe ein, die NET heute abweisen würde.
- Entsteht kein Beleg, weil die Menge der BLF abweicht, übergibt NET die Bedarfe je Ressource (`open-iam:SPEC-676`
  Nr. 1 a) (2)). So hält eine Abweichung nur die Entfernungen ihrer eigenen Ressource auf. NET meldet diese Ressource
  und eskaliert (LH-FA-10).

**Verwaiste Ressource:** Eine eigene Ressource, zu der es keine Freigabe gibt, meldet die BLF mit `ORPHANED`. Das
geschieht etwa nach einem Restore, wenn die Freigabe erst nach der Sicherung entstand. NET zeigt den Zugriff als offene
Exposition und eskaliert (LH-FA-10), bis die Ressource entfernt ist.

- **Mit `resourceId`:** Die Ressource steht im Bestand der BLF. NET erteilt die Löschvorgabe, in einem ungeprüften
  Mandanten erst nach der Bestätigung (LH-FA-11.a). Solange daraus kein Löschauftrag zugesagt ist (`SPEC-031`), entfernt
  der Betreiber die Regel im Ziel.
- **Ohne `resourceId`:** Die Ressource wurde erst nach der Sicherung angelegt. NET kann sie weder benennen noch
  entfernen (`SPEC-034`). Der Betreiber prüft das Ziel und entfernt dort, was keine Freigabe hat
  (LH-FA-11.a, Schritt 5).
- Kann das Ziel eigene Regeln nicht kennzeichnen, erscheint sie als Fremdbestand (LH-FA-08.a).

**Komplexität:** linear in der Zahl der betroffenen Bedarfe, beim Aufbau in der aller Bedarfe des Mandanten,
**Fehlermodi:** Ein ausstehender Entfall bleibt sichtbar und wird eskaliert (LH-FA-10), bis er übergeben ist.

### LH-FA-08.a — Umgang mit Fremdbestand

**Eingabe:** eine fremde Ressource aus einem Bestandslauf. **Ausgabe:** eine Meldung. **Schritte:**

1. NET meldet die Ressource mit Bindung und Zeitpunkt der Beobachtung und ändert sie nicht.
2. Eine Übernahme bietet NET nicht an: Es ruft `adopt` nicht auf, und `ProvisioningAuthority` verweigert `ADOPT`.

**Komplexität:** linear in der Zahl der gelesenen Ressourcen, **Fehlermodi:** Aus einem unvollständigen Lauf folgt keine
Aussage über fehlende Ressourcen (LH-FA-09).

### LH-FA-11.a — Abgleich mit Verengungen nach einem Restore

**Eingabe:** die Datenhaltung eines Mandanten und sein **Verengungsprotokoll**, das außerhalb des Restore-Bereichs liegt
(`SPEC-033`). **Ausgabe:** ein geprüfter Mandant oder zurückgehaltene Erweiterungen.

Eine **Verengung** ist:

- das vorzeitige Ende einer Freigabe;
- jede verengende Änderung einer Freigabe, Regel, Priorität, Zielabbildung oder Zuordnung;
- eine Schutzmaßnahme (LH-FA-04.a);
- die Sperre oder Stilllegung einer Zielbindung durch NET, der Entzug ihrer Schreibverantwortung, jede Änderung ihrer
  Bindungskonfiguration (`SPEC-018`) und jeder Beginn von `confirmationRequired` (`SPEC-004`).

Eine Änderung, die zugleich erweitert, etwa eine ausgetauschte Adresse, zählt mit, ebenso jede, bei der sich eine
Verengung nicht ausschließen lässt. Der Ablauf einer Freigabe zählt nicht, weil sein Zeitpunkt schon in den Daten steht.

**Schritte:**

1. **Festhalten.** Jede Verengung schreibt in ihrer Transaktion einen Eintrag in die Datenhaltung. Sperrt NET eine
   Bindung oder legt es sie still, führt die BLF die Transaktion. NET schreibt den Eintrag dann vorher in einer eigenen.
   Nach der Sperre oder Stilllegung vermerkt NET am Eintrag, dass sie vollzogen ist. Fehlt der Vermerk beim Start, etwa
   nach einem Abbruch oder einem Restore, holt NET sie nach. Bis dahin ruhen die erweiternden Aufträge dieser Bindung.
   Scheitert das Nachholen, wiederholt NET es und eskaliert (LH-FA-10). Ohne Sperre oder Stilllegung erledigt ist der
   Eintrag nur in zwei Fällen: Die BLF lehnt eine Stilllegung ab, weil die Bindung noch genutzt wird, oder eine
   berechtigte Person hat die Bindung danach erneut freigegeben (LH-FA-13.a, Schritt 5). NET vermerkt das am Eintrag.
2. **Übertragen.** Nach dem Commit überträgt NET den Eintrag in das Protokoll, wiederholt das bis zum Erfolg und
   vermerkt ihn dann als übertragen. Die Verengung wirkt unabhängig davon; einen Rückstand meldet NET.
3. **Vergleichen.** Bei jeder Initialisierung vergleicht NET je Mandant Datenhaltung und Protokoll. Einträge, die älter
   als die Aufbewahrungsfrist des Protokolls sind, bleiben außer Betracht. NET liest zuerst die als übertragen geführten
   Einträge der Datenhaltung, dann das Protokoll und zuletzt alle Einträge der Datenhaltung. Eine Übertragung durch eine
   andere laufende Instanz gilt so nicht als Abweichung. Eine gefundene Abweichung zählt erst, wenn ein danach
   begonnener zweiter Vergleich sie ebenfalls findet. Der Mandant ist **ungeprüft**, wenn eine Bedingung zutrifft:
   - Der Betreiber hat einen Restore angegeben (`RestoreNotice`), der für den Mandanten noch nicht bestätigt ist.
   - Das Protokoll enthält einen Eintrag, den die Datenhaltung nicht kennt.
   - Dem Protokoll fehlt ein Eintrag, den die Datenhaltung als übertragen führt.
   - Das Protokoll ist nicht lesbar.
   - Eine frühere Initialisierung hat ihn als ungeprüft festgestellt, und Schritt 5 steht noch aus. War allein das
     Protokoll nicht lesbar, genügt statt Schritt 5 ein späterer Vergleich ohne Befund, auch im laufenden Betrieb.
4. **Zurückhalten.** Ab jedem Start ruhen die erweiternden Aufträge aller Zielbindungen (`SPEC-023`, `SPEC-032`). Ist
   der Mandant nach dem Vergleich geprüft, beendet NET diesen Grund. Sonst besteht er, bis der Mandant durch Schritt 5
   oder einen späteren Vergleich nach Schritt 3 geprüft ist. Entzüge laufen weiter. NET zeichnet Entscheidungen und
   Bedarfe weiter auf; ihre Erweiterungen warten. Eine gültige Freigabe, deren vorzeitiges Ende ein Eintrag dieser
   Installation belegt, beendet NET selbst nach LH-FA-05.a. Ein Eintrag mit fremder `installationId` beendet nichts;
   über ihn entscheidet eine Person in Schritt 5. Die Umgebungssperre (LH-FA-13.a, Schritt 7) ist ein eigener Grund;
   endet der eine, wirkt der andere weiter.
5. **Prüfen und bestätigen.** NET legt einer berechtigten Person den Bestand des Mandanten vor, dazu jeden Eintrag, den
   die Datenhaltung nicht kennt, die verwaisten Ressourcen und den Hinweis, dass zuletzt nicht übertragene Verengungen
   fehlen können.
   - Zu jedem unbekannten Eintrag verengt oder beendet die Person das Objekt neu, oder sie behält den
     wiederhergestellten Umfang bei. Beibehalten ist eine Erweiterung und braucht die Genehmigung nach LH-FA-03 oder
     LH-FA-04, bei einer Zielbindung die Freigabe nach LH-FA-13.a.
   - Fehlt eine belegte Schutzmaßnahme im wiederhergestellten Stand, ordnet die Person sie neu an, auch für eine noch
     nicht vorhandene Ressource, oder sie hebt sie auf. Welche Ressource gemeint war, sagt der Eintrag nicht. Die
     Aufhebung braucht deshalb immer die Genehmigung nach LH-FA-04.
   - Kein eigener Entscheid ist nötig, wenn die Datenhaltung ein anderes Objekt nicht enthält, wenn NET die Freigabe
     nach Schritt 4 beendet hat oder wenn eine Quelle die Zuordnung verengt hatte (`origin = SOURCE`) und sie nach
     dieser Initialisierung neu geliefert hat.
   - Der Betreiber weist je Zielbindung nach, dass er im Ziel geprüft hat, was seit der Sicherung angelegt wurde. NET
     zeigt dazu, wie viele eigene Objekte ohne `resourceId` die Bestandsaufnahme meldet (`SPEC-034`). Ohne diesen
     Nachweis scheitert die Bestätigung.
   - Mit der Bestätigung des ganzen Bestands übernimmt NET in einer Transaktion die unbekannten Einträge in die
     Datenhaltung, stellt fehlende Einträge des Protokolls zur erneuten Übertragung an, beendet den ungeprüften Zustand
     und auditiert das. Sie scheitert, solange ein unbekannter Eintrag nicht entschieden ist, auch wenn er erst nach der
     Vorlage hinzukam. Andere Änderungen seit der Vorlage hindern sie nicht, weil jede ihr eigenes Verfahren durchläuft.
6. **Restore-Sperre.** `ProvisioningAuthority` erlaubt einer berechtigten Person die Freigabe (`RESTORE_RELEASE`,
   `open-iam:SPEC-680` Nr. 3) erst, wenn der Mandant geprüft ist. NET meldet der BLF keine Einschränkung als belegt
   (`RestrictionLedger`), damit kein erweiternder Auftrag vor dieser Freigabe läuft.

**Komplexität:** linear in der Zahl der Einträge innerhalb der Aufbewahrungsfrist, **Fehlermodi:** Ist das Protokoll
nicht lesbar, läuft die Initialisierung weiter, und NET meldet den Zustand. Bestätigen lässt sich ein Mandant nur mit
lesbarem Protokoll. Ist es endgültig verloren, stellt der Betreiber ein leeres bereit; danach gilt Schritt 5.

**Grenzen:** Der Betreiber muss jeden Restore angeben und das Protokoll getrennt von der Datenhaltung sichern. Einen
nicht angegebenen Restore erkennt NET nur, wenn seit der Sicherung eine Verengung übertragen wurde und das Protokoll
nicht mit zurückgesetzt ist. Jede Installation braucht einen eigenen Speicher für ihr Protokoll, auch eine
Testinstallation aus einer Kopie der Datenhaltung. Die Aufbewahrungsfrist muss länger sein als das Alter jeder
Sicherung, die noch eingespielt werden kann.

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
3. **Bindung vorlegen.** NET legt die Bindung über `proposeBinding` (`open-iam:SPEC-675` Nr. 5) mit der Fachdomäne `net`
   vor und führt zu ihr den Bindungsnachweis (`SPEC-004`). Die `bindingId` vergibt NET; sie enthält keine Angaben über
   Ziel oder Netz. Eine vorgelegte Bindung schreibt nicht. Zur Vorlage gehört der Nachweis des Betreibers, dass er für
   den Verwaltungsbereich exklusiv oder koordiniert schreibt, auch gegenüber anderen Installationen und externen
   Verwaltungsinstanzen (LH-FA-08). Kann das Entfernen einer Regel im Ziel Zugriff öffnen (`removalMayExpose` in
   `SPEC-001`), weist NET die Vorlage mit `REMOVAL_EFFECT_NOT_SUPPORTED` ab, solange der BLF-Vertrag diesen Fall nicht
   trägt (`SPEC-024`).
4. **Eignungsprüfung.** NET liest die Zielumgebung über die Umgebungsabfrage und prüft jede verlangte Fähigkeit nach
   `SPEC-003`. Ein Nachweis zählt nur, wenn er auf die eingebundene `connectorId` und `connectorVersion`, die eben
   gelesene Zielumgebung und den Prüfwert der geprüften Bindungskonfiguration (`SPEC-018`) lautet. Für die Garantien des
   `ConnectorDescriptor` gilt die gleiche Regel nach `open-iam:SPEC-678` Nr. 2; die Nachweise dazu übergibt der
   Consumer der BLF-Komposition.
5. **Freigabe.** Erst nach bestandener Eignungsprüfung und mit gültigem Nachweis der Schreibverantwortung, sonst
   `WRITE_RESPONSIBILITY_NOT_EVIDENCED`, ruft NET `approveBinding` im Sicherheitskontext der freigebenden Person auf.
   Die BLF prüft dabei die Überschneidung (`BINDING_OVERLAP`), das Vier-Augen-Prinzip und die
   eingebundene Connector-Identität und -Version (`open-iam:SPEC-675` Nr. 5 b)); diese beiden führt allein die
   BLF-Bindung. NET hält im Bindungsnachweis die bei der Eignungsprüfung gelesene Zielumgebung und die geprüfte
   Bindungskonfiguration als freigegeben fest. Ist die Lesung dabei älter als `NET_ENVIRONMENT_MAX_AGE` (`SPEC-017`)
   oder der Bindungsnachweis inzwischen geändert, wiederholt NET zuerst Schritt 4. Solange der BLF-Vertrag die
   Umgebungssperre aus Schritt 7 nicht trägt (`SPEC-023`, `SPEC-032`), gibt NET keine Bindung frei.
6. **Betrieb.** Aufträge adressieren Zielressourcen über `ResourceRef` (`open-iam:SPEC-675` Nr. 2). Gleiche
   `externalKey` in verschiedenen Bindungen ohne gemeinsame `coordinationRef` bezeichnen verschiedene Ressourcen; bei
   gemeinsamer `coordinationRef` trägt der Koordinationsnachweis nach LH-FA-08 die Zuordnung.
   - **Prüfung eines Bedarfs.** Bevor NET einen Bedarf aufzeichnet, prüft es ihn gegen Bindung und Netzwerkprofil. Er
     darf nur Fähigkeiten nutzen, die die Bindung verlangt und die damit nachgewiesen sind; ein IPv6-Bedarf braucht
     also `ADDRESS_FAMILY_IPV6` in `requiredCapabilities`. Sonst gilt `CAPABILITY_NOT_EVIDENCED`. Trifft eine
     Einschränkung des Profils zu (`SPEC-001`), gilt `PARAMETER_NOT_SUPPORTED`. In beiden Fällen zeichnet NET den Bedarf
     nicht auf.
   - **Entfernen.** Entfällt der letzte Bedarf einer Ressource durch Entzug, Ablauf oder ausbleibende Rezertifizierung,
     ist das die Löschvorgabe für diese Ressource. NET erteilt sie über `releaseRemoval`, bevor es den Entfall
     aufzeichnet; ohne sie entsteht kein Löschauftrag (`open-iam:SPEC-675` Nr. 2 b)). Die Ressourcenklassen von NET
     tragen dafür `onLastDemand = REMOVE` und ein freigegebenes `DELETE`. Den Vollständigkeitsbeleg stellt NET durch
     den Aufbau aus seinem eigenen Bestand her (`open-iam:SPEC-676` Nr. 1 a)).
   - **Ändern.** Verlangt eine Änderung mehrere Ressourcen, zeichnet NET sie nur auf, wenn kein Zwischenzustand mehr
     Zugriff erlaubt als der alte oder der neue Sollzustand und kein weiter gültiger Bedarf seine Wirkung verliert.
     Sonst meldet NET sie als nicht sicher ausführbar (LH-FA-05, LH-FA-06).
7. **Neubewertung der Zielumgebung.** NET liest die Zielumgebung jeder `ACTIVE` Bindung nach jedem Prozessstart, bei
   jedem Bestands- und Driftlauf (LH-FA-09) und so oft, dass die letzte Lesung nie älter als
   `NET_ENVIRONMENT_MAX_AGE` wird. Die Umgebung ist **belegt**, wenn alle Bedingungen gelten:
   - Die letzte Lesung war erfolgreich, stammt aus der Zeit nach dem Start des Prozesses und ist nicht älter als
     `NET_ENVIRONMENT_MAX_AGE`.
   - Sie stimmt mit der freigegebenen Zielumgebung überein.
   - Es steht keine Bestätigung nach Schritt 8 aus (`confirmationRequired` in `SPEC-004`).

   Ist sie nicht belegt, gilt die **Umgebungssperre** der Bindung:
   - Die Isolationsaussage der Bindung ist nicht mehr aktuell (LH-FA-07). NET zeigt sie nur mit dem Zeitpunkt der
     letzten Lesung an.
   - Kein erweiternder Schreibaufruf erreicht das Ziel, auch keiner aus einer Driftkorrektur. Entzüge und verengende
     Korrekturen laufen weiter. Aufhalten und Fortsetzen der Aufträge ist Aufgabe der BLF; der Vertrag trägt das noch
     nicht (`SPEC-023`, `SPEC-032`).
   - NET zeichnet genehmigte Bedarfe und Entzüge weiter auf. `ReleaseCheck` (`open-iam:SPEC-674` Nr. 3 b)) antwortet
     allein nach der fachlichen Freigabe, weil er für eine ganze Sollversion gilt und sonst auch deren Entzüge verwürfe.
   - Die BLF-Bindung bleibt `ACTIVE`.
8. **Ende der Umgebungssperre.** War die Umgebung nur nicht lesbar oder die Lesung zu alt, endet die Sperre mit der
   nächsten Lesung, die mit der freigegebenen Zielumgebung übereinstimmt. Eine festgestellte Abweichung und ein
   abgelaufener Nachweis (`validUntil` in `SPEC-004`) setzen `confirmationRequired`. Das endet nur durch eine neue
   Eignungsprüfung nach Schritt 4 und eine auditierte Bestätigung, auch wenn eine spätere Lesung scheitert oder wieder
   der freigegebenen Umgebung entspricht. Es bestätigt eine berechtigte Person, die nicht selbst die neuen Nachweise
   vorgelegt hat, sonst `FOUR_EYES_VIOLATION`. Mit der Bestätigung gilt die dabei geprüfte Umgebung als freigegeben.
9. **Geänderte Bindungskonfiguration.** Eine Änderung nach `SPEC-018` legt eine berechtigte Person vor. Sie durchläuft
   die Eignungsprüfung nach Schritt 4 und die Prüfung der Schreibverantwortung nach Schritt 5 und wird von einer
   anderen Person freigegeben, sonst `FOUR_EYES_VIOLATION`. Bis dahin arbeitet der Adapter mit der bisher
   freigegebenen Konfiguration weiter.

**Mehrere Adapter und Instanzen:** Eine Installation bindet Adapter verschiedener `targetKind` nebeneinander ein. Ein
Adapter bedient mehrere Zielsysteminstanzen über je eigene Bindungen.

**Fehlermodi:** Abweisungen von NET tragen die Codes aus §4, Abweisungen durch `approveBinding` die der BLF. Eine
verlangte Fähigkeit wird nicht durch eine andere Ausprägung ersetzt.

**Verwaltungsbereich:** Er ist der BLF-`BindingScope` mit einem `container` je Bindung:

- Der `container` enthält jede Ressource der Bindung vollständig. Hängt eine Regel an Ports oder Interfaces, die zum
  verwalteten Bestand des Ziels gehören, ist der Bereich so groß zu wählen, dass er sie alle umfasst, notfalls die ganze
  Zielinstanz. In einem Kubernetes-Cluster ist er ein Namespace, bei nftables eine Tabelle.
- Setzen zwei Bereiche ihre Regeln an derselben Stelle durch, etwa zwei nftables-Tabellen mit Hooks an denselben
  Interfaces, gibt der Betreiber die Bereiche in seiner Zuordnung als überschneidend an (`open-iam:SPEC-675` Nr. 3 a)).
  Beide Bindungen brauchen dann eine gemeinsame `coordinationRef`.
- Mehrere Namespaces brauchen je eine eigene Bindung. Eine Bindung über eine Aufzählung von Teilen trägt der
  BLF-Vertrag nicht (`SPEC-027`).
- Der Adapter schreibt nur im `container`. Was darin einstellbar ist, etwa die Ketten und Hooks einer Tabelle, gehört
  in die Bindungskonfiguration (`SPEC-018`).

**Grenzen:**

- Zwei Zugangspunkte desselben Ziels erkennt die BLF nur anhand der Zuordnung, die der Betreiber in der Komposition
  angibt; ist die Abgrenzung nicht sicher bestimmbar, verweigert sie die Freigabe (`open-iam:SPEC-675` Nr. 3 a)).
- Andere Installationen erkennt das Framework nicht. Dafür steht allein der Nachweis der Schreibverantwortung aus
  Schritt 3, dessen Richtigkeit der Betreiber verantwortet.
- Eine Änderung der Zielumgebung bleibt höchstens für `NET_ENVIRONMENT_MAX_AGE` unerkannt; in dieser Zeit kann eine
  Erweiterung ins Ziel gelangen.
- Wie NET Vorgaben auf Ressourcenklassen und `externalKey` abbildet, legt dieser Abschnitt nicht fest.

### LH-FA-13.b — Aktualisierung und Wechsel eines Adapters

Das Verfahren gilt für eine neue Version des eingebundenen Adapters, für die Rückkehr zu einer früheren Version und für
einen anderen Adapter desselben `targetKind`, sofern er mit unveränderten Ressourcenklassen auskommt. Braucht er andere
Klassen, Felder oder `keyFields`, gibt es noch keinen Weg (`SPEC-021`); NET weist die Vorlage mit `CLASSES_CHANGED` ab.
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
   unbekannten Ausgänge sowie die Ressourcen und Eigentumsnachweise aus dem Bestand der BLF zusammen und legt sie den
   Personen aus Schritt 4 vor. Dabei wird nichts aufgehoben und nicht ins Ziel geschrieben. Die Bindung mit ihrer
   aktuellen `version` und die Auflistung je Bindung liefert noch kein BLF-Port (`SPEC-020`); NET liest dafür nicht
   an den Ports vorbei aus den Tabellen der BLF.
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

**Entzüge während der Sperre:** Auch einschränkende Aufträge schreiben während der Versionssperre nicht; danach gilt für
sie Schritt 6. Die BLF meldet jeden betroffenen Entzug als unerledigt mit `CONNECTOR_VERSION_CHANGED`. Nur eine
Schutzmaßnahme meldet sie zusätzlich mit `PROTECTIVE_MEASURE_BLOCKED` (`open-iam:SPEC-677` Nr. 2 a)). Besteht
neben der Versionssperre ein anderer Sperrgrund, trägt der Auftrag stattdessen `BINDING_NOT_ACTIVE`. Eine Überwachung
blockierter Entzüge wertet deshalb alle drei Codes aus.

**Fehlermodi:** Scheitert Schritt 1, gilt LH-FA-13.a, Schritt 2: Solange eine Bindung des Zieltyps `ACTIVE` ist, startet
die ganze Installation nicht, auch nicht für andere Adapter und Fachdomänen (`SPEC-022`). Nach einem Adapterwechsel
hilft die Rückkehr zur bisherigen Adapterversion. Hat ein Wechsel der NET-Version den Adapter ausgeschlossen, hilft nur
ein kompatibler Adapter oder die Rückkehr zur bisherigen NET-Version. Scheitert Schritt 4, bleibt die Versionssperre der
betroffenen Bindung bestehen. Besteht daneben ein anderer Sperrgrund, etwa eine manuelle Sperre oder `BINDING_OVERLAP`,
muss auch er behoben sein, bevor die BLF freigibt.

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
  removalMayExpose: Boolean, environmentKeys: List<Text>,
  unobservedPrerequisites: List<UnobservedPrerequisite>, restrictions: List<Restriction>
}
UnobservedPrerequisite { name: Text, capabilities: Set<Capability> }
Restriction {
  unsupported: PORT_RANGE | SOURCE_PORT | ANY_PORT | ADDRESS_RANGE | ANY_ADDRESS | PROTOCOL_PARAMETER | DYNAMIC_TARGET,
  protocol: Text?, addressFamily: (IPV4 | IPV6)?, direction: (INGRESS | EGRESS)?
}
```

- `targetKind` ist derselbe Wert wie im `ConnectorDescriptor`, etwa `k8s` oder `nftables`.
- `netContractVersion` hat die Form `Major.Minor` und nennt den NET-Portvertrag, gegen den der Adapter gebaut ist.
- `netCompatibility` ist ein Versionsbereich der NET-Bibliothek, etwa `>=1.2.0 <2.0.0`.
- `existingConnections` weist das Verhalten des Ziels beim Entzug aus und ist keine Zusage; `TARGET_DEPENDENT` heißt,
  dass das Verhalten von Zielkonfiguration oder Umgebung abhängt und je Bindung nachgewiesen wird.
- `environmentKeys` nennt, was ein Nachweis an die Zielumgebung bindet: die Komponenten mit ihrer Version, etwa
  `kernel` und `nftables` oder `kubernetes` und `cni`, und jede Voraussetzung, von der eine deklarierte Fähigkeit
  abhängt, mit ihrem Zustand, soweit der Adapter ihn lesen kann.
- `unobservedPrerequisites` nennt Voraussetzungen, deren Zustand der Adapter im Ziel nicht lesen kann, etwa ob das
  Netzwerk-Plugin eines Clusters die Regeln durchsetzt, und die Fähigkeiten (`SPEC-003`), die davon abhängen. Eine
  solche Fähigkeit braucht einen Nachweis für genau diese Bindung mit Ablaufzeit (`SPEC-004`).
- `removalMayExpose` ist `true`, wenn das Entfernen einer verwalteten Regel im Ziel Zugriff öffnen kann, etwa weil ein
  Workload nur isoliert ist, solange ihn eine Regel auswählt. Kann der Adapter das nicht ausschließen, gilt `true`.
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
EnvironmentSession { tenantId: TenantId, target: TargetRef, scope: BindingScope, config: BindingConfig,
                     secrets: SecretRef }
EnvironmentResult = READ { values: Map<Text, Text> } | UNREADABLE { code: ErrorCode }
```

`TargetRef` und `BindingScope` sind die der BLF (`open-iam:SPEC-675` Nr. 3), `BindingConfig` steht in `SPEC-018`. NET
bildet die `EnvironmentSession` aus der Bindung und `probeSecrets` des Bindungsnachweises (`SPEC-004`), auch für eine
noch nicht freigegebene Bindung. Die `TargetSession` der BLF mit den Schreibzugangsdaten erhält die Umgebungsabfrage
nie.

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
  bindingId: Text, targetKind: Text, requiredCapabilities: Set<Capability>,
  probeSecrets: SecretRef, writeSecrets: SecretRef, writeResponsibility: WriteResponsibility?,
  approvedConfig: BindingConfig?, approvedEnvironment: Map<Text, Text>?,
  lastReading: EnvironmentReading?, confirmationRequired: Boolean,
  evidence: List<Evidence>, version: Long
}
EnvironmentReading { startedAt: Instant, result: MATCH | DEVIATION | UNREADABLE }
WriteResponsibility { mode: EXCLUSIVE | COORDINATED, target: TargetRef, scope: BindingScope, configDigest: Text,
                      coordinationRef: Text?, source: Text }
Evidence { capability: Capability, connectorId: Text, connectorVersion: Text, targetEnvironment: Map<Text, Text>,
           configDigest: Text, bindingId: Text?, validUntil: Instant?, source: Text }
```

- `Capability` ist ein Wert aus `SPEC-003`.
- `probeSecrets` verweist auf eine eigene technische Identität, die im Ziel nur lesen darf, `writeSecrets` auf die
  Schreibzugangsdaten, die die BLF in `TargetSession.secrets` verwendet. Sind beide Verweise gleich, weist NET die
  Vorlage mit `PROBE_SECRETS_NOT_SEPARATE` ab. Die Rechte der Identitäten im Ziel vergibt der Betreiber.
- `writeResponsibility` gilt nur, wenn `target` und `scope` denen der Bindung gleichen, `configDigest` dem
  der geprüften Konfiguration und bei `COORDINATED` auch `coordinationRef`. `source` nennt das Nachweisdokument des
  Betreibers.
- `approvedEnvironment` setzt NET bei jeder Freigabe und jeder Bestätigung (LH-FA-13.a, Schritte 5, 8 und 9),
  `approvedConfig` bei jeder Freigabe (Schritte 5 und 9). Vor der ersten Freigabe fehlen beide. Die freigegebene
  `connectorId` und `connectorVersion` stehen im BLF-`TargetBinding`.
- `lastReading` ist das Ergebnis der zuletzt **begonnenen** Lesung gegen `approvedEnvironment`; das Ergebnis einer
  früher begonnenen überschreibt es nicht. `DEVIATION` setzt `confirmationRequired` in derselben Transaktion, gleich
  welche Lesung zuletzt begann.
- `confirmationRequired` löscht nur eine Freigabe oder Bestätigung.
- Jede Änderung am Bindungsnachweis nutzt den erwarteten Stand `version` und erhöht ihn. Eine Freigabe oder Bestätigung
  auf einem überholten Stand scheitert, damit sie keine neuere Abweichung überdeckt.
- Ein `Evidence`-Eintrag zählt bei einer Eignungsprüfung nur, wenn `connectorId` und `connectorVersion` textgleich mit
  denen der eingebundenen Umsetzung sind, `targetEnvironment` gleich der eben gelesenen Zielumgebung und `configDigest`
  gleich dem der geprüften Konfiguration ist. Hängt die Fähigkeit von einer nicht lesbaren Voraussetzung ab
  (`unobservedPrerequisites`), muss er zusätzlich `bindingId` der Bindung und ein nicht abgelaufenes `validUntil`
  tragen. `source` nennt den Testlauf oder das Nachweisdokument.

### SPEC-015 — zurückgezogen

Das Aufhalten erweiternder Aufträge bei nicht belegter Zielumgebung ist Aufgabe der BLF (`SPEC-023`).

### SPEC-018 — Bindungskonfiguration

Produktspezifische Einstellungen einer Bindung, die weder Ziel, Bereich noch Zugangsdaten sind, etwa die Ketten und
Hooks einer Tabelle.

```text
BindingConfig { values: Map<Text, Text> }
BindingConfigSource { approved(tenantId: TenantId, bindingId: Text): BindingConfig? }
```

- Die Schlüssel legt der Adapter in seiner Dokumentation fest. Einen unbekannten Schlüssel oder ungültigen Wert weist er
  ab; Zugangsdaten stehen nie darin.
- `BindingConfigSource` setzt NET um. Der Consumer übergibt sie dem Connector beim Zusammensetzen der Installation. Der
  Connector liest die Konfiguration bei jedem Aufruf allein von dort und weist einen Schreibaufruf ohne freigegebene
  Konfiguration ab. Eine eigene, davon abweichende Konfiguration führt er nicht.
- `configDigest` ist der SHA-256-Wert über die nach Schlüssel sortierten Paare; Schlüssel und Wert gehen je mit ihrer
  Länge in Bytes und als UTF-8 ein.

### SPEC-033 — Eintrag des Verengungsprotokolls

Derselbe Eintrag steht in der Datenhaltung und im Protokoll außerhalb des Restore-Bereichs.

```text
NarrowingEntry {
  entryId: UUID, installationId: Text, tenantId: TenantId, objectId: Text,
  kind: GRANT | RULE | PRIORITY | MAPPING | ASSIGNMENT | PROTECTIVE_MEASURE | BINDING,
  effect: ENDED | NARROWED, origin: PERSON | SOURCE | SYSTEM, occurredAt: Instant
}
```

- `entryId` vergibt NET einmalig. Allein daran erkennt es, ob ein Eintrag bekannt ist; Versionen von Objekten taugen
  dafür nicht, weil sie nach einem Restore erneut vergeben werden.
- `installationId` ist die Kennung, die der Betreiber für die Installation vergibt; ein Restore ändert sie nicht.
- `objectId` ist die Kennung des verengten Objekts, bei `BINDING` die `bindingId`, bei `PROTECTIVE_MEASURE` die Kennung
  der Anordnung (LH-FA-04.a), die nichts über die Ressource verrät.
- `effect = ENDED` mit `kind = GRANT` belegt das vorzeitige Ende einer Freigabe.
- `origin = SOURCE` steht nur bei einer Zuordnung, die eine Lieferung ihrer vertrauenswürdigen Quelle verengt hat. Hat
  eine Person sie in Open NET verengt, gilt `PERSON`.
- Der Eintrag enthält weder Netzwerkdaten noch Angaben zu Personen (LH-QA-09).
- Die Datenhaltung führt zusätzlich, ob der Eintrag übertragen und eine Sperre oder Stilllegung vollzogen ist. Das
  Protokoll wird nur ergänzt; Einträge entfallen allein nach Ablauf der Aufbewahrungsfrist, die der Betreiber festlegt.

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
| `SPEC-008` | `CAPABILITY_NOT_EVIDENCED` | Kein passender `Evidence`-Eintrag | Keine Freigabe, Bedarf nicht aufzeichnen |
| `SPEC-009` | *zurückgezogen* | Gemeldet als `CONNECTOR_VERSION_CHANGED` der BLF (`open-iam:SPEC-681`) | — |
| `SPEC-010` | `TARGET_ENVIRONMENT_CHANGED` | Zielumgebung weicht von der freigegebenen ab | Umgebungssperre bis zur Bestätigung |
| `SPEC-011` | `TARGET_ENVIRONMENT_UNREADABLE` | Zielumgebung nicht lesbar | Keine Freigabe, Umgebungssperre |
| `SPEC-013` | `WRITE_RESPONSIBILITY_NOT_EVIDENCED` | `writeResponsibility` fehlt oder gilt nicht | Keine Freigabe |
| `SPEC-014` | `PARAMETER_NOT_SUPPORTED` | Eine `Restriction` trifft auf die Vorgabe zu | Bedarf nicht aufzeichnen |
| `SPEC-016` | `PROBE_SECRETS_NOT_SEPARATE` | `probeSecrets` gleich `writeSecrets` | Keine Vorlage |
| `SPEC-019` | `REMOVAL_EFFECT_NOT_SUPPORTED` | `removalMayExpose = true` ohne Träger in der BLF | Keine Vorlage |
| `SPEC-025` | `CLASSES_CHANGED` | Adapterwechsel mit geänderten Klassen (`SPEC-021`) | Keine Vorlage |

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

**Fehlende Zusagen.** Der Vertrag trägt am genannten Stand folgende Fähigkeiten nicht. Außer `SPEC-030` sind sie bei
open-iam angefragt. NET ersetzt sie nicht durch eine eigene Auftragslogik (LH-FA-12).

| ID | Fehlende Fähigkeit | Betroffen | Bis dahin |
| --- | --- | --- | --- |
| `SPEC-020` | Bindung lesen; Ressourcen, Sperren und Aufträge je Bindung auflisten | LH-FA-13.b, Schritte 3, 4 | Kein Adapterwechsel mit `ACTIVE` Bindung |
| `SPEC-021` | Wechsel des Connectors mit geänderten Klassen | LH-FA-13.b | Vorlage abgewiesen |
| `SPEC-022` | Start der Installation ohne den Connector einer `ACTIVE` Bindung | LH-FA-13.a, Schritt 2 | Installation startet nicht |
| `SPEC-023` | Erweiternde Aufträge je Bindung zurückhalten und fortsetzen, mit mehreren unabhängigen Gründen | LH-FA-11.a, Schritt 4; LH-FA-13.a, Schritte 7, 8 | Keine Freigabe einer Bindung |
| `SPEC-024` | Entfernen als erweiternd einstufen; Regel ohne offene Zwischenphase ersetzen | LH-FA-13.a, Schritt 3 | Vorlage abgewiesen |
| `SPEC-026` | Eigene Datensätze einer externen Fachdomäne, die nur ihre Anwendungsfälle schreiben, in der Transaktion der Bedarfe | `SPEC-004`, LH-FA-01, LH-FA-04, LH-FA-11.a | NET speichert keine eigenen Daten |
| `SPEC-027` | Verwaltungsbereich aus mehreren Teilen, mit Prüfung auf Überschneidung und allen betroffenen Teilen je Ressource | LH-FA-13.a, Verwaltungsbereich | Ein `container` je Bindung |
| `SPEC-028` | Prüfwert der freigegebenen Bindungskonfiguration führen und die tatsächlich genutzte dagegen prüfen | `SPEC-018`, LH-FA-13.a, Schritt 9 | NET führt den Prüfwert allein |
| `SPEC-029` | Vertragsmodul der eigenen Fachdomäne als erlaubte Abhängigkeit eines Connectors | `SPEC-001`, `SPEC-002`, `SPEC-018` | Vorbehalt der Klarstellung |
| `SPEC-030` | Ablage der BLF außerhalb des Restore-Bereichs auch für Einträge externer Fachdomänen, ohne dass ein Lesefehler die Initialisierung beendet | LH-FA-11.a, Schritte 2, 3 | Eigener Port für das Protokoll |
| `SPEC-031` | Löschauftrag aus einer Löschvorgabe, die erst nach dem Entfall des letzten Bedarfs oder nach dem Erfassen einer Schutzmaßnahme erteilt wird | LH-FA-04.a, Schritt 3; LH-FA-05.a, verwaiste Ressource | NET eskaliert, der Betreiber entfernt die Regel |
| `SPEC-032` | Erweiternde Aufträge ab dem Start zurückhalten, bis die Fachdomäne sie freigibt, auch ohne `RestoreNotice` | LH-FA-11.a, Schritt 4; LH-FA-13.a, Schritt 7 | Keine Freigabe einer Bindung |
| `SPEC-034` | Eigene Objekte im Ziel, die der Bestand der BLF nach einem Restore nicht kennt, einzeln nennen und entfernen | LH-FA-05.a, verwaiste Ressource; LH-FA-11.a, Schritt 5 | Der Betreiber prüft das Ziel und weist das nach |
| `SPEC-035` | Stilllegung einer Bindung | LH-FA-11.a, Schritt 1 | NET sperrt die Bindung |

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
