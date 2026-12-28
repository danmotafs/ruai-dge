# Example — Team/company with roles and autonomy bands

> Fictional example. No real companies, clients, or numbers. Back to [README](../README.md).

**Profile:** A 25-person software and services company. Leadership wants AI use to be productive and auditable. Roles: a Product Owner (head of product), a coordinator (operations lead, assisted by a designated coordinator assistant), operators (marketing and support staff using connected tools), technical executors (developers with a code-oriented assistant), and reviewers (senior staff rotating weekly).

## Setup

1. One project charter per product line, each naming its record center: a Git repository for code and versioned documents, plus a shared drive folder for handoffs and decisions.
2. Permanent instructions per assistant with the company's classification levels (public / internal / confidential / restricted) and the rule that confidential material never enters prompts or handoffs without recorded authorization.
3. Autonomy defaults: A0/A1. A2 (branch-level implementation) granted per sprint scope. A3 (publishing, campaigns, customer contact) granted per action with account, content, window, and budget cap. A4 reserved to the Product Owner.
4. Quota ledger reviewed in the weekly operations meeting; subscriptions are procurement decisions based on measured pressure per task class.

## A routed sprint

| Task | Level / Band | Route | Record |
|---|---|---|---|
| Explore three onboarding copy directions | N1 / A1 | Cheapest text assistant | Routing card + sample approved before variations |
| Implement approved onboarding change | N2 / A2 | Code-oriented assistant, isolated branch, tests | Handoff manifest with test evidence; status VALIDATED |
| Security review of a new integration | N4 / A1 | Strongest mode + independent reviewer | Review note attached; Product Owner approval gate |
| Publish release notes and schedule announcement | N2 / A3 | Operator assistant prepares; human approves and publishes | Decision log row with account, content, window |
| Migrate production data | — / A4 | Not delegated | Reserved decision; separate plan and authorization required |

## What changed

- Duplicate work across assistants dropped because every deliverable has one named owner in the routing card.
- Audit questions ("who approved this campaign, with what budget?") are answered from the decision log in minutes.
- Expensive modes concentrate on N3/N4 work; bulk text runs on the cheapest route, and the ledger proves it month over month.

## Honest note

Governance adds minutes of recording per deliverable. The company accepts that cost because rework and unauthorized-action risk fell by more. A team that will not keep records should start at Level 1 discipline (see accounts-and-tools) rather than pretend to run Level 3.
