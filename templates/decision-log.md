<!--
HOW TO USE / COMO USAR: One row per decision: approvals, autonomy-band grants,
budget authorizations, scope changes, pattern/sample approvals, revocations.
Verbal approvals are written here the same day. Never record credentials or
sensitive personal data. / Uma linha por decisão: aprovações, concessões de
faixa de autonomia, autorizações de orçamento, mudanças de escopo, aprovações
de amostra/padrão, revogações. Aprovação verbal é escrita aqui no mesmo dia.
Nunca registre credenciais ou dados pessoais sensíveis.
-->

# Decision log / Registro de decisões

| ID | Date / Data | Decision / Decisão | Decided by / Quem decidiu | Scope & limits / Escopo e limites | Status / Estado |
|---|---|---|---|---|---|
| DEC-001 | [YYYY-MM-DD] | [e.g. Sample approved for weekly report format] | [Product Owner name] | [pattern v1 only; batch up to N; expires/changes when pattern changes] | [in force / superseded by DEC-___ / revoked] |
| DEC-002 | [YYYY-MM-DD] | [e.g. A3 granted: publish post X on account Y] | [Product Owner name] | [account, content, window, budget cap, stop condition] | [in force / completed / revoked] |
| DEC-003 | [YYYY-MM-DD] | [e.g. Additional spend authorized: subscription Z] | [Product Owner name] | [purpose, cap, currency, deadline, executor, stop condition] | [in force / completed] |

## Rules / Regras

- A previous approval never authorizes a new external action. Each A3 action gets its own row.
- When a decision is replaced, mark the old row superseded and point to the new ID; do not delete history.
- If two decisions conflict, the more restrictive one applies until the Product Owner decides.
