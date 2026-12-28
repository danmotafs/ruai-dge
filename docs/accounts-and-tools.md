# Accounts and tools — what to create, what to skip

> Portuguese: [contas-e-ferramentas.md](contas-e-ferramentas.md) · Back to [README](../README.md)

RUAI/DGE is a method, not a platform. You bring the AI accounts; the package brings the rules. This page separates what is **required**, **optional**, and **unnecessary**, so you do not create accounts or buy subscriptions you do not need.

> Provider plans, limits, model names, and prices change. Always confirm current conditions on each provider's official pages before creating accounts or subscribing. This document deliberately names no prices and no quota numbers.

## Required

| Item | Notes |
|---|---|
| **At least one AI assistant account** | Any mainstream assistant works (examples: ChatGPT, Claude, Gemini, Copilot). A free tier is enough to learn the method and run the activation test. Create the account on the provider's official site, with an email you control. |
| **A record center** | One folder or repository for handoffs, decisions, and the quota ledger. Local folder (solo), shared drive, wiki, or Git repository (team). This is the "center" of the method — records, not automation. |
| **This package** | Downloaded ZIP or cloned repository. No installation. |

## Optional (add when measured use justifies it)

| Item | When it makes sense |
|---|---|
| **A second/third AI assistant** | When a recurring task class is expensive or weak in your current assistant (e.g. bulk drafting vs. code vs. connected operations). |
| **Paid subscription(s)** | When you repeatedly hit free limits on work that matters, or need project spaces, larger context, or team features. Decide from your quota ledger, not from marketing. |
| **A code-oriented assistant/IDE integration** | When you maintain a repository and want implementation + tests inside it. |
| **Media generation tools** | When image/video/voice output is a recurring deliverable. Treat credits as counted resources; sample before batch. |
| **Git hosting (e.g. GitHub)** | When code or versioned documents need branches, reviews, and history. Also a good record center for technical teams. |
| **Automation/scheduling tools** | Only after the manual method works. Automating an unrecorded process just makes waste faster. |

## Unnecessary

- **An account in every AI tool that exists.** Each extra assistant fragments context and records. Add by need, not curiosity.
- **Paid tiers "to start properly."** Start free, measure, then subscribe where the ledger shows pressure.
- **API keys and developer accounts** — unless you are building software that calls models directly. The method works entirely through normal assistant interfaces.
- **Sharing your passwords with anyone or any tool.** Assistants that operate connected accounts should use the provider's official connection/authorization flows, never your raw credentials in a prompt.

## Three starting levels

### Level 1 — Individual with one AI

- One free (or existing paid) assistant account.
- Local record-center folder.
- Permanent instruction + activation message in one project space.
- Routing card used as a thinking tool: even with one assistant, you choose model/mode deliberately and write acceptance criteria before spending.

Cost to start: **zero**, beyond what you already pay.

### Level 2 — Professional with two or three AIs

- Two or three assistant accounts, each with a defined strength (e.g. bulk text / long documents and code / connected operations and memory).
- Shared folder (cloud drive) as record center, so handoffs survive any single chat.
- Quota ledger reviewed weekly; subscriptions only where limits actually bind.

Cost to start: **zero to one subscription**, decided by measured use.

### Level 3 — Team or company

- Assistant accounts per role (coordinator, operator, technical executor, reviewer), with the human Product Owner holding approvals and budget.
- Shared record center with access control (shared drive with permissions, wiki, or Git repository). One official destination, named in the project charter.
- Autonomy bands A0–A4 and status discipline (CANDIDATE / VALIDATED / APPROVED) enforced in the decision log — see [governance.md](governance.md).
- Company policies (security, privacy, procurement) stay in force; RUAI/DGE operates inside them, never above them.

Cost to start: existing accounts and storage; subscriptions are a procurement decision by the Product Owner, informed by the ledger.

## Choosing the record center

| Option | Good for | Watch out |
|---|---|---|
| Local folder | Solo work, sensitive material | No backup/sharing; be disciplined |
| Google Drive / OneDrive | Teams, mixed file types, easy sharing | Confirm one official folder; avoid look-alike duplicates; manage permissions |
| Notion / wiki | Decision logs and charters people actually read | Files and versions are weaker; pair with a drive for deliverables |
| GitHub / Git repository | Code, versioned documents, review history | Less friendly for non-technical approvers; never commit credentials or sensitive data |

Whatever you choose: name it in the project charter, keep originals preserved, and never declare a deliverable "delivered" just because a link opens — verify the actual destination and content.

## Cost honesty

- **You can start for free.** The method's first savings usually come from routing and sampling discipline, not from buying anything.
- **A subscription is your decision**, made from measured consumption in the quota ledger — which assistant hits limits, on what task class, how often.
- **Included quota is not "free."** Record consumption (in each provider's native unit) separately from additional money spent. Do not convert quota percentages into currency without a real tariff basis.
- **Additional spend defaults to zero.** Any new subscription, credit purchase, or paid generation needs explicit Product Owner authorization with purpose, cap, and stop condition.
