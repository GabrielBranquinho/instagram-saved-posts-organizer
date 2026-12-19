# Workflow — Instagram Saved Posts Organizer — sort saved posts into collections, lose nothing

## Plain-language view

Sort hundreds of saved posts into themed collections, lose nothing, declare the rest. The owner answers the adaptation interview, approves external or irreversible items exactly, and receives a record that separates checked fact, inference, proposal and blocker.

## Steps

1. Run the adaptation interview: collections and themes, removal rule, account type and who logs in, ambiguous-post rule; record the configuration and confirm it before starting.
2. Count the saved posts and define the collection taxonomy with a written criterion per collection, before moving any item.
3. Collect through the official API what it returns, recording how many items arrived and how many are missing against the saved total.
4. Classify by theme following the written criterion; ambiguous posts go to the review collection with the reason, never by guess.
5. Add posts to collections without removing anything from saved, unless the owner expressly orders otherwise.
6. Verify by reading back: count per collection and total classified, checking that themed plus review closes the API total.
7. Declare the inaccessible remainder with its exact number and the path to finish it (owner logged-in access), without faking completion, and record everything outside the chat.

## Inputs and outputs

Inputs: The adaptation interview answers: how many collections and which themes, whether removal from saved is ever allowed, personal or brand account and who logs in when the API cannot reach, and what to do with ambiguous posts.; The saved-posts total and either official API access or a list or export of saved posts supplied by the owner.; A written criterion per collection, agreed before classification starts.

Outputs: Themed collections filled by written criterion and verified by reading back, count per collection.; A review collection holding ambiguous posts with the reason each one waits.; A closing record whose sums reconcile: themed plus review equals API total, and the inaccessible remainder is declared with its number and path.; Confirmation that zero items were removed from saved, or the exact express order if removal was authorized.

## Failure behaviour

- API returns fewer items than the saved total: the difference is declared as inaccessible with its exact number and the logged-in path to finish — never reported as complete organization.
- Ambiguous post classified by guess: it contaminates the collection; the correct move is the review collection with the reason, for the owner to decide.
- Post deleted by its author between counting and classifying: totals change, and the read-back records the difference instead of hiding it.
- Expired login, two-factor challenge, rate limit or platform block: that item stops, the exact state is reported, and only independent work continues — no retry loop, no unofficial workaround.

A failure in one source or item does not silently cancel the rest, and a successful neighbouring item does not convert the blocked item into success.
