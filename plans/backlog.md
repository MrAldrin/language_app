# Backlog

The central index of unfinished work. Details belong in linked plans or docs.
Items here do not authorize implementation. See
[documentation lifecycle](../AGENTS.md#documentation-lifecycle).

Tags: `bug`, `feature`, `infra`, `data`, `refactor`, `docs`, `test`.

## Next

Approved work, in order; the top item is done first.

No implementation task selected. Agree on the next item with the owner.

## Later

Deferred follow-ups already identified; scheduling and implementation scope
still need approval.

- [ ] [data] Complete the meaning-preservation and distractor-count follow-ups
  from [documentation reconciliation](sentence_builder_cleanup_backlog.md).
- [ ] [docs] Move retained audit evidence to `docs/background/` and retire or
  clearly separate historical plans. Update audit output paths and incoming
  links together; preserve unresolved tasks. See
  [background documentation](../docs/background/README.md).

## Ideas

Possibilities, not commitments.

- [feature] Build a small question-review workflow: draft, validate, preview
  as a learner, approve/edit/reject with reasons, then publish. Keep drafts out
  of `apps/public/`. Start with one question type and language pair.
- [data] Use reviewed good/bad examples and corrections to guide batch
  generation. Keep separate evaluation examples to measure improvement.
- [refactor] Extract reusable exercise and validation logic from the large
  notebook while preserving the current UI. Add behavior tests before broad changes.
- [infra] Reconsider Svelte/FastAPI and Railway only if online review or synced
  progress justifies a backend. The current decision is to keep Marimo and
  static hosting. See [architecture](../ARCHITECTURE.md).
- [test] Establish automated exercise tests and decide which checks belong in
  CI. There is no test suite configured currently.
- [refactor] Fix existing Ruff diagnostics and formatting in a small code-only
  cleanup. See the [baseline record](../docs/background/workflow-check-baseline.md).
- [infra] Make the local export helper fail fast and avoid stale exported
  assets. See [export behavior](../docs/development.md#browser-based-export).
- [data] Reassess the disabled lexical heuristic before implementing its old
  redesign proposal. See [step 14](sentence_builder_step12_step14_plan.md).

## Manual checks

Owner/device verification; local tooling is not live-site evidence.

No new deployment or device check is claimed or scheduled by the documentation
cleanup. Add concrete checks here when a behavior change or deployment needs them.
