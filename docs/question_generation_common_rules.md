# Question Generation Common Rules

This is the shared, high-level ruleset for all question generation in the language app.


## Schema

Each question object must include:

- `id`: sequential integer
- `question_type`: discriminator for interaction type
- `difficulty`: integer `1-10`
- `tags`: canonical namespaced labels (`namespace:value`)
- `translations`: language payload(s) used by that question type

Common translation payload fields:

Each answer-bearing `translations.<lang>` object must contain:
- `text`: canonical text in that language
- `accepted`: alternative correct answers; use an empty list when none exist
- `distractors`: 3–6 extra answer options

Cloze hint-only translations require only `text`. See the type-specific specs.

Type-specific payload fields:

- `hint`: optional field inside a word-translation language payload
- `content`: top-level interaction metadata for sentence builder and cloze
- `hidden_word_index`: inside the cloze practice-language payload


## General authoring Rules

- Keep grammar and spelling correct in every language.
- Use correct written characters and orthography for each language (for example `kjørte`, not `kjorte`; `fløy`, not `floy`).
- Do not replace language-specific characters with ASCII approximations.
- Prefer natural, modern phrasing.


## Definitions:
- Token set: All the possible words the user can choose from.
  - sentence builder: canonical `text` words plus extra options
  - word translation: canonical answer plus accepted alternatives and extra options
  - cloze: hidden token plus accepted alternatives and extra options

The current loader also adds `accepted` tokens to the pool. Sentence-builder authoring must not rely on that: accepted sentences use only canonical `text` tokens.


## Detailed description of the fields
This part explains the intent of the fields and the rules they have to follow


### distractors:
Distractors are wrong-but-plausible options that test the tagged learning goal.
- Use 3–6 entries in the stored `distractors` list.
- Avoid clues from punctuation or capitalization.
- A valid answer must never be offered and then marked wrong.

For word translation and cloze, the existing `distractors` field can also contain an option listed in `accepted`. Such an option is an accepted answer, not a true distractor; the loader also adds accepted answers to the pool. This compatibility convention does not apply to sentence builder.

Distractors should NEVER contain:

- misspellings 
- unaccepted synonyms or other valid answers
- contraction variants used as traps
- orthographic trap options


### accepted:

Accept legitimate alternatives only when they preserve the prompt's meaning and satisfy its hints or context. Rewrite ambiguity when it weakens the intended learning goal.

- Sentence builder: allow `word_order` or `text_subset` alternatives made only from canonical `text` tokens. A subset must preserve the full source meaning; omitting words is not automatically valid.
- Word translation: allow equivalent forms that match the requested meaning, number, case, and register.
- Cloze: allow replacement tokens that fit both the sentence and any meaning supplied by the translated hint.

Token validity and grammaticality alone do not prove semantic equivalence. Do not silently remove valid alternatives to force a single answer.


## Canonical Tag System

All tags must follow:

- `namespace:value`

Recommended namespaces:

- `family:*` (for broad families, e.g. `family:pronoun`)
- `pronoun_type:*` (e.g. `pronoun_type:personal`)
- `case:*`, `person:*`, `number:*`, `role:*`, `gender:*`, `register:*`, `deixis:*`
- `tense:*`, `pos:*`, `grammar:*`
- `topic:*` (domain/theme labels)
- `feature:*` (non-topic semantic distinctions)

Tag policy notes:

- Keep tags concise and high-signal; avoid redundant synonyms when one canonical tag already captures meaning.


General namespace intent:

- `topic:*` = scenario/domain context (`topic:travel`, `topic:family`)
- `pos:*` = part-of-speech focus (`pos:verb`, `pos:adjective`, `pos:pronoun`)
- `grammar:*` = grammar intent (`grammar:question`, `grammar:negation`)
- `tense:*` = tense dimension (`tense:present`, `tense:past`, `tense:future`)
- `feature:*` = non-topic semantic distinctions used when they add targeting value


## File Families and Naming

### Pair-based files (bilingual)

Stored under `apps/public/<lang1>_<lang2>/`:

- `sentence_builder.json`
- `single_word_translation.json`


### Language-based files (monolingual)

Stored under `apps/public/<lang>/`:

- `cloze_word.json`


## Type-Specific Specs

- Sentence builder: `docs/sentence_builder_rules.md`
- Word translation: `docs/single_word_translation_rules.md`
- Cloze word choice: `docs/cloze_word_rules.md`
