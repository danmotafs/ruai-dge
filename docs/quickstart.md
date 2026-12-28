# Quickstart — RUAI/DGE in one sitting

> Portuguese: [guia-rapido.md](guia-rapido.md) · Back to [README](../README.md)

Goal: by the end of this guide, at least one AI assistant is routing tasks by the RUAI/DGE rules, and you have a place where records accumulate. There are two paths: the simple one takes a minute and needs no setup; the full one (15–30 minutes) makes the method a standing rule.

## Simple path — 1 minute, one step

1. **Download the ZIP** from the website or the repository.
2. **Attach the ZIP** to a conversation in the AI assistant you already use.
3. **Paste the start-here prompt** from [templates/start-here-prompt.en.md](../templates/start-here-prompt.en.md) as your message (a shorter version is printed in the [README](../README.md)).

The assistant reads the package, takes the coordinator role, asks at most 3 questions (your assistants/plans, your project or first task, where to keep records), proposes your initial routing table, and delivers the first routing card. You are using the method.

Honest limit: the attachment works for that conversation. It does not guarantee the assistant will apply the method in later chats. When you want it to stick — continuous use, several projects, a team — do the full path below: the permanent instruction is what turns one conversation's reading into a project rule.

## Full path — make it a standing rule

### Step 0 — Download the package

Download the ZIP from the website (or clone the repository) and unzip it somewhere you will find again, e.g. `Documents/ruai-dge/`. There is nothing to install and nothing to run.

### Step 1 — Choose your assistants

Start with what you already have. The method works with one assistant and pays off with two or three.

- **One assistant:** you still gain triage, model/mode discipline, acceptance criteria, and records.
- **Two or three assistants:** routing becomes real — bulk drafting in the cheapest text route, code/long documents in the assistant set up for that, connected operations in the one holding your accounts.
- **More than three:** only add a new assistant when a recurring task class is poorly served by the current set. Every extra assistant is another quota, another context, another place records can scatter.

Examples of interchangeable assistants: ChatGPT, Claude, Gemini, Copilot, and similar tools. RUAI/DGE does not depend on any of them. What accounts to create (and what not to) is covered in [accounts-and-tools.md](accounts-and-tools.md).

### Step 2 — Create one project per project, in each assistant

Inside each assistant, create a separate project/space/workspace for each real project you run (the exact name varies by provider). Keep one main space only for the agenda of the day and decisions that cross projects.

Why: mixing projects in one thread makes every later prompt carry unrelated context, which costs quota and invites cross-project mistakes.

### Step 3 — Paste the permanent instruction

Open [templates/permanent-instruction.en.md](../templates/permanent-instruction.en.md), fill in the bracketed fields (your name/organization, your assistants, your record center), and paste it into the **project instructions** (sometimes called system instructions, custom instructions, or project prompt) of each assistant's project.

This is layer 1 of 3. It is the standing rule; without it, everything else is reading material for one conversation.

### Step 4 — Attach the routing document

Attach [routing.md](routing.md) (and, for teams, [governance.md](governance.md)) as a **project reference file** in each assistant, where the provider supports attachments. This is layer 2: the detail the short instruction points to.

### Step 5 — Send the activation message

In the first conversation of each project, send the message from [templates/activation-message.en.md](../templates/activation-message.en.md), filled in. This is layer 3: it makes the assistant confirm, in its own words, how it will route, price, and format — which exposes misunderstandings immediately.

### Step 6 — Run a first test task

Give each assistant one small, real task and check three things:

1. Did it check whether the task belongs there, or should be routed elsewhere?
2. Did it name the most economical model/mode and the expected cost (none / low / medium / high / unknown)?
3. Did it return the result with acceptance criteria checked and a clear "what to bring back"?

If any answer is no, fix the permanent instruction (be more explicit) and test again. Do not trust an assistant with a batch before it passes this test.

### Step 7 — Create the record center

Create one folder or repository that is the single official destination for records:

```text
record-center/
├── handoffs/        ← one manifest per deliverable (templates/handoff-manifest.md)
├── decisions/       ← decision log (templates/decision-log.md)
├── quota-ledger.csv ← consumption and cost record (templates/quota-ledger.csv)
└── charters/        ← one project charter per project (templates/project-charter.md)
```

Solo, a local folder is enough. For a team, use a shared drive (Google Drive, OneDrive), a wiki (Notion), or a Git repository (GitHub) — see [accounts-and-tools.md](accounts-and-tools.md). Confirm **one** official destination; when several similar folders exist and none is confirmed, keep returns local and say so, instead of guessing.

### Step 8 — Route your first real task

For the next real task, fill in a [task routing card](../templates/task-routing-card.md) before executing:

1. Assistant and most economical model/mode.
2. Settings to use.
3. Expected cost (quota) and any additional monetary cost, separately.
4. Ready-to-paste, self-contained prompt.
5. Files/context to attach.
6. Acceptance criteria.
7. What to bring back to the record center.

If the task involves volume (many texts, images, records), produce **one sample first** and approve the pattern before the batch.

### Step 9 — Record the result

When the result returns, review it against what was already approved or paused — do not treat an outside draft as approved. File the handoff manifest, log any decision, and add a line to the quota ledger. Mark the deliverable CANDIDATE, VALIDATED, or APPROVED honestly (see [governance.md](governance.md)).

## Weekly habit (5 minutes)

- Check each assistant's usage screen; note balances and reset dates in the ledger. Never guess them.
- Review the decision log: anything approved verbally that is not written down?
- Update the routing table when a plan, model lineup, or limit changes.

## Common mistakes

- **Stopping at the simple path for continuous use.** Attaching the ZIP is a fine start, but without the permanent instruction and activation message, the assistant treats the method as one conversation's reading.
- **One giant chat for everything.** Context and cost grow; projects contaminate each other.
- **Batch before sample.** The cheapest time to fix a pattern is on piece number one.
- **Treating quota as free because the plan is paid.** Included consumption is still counted; record it separately from additional money spent.
- **Credentials or sensitive data in prompts.** Never. See the privacy rules in [governance.md](governance.md).
