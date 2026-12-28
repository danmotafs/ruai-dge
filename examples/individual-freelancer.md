# Example — Individual freelancer with two assistants

> Fictional example. No real people, clients, or numbers. Back to [README](../README.md).

**Profile:** Marina is a freelance copywriter with three recurring clients. She has two AI assistants: a general chat assistant (Assistant A, free tier) and a second assistant with stronger long-document handling (Assistant B, one paid subscription she already had). Her record center is a local folder synced to her personal cloud drive.

## Setup (one afternoon)

1. One project space per client in each assistant, plus a "main" space for the day's agenda.
2. Permanent instruction pasted in every project, naming Assistant A for bulk drafting/variations and Assistant B for long documents and final review.
3. Routing document attached; activation message sent; one small test task per assistant.
4. Record center with `handoffs/`, `decisions/`, and the quota ledger.

## A routed week

| Task | Level | Route | Why |
|---|---|---|---|
| 20 headline variations for Client 1 | N1 | Assistant A, fast mode | Bulk text; cheapest route is good enough |
| Restructure a 40-page brand guide | N2 | Assistant B, standard mode | Long context is its strength |
| Final tone review of a launch page | N3 | Assistant B, strongest mode | High-visibility writing; criteria stated in advance |
| Word count and reading-level check on 60 files | N0 | Small script | Deterministic; no model needed |
| Decide whether to accept a rush job | A4 | Marina | Reserved human decision; assistants only summarize trade-offs |

For the headline batch, Marina approved **one sample set** first, then let the batch run. The routing card stated acceptance criteria (length, banned words, claim limits), so weak variations were rejected in Assistant A instead of coming back for repair.

## What changed

- The paid subscription's quota stopped dying on drafts; the ledger showed consumption concentrating on N2/N3 work, which justified keeping exactly one subscription.
- Client contexts stopped contaminating each other; no prompt carried another client's material.
- Every deliverable has a manifest and a status, so "which version did the client approve?" has a written answer.

## Honest note

Marina still carries routing cards between assistants herself — there is no automatic connection. The gain is decision quality and records, not magic automation.
