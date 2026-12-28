# Governance — autonomy bands, status, approvals, privacy

> Portuguese: [governanca.md](governanca.md) · Back to [README](../README.md)

Governance is what keeps rational AI use from becoming fast, well-routed chaos. Four mechanisms: **autonomy bands** (what an assistant may do without asking), **deliverable status** (how approved something really is), **sample before batch**, and **privacy rules**.

## Autonomy bands A0–A4

Assign every task a band before execution. When in doubt, choose the lower band. A band granted for one task does not carry over to the next.

| Band | The assistant may | Hard blocks |
|---|---|---|
| **A0 — Consultation** | Read authorized documents/accounts, inventory, research, propose, estimate | No external writes, no transactions |
| **A1 — Internal and reversible** | Drafts/candidates in an already verified folder, local analysis, samples, non-destructive tests, handoffs | No publishing, no widening access, no spending, no sending unauthorized data |
| **A2 — Delimited technical execution** | Implement approved scope in a dev environment or isolated branch, run tests and fixes; commit/push to a branch or pull request only if authorized | Production/main, real migrations, public deploys, payments, and access changes need separate authorization |
| **A3 — Delimited external operation** | Publish, schedule, change commercial settings, operate campaigns — only after explicit approval of account, action, scope, content, time window, and budget | Never infer permission from a previous approval; revocation ends the scope immediately |
| **A4 — Reserved decision** | The human Product Owner approves product changes, samples/patterns, UX acceptance, launches, spending, hiring/subscriptions, security, and relevant changes | No assistant approves in the Product Owner's name |

**Default starting point:** A0/A1. Raise bands per task, with the authorization recorded in the decision log (who, what, scope, window, budget cap, stop condition).

**Money rule:** no new expense, paid credit, upgrade, campaign spend, or financial commitment without explicit authorization stating purpose, cap, currency, deadline, executor, and stop condition. Consumption of already-contracted quota is recorded in the ledger and respected as a counted resource; it is not the same as additional spend, and additional spend defaults to zero.

**Stop conditions:** on risk of data exposure, data loss, unplanned cost, credential involvement, scope conflict, critical regression, or contradictory instructions — stop at the safe point and inform the Product Owner. Limit unproductive retries to two per equivalent block, then return with evidence.

## Deliverable status: CANDIDATE → VALIDATED → APPROVED

| Status | Meaning | Who sets it |
|---|---|---|
| **CANDIDATE** | Produced, not yet checked against criteria | Executor |
| **VALIDATED** | Checked against acceptance criteria, tests, or review; evidence attached | Reviewer / coordinator |
| **APPROVED** | Accepted for use, publication, or release | Human Product Owner only |

Rules:

- Never present a candidate as approved. In handoffs and file names, state the status plainly.
- Validation is evidence-based: test output, checklist, screenshot, or review note — not "looks good."
- Approval of a sample approves that pattern, not future variations of it.
- Superseded versions are kept and marked superseded; never silently overwritten.

## Sample before batch

Any volume production (texts, images, videos, records, messages) starts with **one representative sample** that the Product Owner approves before replication. A batch identical to an already approved pattern may proceed within the approved scope and limit; any change to the pattern needs a new sample.

Before a batch in a quota-counted assistant, state the expected cost beside the remaining balance. A batch that starts near the limit can die halfway and leave partial work with no assistant until reset.

## Handoffs and records (the DGE layer)

- **One official destination** per project (folder/repository), named in the project charter. If none is confirmed, keep returns local and say so.
- **Manifest with every handoff**: contents in reading order, purpose and status of each item, what is superseded, known pending corrections, and where each attachment actually is. Naming a file is not delivery — the recipient must be able to open it.
- **Naming**: descriptive name + project prefix/ID + date + version + status, e.g. `billing-report_2026-12-28_v02_CANDIDATE.md`.
- **Decision log**: every approval, band grant, budget authorization, and scope change, with date and who decided. Verbal approvals get written down the same day.
- **Integrity**: verify destination and content before declaring delivery. A link that opens is not proof the right file, version, and permissions are in place.
- **Conflict**: if classification, identity, account, or folder conflict, block and escalate — never overwrite silently. If two approved rules conflict, the more restrictive one wins until the Product Owner decides.

## Privacy and security

- **Never** put passwords, tokens, API keys, or recovery codes in prompts, handoffs, decision logs, or shared folders.
- **Never** paste sensitive personal data (identification numbers, health or financial records, client/student/patient data) into an assistant or handoff without a specific, recorded authorization and a lawful basis under your organization's policy.
- Classify material before transferring it between assistants: public / internal / confidential / restricted. Confidential and above moves only through channels your organization authorizes.
- Least access: assistants and people get the minimum access the task needs. Widening access is an A3/A4 decision, never a side effect.
- Use providers' official connection/authorization flows for connected accounts. Do not share raw credentials with tools or colleagues.

## Roles and accountability

One owner per deliverable. The coordinator routes and records; the operator runs connected tools within the authorized band and verifies real results; the technical executor implements and tests; the reviewer checks proportionally to risk; the human Product Owner owns scope, budget, and final acceptance. Assistants are delegated executors — authority always traces back to a recorded human decision.

## Simple indicators (optional, honest)

Track only what you can measure without inventing numbers:

- First-delivery approval rate (approved without reopening ÷ first deliveries reviewed).
- Rework rate (deliverables reopened for defects ÷ deliverables handed over).
- Additional monetary cost per approved deliverable (real receipts only).
- Quota consumption per deliverable, in each provider's native unit — never summed across providers, never converted to currency without a tariff basis.
- Unauthorized actions: target zero, logged immediately if they occur.

Missing data is recorded as "not measured," never as zero.
