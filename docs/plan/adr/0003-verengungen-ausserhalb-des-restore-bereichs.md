# ADR-0003: Verengungen außerhalb des Restore-Bereichs festhalten

**Status:** Proposed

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
[`LH-FA-05.a`](../../../spec/specification.md#lh-fa-05a--aufzeichnen-und-entfall-von-bedarfen),
[`ARC-003`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-004`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-005`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-006`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-008`](../../../spec/architecture.md#1-komponenten-übersicht),
[`ARC-021`](../../../spec/architecture.md#3-externe-abhängigkeiten)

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
neu eingerichtet wird, und verweist auf Nachweise außerhalb des Restore-Bereichs.

**Verengung** heißt hier wie in
[`LH-FA-11.a`](../../../spec/specification.md#lh-fa-11a--abgleich-mit-verengungen-nach-einem-restore): das vorzeitige
Ende einer Freigabe und jede verengende Änderung einer Freigabe, Regel, Priorität, Zielabbildung oder Zuordnung zu
Endpunkt, Workload, Dienst oder Zone. Eine Änderung zählt auch dann, wenn sie zugleich etwas erweitert, etwa eine
ausgetauschte Adresse.

Was die BLF beiträgt (`open-iam:SPEC-680`):

- Gibt der Betreiber den Restore bei der Initialisierung an, hält sie erweiternde Aufträge zurück, bis eine berechtigte
  Person die Sperre freigibt. Entzüge laufen weiter.
- Ohne diese Angabe gilt der Restore als Neustart, und es gibt keine Sperre.
- Nach der Freigabe arbeitet sie mit dem dann geltenden Sollzustand von Open NET. Ob etwas inzwischen verengt war, weiß
  sie nicht.

Offen ist der Speicher. Die BLF hat für Einschränkungen eine Ablage außerhalb der Datenhaltung (`open-iam:SPEC-982`).
Deren Arten von Einträgen sind aber eine geschlossene Menge für IAM
([`SPEC-030`](../../../spec/specification.md#6-externe-verträge)).

Annahmen, mit denen die Entscheidung steht und fällt:

- Eine beendete Freigabe lebt nicht wieder auf. Wer den Zugriff erneut braucht, erhält eine neue Freigabe mit eigener
  Kennung.
- Open NET kann eigene Datensätze in derselben Transaktion schreiben wie die Verengung. Das ist noch nicht zugesagt
  ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)).
- Die BLF kann erweiternde Aufträge je Bindung zurückhalten, auch solche aus dem wiederhergestellten Stand. Das ist noch
  nicht zugesagt ([`SPEC-023`](../../../spec/specification.md#6-externe-verträge)). Bis dahin gibt Open NET keine
  Bindung frei.

**Bedrohung:** Eine Verengung, deren Nachweis beim Verlust der Datenhaltung noch nicht im äußeren Speicher steht, fehlt
nach dem Restore, und der alte Umfang gilt wieder. Die Grenze ist
[`ARC-021`](../../../spec/architecture.md#3-externe-abhängigkeiten). Das Risiko ist tragbar, weil das Zeitfenster im
Normalfall kurz ist, Open NET den Rückstand meldet und erweiternde Aufträge nach einem angegebenen Restore auf die
Freigabe durch eine Person warten.

## Entscheidung

Wir wählen **einen Nachweis je Verengung in einem Speicher außerhalb des Restore-Bereichs und den Abgleich damit bei
jeder Initialisierung; was der Abgleich nicht selbst klären kann, erweitert nichts, bis es bestätigt ist**.

1. **Festhalten.** Jede Verengung schreibt in ihrer Transaktion einen ausstehenden Nachweis. Nach dem Commit überträgt
   Open NET ihn in den äußeren Speicher und wiederholt das bis zum Erfolg. Die Verengung scheitert nie an diesem
   Speicher; ein Rückstand wird gemeldet. Lässt sich eine Verengung nicht ausschließen, gilt die Änderung als eine.
2. **Inhalt.** Der Nachweis nennt Mandant, Kennung und Version des Objekts, Art und Zeitpunkt, aber keine Netzwerkdaten
   und keine Personen ([`LH-QA-09`](../../../spec/lastenheft.md#lh-qa-09--schutz-von-audit-und-netzwerkmetadaten)).
3. **Erkennen.** Die Datenhaltung führt zu jedem Nachweis einen Vermerk, geschrieben in derselben Transaktion. Fehlt er,
   enthält der Bestand die Verengung nicht. Ein Vergleich der Versionen genügt nicht, weil sie nach einem Restore erneut
   vergeben werden.
4. **Abgleichen.** Bei jeder Initialisierung, auch ohne Restore-Angabe, gleichen
   [`ARC-003`](../../../spec/architecture.md#1-komponenten-übersicht),
   [`ARC-004`](../../../spec/architecture.md#1-komponenten-übersicht) und
   [`ARC-005`](../../../spec/architecture.md#1-komponenten-übersicht) ihren eigenen Bestand ab, bevor die BLF Aufträge
   bearbeitet. Eine Freigabe, deren vorzeitiges Ende fehlt, wird beendet. Fehlt eine andere Verengung, ist das Objekt
   unbestätigt. [`ARC-006`](../../../spec/architecture.md#1-komponenten-übersicht) führt den Stand des Abgleichs
   zusammen.
5. **Bestätigen.** Eine berechtigte Person bestätigt den Stand des Objekts oder legt ihn neu fest; Open NET auditiert
   das. Gilt danach wieder der weitere Umfang, braucht das die für eine Erweiterung vorgeschriebene Genehmigung
   ([`LH-FA-03`](../../../spec/lastenheft.md#lh-fa-03--deklarative-regeln-und-konflikte),
   [`LH-FA-04`](../../../spec/lastenheft.md#lh-fa-04--governance-und-lebenszyklus)). Bei einer Zuordnung genügt statt
   der Person eine neue Lieferung ihrer vertrauenswürdigen Quelle
   ([`LH-FA-01`](../../../spec/lastenheft.md#lh-fa-01--netzwerkobjekte-und-verwaltungsbereiche)).
6. **Zurückhalten.** Solange ein Objekt unbestätigt ist, zeichnet Open NET daraus keinen neuen erweiternden Bedarf auf.
   Zugleich lässt es die erweiternden Aufträge der betroffenen Bindungen durch die BLF zurückhalten
   ([`SPEC-023`](../../../spec/specification.md#6-externe-verträge)), weil deren wiederhergestellter Stand schon Bedarfe
   im alten Umfang enthält. Das gilt, bevor die BLF Aufträge bearbeitet, und unabhängig von einer Umgebungssperre
   derselben Bindung: Endet der eine Grund, wirkt der andere weiter. Entzüge laufen weiter. Ein Aufbau des
   Bedarfsbestands übergibt die schon aufgezeichneten Bedarfe des Objekts unverändert, damit der Vollständigkeitsbeleg
   entsteht und die BLF Entfernungen nicht aufhält
   ([`LH-FA-05.a`](../../../spec/specification.md#lh-fa-05a--aufzeichnen-und-entfall-von-bedarfen)).
7. **Restore-Sperre.** `ProvisioningAuthority` erlaubt ihre Freigabe erst, wenn der Abgleich gelungen und kein Objekt
   unbestätigt ist.
8. **Nicht lesbare Nachweise.** Sind Nachweise nicht lesbar oder widersprechen sie sich, gilt Nr. 6 für alle Bindungen
   des Mandanten, und eine Restore-Sperre bleibt bestehen. Die Initialisierung läuft weiter, und Open NET meldet den
   Zustand, bis der Abgleich gelungen ist.
9. **Keine Ausnahme je Auftrag.** Open NET meldet der BLF keine Einschränkung als belegt (`RestrictionLedger`). Eine
   solche Meldung ließe einen erweiternden Auftrag schon vor der Freigabe laufen, obwohl an derselben Ressource noch
   andere Freigaben hängen können.
10. **Speicher.** Open NET erreicht ihn über einen Port und legt kein Produkt fest. Vorrang hat die Ablage der BLF,
    sobald sie Einträge anderer Fachdomänen trägt ([`SPEC-030`](../../../spec/specification.md#6-externe-verträge)).

## Verglichene Alternativen

Regeln dieser Sektion: **mindestens drei Optionen mit Pro/Contra** — „nichts
tun" ist eine davon. Eine ADR ohne Alternativen ist ein Postulat, kein
Entscheidungsprotokoll, und im Review nicht verteidigbar (Baseline-Regelwerk
`modul-04-adrs.md` §Ziel-Form: ADR (MADR)).

| Option | Pro | Contra |
|---|---|---|
| A — Nichts tun: allein die Restore-Sperre der BLF | Kein zusätzlicher Speicher | Die freigebende Person sieht nicht, was inzwischen verengt war; mit der Freigabe richtet die BLF es wieder ein, entgegen [`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--wiederherstellung) |
| B — Nur vorzeitig beendete Freigaben festhalten | Sehr kleiner Bestand; der Abgleich braucht keine Person | Verengte Freigaben, Regeln und Zuordnungen gelten nach dem Restore unbemerkt im alten Umfang |
| C — Den neuen Umfang mit festhalten und selbst wiederherstellen | Keine Bestätigung nötig; auch ein verlorener Entzug lässt sich nachholen | Adressen, Selektoren und Regeln lägen in einem zweiten Speicher, der wie die Datenhaltung zu schützen wäre; er würde zur zweiten führenden Quelle |
| D — Nach jedem Restore alle Freigaben neu genehmigen lassen | Kein zusätzlicher Speicher | Jede Erweiterung steht still, und bei vielen Freigaben wird die Prüfung zur Formalität; ein nicht angegebener Restore bleibt unbemerkt |
| E — Verengungen nach dem Restore aus dem Audit lesen | Kein zusätzlicher Nachweis | Liegt das Audit in derselben Datenhaltung, geht es mit ihr zurück |
| **F — Jede Verengung ohne Netzwerkdaten festhalten, offene bestätigen lassen (gewählt)** | Kein belegter Fall wird unbemerkt rückgängig gemacht; keine Netzwerkdaten außerhalb | Viele Nachweise bei häufig wechselnden Zuordnungen; Handarbeit nach dem Restore, außer bei Zuordnungen mit liefernder Quelle; ein Nachweis im Rückstand kann verloren gehen |

## Konsequenzen

- Positiv: Eine übertragene Verengung wird nach jedem Restore erkannt, auch wenn der Betreiber den Restore nicht
  angegeben hat.
- Positiv: Abgelaufene Freigaben brauchen keinen Nachweis, weil ihr Ende in den wiederhergestellten Daten steht.
- Negativ: Der Nachweis sagt, dass etwas verengt wurde, aber nicht worauf. Die bestätigende Person muss den letzten
  Umfang aus anderer Quelle kennen.
- Negativ: War eine Verengung beim Datenverlust im Ziel noch nicht umgesetzt, bleibt der alte Zugriff dort bis zur
  Klärung bestehen. Open NET kennt den neuen Umfang nicht und kann den Entzug nicht ableiten; es zeigt die Exposition
  als offen.
- Negativ: Wechseln Zuordnungen oft, entstehen viele Nachweise. Nach einem Restore klärt sie die nächste Lieferung der
  Quelle; Handarbeit bleibt nur, wo eine Zuordnung keine solche Quelle hat oder die Quelle nicht liefert.
- Negativ: Ein unbestätigtes Objekt hält alle Erweiterungen der betroffenen Bindungen auf. Nach einem angegebenen
  Restore hält es über die Restore-Sperre alle Erweiterungen des Mandanten auf.
- Negativ: Ist der äußere Speicher bei einem gewöhnlichen Neustart nicht lesbar, ruht jede Erweiterung.
- Negativ: Freigaben, die nach der Sicherung genehmigt wurden, fehlen und müssen neu beantragt werden.
- Negativ: Der Betreiber muss den äußeren Speicher getrennt sichern. Die Nachweise müssen länger bestehen als die
  älteste Sicherung, die noch eingespielt werden kann.
- Folgepflicht: Bei open-iam anfragen, ob die Ablage Einträge anderer Fachdomänen aufnimmt
  ([`SPEC-030`](../../../spec/specification.md#6-externe-verträge)) und ob das Zurückhalten je Bindung
  ([`SPEC-023`](../../../spec/specification.md#6-externe-verträge)) zwei unabhängige Gründe trägt und vor der ersten
  Auftragsbearbeitung greift.
- Folgepflicht: Mit der Umsetzung entstehen die Prüfungen nach dem nächsten Abschnitt.

## Fitness Function (falls maschinell prüfbar)

Es gibt noch keinen Code und kein Target dafür. Geprüft wird Verhalten, keine Abhängigkeit.

| Tooling | Regel | Make-Target |
|---|---|---|
| Restore-Test am simulierten Ziel | Restore vor ein übertragenes vorzeitiges Ende, mit und ohne Restore-Angabe: Die Freigabe ist nach der Initialisierung beendet, und ihre Regel entsteht nicht neu | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Restore vor eine andere übertragene Verengung, je Objektart, mit und ohne Restore-Angabe und mit einem offenen erweiternden Auftrag im Stand: Bis zur Bestätigung erreicht keine Erweiterung das Ziel, und die Restore-Sperre ist nicht freigebbar; ein Entzug läuft | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Zweiter Restore, nachdem eine Version erneut vergeben wurde: Die fehlende Verengung wird erkannt | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Nachweise nicht lesbar, mit und ohne Restore-Angabe: Die Initialisierung läuft weiter, keine Erweiterung erreicht das Ziel, Entzüge laufen, der Zustand wird gemeldet | noch keines, Folgepflicht |
| Test am simulierten Ziel | Umgebungssperre und unbestätigtes Objekt an derselben Bindung: Endet ein Grund, bleiben Erweiterungen zurückgehalten | noch keines, Folgepflicht |
| Test mit Fehlereinjektion | Speicher nicht erreichbar: Die Verengung wirkt, der Rückstand wird gemeldet und später übertragen; eine zurückgerollte Transaktion hinterlässt keinen Nachweis | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Unbestätigte Zuordnung: Eine neue Lieferung der vertrauenswürdigen Quelle beendet das Zurückhalten ohne Person, eine Lieferung aus dem wiederhergestellten Stand nicht | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Aufbau des Bedarfsbestands bei unbestätigtem Objekt: Der Vollständigkeitsbeleg entsteht, und eine Entfernung läuft | noch keines, Folgepflicht |
| Test des Nachweises | Er enthält nur die Felder aus Nr. 2 | noch keines, Folgepflicht |

## Re-Evaluierungs-Trigger

Regeln dieser Sektion: **jede ADR trägt einen Trigger** — eine beobachtbare
Bedingung — oder ausdrücklich *permanent*. Ohne Trigger gilt die Entscheidung
unbefristet weiter, auch wenn ihre Voraussetzung weg ist (Baseline-Regelwerk
`modul-04-adrs.md` §Kernidee (Modul 4)).

Eine dieser Bedingungen genügt:

- open-iam öffnet die Ablage für andere Fachdomänen oder lehnt das ab
  ([`SPEC-030`](../../../spec/specification.md#6-externe-verträge)).
- open-iam sagt eigene Datensätze in der Transaktion der Bedarfe
  ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)) oder das Zurückhalten je Bindung
  ([`SPEC-023`](../../../spec/specification.md#6-externe-verträge)) nicht zu.
- Eine beendete Freigabe soll wieder aufleben können.
- Die Zahl der Nachweise aus wechselnden Zuordnungen oder der Bestätigungen von Hand ist im Betrieb nicht zu bewältigen.
- Die Bedrohung oben ist nicht mehr tragbar: Der Rückstand besteht im Betrieb regelmäßig länger, oder ein Restore hat
  eine Verengung verloren.

## Geschichte

| Datum | Ereignis | Verweis |
|---|---|---|
| 2026-12-23 | Proposed | — |

Nach `Accepted` wird diese Datei **nicht mehr inhaltlich überschrieben**.
Spätere Korrekturen oder Schärfungen entstehen als neue ADR mit
`Supersedes ADR-NNNN` (Baseline-Regelwerk `modul-04-adrs.md`
§Hard Rule für Accepted-ADRs).
