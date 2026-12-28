# RUAI/DGE — Rational Use of Artificial Intelligence + Document Governance Engine

> **Version 1.0.0 · 2026-12-28 · Author: Daniel Mota Ferreira Silva · https://danielmotaferreira.com.br**
>
> Portuguese version: [README.pt-BR.md](README.pt-BR.md)

RUAI/DGE is an open **method** for people and companies that use more than one AI assistant — and want each task to go to the right assistant, at the lowest cost that still delivers quality, with a written record of what was decided, produced, and approved.

It is **not software**. There is nothing to install and no automatic hub connecting the AIs. RUAI/DGE is a set of principles, protocols, and copy-ready templates that you apply inside the AI tools you already use (for example ChatGPT, Claude, Gemini, Copilot, or similar — all interchangeable). Communication between assistants happens through **structured handoffs**, a **shared folder or repository** that acts as the record center, and a **decision log**. A human always approves anything external: publishing, spending, sending, or changing access.

## The problem

Using several AI assistants without a method creates predictable waste:

- Expensive models and reasoning modes spent on cheap tasks (drafts, summaries, variations).
- The same task done twice in two assistants because nobody recorded who owned it.
- Long, mixed conversations where every new prompt drags unrelated context — and cost — along.
- Results that arrive without acceptance criteria, so weak output is discovered late and redone.
- No record of decisions, versions, or approvals, so nobody can audit what happened.
- Quotas and credits exhausted mid-batch because nobody checked the balance or approved a sample first.

## What RUAI/DGE does

Two complementary halves:

- **RUAI (Rational Use of Artificial Intelligence)** — task triage and routing: classify the task, pick the most economical assistant/model/mode that can do it well, write a ready-to-paste prompt with acceptance criteria, and define what comes back.
- **DGE (Document Governance Engine)** — the record layer: classification, naming, versions, status (candidate → validated → approved), decision log, handoff manifests, and integrity checks, so every deliverable is traceable.

The golden rule: **do not spend an expensive model on a cheap task; do not spend a connected operator assistant on bulk work; do not spend long context without a file or a summary.**

## Who it is for

- **Individuals** using one AI who want discipline before adding a second.
- **Freelancers and professionals** using two or three assistants across clients and projects.
- **Small businesses and teams** that need shared rules: who routes, who executes, who reviews, who approves — and where the records live.
- **Companies** that want AI use to be auditable: autonomy bands, human approval gates, and a quota/cost ledger instead of invisible consumption.

You do **not** need a paid plan to start. See [docs/accounts-and-tools.md](docs/accounts-and-tools.md).

## How it works

```text
                         ┌─────────────────────────────┐
   New task ───────────► │ 1. TRIAGE (RUAI)            │
                         │    Classify: level N0–N4,   │
                         │    autonomy band A0–A4      │
                         └──────────────┬──────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 2. ROUTING CARD             │
                         │    Assistant, model/mode,   │
                         │    expected cost, prompt,   │
                         │    acceptance criteria,     │
                         │    what to bring back       │
                         └──────────────┬──────────────┘
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              ▼                         ▼                         ▼
     Assistant A               Assistant B               Deterministic tool
     (bulk drafting)           (code / long docs)        (script, formula, test)
              └─────────────────────────┼─────────────────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 3. SAMPLE BEFORE BATCH      │
                         │    One representative piece │
                         │    approved before volume   │
                         └──────────────┬──────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 4. HANDOFF + RECORD (DGE)   │
                         │    Manifest, files, status, │
                         │    decision log, ledger     │
                         └──────────────┬──────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 5. HUMAN APPROVAL           │
                         │    Publish / spend / send   │
                         │    only with explicit OK    │
                         └─────────────────────────────┘
```

There is no automatic integration between assistants. The human (or a designated coordinator assistant, where one exists) carries the routing card and the handoff between tools, and the shared folder/repository is the single place where records accumulate.

## Principles

