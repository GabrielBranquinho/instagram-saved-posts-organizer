# Limitations — Instagram Saved Posts Organizer — sort saved posts into collections, lose nothing

- The API may not return every saved post. Concrete case from the fictional example: 350 of 412 returned leaves 62 pending logged-in access, and a report announcing complete organization in that state is lying with numbers.
- A post can be deleted by its author between counting and classifying, changing the totals; the read-back records the difference instead of hiding it.
- Classification by guess contaminates a collection: an ambiguous post in the wrong theme looks organized and is not, so it waits in review.
- The part that depends on logged-in access is declared, not faked as done; without an official connector you supply the list and adding to collections still depends on your account access.

## Concrete failure cases

- Report announces 100% organized while the API returned only part of the saved posts: a false number; the remainder must be declared exactly, as in the fictional 62 of 412.
- Ambiguous post forced into a theme: it looks organized and is not, which is worse than waiting in review with the reason written.
- Removing from saved right after classifying, without an express order: a wrong collection can be undone, a removed and forgotten item does not come back.
- Taxonomy invented after moving items: criteria written later rationalize guesses instead of preventing them; count and criteria come first.

## What this does not promise

It does not promise an external result, platform approval, account safety, income, hiring, admission, audience growth or legal compliance. It makes the work explicit, gated, recorded and verifiable; the owner still decides and the external system still decides its own outcome.
