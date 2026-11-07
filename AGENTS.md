# Language App: Agent Instructions

## Working style

- Build a simple language-practice app. Explain technical choices in plain language.
- Do not implement while we are only discussing. Start when the user approves the task.
- Make small, reviewable changes. Preserve unrelated edits.
- Keep the current Marimo/AnyWidget UI; minor improvements are fine within an approved task. Discuss stack or hosting changes first.
- For larger work, agree on a plan before implementation. Do not treat backlog ideas as approval to start.

## Architecture and tools

[ARCHITECTURE.md](ARCHITECTURE.md) defines the current stack and boundaries.
Flag deviations; agree whether to change the code or the architecture document.

- `apps/language_app.py`: Marimo app, Python exercise logic, and embedded JavaScript widgets.
- `apps/public/`: curriculum JSON and `styles.css`.
- `scripts/`: export, audit, and data maintenance tools.
- Use `uv`, Python type hints on function signatures, Polars, and Ruff.
- Follow [development checks](docs/development.md#validation). Do not apply broad formatting or automatic fixes outside the approved scope.

## Question generation and review

- Read [shared rules](docs/question_generation_common_rules.md), the relevant type-specific spec, and any applicable review checklist before changing questions.
- Accept legitimate alternatives that preserve meaning. Rewrite ambiguity when it undermines the learning goal.
- Automated checks do not prove naturalness, semantic equivalence, or complete answer coverage.
- Do not silently deviate from the rules. Explain the conflict and agree on a policy update first.
- Keep unapproved generated drafts outside `apps/public/`; that directory is published.
- Maintenance scripts can overwrite curriculum or reports. Inspect their behavior and explain the impact before running a mutating script.

## Documentation lifecycle

- `README.md`: introduction, setup, and links. Avoid duplicating detailed rules.
- `ARCHITECTURE.md`: current stack, boundaries, and major decisions—not future feature promises.
- `docs/`: current behavior, authoring rules, and operational guides. Keep them concise and update affected references with behavior changes.
- `docs/background/`: investigations, measurements, audit evidence, and historical reasoning. Not the source of truth for current behavior.
- `plans/`: proposed work and progress. State whether work is planned, implemented, or verified; record progress at the bottom of new plans.
- Beads is the task queue; `plans/backlog.md` is an entry point, not a second status list. Follow [the operating guide](docs/beads.md).
- Set `BEADS_DIR=/home/hsa/projects/language_app/.beads` explicitly per command, including setup/configuration/backup, and verify `bd where` before writes. Do not rely on cwd or `-C` alone, and do not initialize a store per jj workspace.
- Use a distinct actor and atomic `bd --actor SESSION update TASK-ID --claim` for specifically approved work. Stop on a rejected claim. Close as the same actor with a reason and evidence. Queue placement and `ready` output do not approve execution.
- Sync: follow "Sync with GitHub" in the shared PRIME.md. Beads data remote: MrAldrin/language_app-beads (private).
- Preserve source labels and approval limits. Ask before promoting deferred work or changing priorities; keep ownership and multi-session progress in Beads.
- Keep each fact in one primary document and link to it. Historical files currently under `plans/reports/` stay there until a separately approved move updates script paths and incoming links.
- On completion, update affected references and task status; keep unresolved verification separate. Do not delete or relocate historical plans without approval.

## Version control and deployment

- Use `jj`. Inspect status, graph, bookmarks, and diff before editing.
- Keep each logical outcome in a reviewable change. Describe it as `<category> - <goal>: <change>`; leave a clean working change above completed work.
- Do not move bookmarks, merge, or deploy without explicit approval. Code sync follows the shared PRIME.md. Do not copy another repository's bookmark conventions into this one.
- Production and dev GitHub Pages workflows can deploy on pushes to their configured branches. See [deployment](docs/development.md#deployment); treat a push as a possible deployment.
- Verify changes and report failed or unavailable checks honestly. Stop for user review after the approved task.