1. **Reuse before generating.** Check whether an approved asset, document, or module already exists; verify it is current and compatible.
2. **Deterministic before generative.** Calculations, transformations, and repetitive validation belong to scripts, formulas, and tests — not to a language model.
3. **Smallest sufficient capacity.** Classify criticality (N0–N4) and escalate model, context, or operator only when a lower level fails an objective criterion or the risk justifies it. Record why.
4. **Quota is a counted resource; money is separate.** State the expected consumption (none / low / medium / high / unknown) and, separately, any additional monetary cost. Never invent a balance, a price, or a reset date.
5. **Sample before batch.** One representative piece is approved before any volume production. A previously approved pattern does not cover a changed pattern.
6. **One owner per deliverable.** Others contribute only when there is concrete benefit. Never run the same task in two assistants "to compare" without recording that choice.
7. **Status is explicit.** CANDIDATE is not VALIDATED, and VALIDATED is not APPROVED. Only the human Product Owner approves.
8. **External actions need explicit authorization.** Publishing, scheduling, spending, contacting people, and changing access are never inferred from a previous approval.
9. **Privacy by default.** Never put credentials, tokens, or sensitive personal data in prompts, handoffs, or shared folders.
10. **Evidence before narrative.** Separate facts, estimates, and recommendations. Do not invent metrics, testimonials, or results.

## Start here

Two paths. The simple one takes a minute; the full one makes the method a standing rule.

### Simple path (1 minute, no setup)

1. **Download the ZIP** (from the website or this repository).
2. **Attach the ZIP** to a conversation in the AI assistant you already use.
3. **Paste this prompt** as your message:

```text
I just attached the RUAI/DGE package (Rational Use of Artificial Intelligence + Document Governance Engine). Read it and act as my RUAI/DGE coordinator in this conversation.

Start by asking me at most 3 questions: (1) which AI assistants and plans I have, (2) my project or first task, (3) where I want to keep records. Then propose my initial routing table and deliver the first task routing card in the method's format: assistant, most economical model/mode, settings, expected cost, ready-to-paste prompt, files to attach, acceptance criteria, and what to bring back.

Rules: separate facts, estimates, and recommendations; never invent metrics, balances, or prices; never ask me for credentials or sensitive data; and never publish, spend, or send anything without my explicit approval.
```

The assistant reads the package, takes the coordinator role, and guides you from there. A fuller version of this prompt is in [templates/start-here-prompt.en.md](templates/start-here-prompt.en.md), and as a clean text file ready to download on its own: [templates/start-here-prompt.txt](templates/start-here-prompt.txt) (also attached separately to the v1.0.0 release).

Honest limit: the attachment works for that conversation. It does not guarantee the assistant will apply the method in later chats — that is what the full path is for.

### Full path (recommended for continuous use and teams)

About 15 minutes, once per assistant:

1. **Download this package** (ZIP from the website, or clone the repository) and unzip it. Nothing to install.
2. **Pick your assistants.** One is enough to start; two or three is where routing pays off. See [docs/accounts-and-tools.md](docs/accounts-and-tools.md) for what is required, optional, and unnecessary.
3. **Create one project/space per project** inside each assistant (not one giant mixed chat).
4. **Paste the permanent instruction** from [templates/permanent-instruction.en.md](templates/permanent-instruction.en.md) into the project instructions of each assistant.
5. **Attach the routing document** ([docs/routing.md](docs/routing.md)) as project reference, and send the **activation message** from [templates/activation-message.en.md](templates/activation-message.en.md) in the first conversation.
6. **Run one small test task** and check that the assistant routes, prices, and formats as instructed. Fix the instruction if it does not.
7. **Create the record center**: one shared folder or repository with `handoffs/`, `decisions/`, and the [quota ledger](templates/quota-ledger.csv). Every deliverable lands there with a [handoff manifest](templates/handoff-manifest.md).

Full walkthrough: [docs/quickstart.md](docs/quickstart.md).

