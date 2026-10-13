# Workflow Check Baseline

Evidence captured during the repository-workflow documentation cleanup.
No Python files were changed or automatically fixed in that task.

## Commands and results

- `uv run marimo check apps/language_app.py`: passed without diagnostics.
- `uv run ruff format --check .`: failed; `apps/language_app.py` needs formatting.
- `uv run ruff check .`: failed with five existing findings:
  - `F841`: `question_attempt_counts`, `is_last_question`, and `incorrect` in
    `apps/language_app.py`.
  - `F841`: `distractors` in `scripts/cleanup_sentence_builder.py`.
  - `F401`: unused `os` import in `scripts/migrate_schema.py`.

These are a snapshot, not permanent expected failures. Re-run the commands
before fixing them. The code cleanup remains an idea in the
[backlog](../../plans/backlog.md), not an approved part of documentation work.
Current commands and their purpose live in the
[development guide](../development.md#validation).
