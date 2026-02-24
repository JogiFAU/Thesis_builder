# Dissertation mit LLMs: Konkrete Architektur und Workflow

## 1) Zielbild (hybrider Ansatz)

- **LLM automatisiert Vorarbeit**: Strukturierung, Quellenaufbereitung, Entwurfsfassungen, Konsistenzchecks.
- **Du triffst alle wissenschaftlich relevanten Entscheidungen**: zentrale Argumentation, Interpretation, finale Claims, finale Formulierungen.
- **Jede inhaltliche Aussage bleibt quellengebunden und überprüfbar**.

---

## 2) Empfohlene Tool-Architektur (privat, pragmatisch)

### Ebene A: Wissensbasis
- **Zotero + Better BibTeX** für Literaturverwaltung.
- Ablage der Primärquellen (PDFs/Notizen) lokal in klarer Ordnerstruktur.
- Optional: täglicher Export der Bibliografie (`.bib`) in dein Projekt.

### Ebene B: Retrieval / RAG
- Ingestion-Pipeline (z. B. Python):
  - PDFs + Notizen einlesen
  - Chunks erzeugen (ca. 500–1200 Tokens)
  - Metadaten setzen (`author`, `year`, `topic`, `chapter`, `source_id`)
- Embeddings + Vektorstore (einfach lokal: **Chroma** oder **Qdrant**).

### Ebene C: Schreib- und Review-Pipeline
- **Modell A (Author)** erstellt Outline + Entwurf.
- **Modell B (Reviewer)** prüft Claim–Evidence-Fit, Lücken, mögliche Halluzinationen.
- Ergebnisse gehen in einen **manuellen Review-Schritt**.

### Ebene D: Ausgabe + Versionierung
- Kapitel in Markdown/LaTeX führen.
- Git-Repository für:
  - Kapitelstände
  - Prompts
  - Review-Notizen
  - Änderungslog

---

## 3) Ordnerstruktur (Template)

```text
thesis-assistant/
  data/
    raw_papers/
    notes/
    bibliography/
  index/
    vector_store/
    chunk_manifest.jsonl
  prompts/
    outline.prompt.md
    draft.prompt.md
    review.prompt.md
    revise.prompt.md
  chapters/
    01_intro.md
    02_related_work.md
    ...
  reviews/
    2026-02-24_ch02_review.md
  scripts/
    ingest.py
    retrieve.py
    run_chapter_pipeline.py
  logs/
    pipeline_runs.jsonl
  CHECKLIST_REVIEW.md
```

---

## 4) Rollenmodell für LLMs

### Rolle 1: Author (Entwurf)
**Aufgabe**: Aus Ziel + relevanten Quellen einen Entwurf erzeugen.

**Muss-Regeln im Prompt**:
1. Nutze nur übergebene Quellen.
2. Markiere Unsicherheit explizit.
3. Hinter jeden zentralen Claim eine Quellen-ID.
4. Keine erfundenen Zitate, keine erfundenen Zahlen.

### Rolle 2: Reviewer (kritisch)
**Aufgabe**: Entwurf angreifen, nicht bestätigen.

**Muss-Regeln im Prompt**:
1. Identifiziere unbelegte Aussagen.
2. Suche Argumentationssprünge.
3. Prüfe, ob Quelle wirklich den Claim stützt.
4. Erzeuge priorisierte Korrekturliste (High/Med/Low).

---

## 5) Prompt-Templates (kurz und robust)

## 5.1 Outline Prompt

```md
System: Du bist ein wissenschaftlicher Schreibassistent.
User:
Ziel des Abschnitts: {{goal}}
Kapitelkontext: {{chapter_context}}
Verfügbare Quellen (mit IDs): {{sources}}

Aufgabe:
1) Erstelle eine präzise Gliederung (max. {{n_sections}} Unterpunkte).
2) Nenne pro Unterpunkt: zentrale Aussage, benötigte Evidenz, passende Quellen-IDs.
3) Nenne offene Lücken/fehlende Evidenz separat.
Regeln: Keine Inhalte ohne Quellenbezug behaupten.
```

