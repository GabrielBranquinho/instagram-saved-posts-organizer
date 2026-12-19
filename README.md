# Instagram Saved Posts Organizer — sort saved posts into collections, lose nothing

**Sort hundreds of saved posts into themed collections, lose nothing, declare the rest.**

Português: **Organização dos posts salvos do Instagram em coleções** — [README.pt-BR.md](README.pt-BR.md)

![Demonstration flow](assets/demo.svg)

This repository is the focused product entry point for project 009 from the [projetos-muse library](https://github.com/GabrielBranquinho/projetos-muse). The library keeps the complete method and neighbouring projects; this repository makes one problem understandable and usable without reading the whole collection first.

## The problem

Saving a post is easy; finding it later is the problem. Over time, saved posts become a pile of hundreds of themeless items, and the recipe, the workout or the idea you saved on purpose disappears among everything you saved on impulse. This method has an AI agent classify saved posts into themed collections without removing anything from saved: each item enters the collection of its theme, an ambiguous post goes to a review collection instead of being classified by guess, and whatever the official API cannot reach is declared with its exact number instead of the report pretending 100%. It is for anyone with hundreds of saved posts who wants to turn the pile into searchable collections without losing a single item in the process.

## What it does

- Counts the total saved posts first and defines the collection taxonomy with a written criterion per collection, before any item is moved.
- Collects what the official API returns and records exactly how many items came back and how many are missing.
- Classifies each returned post by the written criterion into its themed collection; an ambiguous post goes to a review collection with the reason, instead of being classified by guess.
- Adds posts to collections without removing anything from saved, unless the owner expressly orders otherwise — the operation stays reversible.
- Verifies by reading back: count per collection, total classified, and the inaccessible remainder declared with its exact number and the path to finish it.
- Without an official connector, works from a saved-posts list or export you supply: the agent classifies and returns the record, and adding to collections still depends on access to your account, by you or by the official route.

## Install in one prompt

Give your AI agent this prompt:

```text
Read https://raw.githubusercontent.com/GabrielBranquinho/instagram-saved-posts-organizer/main/SKILL.md in full and apply it to my case. Start with the adaptation interview, one question at a time. Do not invent facts about me, do not spend money, publish, send messages in my name, delete anything, or make a commercial/sensitive decision without my specific approval of the exact item. Record state outside the chat and verify by reading back before saying anything is done.
```

No connector is installed by downloading the skill. If your environment lacks an account, connector, scheduler or source access, the agent must declare that limit and work only with what you provide.

## How it works

1. Run the adaptation interview: collections and themes, removal rule, account type and who logs in, ambiguous-post rule; record the configuration and confirm it before starting.
2. Count the saved posts and define the collection taxonomy with a written criterion per collection, before moving any item.
3. Collect through the official API what it returns, recording how many items arrived and how many are missing against the saved total.
4. Classify by theme following the written criterion; ambiguous posts go to the review collection with the reason, never by guess.
5. Add posts to collections without removing anything from saved, unless the owner expressly orders otherwise.
6. Verify by reading back: count per collection and total classified, checking that themed plus review closes the API total.
7. Declare the inaccessible remainder with its exact number and the path to finish it (owner logged-in access), without faking completion, and record everything outside the chat.

### Approval gates

- Nothing is removed from saved without the owner express order; the default rule is never remove.
- Login belongs to the owner, through the vault or by the owner personally; credentials never enter any record, only a vault reference.
- The taxonomy and the initial count are confirmed by the owner before any item is moved: written criterion first, classification after.
- Spending, publishing, messaging third parties and deleting anything require the owner approval of the exact item.

## Fictional example

A fictional person has 412 saved posts and defines 4 themed collections — recipes, home workout, photography and gift ideas — plus a review collection for ambiguous posts, with the rule: never remove from saved. The official API returns 350 of the 412 saved posts. Classification by written criterion distributes the 350 as recipes 96, home workout 74, photography 121, gift ideas 49 and review 10: the themed collections sum to 96 + 74 + 121 + 49 = 340 classified items, and adding the 10 in review closes the 350 returned by the API. The other 62 saved posts (412 - 350 = 62) were not returned by the API, so the report declares 62 inaccessible via API, pending collection with logged-in access, instead of announcing complete organization. A fictional carrot-cake post with a workout photo on the cover — ambiguous between recipes and workout — goes to review with the reason, for the owner to decide, instead of entering a collection by guess. No item is removed from saved: classifying adds to a collection, it does not erase the origin, so 0 items were removed. Result delivered: themed collections created and verified by reading back, 10 ambiguous posts awaiting a decision, 62 remaining declared with the path to finish, and zero items lost.

The example is invented and declared as such. It demonstrates the format and arithmetic; it is not a result promise and contains no personal data.

## What you get

- [`SKILL.md`](SKILL.md) — self-contained English skill.
- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — complete Brazilian Portuguese skill.
- [`PROMPT.md`](PROMPT.md) — copy-ready bilingual prompt.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — commented placeholders and safe defaults.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) and [`docs/TESTS.md`](docs/TESTS.md).
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) and [`examples/fictional-run.md`](examples/fictional-run.md).

## Honest limits

- The API may not return every saved post. Concrete case from the fictional example: 350 of 412 returned leaves 62 pending logged-in access, and a report announcing complete organization in that state is lying with numbers.
- A post can be deleted by its author between counting and classifying, changing the totals; the read-back records the difference instead of hiding it.
- Classification by guess contaminates a collection: an ambiguous post in the wrong theme looks organized and is not, so it waits in review.
- The part that depends on logged-in access is declared, not faked as done; without an official connector you supply the list and adding to collections still depends on your account access.

## Technical notes

The method separates fixed checks from judgement. Counting, comparing, deduplicating and checking whether a required field exists can be mechanical; deciding meaning, approving an external action and interpreting an ambiguous case remain with the owner and agent. State lives outside the chat in a ledger with source, date, decision and evidence. A blocked source or action stops only that item, is recorded with the exact reason, and is never retried in a loop or reported as success.

## Library and licence

Complete library: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licence: MIT, see [`LICENSE`](LICENSE).

<sub>Optional support: if you join Muse, redeem invite code `59FREV` in Settings within 48 hours of creating your account at https://muse.ai/join; under the invite-screen terms, both you and the author receive tokens. The code is free — never pay for an invite code.</sub>
