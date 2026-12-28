# Example — Small business with marketing, support, and spreadsheets

> Fictional example. No real companies, customers, or numbers. Back to [README](../README.md).

**Profile:** A neighborhood home-goods store with five employees. The owner, Rafael, is the human Product Owner. The team uses two assistants: Assistant A for text (product descriptions, social posts, support reply drafts) and Assistant B for spreadsheet analysis and longer documents. The record center is a shared cloud folder with named permissions.

## Setup

1. Project charter naming Rafael as Product Owner, the store manager as coordinator, and the shared folder as the single official destination.
2. Permanent instruction in both assistants, including: never paste customer personal data into prompts; support drafts are CANDIDATE until a human sends them.
3. Autonomy defaults: A0/A1 for assistants; publishing posts or replying to customers is A3 and needs Rafael's explicit approval per batch of content.

## A routed month

| Task | Level / Band | Route | Governance point |
|---|---|---|---|
| 80 product descriptions from a spreadsheet | N1 / A1 | Assistant A, fast mode | One sample description approved before the batch of 80 |
| Weekly sales summary from exported data | N0 + N2 / A1 | Script aggregates; Assistant B interprets | Numbers are deterministic; interpretation is labeled as such |
| Support reply drafts for common questions | N1 / A1 | Assistant A | Drafts only; human reviews and sends (A3) |
| Price promotion announcement | N2 / A3 | Assistant A drafts; Rafael approves | Commercial change needs explicit approval of content and window |
| Decide whether to subscribe to a third tool | A4 | Rafael, informed by quota ledger | Ledger showed limits binding only twice in the month — decision: not yet |

## What changed

- The sample-before-batch rule caught a wrong tone in product descriptions on piece one instead of piece eighty.
- Support replies got faster without any customer data entering prompts: drafts use placeholders that staff fill in.
- The decision log ended "but I thought you approved it" discussions: approvals are rows with dates and scope.

## Honest note

The store did not buy anything new to start. The one subscription decision was postponed with evidence, which is also a valid outcome of the method.