> The three layers — permanent instruction + attached reference + activation message — are what turn reading material into a standing rule of the project. The simple path gets you started today; the full path is what makes it stick.

## What to download

| Item | Where | Needed? |
|---|---|---|
| This package (docs + templates + examples) | ZIP on the website / repository | Yes — it is the whole method |
| An AI assistant account | Provider's official site | Yes — at least one; free tiers are enough to start |
| A shared folder or repository | Drive, OneDrive, Notion, GitHub, or local folder | Yes for teams; a local folder is enough solo |
| Paid subscriptions | Provider's official site | Optional — your decision, based on your measured use |

## Package structure

```text
ruai-dge-public/
├── README.md                  ← you are here (English)
├── README.pt-BR.md            ← Portuguese version
├── CHANGELOG.md
├── CITATION.cff
├── LICENSE                    ← dual license summary (CC BY 4.0 + MIT)
├── LICENSE-CC-BY-4.0.md
├── LICENSE-MIT.md
├── docs/
│   ├── quickstart.md          · guia-rapido.md
│   ├── accounts-and-tools.md  · contas-e-ferramentas.md
│   ├── governance.md          · governanca.md
│   └── routing.md             · roteamento.md
├── templates/
│   ├── start-here-prompt.en.md · start-here-prompt.txt
│   ├── prompt-comecar-aqui.pt-BR.md · prompt-comecar-aqui.txt
│   ├── permanent-instruction.en.md
│   ├── instrucao-permanente.pt-BR.md
│   ├── activation-message.en.md
│   ├── mensagem-ativacao.pt-BR.md
│   ├── task-routing-card.md
│   ├── handoff-manifest.md
│   ├── decision-log.md
│   ├── quota-ledger.csv
│   └── project-charter.md
└── examples/
    ├── individual-freelancer.md
    ├── small-business.md
    └── team-company.md
```

## Roles (adapt to your size)

| Role | Responsibility |
|---|---|
| **Human Product Owner** | Owns scope, budget, final acceptance, and every external authorization. Nobody approves in their name. |
| **Coordinator** | Triages and routes tasks, keeps the decision log and ledger current. Can be the human or a designated assistant. |
| **Operator** | Runs connected tools (accounts, browser, scheduling) within the authorized band, and verifies real results. |
| **Technical executor** | Implements in repositories, runs tests, fixes defects within approved scope. |
| **Reviewer** | Independent check proportional to risk (mandatory at the highest criticality level). |

Solo? You are all five roles — the method still helps, because the routing card forces the decision before the spend.

## Honest limits

- This is a **method with templates and protocols**, not software, not an automatic hub, and not a guarantee of savings. Savings depend on your tasks, plans, and discipline.
- **Provider limits, model names, modes, and prices change.** Always confirm current rules on each provider's official help pages or your own account screen before routing relevant work. This package deliberately avoids hard-coding model names and quota numbers.
- Assistants can ignore instructions. The activation test and the sample-before-batch rule exist because of that.
- RUAI/DGE does not replace your organization's security, legal, or compliance policies. Where they conflict, the more restrictive rule wins until the Product Owner decides.

## License

Open for individuals and companies, including commercial use, with attribution. This package is dual-licensed:

- **Documentation** (READMEs, `docs/`, `examples/`): [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CC-BY-4.0.md) — copy, adapt, and use commercially, crediting Daniel Mota Ferreira Silva.
- **Templates** (`templates/`): [MIT License](LICENSE-MIT.md) — use, copy, modify, and embed in commercial products and company processes, keeping the copyright notice.

Summary and scope: [LICENSE](LICENSE). No trademark rights are granted; modified versions must not be presented as the official RUAI/DGE.

## Author and citation

Created by **Daniel Mota Ferreira Silva** — https://danielmotaferreira.com.br

If you use RUAI/DGE in your work, a citation is appreciated; see [CITATION.cff](CITATION.cff).

## Version

v1.0.0, 2026-12-28. Changes are recorded in [CHANGELOG.md](CHANGELOG.md).
