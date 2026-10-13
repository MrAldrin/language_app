# Development Guide

Run commands from the repository root. Use Python 3.13+ and
[uv](https://docs.astral.sh/uv/).

## Setup and local use

```bash
uv sync
uv run apps/language_app.py
# Interactive notebook editing:
uv run marimo edit apps/language_app.py
```

In a new jj workspace, ignored files such as `.venv/` are not copied. Run
`uv sync` again; use disposable browser data when testing lifetime statistics.

## Validation

For Python or notebook changes, run non-mutating checks first:

```bash
uv run ruff format --check .
uv run ruff check .
uv run marimo check apps/language_app.py
```

Review diagnostics before using formatters or fixes. Keep unrelated repairs
out of the current task. There is no automated test suite configured yet;
these checks are not a substitute for exercising the app.

For sentence-builder content, write audit outputs to a temporary directory
so existing evidence is not overwritten:

```bash
report_dir=$(mktemp -d)
uv run python scripts/audit_sentence_builder.py \
  --report-json "$report_dir/audit.json" \
  --summary-md "$report_dir/summary.md" \
  --accepted-inventory-json "$report_dir/inventory.json" \
  --accepted-inventory-md "$report_dir/inventory.md"
```

The script scans sentence-builder datasets only. It checks structure and
selected token/policy conditions, not all authoring rules or linguistic quality.
Read the [question rules](question_generation_common_rules.md) and do a
meaning-preservation review. See [known follow-ups](../plans/sentence_builder_cleanup_backlog.md).
Without output overrides, the script overwrites reports in `plans/reports/`.
Other maintenance scripts may rewrite datasets; do not run them casually.

## Browser-based export

```bash
scripts/build.sh
uv run -m http.server --bind 127.0.0.1 -d _site
```

The build writes `_site/index.html` and copies `apps/public/`. Open
<http://localhost:8000>. This checks the browser/WASM path rather than only
local Python execution. The helper does not fail fast on every command error;
inspect its output and verify the resulting page, not just its final message.

For behavior changes, check the affected question types and directions,
answer selection/reordering/removal, Check and Reveal, navigation, session
summary, and lifetime statistics as relevant. Local checks do not prove the
live deployment or real-device behavior.

## Deployment

Both workflows export the same static app and publish `_site/`:

- [Production workflow](../.github/workflows/deploy-main.yml): push to `main`
  or manual dispatch, with builds restricted to `MrAldrin/language_app`.
- [Dev workflow](../.github/workflows/deploy-dev.yml): push to `dev` or manual
  dispatch, restricted to `MrAldrin/language_app_dev`.

Get explicit approval before pushing or dispatching a deployment. Verify the
repository, destination, and intended change; run relevant checks and test a
fresh WASM export. After deployment, check the actual site and record any
unresolved device verification in the [backlog](../plans/backlog.md).
GitHub Pages is the current host; Railway is only an idea, not configured here.
