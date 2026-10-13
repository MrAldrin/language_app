# Sentence Builder Cleanup Follow-up

Detailed content follow-ups linked from the [central backlog](backlog.md).
This file is not a second project-wide priority list.

## Verified baseline

The stored audit and accepted inventory match a fresh run on the current data:
6 files, 300 questions, 12 accepted alternatives, zero implemented audit findings.
Historical cleanup and a language-review pass are recorded in the
[execution checklist](sentence_builder_execution_checklist.md).

This is not a claim that every authoring rule or linguistic decision passes.
The old generated backlog contained zero automated findings; it did not track
all remaining review work.

## Remaining work

- Review meaning preservation for German question 33 in `de_en`, `de_nl`, and
  `de_no`: `Es regnet draußen` omits the explicit current-time wording present
  in the paired source. Correct the data in a separate approved content change.
- Review Norwegian question 33 in `nl_no`: `Det regner ute nå` versus
  `Det regner ute akkurat nå`, paired with Dutch `Het regent nu buiten`.
  The [manual log](reports/sentence_builder_manual_review_log.md) now identifies
  the current language side and marks semantic review pending.
- Review all remaining accepted alternatives against the current
  [meaning-preservation rule](../docs/sentence_builder_rules.md), not token
  constructibility alone.
- Resolve distractor-count compliance: 410 of 600 sentence-builder language
  payloads fall outside the shared 3–6 range. The current audit does not check
  this constraint. Keep the rule until a deliberate policy change is approved.
- Reassess whether the [step 14 lexical heuristic proposal](sentence_builder_step12_step14_plan.md)
  still addresses a useful problem under text-only accepted alternatives.
  The heuristic remains disabled; its proposed flag, gold set, and calibration
  are not implemented. Do not start redesign without agreeing on scope.

## Related content follow-up

Word translation and cloze now explicitly allow meaning-preserving accepted
answers. Existing nonempty lists are not automatically violations. Review
whether their options preserve the prompt and context; rewrite ambiguity that
weakens the learning goal. This documentation pass does not certify or change
those datasets.

## Documentation reconciliation progress

- [x] Reconcile stale cleanup status with current reports and history.
- [x] Correct the manual log's outdated Dutch/Norwegian entry without claiming a new review passed.
- [x] Align authoring guidance with meaning-preserving alternatives.
- [x] Distinguish manual labels, metadata, and structural estimates.
- [x] Record audit limitations and unfinished heuristic work.
- [ ] Complete the content and tooling follow-ups above in separately approved work.
