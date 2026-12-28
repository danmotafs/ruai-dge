# Routing — criticality levels, generic matrix, routing card

> Portuguese: [roteamento.md](roteamento.md) · Back to [README](../README.md)

Routing is the RUAI core: before executing, decide **where** a task belongs, at **what capacity**, at **what expected cost**, and **how acceptance will be judged**. Attach this document as project reference in each assistant (see [quickstart.md](quickstart.md)).

## Routing procedure

1. **Reuse first.** Check for an existing approved asset, document, code, or module; verify currency and compatibility.
2. **Deterministic before generative.** If a script, formula, query, or test can do it repeatably, it is not a language-model task.
3. **Classify criticality** (N0–N4 below) and pick the smallest sufficient capacity.
4. **Record the routing card** (format below): owner, assistant, model/mode, expected cost, inputs, prompt, acceptance criteria, what comes back.
5. **Escalate only on evidence.** Raise model, context, or operator when the lower level fails an objective criterion or risk justifies it — and record the reason.
6. **Sample before batch** for any volume work.
7. **Close the loop.** Review the return against what was approved or paused; file the handoff; log decisions and consumption.

## Criticality levels N0–N4

| Level | Nature | Typical route |
|---|---|---|
| **N0 — Deterministic** | Calculation, transformation, repetitive validation, format conversion | Script, formula, test, query. No generative model. |
| **N1 — Simple text/triage** | Drafts, summaries, classification, variations, prompts, first-pass exploration | Cheapest good-enough text route; fast/instant mode where available |
| **N2 — Common analysis/implementation** | Structured analysis, documents, code changes with tests, spreadsheets with reasoning | Standard model/mode; assistant set up for the material (repository, long context) |
| **N3 — Complex decision/engineering** | Architecture, difficult review, high-stakes writing, ambiguous trade-offs | Strongest suitable model/mode, minimal necessary context, explicit criteria |
| **N4 — Elevated risk** | Security, legal/financial exposure, irreversible or public-facing consequences | N3 route **plus** independent review proportional to risk; human approval gate mandatory |

## Generic routing matrix (by task nature)

Adapt the "route" column to the assistants you actually have. The principle is stable even when provider lineups change: **bulk to the cheapest text route, repository work to the code setup, connected operations to the assistant holding the connections, judgment to the strongest mode only when the level demands it.**

| Task nature | Default route | Economical mode |
|---|---|---|
| Calculation, transformation, repetitive validation | Deterministic tool | N0 |
| Drafts, summaries, variations, scripts, prompts, candidate text banks | Cheapest text assistant | Fast/instant mode, N1 |
| Business triage and delivery coordination | Coordinator (human or designated assistant) | Minimum sufficient mode; batch review cycles |
| Connected operations (accounts, browser, scheduling, publishing prep) | Assistant holding the authorized connections | Within approved autonomy band; batch only with approved pattern |
| Repository work, fixes, tests, integration | Code-oriented assistant/IDE | Low/medium effort; raise only on evidence |
| Architecture, difficult review, long-document restructuring | Strongest suitable assistant | N3/N4; minimal context; independent review if needed |
| Final image/video/voice | Specialized media tool already available | One sample; no paid generation without authorization |
| Research and synthesis with sources | Assistant with source access pertinent to the question | Verifiable sources; do not re-research what is already recorded |
| Deciding which assistant to use | Coordinator | Routing card format, every time |

## Model/mode discipline

- A fast or "instant" option may be a **reasoning level inside a model**, not a separate model in a list. If you cannot find a setting, check the provider's current official help and your own screen; names and controls change.
- Turn off settings that automatically raise intelligence/effort when you have deliberately chosen an economical mode, where the provider offers that control.
- Long conversations cost more and drift. Prefer project spaces, attached files, and a short state summary to start a lean session.
- Know each plan's limit structure (session windows, weekly caps, shared quotas between surfaces) from the provider's official pages or your usage screen. Record balances and reset dates in the quota ledger; never invent them.
- Keep one project per project space in each assistant. The main space is for the day's agenda and cross-project decisions.

## The routing card (mandatory format)

Every task routed to another assistant — or to a different mode — is answered with these fields. Copy-ready version: [templates/task-routing-card.md](../templates/task-routing-card.md).

1. **Recommended assistant** (and why it fits this task nature).
2. **Most economical model/mode** that can do it well, plus settings to use.
3. **Expected cost**: quota consumption (none / low / medium / high / unknown) and, separately, any additional monetary cost (default zero).
4. **Ready-to-paste prompt**, self-contained: goal, established facts, approved/paused decisions, constraints and banned moves, output format, and limits of authority (no publishing, spending, or contacting anyone unless approved).
5. **Files/context to attach**, verified to be somewhere the recipient can actually open.
6. **Acceptance criteria**, stated in advance so weak output can be rejected on the spot.
7. **What to bring back**: result, files, decisions made, open items, and consumption observed — to be filed in the record center.

When the coordinator assistant itself is the right route and the human asked for the work, it states the route and expected cost in one line and does the work, instead of handing back a prompt to paste into the same conversation.

## Splitting work across assistants

Split large jobs by phase when phases belong in different assistants — who explores, who builds, who reviews, who operates — so the expensive assistant is not paid for work a cheaper one already did. Name the phase owners in the routing card, and hand off with a manifest between phases.

## Reviewing what comes back

- Compare against what was already approved or paused before adopting anything.
- State what to keep, what to correct, and what to discard.
- Mark status honestly: CANDIDATE until validated, APPROVED only by the human Product Owner.
- If an omission surfaces after a handoff, issue a versioned addendum and a regenerated package; do not silently replace the earlier one.
