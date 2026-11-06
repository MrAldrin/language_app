# Language App Architecture

## Current stack

- Marimo runs the Python application in `apps/language_app.py`.
- AnyWidget supplies the interactive question UI and browser-side lifetime
  statistics storage. Question rendering and answer checking use JavaScript.
- Curriculum is authored as JSON under `apps/public/`.
- Polars holds the canonical in-memory question data.
- GitHub Pages serves a static WebAssembly export; learner execution runs in
  the browser. There is no hosted application backend.

Keep this stack unless a migration is explicitly agreed.

## Storage and application boundaries

Authoring data and exercise presentation are separate:

1. **Storage:** bilingual folders (`en_nl/`, `de_no/`, etc.) contain sentence
   builder and word translation. Monolingual folders (`nl/`, `de/`) contain
   cloze exercises, optionally with translated hints.
2. **Adapter:** `transform_to_canonical()` converts JSON into a common Polars
   shape with text, hints, accepted answers, word pools, tags, and metadata.
3. **Question builder:** creates directional exercise payloads for the widget.
4. **Widget:** renders questions, builds the selected answer, and compares it
   with the canonical target and accepted alternatives.

Translation pairs are explicitly authored; the app does not derive new pairs
through an intermediate language.

## Question routing

The runtime uses `sentence_builder_multiple_choice`, `word_translation`, and
`cloze_word_choice`. `content.response_mode` retains presentation metadata;
it does not replace these discriminators with a generic translation type.

For translation exercises, direction chooses the source prompt and source-side
hint. The target side supplies the answer, accepted alternatives, and pool.

For cloze, the adapter stores the practice-language sentence on both canonical
text sides. A translated source-language hint lives in `hint_l1`/`hint_l2`.
The target is extracted with `text.split()[hidden_word_index]`; the widget
receives the full practice sentence and blank index.

## Answer contract

The loader builds pools from canonical text (or the cloze hidden token),
accepted tokens, and extra options, with normalized deduplication. The widget
compares normalized selected text against the target and `accepted`.
It does not judge semantic equivalence; that is an authoring responsibility.

[Shared question rules](docs/question_generation_common_rules.md) define
meaning preservation. Sentence-builder accepted answers must use canonical
text tokens only. Word translation and cloze may accept equivalent alternatives.
Do not rewrite data merely to force one answer when several are legitimate.

## Documentation boundaries

- `README.md`: setup, deployment commands, and project introduction.
- `docs/`: current authoring rules and reference guidance.
- `plans/`: proposals, historical progress, and unfinished work; plans do not
  prove a feature or check exists.
- Beads: task status and ownership; [queue entry point](plans/backlog.md) and
  [operating guide](docs/beads.md). Markdown plans are supporting detail.
- [Cleanup follow-up](plans/sentence_builder_cleanup_backlog.md): detailed
  content review tasks and audit limitations.

If implementation differs from these boundaries, flag it before changing the
architecture or documenting proposed behavior as implemented.
