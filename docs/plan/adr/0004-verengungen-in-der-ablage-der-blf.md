# ADR-0004: Verengungen in der Ablage der BLF festhalten

**Status:** Proposed

**Datum:** 2026-12-25

**Autor:** Claude (Architect)

**Bezug:** [`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--wiederherstellung),
[`LH-FA-01`](../../../spec/lastenheft.md#lh-fa-01--netzwerkobjekte-und-verwaltungsbereiche),
[`LH-FA-03`](../../../spec/lastenheft.md#lh-fa-03--deklarative-regeln-und-konflikte),
[`LH-FA-04`](../../../spec/lastenheft.md#lh-fa-04--governance-und-lebenszyklus),
[`LH-FA-12`](../../../spec/lastenheft.md#lh-fa-12--einbettung-und-fachdomänenübergreifende-nutzung),
[`LH-QA-09`](../../../spec/lastenheft.md#lh-qa-09--schutz-von-audit-und-netzwerkmetadaten),
[ADR-0001](0001-modulschnitt-nach-nutzern.md),
Supersedes [ADR-0003](0003-verengungen-ausserhalb-des-restore-bereichs.md)

**Schärft:** [`LH-FA-11.a`](../../../spec/specification.md#lh-fa-11a--abgleich-mit-verengungen-nach-einem-restore),
[`LH-FA-12.a`](../../../spec/specification.md#lh-fa-12a--zusammensetzen-einer-installation),
[`SPEC-033`](../../../spec/specification.md#spec-033--eintrag-des-verengungsprotokolls),
[`SPEC-124`](../../../spec/specification.md#spec-124--bausteine-einer-installation),
[`SPEC-134`](../../../spec/specification.md#spec-134--prüfzustand-eines-mandanten),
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

[ADR-0003](0003-verengungen-ausserhalb-des-restore-bereichs.md) hält deshalb jede Verengung in einem Protokoll außerhalb
des Restore-Bereichs fest, in einem eigenen Speicher, den die Anwendung umsetzt. Die Ablage der BLF kommt dort nur
infrage, wenn sie Einträge anderer Fachdomänen trägt und ein Lesefehler die Initialisierung nicht beendet.

Die BLF führt solche Einträge jetzt (`open-iam:SPEC-1013`): Sie nimmt den Eintrag in der Transaktion der Verengung an,
überträgt ihn, trennt die Fachdomänen und entfernt ihn mit dem Mandanten. Ein Lesefehler nach dem Start hält nichts
anderes auf. Beim Start gilt das nicht: Ist die Ablage nicht erreichbar oder fehlt eine ihrer Tabellen, scheitert die
Initialisierung für alle Fachdomänen, und auch Entzüge laufen nicht.

Annahmen, mit denen die Entscheidung steht und fällt:

- Ein Restore ist selten. Ein Halt aller Erweiterungen eines Mandanten, bis Personen seinen Bestand geprüft haben, ist
  dann vertretbar.
- Eine beendete Freigabe lebt nicht wieder auf. Wer den Zugriff erneut braucht, erhält eine neue Freigabe mit eigener
  Kennung.
- Die BLF verlangt ihre Ablage ohnehin für das Löschprotokoll, außer der Betreiber schaltet sie ab
  (`open-iam:SPEC-411` Nr. 1). Ist sie beim Start nicht erreichbar, scheitert er deshalb auch ohne Einträge von Open
  NET.
- Die BLF kann erweiternde Aufträge je Bindung ab dem Start zurückhalten
  ([`SPEC-023`](../../../spec/specification.md#6-externe-verträge),
  [`SPEC-032`](../../../spec/specification.md#6-externe-verträge)).

**Bedrohungen** an der Grenze [`ARC-021`](../../../spec/architecture.md#3-externe-abhängigkeiten) und ihr Ausgang:

| Bedrohung | Ausgang |
|---|---|
| Eine Verengung war beim Datenverlust noch nicht übertragen | Restore angegeben: Der ganze Mandant wird geprüft, und die prüfende Person erfährt, dass Einträge fehlen können. Nicht angegeben: unerkannt, wenn auch keine andere Verengung seit der Sicherung übertragen wurde; getragen, weil der Betreiber jeden Restore angeben muss und der Rückstand gemeldet wird |
| Die Ablage ist gelöscht, gekürzt oder älter als die Datenhaltung | Erkannt, weil ihr übertragene Einträge fehlen; der Mandant ist ungeprüft |
| Die Ablage ist beim Start nicht erreichbar, oder eine Tabelle fehlt | Die Installation startet nicht, und kein Entzug läuft; getragen, weil der Betreiber es sofort sieht, die Meldung die Tabelle nennt und eine nicht erreichbare Ablage den Start ohnehin verhindert |
| Die Einträge sind nach dem Start nicht lesbar | Der Mandant ist ungeprüft; Entzüge laufen |
| Die Ablage ist oder war abgeschaltet | Jeder Mandant ist ungeprüft, seine Erweiterungen ruhen; Entzüge laufen. Verengungen aus dieser Zeit stehen nur in der Datenhaltung, und ein Restore kann sie unbemerkt entfernen. Deshalb endet der Zustand auch nach dem Einschalten erst mit der Bestätigung durch eine Person |
| Ein Restore auf einen Stand vor einer Abschaltung ist nicht angegeben, und die Ablage ist wieder eingeschaltet | Unerkannt, wenn Verengungen nur während der Abschaltung entstanden; getragen, weil der Betreiber jeden Restore angeben muss und die Ablage mit Open NET nicht abschalten darf |
| Ein Eintrag hat eine falsche Form | Der Mandant ist ungeprüft; Entzüge laufen. Der Betreiber entfernt den Eintrag und gibt das beim Start an; danach bestätigt eine Person. Lässt er die Angabe weg, bleibt ein sonst nicht belegter Restore unerkannt; getragen wie ein nicht angegebener Restore |
| Sie enthält gefälschte Einträge oder die einer anderen Installation | Ein Eintrag kann Zugriff nur verringern oder Erweiterungen aufhalten, nie erweitern. Einträge mit fremder oder ohne Kennung beenden keine Freigabe. Gefälschte mit eigener Kennung können gültige Freigaben beenden; getragen, weil dafür Schreibrecht an der Ablage nötig ist, das der Betreiber allein dieser Installation gibt, und jedes Ende auditiert wird |
| Unbefugte lesen die Einträge | Sie enthalten nur Kennungen, Art, Herkunft und Zeitpunkt; daraus lassen sich weder Adressen, Ports noch Personen gewinnen. Erkennbar bleibt, wann und wie oft ein Mandant verengt; getragen, weil der Betreiber den Lesezugriff auf diese Installation beschränkt und die Angabe allein keinen Zugriff ermöglicht |
| Ablage und Datenhaltung sind gemeinsam zurückgesetzt | Restore angegeben: Der ganze Mandant wird geprüft. Nicht angegeben: unerkannt; getragen, weil der Betreiber beide getrennt sichern muss |

## Entscheidung

Wir wählen **das Protokoll aller Verengungen in der Ablage der BLF und nach einem angegebenen oder erkannten Restore die
Prüfung des ganzen Mandanten; bis dahin ruht jede Erweiterung**.

1. **Protokoll.** Jede Verengung schreibt in ihrer Transaktion einen Eintrag nach
   [`SPEC-033`](../../../spec/specification.md#spec-033--eintrag-des-verengungsprotokolls) und übergibt ihn darin der
   BLF, die ihn nach dem Commit überträgt. Die Verengung scheitert nie an der Ablage. Führt die BLF die Transaktion der
   Verengung, entsteht der Eintrag davor. Eine nicht vollzogene holt Open NET beim Start nach, außer einer Stilllegung
   mit Rest, die zwei Personen bestätigen.
2. **Ein Speicher.** Open NET hat keinen eigenen Port für das Protokoll und legt kein Produkt fest. Übertragung,
   Trennung der Fachdomänen und das Entfernen mit dem Mandanten liegen bei der BLF.
3. **Erkennen.** Nach jeder Initialisierung vergleicht
   [`ARC-022`](../../../spec/architecture.md#1-komponenten-übersicht) Protokoll und Datenhaltung über die Kennungen der
   Einträge, in beide Richtungen. Jede Abweichung, ein nicht lesbares Protokoll, eine abgeschaltete Ablage und jeder
   angegebene Restore machen den Mandanten ungeprüft. Übertragungen anderer laufender Instanzen zählen nicht als
   Abweichung.
4. **Einheit ist der Mandant.** Es gibt keinen Zustand je Objekt. Das Protokoll sagt der prüfenden Person, was sie
   einzeln entscheiden muss; der übrige Bestand wird im Ganzen bestätigt.
5. **Zurückhalten.** Solange der Mandant ungeprüft ist, ruhen die Erweiterungen aller seiner Bindungen. Entzüge laufen.
   Belegte vorzeitige Enden von Freigaben setzt Open NET ohne Person um.
6. **Bestätigen.** Den Umfang eines wiederhergestellten Objekts trotz belegter Verengung beizubehalten, ist eine
   Erweiterung und braucht deren Genehmigung. Mit der Bestätigung übernimmt die Datenhaltung die unbekannten Einträge;
   ein weiterer Neustart findet keine Abweichung mehr. Laufende Änderungen hindern die Bestätigung nicht, nur ein nicht
   entschiedener Eintrag. Welche Einträge auch dann einen Entscheid verlangen, wenn die Datenhaltung ihr Objekt nicht
   enthält, sagt [`LH-FA-11.a`](../../../spec/specification.md#lh-fa-11a--abgleich-mit-verengungen-nach-einem-restore),
   Schritt 5.
7. **Restore-Sperre.** Sie ist erst freigebbar, wenn der Mandant geprüft ist. Open NET meldet der BLF keine
   Einschränkung als belegt (`RestrictionLedger`), weil an derselben Ressource andere Freigaben hängen können.
8. **Fehler der Ablage.** Beim Start beendet er die Initialisierung, auch für Entzüge. Danach beendet er nichts, und
   Entzüge laufen weiter.

Den Ablauf im Einzelnen legt fest:
[`LH-FA-11.a`](../../../spec/specification.md#lh-fa-11a--abgleich-mit-verengungen-nach-einem-restore).

## Verglichene Alternativen

Regeln dieser Sektion: **mindestens drei Optionen mit Pro/Contra** — „nichts
tun" ist eine davon. Eine ADR ohne Alternativen ist ein Postulat, kein
Entscheidungsprotokoll, und im Review nicht verteidigbar (Baseline-Regelwerk
`modul-04-adrs.md` §Ziel-Form: ADR (MADR)).

Den Vergleich, ob und was festzuhalten ist, führt ADR-0003, Optionen A bis G. Er gilt weiter; offen war allein der
Speicher.

| Option | Pro | Contra |
|---|---|---|
| A — Nichts tun: eigener Port, den die Anwendung umsetzt | Ein Fehler des Speichers hält nie einen Entzug auf | Jede Anwendung baut und betreibt einen zweiten Speicher neben der Ablage der BLF; Übertragung und Wiederholung baut Open NET doppelt; das Entfernen mit dem Mandanten braucht einen Vertrag, den die BLF dafür erst bauen müsste, und eine zugesagte Höchstdauer jeder Übertragung |
| B — Eigener Port, die Ablage der BLF als eine mögliche Umsetzung | Der Betreiber wählt | Zwei Wege mit verschiedenem Verhalten beim Start, bei Übertragung und beim Löschen, beide zu prüfen |
| C — Verengungen nur in der Datenhaltung, Abgleich nach Angabe des Betreibers | Kein Speicher außerhalb | Ein nicht angegebener Restore bleibt immer unbemerkt, entgegen [`LH-FA-11`](../../../spec/lastenheft.md#lh-fa-11--wiederherstellung) |
| **D — Allein die Ablage der BLF (gewählt)** | Ein Speicher für die Installation; Übertragung, Trennung und Löschen sind Sache der BLF; der Betreiber richtet eine Tabelle zusätzlich ein | Fehlt diese Tabelle beim Start, laufen auch Entzüge nicht; eine abgeschaltete Ablage hält alle Erweiterungen auf |

## Konsequenzen

- Positiv: Ein Restore wird auch ohne Angabe erkannt, sobald seit der Sicherung eine Verengung übertragen wurde.
- Positiv: Abgelaufene Freigaben brauchen keinen Eintrag, weil ihr Ende in den wiederhergestellten Daten steht.
- Positiv: Ein gelöschter Mandant hinterlässt bei eingeschalteter Ablage keine Einträge, ohne dass Open NET oder der
  Betreiber etwas tun. Wird er bei abgeschalteter Ablage gelöscht, entfernt der Betreiber sie.
- Positiv: Einträge haben keine Frist; keine Sicherung ist dafür zu alt.
- Negativ: Eine fehlende oder nicht lesbare Tabelle beim Start hält die ganze Installation auf, auch Entzüge und andere
  Fachdomänen.
- Negativ: Wer Open NET betreibt, darf die Ablage der BLF nicht abschalten.
- Negativ: Open NET kann beim Start nicht prüfen, ob der Betreiber der BLF die Kennung der Installation angegeben hat.
  Ohne sie gelten die eigenen Einträge nach einem Restore als fremd, und eine Person entscheidet über jeden.
- Negativ: Eine einzige Abweichung hält alle Erweiterungen des Mandanten auf, auch in unbeteiligten Bindungen.
- Negativ: Das Protokoll sagt, dass etwas verengt wurde, aber nicht worauf. Die prüfende Person muss den letzten Umfang
  aus anderer Quelle kennen, bei einer Schutzmaßnahme auch die gemeinte Ressource.
- Negativ: War eine Verengung beim Datenverlust im Ziel noch nicht umgesetzt, bleibt der alte Zugriff dort bis zur
  Prüfung bestehen. Open NET zeigt die Exposition als offen.
- Negativ: Regeln, die erst nach der Sicherung angelegt wurden, muss der Betreiber nach jedem Restore im Ziel suchen;
  ohne Nachweis darüber lässt sich der Mandant nicht bestätigen. Ein Bestandslauf hilft dabei, ersetzt die Prüfung aber
  nicht ([`SPEC-034`](../../../spec/specification.md#6-externe-verträge)).
- Negativ: Freigaben, die nach der Sicherung genehmigt wurden, fehlen und müssen neu beantragt werden.
- Negativ: Der Betreiber muss jeden Restore angeben und die Ablage getrennt von der Datenhaltung sichern.
- Folgepflicht: Die Anleitung für den Betreiber nennt die Tabelle, `INSTALLATION_ID`, die getrennte Sicherung und das
  Verbot, die Ablage abzuschalten.
- Folgepflicht: Mit der Umsetzung entstehen die Prüfungen nach dem nächsten Abschnitt.

## Fitness Function (falls maschinell prüfbar)

Es gibt noch keinen Code und kein Target dafür. Geprüft wird Verhalten, keine Abhängigkeit.

| Tooling | Regel | Make-Target |
|---|---|---|
| Restore-Test am simulierten Ziel | Restore vor ein übertragenes vorzeitiges Ende, mit und ohne Restore-Angabe: Die Freigabe ist beendet, und ihre Regel entsteht nicht neu | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Restore vor eine andere übertragene Verengung, je Art, mit und ohne Restore-Angabe und mit einem offenen erweiternden Auftrag im Stand: Bis zur Bestätigung erreicht keine Erweiterung ein Ziel des Mandanten, und die Restore-Sperre ist nicht freigebbar; ein Entzug läuft; ein anderer Mandant ist nicht betroffen | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Angegebener Restore, die einzige Verengung war nicht übertragen: Der Mandant ist ungeprüft | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Objekt eines unbekannten Eintrags fehlt im wiederhergestellten Stand: Der Mandant ist bestätigbar; bei jeder Art, für die `LH-FA-11.a`, Schritt 5 immer einen Entscheid verlangt, erst nach diesem | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Laufende Lieferungen und Entzüge während der Prüfung: Die Bestätigung gelingt | noch keines, Folgepflicht |
| Test mit zwei Instanzen | Eine überträgt laufend Verengungen, die andere startet: Der Mandant bleibt geprüft | noch keines, Folgepflicht |
| Test mit Fehlereinjektion | Abbruch zwischen Eintrag und Sperre einer Bindung und Restore auf diesen Stand: Die Sperre wird beim Start nachgeholt, vorher läuft keine Erweiterung der Bindung | noch keines, Folgepflicht |
| Test am simulierten Ziel | Eintrag mit fremder oder ohne Kennung der Installation: Keine Freigabe endet, der Mandant ist ungeprüft; nach der Bestätigung steht er weiter mit seiner Kennung in der Ablage | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Neustart nach der Bestätigung: Der Mandant bleibt geprüft; zweiter Restore: Die Abweichung wird erneut erkannt | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Von einer Person verengte Zuordnung: Eine neue Lieferung der Quelle ersetzt die Entscheidung nicht | noch keines, Folgepflicht |
| Test am simulierten Ziel | Einträge nach dem Start nicht lesbar, Ablage geleert, auf älterem Stand oder abgeschaltet: Die Installation arbeitet, keine Erweiterung erreicht das Ziel, Entzüge laufen, der Zustand wird gemeldet | noch keines, Folgepflicht |
| Test der Initialisierung | Tabelle der Einträge fehlt, Ablage nicht erreichbar: Der Start scheitert mit dem Code der BLF, kein Aufruf erreicht ein Ziel | noch keines, Folgepflicht |
| Test am simulierten Ziel | Umgebungssperre in einem ungeprüften Mandanten: Endet ein Grund, bleiben Erweiterungen zurückgehalten | noch keines, Folgepflicht |
| Test mit Fehlereinjektion | Ablage fällt nach dem Start aus: Die Verengung wirkt, der Rückstand wird gemeldet und später übertragen; eine zurückgerollte Transaktion hinterlässt keinen Eintrag | noch keines, Folgepflicht |
| Test am simulierten Ziel | Mandant bei eingeschalteter Ablage gelöscht: Kein Eintrag von ihm bleibt in der Ablage | noch keines, Folgepflicht |
| Test am simulierten Ziel | Ablage abgeschaltet und wieder eingeschaltet: Erweiterungen ruhen bis zur Bestätigung | noch keines, Folgepflicht |
| Test am simulierten Ziel | Ein Eintrag in falscher Form wird entfernt und das angegeben: Der Mandant bleibt bis zur Bestätigung ungeprüft, auch wenn der Vergleich nichts findet | noch keines, Folgepflicht |
| Restore-Test am simulierten Ziel | Regel im Ziel, die erst nach der Sicherung angelegt wurde: Ohne Nachweis der Prüfung im Ziel scheitert die Bestätigung | noch keines, Folgepflicht |
| Test des Eintrags | Er enthält nur die Felder aus `SPEC-033` und hat die Form nach `open-iam:SPEC-1013` Nr. 3 | noch keines, Folgepflicht |

## Re-Evaluierungs-Trigger

Regeln dieser Sektion: **jede ADR trägt einen Trigger** — eine beobachtbare
Bedingung — oder ausdrücklich *permanent*. Ohne Trigger gilt die Entscheidung
unbefristet weiter, auch wenn ihre Voraussetzung weg ist (Baseline-Regelwerk
`modul-04-adrs.md` §Kernidee (Modul 4)).

Eine dieser Bedingungen genügt:

- open-iam nimmt eine Zusage zurück, auf der die Entscheidung ruht: Einträge externer Fachdomänen in der Ablage
  ([`SPEC-030`](../../../spec/specification.md#6-externe-verträge)), eigene Datensätze in der Transaktion der Bedarfe
  ([`SPEC-026`](../../../spec/specification.md#6-externe-verträge)) oder das Zurückhalten ab dem Start.
- Eine Störung der Ablage hat im Betrieb einen Start und damit einen fälligen Entzug aufgehalten.
- Ein Betreiber muss ohne Ablage der BLF arbeiten.
- Eine beendete Freigabe soll wieder aufleben können.
- Restores kommen im Betrieb regelmäßig vor, oder die Prüfung eines Mandanten ist nicht zu bewältigen.
- Der gemeldete Rückstand der Übertragung besteht im Betrieb regelmäßig länger.
- Unbefugte haben die Einträge gelesen, oder ein Betreiber stuft Zeitpunkt und Häufigkeit der Verengungen als
  schutzbedürftig ein.

## Geschichte

| Datum | Ereignis | Verweis |
|---|---|---|
| 2026-12-25 | Proposed | — |

Nach `Accepted` wird diese Datei **nicht mehr inhaltlich überschrieben**.
Spätere Korrekturen oder Schärfungen entstehen als neue ADR mit
`Supersedes ADR-NNNN` (Baseline-Regelwerk `modul-04-adrs.md`
§Hard Rule für Accepted-ADRs).
