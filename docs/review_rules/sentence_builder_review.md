## Review Check

For each question and each language:

1. Is `text` the most direct natural translation of the paired `text`?
2. Do the available words create another meaningful translation?
3. If yes, is it a case we intentionally want to accept?
4. If not, should a distractor be replaced or removed?
5. Is each accepted answer built only from canonical `text` tokens and labeled `word_order` or `text_subset` in the review log?
6. Does it preserve the full source meaning, including time, number, negation, and register? A valid token subset is not enough.

See [sentence-builder rules](../sentence_builder_rules.md). Manual reason labels live in the review log; inventory estimates are not semantic approval.
