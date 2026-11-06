# Language Learning App

A language-practice app for vocabulary and grammar, built with Marimo and
JavaScript AnyWidgets. JSON supplies the curriculum. The live app is a static
WebAssembly site on GitHub Pages; no hosted application backend is required.

## Quick start

Install [uv](https://docs.astral.sh/uv/), then run from the repository root:

```bash
uv sync
uv run apps/language_app.py
```

Python 3.13 or newer is required. To edit the notebook interactively:

```bash
uv run marimo edit apps/language_app.py
```

To test the browser-based export:

```bash
scripts/build.sh
uv run -m http.server --bind 127.0.0.1 -d _site
```

Open <http://localhost:8000>. Building updates generated files in `_site/`.
Setup, checks, and deployment details: [development guide](docs/development.md).

## Practice

Choose languages, a question set, difficulty, and optional tag-based focus.
Translation exercises support both directions; cloze practices one language.

- **Sentence builder:** assemble and reorder answer chips.
- **Word translation:** select a translation from the available chips.
- **Cloze:** choose a token for a blank in a sentence, with a translated hint when available.

Check your answer, reveal it, or navigate between questions. Selected chips
can be removed by clicking them; there is no separate Clear button. Sessions
show a summary, and lifetime statistics are stored in the browser.

## Project layout

- `apps/language_app.py`: application and embedded widget code.
- `apps/public/`: bilingual and monolingual curriculum JSON, plus `styles.css`.
- `scripts/`: local export, audit, and data maintenance tools.
- `docs/`: current guidance; `docs/background/` is for supporting evidence.
- `plans/`: proposals and progress; existing audit records remain in `plans/reports/`.

## Documentation

- [Architecture](ARCHITECTURE.md)
- [Development, validation, and deployment](docs/development.md)
- [Shared question rules](docs/question_generation_common_rules.md)
- Question types: [sentence builder](docs/sentence_builder_rules.md),
  [word translation](docs/single_word_translation_rules.md),
  [cloze](docs/cloze_word_rules.md)
- [Sentence-builder review checklist](docs/review_rules/sentence_builder_review.md)
- [Work queue](plans/backlog.md) and [Beads operations](docs/beads.md)
- [Agent instructions](AGENTS.md)

Current rules take precedence over historical plans. A clean automated audit
is not a substitute for linguistic review.
