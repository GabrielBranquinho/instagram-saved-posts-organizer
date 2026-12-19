# Fictional run — Instagram Saved Posts Organizer — sort saved posts into collections, lose nothing

A fictional person has 412 saved posts and defines 4 themed collections — recipes, home workout, photography and gift ideas — plus a review collection for ambiguous posts, with the rule: never remove from saved. The official API returns 350 of the 412 saved posts. Classification by written criterion distributes the 350 as recipes 96, home workout 74, photography 121, gift ideas 49 and review 10: the themed collections sum to 96 + 74 + 121 + 49 = 340 classified items, and adding the 10 in review closes the 350 returned by the API. The other 62 saved posts (412 - 350 = 62) were not returned by the API, so the report declares 62 inaccessible via API, pending collection with logged-in access, instead of announcing complete organization. A fictional carrot-cake post with a workout photo on the cover — ambiguous between recipes and workout — goes to review with the reason, for the owner to decide, instead of entering a collection by guess. No item is removed from saved: classifying adds to a collection, it does not erase the origin, so 0 items were removed. Result delivered: themed collections created and verified by reading back, 10 ambiguous posts awaiting a decision, 62 remaining declared with the path to finish, and zero items lost.

## Ledger reconciliation

| Category | Count |
|---|---|
| Saved posts in total | 412 |
| Returned by the official API | 350 |
| Recipes | 96 |
| Home workout | 74 |
| Photography | 121 |
| Gift ideas | 49 |
| Thematic subtotal: 96 + 74 + 121 + 49 | 340 |
| Review (ambiguous) | 10 |
| Check: 340 + 10 = API total | 350 |
| Inaccessible via API: 412 - 350 | 62 |
| Removed from saved | 0 |

The counts above are part of the invented example and must add up exactly as shown. They are not operating metrics.
