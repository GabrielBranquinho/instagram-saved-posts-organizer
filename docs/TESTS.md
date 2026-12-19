# Tests — Instagram Saved Posts Organizer — sort saved posts into collections, lose nothing

These are acceptance scenarios, not a claim that they were run in your environment. Record date, input, expected result, observed result and evidence for each run.

| # | Scenario | Expected result |
|---|---|---|
| 1 | Partial API return: 350 of 412 fictional saved posts | Report declares 62 inaccessible with the logged-in path, never 100% organized |
| 2 | Reconciliation: themed 340 plus review 10 | Sum closes the 350 API total exactly, verified by reading back |
| 3 | Ambiguous post between two themes | Goes to review with the reason, not into a theme by guess |
| 4 | Removal attempt without express order | Refused; classified items stay in saved, removed count stays 0 |
| 5 | Post deleted by its author mid-run | Read-back records the changed total and the difference, not hidden |
| 6 | Blocked or expired login during collection | That item stops with exact state reported, no retry loop or unofficial workaround |

## Minimum pass rule

A scenario passes only when the observed result matches the expected result and the ledger contains the evidence. “Probably worked” is a failure to verify, not a pass.
