# Open NET

[English](README.md) | **Deutsch**

Open NET ist ein quelloffenes, einbettbares Framework für Network Access Governance, derzeit in der Anforderungsphase.
Es soll fachlich autorisierte Kommunikationsbeziehungen verwalten und daraus deklarative Vorgaben für externe
Netzwerk-Zielsysteme ableiten. Im Mittelpunkt stehen Workloads, Dienste und Endpunkte und die Frage, wer mit wem
kommunizieren darf, nicht die Administration einzelner Geräte. Geplant ist eine Bibliothek für Kotlin/JVM-Anwendungen;
ein eigener Server ist für den fachlichen Kern nicht nötig.

Open NET gehört zu IDA (Identity Driven Architecture).

> **Stand: Anforderungsphase. Es gibt noch keinen Code und kein Release.** Lastenheft und Architektur liegen als
> Entwurf vor; die Spezifikation behandelt bisher einen Teil der Anforderungen (siehe unten). Alle Fähigkeiten unten
> beschreiben das Ziel. Die Projektdokumente sind auf Deutsch verfasst.

## Warum Open NET?

Eine Firewall-Regel zeigt, was erlaubt ist, aber oft nicht, wer es genehmigt hat, wofür und wie lange. Open NET soll
diese Lücke schließen: Jede verwaltete Freigabe geht auf eine fachliche Entscheidung zurück, und endet der Bedarf,
wird der Entzug angestoßen.

## Kerngedanke

1. **Freigeben:** Eine Kommunikationsberechtigung beschreibt Quelle, Ziel, Richtung, Dienst und Gültigkeit. Sie wird
   beantragt und nach konfigurierbaren Regeln genehmigt.
2. **Ableiten:** Gültige Freigaben werden je Zielressource zu einem eindeutigen, versionierten Sollzustand
   zusammengeführt.
3. **Umsetzen:** Austauschbare Adapter gleichen das Zielsystem mit dem Sollzustand ab. Durchgesetzt werden die Regeln
   im Zielsystem, nicht in Open NET.
4. **Verifizieren:** Eine Änderung zählt erst als Erfolg, wenn sie aus dem Ziel zurückgelesen wurde und dem Sollzustand
   entspricht.

Im Zweifel wird kein Zugriff erweitert: Ohne gültige Freigabe entsteht keine erlaubende Vorgabe, und was ein Ziel nicht
sicher umsetzen kann, wird abgewiesen statt abgeschwächt.

## Was es können soll

- **Modell:** Endpunkte, Workloads, Dienste, Zonen und Zielbindungen als typisierte, mandantengebundene Objekte
- **Governance:** Anfragen mit Genehmigung, Funktionstrennung, Befristung, Widerruf und Rezertifizierung
- **Regeln:** deklarative, versionierte Kundenregeln; ausführbarer Kundencode wird abgewiesen
- **Provisionierung:** Ingress-, Egress- und Firewall-Freigaben mit kontrollierter Behandlung von Teilwirkung,
  Timeout und Wiederaufnahme
- **Bestand und Drift:** Abweichungen erkennen; fremde Regeln melden, nicht verändern
- **Audit und Betrieb:** nachvollziehbare Entscheidungskette, klare Anzeige, wo nach einem Entzug noch Zugriff möglich
  sein kann, sichere Wiederaufnahme nach einem Restore

Nicht dazu gehören eine eigene Firewall oder Paketfilterung, Routing, NAT, Load Balancing, Anmeldung und
Identitätsverwaltung. Umfang und Grenzen legt das [Lastenheft](spec/lastenheft.md) fest.

## Einordnung

- **BLF (Business Logic Framework):** die fachdomänenneutrale Grundlage. Open NET setzt dessen generische
  Provisionierung voraus und baut keine eigene. Ihre Verfügbarkeit ist eine noch nicht nachgewiesene externe
  Voraussetzung.
- **[Open IAM](https://github.com/ida-open/open-iam):** keine Abhängigkeit. Eine Anwendung soll beide gemeinsam
  oder Open NET allein nutzen können.
- **Zieladapter:** entstehen in eigenen Projekten gegen öffentliche Portverträge. Open NET soll dafür ein Testkit und
  ein simuliertes Netzwerkziel liefern, aber keine Adapter für konkrete Produkte.

## Stand des Projekts

- Das [Lastenheft](spec/lastenheft.md) ist ein Entwurf (Version 0.1.0) und nicht abgenommen. Offen sind unter anderem
  die verbindlichen Betriebsgrenzen und das Lastprofil.
- Die [Spezifikation](spec/specification.md) legt fest, wie Netzwerkobjekte und ihre Adressen geführt, Berechtigungen
  geprüft, genehmigt, aufgelöst und rezertifiziert und Zieladapter eingebunden und gewechselt werden, dazu Entzug,
  Umgang mit Abweichungen im Ziel und Abgleich nach einem Restore, außerdem Vertragsfälle, Veröffentlichung, Telemetrie
  und Betriebsgrenzen; deren Werte sind noch nicht festgelegt. Solange es die BLF-Provisionierung nicht als Code gibt,
  kann in kein Ziel geschrieben werden; ihr Vertrag ist spezifiziert, und keine bekannte Lücke darin verhindert
  Schreiben oder Entziehen. Die [Architektur](spec/architecture.md) ist ein erster Entwurf.
- Die [Roadmap](docs/plan/planning/in-progress/roadmap.md) ist noch eine unausgefüllte Vorlage.
- Die [Architekturentscheidungen](docs/plan/adr/README.md) stehen mit ihrem Status im Index.
- Die [Anwenderdokumentation](docs/user/README.md) enthält eine erste Anleitung für Betreiber, zu Ablage und Restore.
- `make gates` prüft die benötigten Werkzeuge, die Dokumente und die Integrität der mitgelieferten Regeln und Vorlagen
  für den Entwicklungsprozess (`.harness/baseline/`). Gates für Code gibt es noch nicht.

## Mitarbeiten

Gebraucht wird Linux (x86_64 oder arm64) mit `bash` ab 4.0, `git`, GNU `make`, `sha256sum`, `curl` und `tar`. Die
folgenden Schritte brauchen kein Docker.

```bash
make dcheck-fetch    # holt das Prüfwerkzeug für die Dokumente, braucht einmalig Netz
make hooks-install   # aktiviert den commit-msg-Hook
make gates           # läuft ohne Netz
```

Jede Commit-Message muss die betroffene Anforderung oder Architekturentscheidung nennen, etwa `LH-FA-01` aus dem
Lastenheft; der Hook prüft, ob eine Kennung vorhanden ist. Regeln und Arbeitsweise stehen in
[`AGENTS.md`](AGENTS.md) und [`harness/README.md`](harness/README.md), alle Targets zeigt `make help`.

Beide README-Fassungen haben denselben Inhalt und werden gemeinsam geändert.

## Lizenz

[MIT](LICENSE)
