# Harness

---

## Purpose

Dieser Harness verbindet bestehende Spezifikationen, ADRs,
Planning-Dokumente und Gates. Er ist **kein Ersatz** für `spec/` oder
`docs/`, sondern ein **Einstiegspunkt** für Menschen und AI-Code-Agenten.

Wenn diese Datei einer kanonischen Quelle widerspricht, **gewinnt die
kanonische Quelle**, und diese Datei wird angepasst.

Strukturregeln (Verzeichniskonvention, ID-Schemata, Modus-Deklarationen
pro Sub-Area, Zusatzklassen für Sensors-Bindung) sowie Adaptionen ggü.
der adoptierten Baseline leben in [`conventions.md`](conventions.md).
Diese Datei dupliziert sie nicht.

## Source precedence

| Rang | Datei | Charakter |
|---|---|---|
| 1 | [`spec/lastenheft.md`](../spec/lastenheft.md) | vertraglich abnahmebindend |
| 2 | [`spec/specification.md`](../spec/specification.md) | technisch fortschreibbar |
| 3 | [`spec/architecture.md`](../spec/architecture.md) | Komponenten/Sequenzen, meilensteinfrei |
| 4 | [`docs/plan/adr/`](../docs/plan/adr/) | Architekturentscheidungen |
| 5 | [`docs/plan/planning/in-progress/roadmap.md`](../docs/plan/planning/in-progress/roadmap.md) | Wellen-Sequenz |
| 6 | `docs/user/*` *(falls vorhanden)* | Operations, Quality, Releasing | <!-- d-check:ignore (Verzeichnis optional; entlinkt, da im frischen Repo selten vorhanden) -->
| 7 | [`README.md`](../README.md) | Projekt-Überblick |
| 8 | [`AGENTS.md`](../AGENTS.md) | Agent-Briefing |
| 9 | diese Datei | Harness-Einstieg |

> Die Ränge 1–3 sind die **drei Spec-Straten** — Vertrag, Technik, Sicht —,
> und alle drei sind obligatorisch (Baseline-Regelwerk
> `grundlagen-referenz-richtung.md` §Spec-Straten). **Adaption ist die
> Zwei-Straten-Form, nicht die Drei-Straten-Form**: Wer Rang 2 streicht,
> deklariert das als `MR-<NNN>` in [`conventions.md`](conventions.md) und
> nummeriert neu (dann acht Ränge).

## Guides (Feedforward-Quellen)



| Quelle | Inhalt |
|---|---|
| [`spec/lastenheft.md`](../spec/lastenheft.md) | Anforderungen, IDs, Akzeptanzkriterien |
| [`spec/specification.md`](../spec/specification.md) | technische Details, Defaults |
| [`spec/architecture.md`](../spec/architecture.md) | Komponenten, Schichten, Constraints |
| [`docs/plan/adr/`](../docs/plan/adr/) | Architekturentscheidungen |
| [`docs/plan/planning/`](../docs/plan/planning/) | Slice-Pläne und Roadmap |
| [`AGENTS.md`](../AGENTS.md) | Hard Rules, Source Precedence, Workflow |
| [`conventions.md`](conventions.md) | repo-lokale Strukturregeln, Adaptions-Block (`MR-*`), Modus-Deklarationen |
| `.harness/skills/reviewer.md` | Reviewer-Skill: HIGH-Liste, Kategorien-Regeln, Negativbefund-Pflicht, Output-Schema (Modul 10) — nächste Rolle nach Schritt 8 des Minimal Agent Workflow, nicht Teil der Implementer-Eingabe |
| `.harness/baseline/<tag>/regelwerk/` (vendored; `README.md` = Index) | adoptiertes Betriebsregelwerk in Agenten-Kurzform — **präsente nachschlagbare Vertiefung**, pro Entscheidung abschnittsweise (siehe [`AGENTS.md`](../AGENTS.md) §1); derivativ, Stand/Tag siehe [`conventions.md`](conventions.md) §Baseline |
| `.harness/baseline/<tag>/templates/` (vendored, parallel) | Referenz-Form der Skelette, auf die das Regelwerk mit `../templates/…` als „Ziel-Form" verweist (netzlos, weil parallel zu `regelwerk/`); Vorlagen zum Kopieren-und-Ausfüllen |

## Sensors (Feedback-Gates)



| Target | Vertrag | Bindung |
|---|---|---|
| `make docs-check` | Doku-Referenzen und Dokumentregeln nach `.d-check.yml`, einzeln aufrufbar | Tool-Pin (Digest) in `d-check.mk` |
| `make gates` | alle Gates dieses Repos: Umgebung, Integrität der Baseline und Doku-Gate; danach der Gate-Nachweis | — |

`make docs-check` fährt das Binary aus `make dcheck-fetch`; fehlt es, läuft dieselbe Prüfung im gepinnten
Docker-Image. In `make gates` läuft die docker-lose Fassung `make docs-check-host`.

