# Sentence Builder Manual Review Log

This is a historical review record, not proof of compliance with the newly agreed meaning-preservation rule. The final row is reconciled with the current dataset; its earlier `keep` decision is not a new semantic approval.

## Summary of Remaining Accepted Items

- Total items reviewed: 12
- Structural reason counts: {'word_order': 8, 'text_subset': 4}
- German question 33 in `de_en`, `de_nl`, and `de_no` needs semantic follow-up: the accepted sentence drops explicit current-time wording from the source. Historical `keep` rows below are not renewed approval.

| file path | question id | language side | accepted reason | decision | rationale | status |
|---|---:|---|---|---|---|---|
| apps/public/de_en/sentence_builder.json | 14 | de | word_order | keep | "Oft reisen sie..." vs "Sie reisen oft...". Same tokens. | done |
| apps/public/de_en/sentence_builder.json | 14 | en | word_order | keep | "They travel... often" vs "They often travel...". Same tokens. | done |
| apps/public/de_en/sentence_builder.json | 33 | de | text_subset | keep | "Es regnet draußen" (It is raining outside) vs "Draußen regnet es gerade" (It is currently raining outside). Valid subset. | done |
| apps/public/de_en/sentence_builder.json | 47 | de | word_order | keep | "Normalerweise trinke ich..." vs "Ich trinke normalerweise...". Same tokens. | done |
| apps/public/de_nl/sentence_builder.json | 14 | de | word_order | keep | "Oft reisen sie..." vs "Sie reisen oft...". Same tokens. | done |
| apps/public/de_nl/sentence_builder.json | 33 | de | text_subset | keep | "Es regnet draußen" vs "Draußen regnet es gerade". Valid subset. | done |
| apps/public/de_nl/sentence_builder.json | 47 | de | word_order | keep | "Normalerweise trinke ich..." vs "Ich trinke normalerweise...". Same tokens. | done |
| apps/public/de_no/sentence_builder.json | 33 | de | text_subset | keep | "Es regnet draußen" vs "Draußen regnet es gerade". Valid subset. | done |
| apps/public/de_no/sentence_builder.json | 47 | de | word_order | keep | "Normalerweise trinke ich..." vs "Ich trinke normalerweise...". Same tokens. | done |
| apps/public/en_nl/sentence_builder.json | 14 | en | word_order | keep | "They travel... often" vs "They often travel...". Same tokens. | done |
| apps/public/en_no/sentence_builder.json | 14 | en | word_order | keep | "They travel... often" vs "They often travel...". Same tokens. | done |
| apps/public/nl_no/sentence_builder.json | 33 | no | text_subset | review_required | Current data accepts "Det regner ute nå" for "Det regner ute akkurat nå"; paired Dutch is "Het regent nu buiten". Token subset confirmed; semantic equivalence needs review. | pending |
