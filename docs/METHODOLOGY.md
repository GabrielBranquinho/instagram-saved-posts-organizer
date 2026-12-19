# Methodology — Instagram Saved Posts Organizer — sort saved posts into collections, lose nothing

## Mechanism

The mechanism is taxonomy before moving, with arithmetic that closes. First the saved total is counted and the collection list is defined with a written criterion for each collection; only then does collection through the official API record how many items arrived and how many are missing. Classification follows the written criterion, and whatever does not fit safely goes to a review collection with the reason — declared ambiguity beats a silently wrong theme. Verification is arithmetic: the themed collections sum to the classified total, plus review closes the API-returned total, and the difference against the saved total is the inaccessible remainder, named with its exact number and the logged-in path to finish it. Adding to a collection never removes from saved unless the owner expressly orders it, because the operation must stay reversible: a wrong collection can be undone, a removed and forgotten item cannot. Login stays with the owner through the vault, and a platform block stops only that item with the exact state reported.

## What is mechanical and what is judgement

Mechanical checks count, compare, deduplicate, validate required fields and detect change against a declared source of truth. Judgement interprets ambiguous meaning, chooses among legitimate options and approves external consequences. A script or checklist may collect and compare; it must not decide meaning or publish by itself.

## Measurement

- Coverage with denominator and date: items returned by the API over total saved, and classified over returned.
- Ambiguous rate: posts in review over posts classified, with the reasons grouped.
- Remainder trend across runs: inaccessible count declared each time, never silently absorbed into a percentage.
- Items removed from saved, which stays zero unless an express owner order is recorded.

Every rate names its denominator and date. A small sample is reported as a small sample, not as a forecast. Missing measurement is “not measured”, never zero.

## Verification

The person or agent that performs the work does not verify it alone. Verification reads the source back, checks each done criterion, and records confirmed, divergent or not verifiable item by item.