**Werkzeuge — genannt, weil der Lauf sie braucht, aber kein Gate:**

| Target | Tut was | Bindung |
|---|---|---|
| — | keine eigenen Werkzeug-Targets; `repo.mk` enthält keine Targets | — |

**Aktueller Lauf-Status:** lokal `make gates`; eine CI ist nicht eingerichtet.

**Rote Gates:** keine dauerhaft roten Gates, es gibt keinen Carveout.

**Nicht behauptet:** Gates für Code (Lint, Tests, Architektur, Abdeckung) gibt es nicht, weil es noch keinen Code gibt.

**Targets der Werkzeug-Fragmente:** [`mk/ai-harness-init.md`](mk/ai-harness-init.md) — der Teil dieses Index,
den `ai-harness-init` bei jedem Lauf neu schreibt; was das Repo über eines dieser Targets entscheidet,
steht in dieser Zeile: `make environment-check` läuft als erster Check in `make gates`, seine Sensor-Datei ist
[`sensors/environment-check.md`](sensors/environment-check.md).

## Traceability rules

- PRs/Commits **müssen** mindestens eine `LH-*`- oder `ADR-*`-ID nennen.
- Nach `make hooks-install` weist der commit-msg-Hook Messages ohne Kennung ab. Er prüft nur, ob eine Kennung
  vorhanden ist, nicht, ob sie passt, und lässt auch `MR-*` und `slice-*` gelten.
- Neue oder geänderte Anforderungen brauchen einen Beleg: Test, Gate, Demo oder ADR.
- Neue ADRs müssen im ADR-Index ergänzt werden.
- Änderungen an Planning-Dokumenten müssen die Lifecycle-Regeln beachten (open → next → in-progress → done;
  reine `git mv`-Commits siehe AGENTS.md §3.3).

## Safety and scope boundaries



- Open NET leitet Vorgaben ab, durchgesetzt werden sie in den Zielsystemen. Eine eigene Firewall, Paketfilterung,
  Routing, NAT oder Load Balancing entsteht hier nicht (Lastenheft §5).
- Im Zweifel kein erweiterter Zugriff: Ohne gültige Freigabe entsteht keine erlaubende Vorgabe, und nicht unterstützte
  Parameter werden nicht durch weiter gefasste Regeln ersetzt (`LH-FA-02`).
- Eine Änderung gilt erst als Erfolg, wenn der verwaltete Umfang durch Lesen vollständig verifiziert ist (`LH-FA-06`).
- Fremdbestand bleibt unverändert; eine Übernahme braucht eindeutige Zuordnung und ausdrückliche Freigabe
  (`LH-FA-08`).
- Secrets stehen nie in Logs, Audit oder Fehlerantworten (`LH-QA-02`).
- Kundenlogik ist deklarativ (`LH-QA-01`). Die generische Provisionierung und konkrete Produktadapter entstehen
  außerhalb dieses Repos (Lastenheft §5).

## Minimal agent workflow

1. Diese Datei lesen.
2. Relevante kanonische Quelle lesen.
3. Betroffene IDs identifizieren.
4. Kleinste Änderung planen.
5. Engsten nützlichen Sensor laufen lassen.
6. Repo-weiten Gate-Lauf vor Handoff (`make gates`).
7. Doku/Indizes aktualisieren, falls ein öffentlicher Vertrag berührt.
8. Ausgeführte Sensors und verbleibende Risiken berichten.

Dieser Workflow deckt ausschließlich die Implementer-Rolle ab. Schritt 8
ist der Rollenwechsel, kein Abschluss: Bericht → Handoff an Reviewer
(`.harness/skills/reviewer.md`, siehe §Guides) → Verifier. Kein
Self-Review — anderer Kontext findet andere Findings, derselbe Kontext
dieselben blinden Flecken (Baseline-Regelwerk `modul-08-agentenrollen.md`).

## Leseordnung

Regeln dieser Sektion: Baseline-Regelwerk `grundlagen-harness-dateien.md`
§harness/README.md als Einstiegspunkt — die Menschen-Hälfte des Einstiegs:
drei bis fünf **geordnete** Zeiger, was ein neuer Mensch zuerst liest und was
bei Bedarf; eine Leseordnung, die alles nennt, ist keine.

1. [`README.md`](../README.md) — Zweck, Einordnung und Stand des Projekts.
2. [`spec/lastenheft.md`](../spec/lastenheft.md) — Geltungsbereich (§1), Anforderungen und Grenzen (§5).
3. [`AGENTS.md`](../AGENTS.md) — die harten Regeln (§3) und der Arbeitsablauf (§6).
4. Bei Bedarf [`conventions.md`](conventions.md) — Baseline, ID-Schema und Adaptionen.
