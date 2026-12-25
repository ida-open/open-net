# ADR-0003: Verengungen außerhalb des Restore-Bereichs festhalten

**Status:** Superseded by [ADR-0004](0004-verengungen-in-der-ablage-der-blf.md)

**Datum:** 2026-12-23

**Autor:** Claude (Architect)

**Bezug:** [`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--wiederherstellung),
[`LH-FA-01`](../../../spec/lastenheft.md#lh-fa-01--netzwerkobjekte-und-verwaltungsbereiche),
[`LH-FA-03`](../../../spec/lastenheft.md#lh-fa-03--deklarative-regeln-und-konflikte),
[`LH-FA-04`](../../../spec/lastenheft.md#lh-fa-04--governance-und-lebenszyklus),
[`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--einbettung-und-fachdomänenübergreifende-nutzung),
[`LH-QA-09`](../../../spec/lastenheft.md#lh-qa-09--schutz-von-audit-und-netzwerkmetadaten),
[ADR-0001](0001-modulschnitt-nach-nutzern.md)

**Schärft:** [`LH-FA-11.a`](../../../spec/specification.md#lh-fa-11a--abgleich-mit-verengungen-nach-einem-restore),
[`SPEC-033`](../../../spec/specification.md#spec-033--eintrag-des-verengungsprotokolls),
[`SPEC-030`](../../../spec/specification.md#6-externe-verträge),
[`ARC-008`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-021`](../../../spec/architecture.md#3-externe-abhängigkeiten),
[`ARC-022`](../../../spec/architecture.md#1-komponenten-übersicht)

**Regeln:** Baseline-Regelwerk `modul-04-adrs.md`
§Ziel-Form: ADR (MADR).

> **IDs als Markdown-Link** (klickbar zur Quelle, Baseline-Regelwerk `grundlagen-referenz-richtung.md`
> §Referenz-Richtung (SDP)).
> Der `<anker>` ist der GitHub-Heading-Slug der Ziel-Überschrift. Der
> Der Referenz-Richtungs-Gate prüft heute nur Token-Richtung, **nicht** die
> Anker-Auflösung — ein umbenannter Abschnitt rottet den Link still. Die
> anker-validierende Reifestufe löst Links auf und prüft die Anker-Existenz
> am Zielknoten.

---

## Kontext

Ein Restore setzt die Datenhaltung auf einen älteren Stand zurück. Eine danach widerrufene Freigabe gilt dort wieder,
und eine danach verengte Regel oder Zuordnung hat wieder ihren alten Umfang.
[`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--wiederherstellung) verlangt, dass eine alte Freigabe nicht unzulässig
neu eingerichtet wird, und sperrt Schreiboperationen, wenn maßgebliche Nachweise fehlen.

**Verengung** ist in
[`LH-FA-11.a`](../../../spec/specification.md#lh-fa-11a--abgleich-mit-verengungen-nach-einem-restore)
abschließend bestimmt. Dazu gehören auch Schutzmaßnahmen und Sperren einer Zielbindung.

Was die BLF beiträgt (`open-iam:SPEC-680`):

- Gibt der Betreiber den Restore bei der Initialisierung an, hält sie erweiternde Aufträge zurück, bis eine berechtigte
  Person die Sperre freigibt. Entzüge laufen weiter.
- Ohne diese Angabe gilt der Restore als Neustart, und es gibt keine Sperre.
- Nach der Freigabe arbeitet sie mit dem dann geltenden Sollzustand von Open NET. Ob etwas inzwischen verengt war, weiß
  sie nicht.

Annahmen, mit denen die Entscheidung steht und fällt:

- Ein Restore ist selten. Ein Halt aller Erweiterungen eines Mandanten, bis Personen seinen Bestand geprüft haben, ist
  dann vertretbar.
- Eine beendete Freigabe lebt nicht wieder auf. Wer den Zugriff erneut braucht, erhält eine neue Freigabe mit eigener
  Kennung.
- Open NET kann eigene Datensätze in der Transaktion seiner fachlichen Änderung schreiben
  ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)).
- Die BLF kann erweiternde Aufträge je Bindung zurückhalten
  ([`SPEC-023`](../../../spec/specification.md#6-externe-verträge)), und zwar ab dem Start und auch ohne Restore-Angabe
  ([`SPEC-032`](../../../spec/specification.md#6-externe-verträge)). Beides setzt die Spezifikation voraus, bevor Open
  NET eine Bindung freigibt.

**Bedrohungen** an der Grenze [`ARC-021`](../../../spec/architecture.md#3-externe-abhängigkeiten) und ihr Ausgang:

| Bedrohung | Ausgang |
|---|---|
| Eine Verengung war beim Datenverlust noch nicht übertragen | Restore angegeben: Der ganze Mandant wird geprüft, und die prüfende Person erfährt, dass Einträge fehlen können. Nicht angegeben: unerkannt, wenn auch keine andere Verengung seit der Sicherung übertragen wurde; getragen, weil der Betreiber jeden Restore angeben muss und der Rückstand gemeldet wird |
| Das Protokoll ist gelöscht, gekürzt oder älter als die Datenhaltung | Erkannt, weil ihm übertragene Einträge fehlen; der Mandant ist ungeprüft |
| Das Protokoll ist nicht lesbar | Der Mandant ist ungeprüft; Entzüge laufen |
| Das Protokoll enthält gefälschte Einträge oder die einer anderen Installation | Ein Eintrag kann Zugriff nur verringern oder Erweiterungen aufhalten, nie erweitern. Einträge mit fremder Kennung beenden keine Freigabe. Gefälschte mit eigener Kennung können gültige Freigaben beenden; getragen, weil dafür Schreibrecht am Speicher nötig ist, das der Betreiber allein dieser Installation gibt, und jedes Ende auditiert wird |
| Unbefugte lesen das Protokoll | Einträge enthalten nur Kennungen, Art, Herkunft und Zeitpunkt; daraus lassen sich weder Adressen, Ports noch Personen gewinnen. Erkennbar bleibt, wann und wie oft ein Mandant verengt; getragen, weil der Betreiber den Lesezugriff auf diese Installation beschränkt und die Angabe allein keinen Zugriff ermöglicht |
| Protokoll und Datenhaltung sind gemeinsam zurückgesetzt | Restore angegeben: Der ganze Mandant wird geprüft. Nicht angegeben: unerkannt; getragen, weil der Betreiber beide getrennt sichern muss |

## Entscheidung

Wir wählen **ein Protokoll aller Verengungen außerhalb des Restore-Bereichs und nach einem angegebenen oder erkannten
Restore die Prüfung des ganzen Mandanten; bis dahin ruht jede Erweiterung**.

1. **Protokoll.** Jede Verengung schreibt in ihrer Transaktion einen Eintrag nach
   [`SPEC-033`](../../../spec/specification.md#spec-033--eintrag-des-verengungsprotokolls). Nach dem Commit überträgt
   Open NET ihn. Die Verengung scheitert nie an diesem Speicher. Führt die BLF die Transaktion der Verengung, entsteht
   der Eintrag davor; eine nicht vollzogene holt Open NET beim Start nach.
2. **Erkennen.** Bei jeder Initialisierung vergleicht [`ARC-022`](../../../spec/architecture.md#1-komponenten-übersicht)
   Protokoll und Datenhaltung über die Kennungen der Einträge, in beide Richtungen. Jede Abweichung, ein nicht lesbares
   Protokoll und jeder angegebene Restore machen den Mandanten ungeprüft. Übertragungen anderer laufender Instanzen
   zählen nicht als Abweichung.
3. **Einheit ist der Mandant.** Es gibt keinen Zustand je Objekt. Das Protokoll sagt der prüfenden Person, was sie
   einzeln entscheiden muss; der übrige Bestand wird im Ganzen bestätigt.
4. **Zurückhalten.** Solange der Mandant ungeprüft ist, ruhen die Erweiterungen aller seiner Bindungen. Entzüge laufen.
   Belegte vorzeitige Enden von Freigaben setzt Open NET ohne Person um.
5. **Bestätigen.** Den Umfang eines wiederhergestellten Objekts trotz belegter Verengung beizubehalten, ist eine
   Erweiterung und braucht deren Genehmigung. Mit der Bestätigung übernimmt die Datenhaltung die unbekannten Einträge;
   ein weiterer Neustart findet keine Abweichung mehr. Laufende Änderungen hindern die Bestätigung nicht, nur ein nicht
   entschiedener Eintrag. Eine fehlende Schutzmaßnahme ordnet eine Person neu an oder hebt sie mit Genehmigung auf.
6. **Restore-Sperre.** Sie ist erst freigebbar, wenn der Mandant geprüft ist. Open NET meldet der BLF keine
   Einschränkung als belegt (`RestrictionLedger`), weil an derselben Ressource andere Freigaben hängen können.
7. **Lesefehler.** Er beendet die Initialisierung nicht, damit Entzüge weiterlaufen.
8. **Speicher.** Open NET erreicht ihn über einen eigenen Port und legt kein Produkt fest. Die Ablage der BLF kommt als
   Umsetzung nur infrage, wenn sie Einträge anderer Fachdomänen trägt und Nr. 7 einhält
   ([`SPEC-030`](../../../spec/specification.md#6-externe-verträge)).

Den Ablauf im Einzelnen legt fest:
[`LH-FA-11.a`](../../../spec/specification.md#lh-fa-11a--abgleich-mit-verengungen-nach-einem-restore).

## Verglichene Alternativen

Regeln dieser Sektion: **mindestens drei Optionen mit Pro/Contra** — „nichts
tun" ist eine davon. Eine ADR ohne Alternativen ist ein Postulat, kein
Entscheidungsprotokoll, und im Review nicht verteidigbar (Baseline-Regelwerk
`modul-04-adrs.md` §Ziel-Form: ADR (MADR)).

| Option | Pro | Contra |
|---|---|---|
| A — Nichts tun: allein die Restore-Sperre der BLF | Kein zusätzlicher Speicher | Die freigebende Person sieht nicht, was inzwischen verengt war; ein nicht angegebener Restore bleibt immer unbemerkt, entgegen [`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--wiederherstellung) |
| B — Nur vorzeitig beendete Freigaben festhalten | Sehr kleiner Bestand; der Abgleich braucht keine Person | Verengte Freigaben, Regeln und Zuordnungen gelten nach dem Restore unbemerkt im alten Umfang |
| C — Den neuen Umfang mit festhalten und selbst wiederherstellen | Keine Prüfung durch Personen nötig; auch ein verlorener Entzug lässt sich nachholen | Adressen, Selektoren und Regeln lägen in einem zweiten Speicher, der wie die Datenhaltung zu schützen wäre; er würde zur zweiten führenden Quelle |
| D — Nach jedem Restore alle Freigaben einzeln neu genehmigen lassen | Kein zusätzlicher Speicher | Bei vielen Freigaben wird die Prüfung zur Formalität; ein nicht angegebener Restore bleibt unbemerkt |
| E — Verengungen nach dem Restore aus dem Audit lesen | Kein zusätzlicher Nachweis | Liegt das Audit in derselben Datenhaltung, geht es mit ihr zurück |
| F — Je Objekt abgleichen und nur betroffene Bindungen zurückhalten | Nach dem Restore ruht weniger | Ein eigener Zustand je Objekt mit vielen Randfällen: fehlende Objekte, erneute Lieferungen, Aufbau des Bedarfsbestands; ein nicht übertragener Eintrag bleibt auch nach einem angegebenen Restore unbemerkt |
| **G — Protokoll ohne Netzwerkdaten, Prüfung je Mandant (gewählt)** | Ein Zustand je Mandant; nach einem angegebenen Restore wird alles geprüft, auch bei verlorenen Einträgen; keine Netzwerkdaten außerhalb | Alle Erweiterungen des Mandanten ruhen bis zur Bestätigung; mehr Handarbeit nach dem Restore |

## Konsequenzen

- Positiv: Ein Restore wird auch ohne Angabe erkannt, sobald seit der Sicherung eine Verengung übertragen wurde.
- Positiv: Abgelaufene Freigaben brauchen keinen Eintrag, weil ihr Ende in den wiederhergestellten Daten steht.
- Negativ: Eine einzige Abweichung hält alle Erweiterungen des Mandanten auf, auch in unbeteiligten Bindungen.
- Negativ: Das Protokoll sagt, dass etwas verengt wurde, aber nicht worauf. Die prüfende Person muss den letzten Umfang
  aus anderer Quelle kennen.
- Negativ: Bei einer Schutzmaßnahme sagt es auch nicht, welche Ressource gemeint war. Die Person braucht dafür eine
  andere Quelle, etwa den Bericht zum Vorfall.
- Negativ: War eine Verengung beim Datenverlust im Ziel noch nicht umgesetzt, bleibt der alte Zugriff dort bis zur
  Prüfung bestehen. Open NET zeigt die Exposition als offen.
- Negativ: Ist das Protokoll bei einem gewöhnlichen Neustart nicht lesbar, ruht jede Erweiterung, bis ein späterer
  Vergleich ohne Befund gelingt.
- Negativ: Regeln, die erst nach der Sicherung angelegt wurden, kennt der wiederhergestellte Stand nicht. Open NET kann
  sie weder benennen noch entfernen ([`SPEC-034`](../../../spec/specification.md#6-externe-verträge)). Der Betreiber
  muss nach jedem Restore die Ziele prüfen; ohne Nachweis darüber lässt sich der Mandant nicht bestätigen.
- Negativ: Freigaben, die nach der Sicherung genehmigt wurden, fehlen und müssen neu beantragt werden. Ihre Regeln im
  Ziel sind verwaist und werden nach
  [`LH-FA-05.a`](../../../spec/specification.md#lh-fa-05a--aufzeichnen-und-entfall-von-bedarfen) behandelt.
- Negativ: Der Betreiber muss jeden Restore angeben, das Protokoll getrennt sichern und seine Aufbewahrungsfrist länger
  wählen als das Alter jeder Sicherung, die er noch einspielen kann.
- Folgepflicht: Bei open-iam klären, ob die Ablage der BLF den Port umsetzen kann
  ([`SPEC-030`](../../../spec/specification.md#6-externe-verträge)).
- Folgepflicht: Mit der Umsetzung entstehen die Prüfungen nach dem nächsten Abschnitt.

## Fitness Function (falls maschinell prüfbar)

Es gibt noch keinen Code und kein Target dafür. Geprüft wird Verhalten, keine Abhängigkeit.

| Tooling | Regel | Make-Target |
|---|---|---|
| Restore-Test am simulierten Ziel | Restore vor ein übertragenes vorzeitiges Ende, mit und ohne Restore-Angabe: Die Freigabe ist beendet, und ihre Regel entsteht nicht neu | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Restore vor eine andere übertragene Verengung, je Art, mit und ohne Restore-Angabe und mit einem offenen erweiternden Auftrag im Stand: Bis zur Bestätigung erreicht keine Erweiterung ein Ziel des Mandanten, und die Restore-Sperre ist nicht freigebbar; ein Entzug läuft; ein anderer Mandant ist nicht betroffen | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Angegebener Restore, die einzige Verengung war nicht übertragen: Der Mandant ist ungeprüft | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Objekt eines unbekannten Eintrags fehlt im wiederhergestellten Stand: Der Mandant ist bestätigbar; bei einer Schutzmaßnahme erst, wenn eine Person sie nach `LH-FA-11.a`, Schritt 5 entschieden hat | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Laufende Lieferungen und Entzüge während der Prüfung: Die Bestätigung gelingt | noch keines, Folgepflicht |
| Test mit zwei Instanzen | Eine überträgt laufend Verengungen, die andere startet: Der Mandant bleibt geprüft | noch keines, Folgepflicht |
| Test mit Fehlereinjektion | Abbruch zwischen Eintrag und Sperre einer Bindung und Restore auf diesen Stand: Die Sperre wird beim Start nachgeholt, vorher läuft keine Erweiterung der Bindung | noch keines, Folgepflicht |
| Test am simulierten Ziel | Eintrag mit fremder Kennung der Installation: Keine Freigabe endet, der Mandant ist ungeprüft | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Neustart nach der Bestätigung: Der Mandant bleibt geprüft; zweiter Restore: Die Abweichung wird erneut erkannt | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Von einer Person verengte Zuordnung: Eine neue Lieferung der Quelle ersetzt die Entscheidung nicht | noch keines, Folgepflicht |
| Test am simulierten Ziel | Protokoll nicht lesbar, geleert oder auf älterem Stand: Die Initialisierung läuft weiter, keine Erweiterung erreicht das Ziel, Entzüge laufen, der Zustand wird gemeldet | noch keines, Folgepflicht |
| Test am simulierten Ziel | Umgebungssperre in einem ungeprüften Mandanten: Endet ein Grund, bleiben Erweiterungen zurückgehalten | noch keines, Folgepflicht |
| Test mit Fehlereinjektion | Protokoll nicht erreichbar: Die Verengung wirkt, der Rückstand wird gemeldet und später übertragen; eine zurückgerollte Transaktion hinterlässt keinen Eintrag | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Regel im Ziel, die erst nach der Sicherung angelegt wurde: Ohne Nachweis der Prüfung im Ziel scheitert die Bestätigung | noch keines, Folgepflicht |
| Test des Eintrags | Er enthält nur die Felder aus `SPEC-033` | noch keines, Folgepflicht |

## Re-Evaluierungs-Trigger

Regeln dieser Sektion: **jede ADR trägt einen Trigger** — eine beobachtbare
Bedingung — oder ausdrücklich *permanent*. Ohne Trigger gilt die Entscheidung
unbefristet weiter, auch wenn ihre Voraussetzung weg ist (Baseline-Regelwerk
`modul-04-adrs.md` §Kernidee (Modul 4)).

Eine dieser Bedingungen genügt:

- open-iam sagt eigene Datensätze in der Transaktion der Bedarfe
  ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)) oder das Zurückhalten ab dem Start
  ([`SPEC-023`](../../../spec/specification.md#6-externe-verträge),
  [`SPEC-032`](../../../spec/specification.md#6-externe-verträge)) nicht zu.
- Eine beendete Freigabe soll wieder aufleben können.
- Restores kommen im Betrieb regelmäßig vor, oder die Prüfung eines Mandanten ist nicht zu bewältigen.
- Der gemeldete Rückstand der Übertragung besteht im Betrieb regelmäßig länger.
- Unbefugte haben das Protokoll gelesen, oder ein Betreiber stuft Zeitpunkt und Häufigkeit der Verengungen als
  schutzbedürftig ein.

## Geschichte

| Datum | Ereignis | Verweis |
|---|---|---|
| 2026-12-23 | Proposed | — |
| 2026-12-23 | Accepted | — |
| 2026-12-25 | Superseded | [ADR-0004](0004-verengungen-in-der-ablage-der-blf.md) |

Nach `Accepted` wird diese Datei **nicht mehr inhaltlich überschrieben**.
Spätere Korrekturen oder Schärfungen entstehen als neue ADR mit
`Supersedes ADR-NNNN` (Baseline-Regelwerk `modul-04-adrs.md`
§Hard Rule für Accepted-ADRs).
