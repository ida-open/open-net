# Ablage und Restore

**Art dieses Dokuments:** Betriebsanleitung. Sie enthält keine Anforderungen und keine Festlegungen; verbindlich ist die
[Spezifikation](../../spec/specification.md). Weicht diese Anleitung von ihr ab, gilt die Spezifikation.

**Für wen:** für den Betreiber einer Installation mit Open NET. Die Anleitung nennt, was Open NET zusätzlich verlangt.
Alles Übrige zur Ablage und zum Restore steht in der
[Anleitung der BLF](https://github.com/ida-open/open-iam/blob/main/docs/user/betrieb-restore.md).

**Wozu die Ablage dient:** Ein Restore setzt die Datenhaltung auf einen älteren Stand zurück. Eine danach widerrufene
Freigabe gälte dann wieder. Open NET hält deshalb jede Verengung zusätzlich in der Ablage der BLF fest, einer eigenen
Datenbank außerhalb der Datenhaltung. Die Einträge tragen Kennungen, Art, Herkunft und Zeitpunkt, aber keine Adressen,
Ports oder Namen.

## Die Ablage für Open NET einrichten

**Wann:** vor der ersten Initialisierung mit Open NET, auch wenn die Installation schon ohne Open NET läuft.

**Voraussetzungen:** eine eingerichtete Ablage der BLF in einer eigenen Datenbank je Installation. Auch eine
Testinstallation aus einer Kopie der Datenhaltung braucht eine eigene.

**Schritte:**

1. **Tabelle:** Legen Sie nach der Schemadatei der Ablage zusätzlich `blf_archive_domain_restriction` an.
2. **Rollen:** Geben Sie der schreibenden Rolle darauf `SELECT` und `INSERT`, der löschenden `SELECT` und `DELETE`.
3. **Kennung:** Geben Sie der BLF `INSTALLATION_ID` und Open NET `installationId` mit **demselben Wert** an. Er ist je
   Installation verschieden und ändert sich nicht.
4. **Sicherung:** Sichern Sie die Ablage getrennt von der Datenhaltung, und setzen Sie beide nie gemeinsam zurück.
5. Initialisieren Sie.

**Erfolg:** Die Initialisierung gelingt.

**Wenn es scheitert:** siehe [Die Installation startet nicht](#die-installation-startet-wegen-der-ablage-nicht).

**Grenzen:**

- **Schalten Sie die Ablage nicht ab.** Die BLF erlaubt das, mit Open NET ruhen dann aber alle Erweiterungen, auch nach
  dem Einschalten, bis eine Person [jeden Mandanten bestätigt](#nach-einem-restore-wieder-anlaufen).
- Open NET prüft weder die getrennte Sicherung noch beim Start, ob beide Kennungen gleich sind. Weichen sie ab, meldet
  es das erst nach der ersten Verengung, die nach einem Start übertragen wird, mit `INSTALLATION_CONFIGURATION_INVALID`.

## Die Installation startet wegen der Ablage nicht

**Anlass:** Die Initialisierung scheitert mit einer
[Fehlerkennung der Ablage](#nachschlagen-fehlerkennungen-der-ablage), etwa weil die Tabelle für Open NET fehlt.

**Folgen:** Kein Aufruf wird bedient, und **kein Auftrag läuft, auch kein Entzug**. Das gilt für alle Fachdomänen der
Installation. Zugriffe, die enden sollten, bleiben im Ziel bestehen. Schon laufende Instanzen arbeiten weiter.

**Schritte:**

1. Muss ein Zugriff sofort enden, sperren Sie ihn direkt im Zielsystem.
2. Beheben Sie die Ursache nach der Fehlerkennung, und starten Sie die Installation neu.
3. Prüfen Sie danach die offenen Entzüge in der Betriebssicht. Die BLF setzt sie selbst fort.
4. Nehmen Sie eine eigene Sperre im Ziel erst zurück, wenn der Entzug als verifiziert gezeigt wird.

**Erfolg:** Die Initialisierung gelingt, und kein Entzug ist mehr offen.

**Vorbeugen:** Legen Sie die Tabelle an, **bevor** Sie Open NET in eine laufende Installation aufnehmen, und starten Sie
während eines Ausfalls der Ablage keine Instanz neu.

## Den Ausfall der Ablage im Betrieb überstehen

**Folgen während des Ausfalls:**

- Laufende Instanzen arbeiten weiter. Verengungen wirken sofort, Entzüge laufen.
- Einträge bleiben ausstehend. Geht die Datenhaltung in dieser Zeit verloren, fehlen sie nach dem Restore.
- Kann Open NET die Einträge beim Vergleich nach einem Start nicht lesen, ruhen die Erweiterungen des Mandanten.

**Schritte:**

1. Achten Sie auf den Rückstand der Übertragungen in der Betriebssicht von Open NET und auf die Meldungen der BLF.
2. Stellen Sie die Ablage wieder her. Die BLF holt ausstehende Einträge nach.
3. Ist die Ablage endgültig verloren, richten Sie sie neu ein. Fehlen dort Einträge, die schon übertragen waren, gilt
   der Mandant als ungeprüft: [Bestätigen Sie ihn](#nach-einem-restore-wieder-anlaufen) wie nach einem Restore.

4. **Ein einzelner Eintrag ist fehlerhaft:** Dann bleiben die Erweiterungen dieses Mandanten auf Dauer zurückgehalten.
   Das Log der BLF oder die Meldung von Open NET nennt den Eintrag mit `entryId`. Sichern Sie ihn, entfernen Sie ihn aus
   `blf_archive_domain_restriction`, legen Sie ihn der Person vor, die über den Mandanten entscheidet, und lassen Sie
   den Mandanten bestätigen.

**Erfolg:** Der Rückstand verschwindet. Waren nur die Einträge nicht lesbar, laufen die Erweiterungen nach dem nächsten
Vergleich ohne Befund wieder.

## Nach einem Restore wieder anlaufen

**Voraussetzungen:** Alle Instanzen sind beendet, und die Ablage ist lesbar. Sonst startet nach dem Restore nichts.

**Schritte:**

1. Stellen Sie die Datenhaltung aus der Sicherung wieder her, **nicht** die Ablage.
2. Binden Sie keine ältere Version eines Adapters ein, als vor dem Restore lief.
3. Starten Sie mit der Restore-Angabe der BLF.
4. Prüfen Sie je Zielbindung im Ziel, was seit der Sicherung angelegt wurde, und weisen Sie das in Open NET nach. Regeln
   aus dieser Zeit kennt der wiederhergestellte Stand nicht.
5. Lassen Sie eine berechtigte Person über die gemeldeten Einträge entscheiden und den Bestand jedes Mandanten
   bestätigen.
6. Lassen Sie danach eine berechtigte Person die Restore-Sperre freigeben.

**Erfolg:** Jeder Mandant ist geprüft, und seine Erweiterungen laufen wieder. Bis dahin ruhen sie; Entzüge laufen.

**Wenn es scheitert:** Ohne den Nachweis aus Schritt 4 oder mit einem nicht entschiedenen Eintrag lässt sich der Mandant
nicht bestätigen.

**Grenzen:**

- **Geben Sie jeden Restore an.** Ohne Angabe erkennt Open NET ihn nur, wenn seit der Sicherung eine Verengung
  übertragen wurde.
- Ein Eintrag sagt, dass etwas verengt wurde, aber nicht worauf. Halten Sie dafür eine eigene Aufzeichnung bereit.
- Freigaben, die nach der Sicherung genehmigt wurden, fehlen und sind neu zu beantragen.

## Einen Mandanten sperren oder löschen

- **Sperren:** Alle Aufträge des Mandanten ruhen, auch Entzüge, und Open NET meldet für ihn nichts. Läuft eine Freigabe
  in dieser Zeit ab, bleibt der Zugriff im Ziel bestehen. Muss er enden, sperren Sie ihn dort.
- **Löschen:** Die BLF entfernt auch die Einträge in der Ablage. Nur wenn die Ablage dabei abgeschaltet war, bleiben sie
  dort: Entfernen Sie sie dann selbst aus `blf_archive_domain_restriction`.

## Nachschlagen: Fehlerkennungen der Ablage

| Fehlerkennung | Ursache | Abhilfe |
| --- | --- | --- |
| `ARCHIVE_CONFIGURATION_INVALID` mit `blf_archive_domain_restriction:MISSING` | Die schreibende Rolle findet die Tabelle nicht | Tabelle anlegen und Rechte geben |
| `ARCHIVE_CONFIGURATION_INVALID` mit `blf_archive_domain_restriction:NOT_READABLE` | Leserecht oder Spalte fehlt | Rechte und Spalten mit der Schemadatei vergleichen |
| `ARCHIVE_CONFIGURATION_INVALID` mit einer anderen Angabe | Betrifft die Ablage der BLF selbst | Anleitung der BLF |
| `ARCHIVE_UNAVAILABLE` | Datenbank der Ablage nicht erreichbar | Datenbank und Verbindung wiederherstellen |
| `PORT_NOT_CONFIGURED` mit `DomainRestrictionArchive` | Die Anwendung hat die Ablage nicht angebunden | Komposition berichtigen |
| `INSTALLATION_CONFIGURATION_INVALID` | Beim Start: Die Angabe von Open NET fehlt oder ist ungültig. Im Betrieb: Sie weicht von `INSTALLATION_ID` der BLF ab | Beide Kennungen gleich setzen und neu starten |