## 5.2 Draft Prompt

```md
System: Du schreibst akademisch präzise, transparent und quellengebunden.
User:
Gliederung: {{outline}}
Quellenkontext: {{retrieved_context}}
Zielstil: {{styleguide}}

Aufgabe:
Schreibe einen Entwurf ({{max_words}} Wörter).
Regeln:
- Hinter zentrale Claims [source_id]
- Unsichere Punkte als "UNSICHER:" markieren
- Keine neuen Quellen erfinden
- Keine Fakten ohne Quellbezug
```

## 5.3 Review Prompt

```md
System: Du bist strenger Reviewer für eine Dissertation.
User:
Entwurf: {{draft}}
Quellen: {{retrieved_context}}

Aufgabe:
1) Liste alle unbelegten oder schwach belegten Claims.
2) Prüfe Logik, Begriffskonsistenz, methodische Sauberkeit.
3) Gib Korrekturvorschläge mit Priorität (High/Med/Low).
4) Liefere eine "Blocker-Liste" vor Finalisierung.
```

---

## 6) Was automatisieren, was manuell machen?

## Gut automatisierbar
- Paper-Zusammenfassungen
- Mapping von Quellen auf Unterkapitel
- Erstentwürfe mit Quellenmarkern
- Konsistenzchecks (Terminologie, Abkürzungen, Redundanz)

## Teilautomatisierbar (mit Pflichtreview)
- Related-Work-Synthese
- Gegenüberstellung konkurrierender Positionen
- Einleitung/Abstract-Varianten

## Manuell bleiben (zwingend)
- Forschungslogik und zentrale Argumentation
- Interpretation der Ergebnisse
- Methodische Begründungen
- Finale wissenschaftliche Claims und Schlussfolgerungen

---

## 7) Qualitäts-Gates vor „final“

Für jeden Abschnitt:
1. **Source Gate**: Jeder starke Claim hat mindestens eine belastbare Quelle.
2. **Reasoning Gate**: Kein Argumentationssprung ohne Brücke.
3. **Scope Gate**: Keine Überverallgemeinerung aus schwacher Evidenz.
4. **Style Gate**: Terminologie konsistent, keine redundanten Absätze.
5. **Compliance Gate**: Zitierstil und Uni-Richtlinien eingehalten.

---

## 8) Sicherheits- und Ethikregeln

- Keine vertraulichen/urheberrechtlich problematischen Daten unreflektiert an externe APIs senden.
- Dokumentiere verwendete Modelle, Versionen und Datum je Kapiteliteration.
- Kennzeichne LLM-Beiträge intern (Audit-Log), auch wenn nicht in der Arbeit offengelegt.
- Prüfe die Promotionsordnung/Leitlinien zur KI-Nutzung.

---

## 9) Konkreter 14-Tage-Startplan

## Tage 1–3
- Zotero bereinigen, Schlüsselquellen priorisieren.
- Kapitelziele als 1-Seiten-Briefs formulieren.

## Tage 4–7
- RAG-Ingestion für Kernkorpus aufsetzen.
- Retrieval-Qualität mit 10 Testfragen prüfen.

## Tage 8–10
- Pipeline für ein Kapitel fahren: Outline → Draft → Review → Revise.
- Review-Checkliste schärfen.

## Tage 11–14
- Zweites Kapitel mit gleicher Pipeline bearbeiten.
- Prozessmetriken erfassen:
  - Zeitersparnis
  - Anzahl Blocker pro Iteration
  - Anteil manuell korrigierter Claims

---

## 10) Tool-Auswahl (einfacher Start)

- **Schnellstart ohne viel Engineering**:
  - NotebookLM + Zotero + manuelle Kapitelarbeit
- **Skalierbarer Workflow**:
  - OpenAI/Anthropic/Gemini API + LlamaIndex/LangChain + Chroma/Qdrant + Git

Faustregel:
- Wenn du primär explorierst: NotebookLM zuerst.
- Wenn du wiederholbare Kapitelpipelines willst: API-Setup aufbauen.
- In beiden Fällen: final immer menschliches wissenschaftliches Review.
