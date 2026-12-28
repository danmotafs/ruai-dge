# RUAI/DGE — Rational Use of Artificial Intelligence + Document Governance Engine

> **Versão 1.0.0 · 28/12/2026 · Autor: Daniel Mota Ferreira Silva · https://danielmotaferreira.com.br**
>
> English version: [README.md](README.md)

O RUAI/DGE — RUAI (Rational Use of Artificial Intelligence — Uso Racional de Inteligência Artificial) + DGE (Document Governance Engine) — é um **método** aberto para pessoas e empresas que usam mais de um assistente de IA — e querem que cada tarefa vá para o assistente certo, no menor custo que ainda entrega qualidade, com registro escrito do que foi decidido, produzido e aprovado.

Ele **não é um software**. Não há nada para instalar e não existe uma central automática ligando as IAs. O RUAI/DGE é um conjunto de princípios, protocolos e modelos prontos para copiar, que você aplica dentro das ferramentas de IA que já usa (por exemplo ChatGPT, Claude, Gemini, Copilot ou similares — todos intercambiáveis). A comunicação entre assistentes acontece por **handoff estruturado** (passagem de bastão com manifesto), uma **pasta ou repositório compartilhado** que funciona como central de registros, e um **registro de decisões**. Um humano sempre aprova qualquer ação externa: publicar, gastar, enviar ou alterar acessos.

## O problema

Usar vários assistentes de IA sem método gera desperdício previsível:

- Modelos e modos de raciocínio caros gastos em tarefas baratas (rascunhos, resumos, variações).
- A mesma tarefa feita duas vezes em dois assistentes porque ninguém registrou quem era o dono dela.
- Conversas longas e misturadas, em que cada prompt novo arrasta contexto — e custo — sem relação com a tarefa.
- Resultados que chegam sem critério de aceite, então a fraqueza só aparece tarde e o trabalho é refeito.
- Nenhum registro de decisões, versões ou aprovações: ninguém consegue auditar o que aconteceu.
- Cotas e créditos esgotados no meio de um lote porque ninguém conferiu o saldo nem aprovou uma amostra antes.

## O que o RUAI/DGE faz

Duas metades complementares:

- **RUAI** — triagem e roteamento de tarefas: classificar a tarefa, escolher o assistente/modelo/modo mais econômico que dá conta dela, escrever um prompt pronto para colar com critério de aceite e definir o que volta.
- **DGE (Document Governance Engine)** — a camada de registro: classificação, nomenclatura, versões, estados (candidato → validado → homologado), registro de decisões, manifestos de handoff e conferência de integridade, para cada entrega ser rastreável.

A regra de ouro: **não gastar modelo caro em tarefa barata; não gastar assistente operador conectado em trabalho de lote; não gastar contexto longo sem arquivo ou resumo.**

## Para quem é

- **Pessoas físicas** que usam uma IA e querem disciplina antes de adicionar a segunda.
- **Freelancers e profissionais** que usam dois ou três assistentes em vários clientes e projetos.
- **Pequenos negócios e equipes** que precisam de regras compartilhadas: quem roteia, quem executa, quem revisa, quem aprova — e onde ficam os registros.
- **Empresas** que querem uso de IA auditável: faixas de autonomia, portões de aprovação humana e um livro de cotas/custos em vez de consumo invisível.

Você **não** precisa de plano pago para começar. Veja [docs/contas-e-ferramentas.md](docs/contas-e-ferramentas.md).

## Como funciona

```text
                         ┌─────────────────────────────┐
   Nova tarefa ────────► │ 1. TRIAGEM (RUAI)           │
                         │    Classificar: nível N0–N4,│
                         │    faixa de autonomia A0–A4 │
                         └──────────────┬──────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 2. CARTÃO DE ROTEAMENTO     │
                         │    Assistente, modelo/modo, │
                         │    custo esperado, prompt,  │
                         │    critério de aceite,      │
                         │    o que trazer de volta    │
                         └──────────────┬──────────────┘
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              ▼                         ▼                         ▼
     Assistente A               Assistente B              Ferramenta determinística
     (rascunho em lote)         (código / docs longos)    (script, fórmula, teste)
              └─────────────────────────┼─────────────────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 3. AMOSTRA ANTES DO LOTE    │
                         │    Uma peça representativa  │
                         │    aprovada antes do volume │
                         └──────────────┬──────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 4. HANDOFF + REGISTRO (DGE) │
                         │    Manifesto, arquivos,     │
                         │    estado, decisões, livro  │
                         └──────────────┬──────────────┘
                                        │
                         ┌──────────────▼──────────────┐
                         │ 5. APROVAÇÃO HUMANA         │
                         │    Publicar / gastar /      │
                         │    enviar só com OK explícito│
                         └─────────────────────────────┘
```

Não há integração automática entre assistentes. O humano (ou um assistente coordenador designado, quando existir) carrega o cartão de roteamento e o handoff entre as ferramentas, e a pasta/repositório compartilhado é o único lugar onde os registros se acumulam.

## Princípios

1. **Reutilizar antes de gerar.** Confira se já existe ativo, documento ou módulo aprovado; verifique se está atual e compatível.
2. **Determinístico antes de generativo.** Cálculo, transformação e validação repetitiva pertencem a scripts, fórmulas e testes — não a um modelo de linguagem.
3. **Menor capacidade suficiente.** Classifique a criticidade (N0–N4) e só escale modelo, contexto ou operador quando o nível inferior falhar em critério objetivo ou o risco justificar. Registre o motivo.
4. **Cota é recurso contado; dinheiro é outra coisa.** Declare o consumo esperado (zero / baixo / médio / alto / desconhecido) e, separadamente, qualquer custo monetário adicional. Nunca invente saldo, preço ou data de renovação.
5. **Amostra antes do lote.** Uma peça representativa é aprovada antes de qualquer produção em volume. Padrão aprovado antes não cobre padrão alterado.
6. **Um dono por entrega.** Outros contribuem só quando há benefício concreto. Nunca rode a mesma tarefa em dois assistentes "para comparar" sem registrar essa escolha.
7. **Estado explícito.** CANDIDATO não é VALIDADO, e VALIDADO não é HOMOLOGADO. Só o Product Owner humano homologa.
8. **Ação externa exige autorização explícita.** Publicar, agendar, gastar, contatar pessoas e alterar acessos nunca são inferidos de uma aprovação anterior.
9. **Privacidade por padrão.** Nunca coloque credenciais, tokens ou dados pessoais sensíveis em prompts, handoffs ou pastas compartilhadas.
10. **Evidência antes da narrativa.** Separe fatos, estimativas e recomendações. Não invente métricas, depoimentos ou resultados.

## Comece aqui

Dois caminhos. O simples leva um minuto; o completo transforma o método em regra permanente.

### Caminho simples (1 minuto, sem configuração)

1. **Baixe o ZIP** (no site ou neste repositório).
2. **Anexe o ZIP** em uma conversa da IA que você já usa.
3. **Cole este prompt** como sua mensagem:

```text
Acabei de anexar o pacote RUAI/DGE (Rational Use of Artificial Intelligence — Uso Racional de Inteligência Artificial + Document Governance Engine). Leia o pacote e atue como meu coordenador RUAI/DGE nesta conversa.

Comece me fazendo no máximo 3 perguntas: (1) quais IAs e planos eu tenho, (2) qual é meu projeto ou primeira tarefa, (3) onde quero guardar os registros. Depois proponha minha tabela de roteamento inicial e entregue o primeiro cartão de roteamento no formato do método: IA indicada, modelo/modo mais econômico, configurações, custo esperado, prompt pronto para colar, arquivos a anexar, critério de aceite e o que trazer de volta.

Regras: separe fatos, estimativas e recomendações; nunca invente métricas, saldos ou preços; nunca me peça credenciais nem dados sensíveis; e nunca publique, gaste ou envie nada sem minha aprovação explícita.
```

A IA lê o pacote, assume o papel de coordenadora e guia você a partir daí. Uma versão mais completa deste prompt está em [templates/prompt-comecar-aqui.pt-BR.md](templates/prompt-comecar-aqui.pt-BR.md) e como arquivo de texto limpo, pronto para baixar separado: [templates/prompt-comecar-aqui.txt](templates/prompt-comecar-aqui.txt) (também anexado separadamente na release v1.0.0).

Limite honesto: o anexo vale para aquela conversa. Ele não garante que a IA aplique o método em conversas futuras — para isso serve o caminho completo.

### Caminho completo (recomendado para uso contínuo e equipes)

Cerca de 15 minutos, uma vez por assistente:

1. **Baixe este pacote** (ZIP no site ou clone do repositório) e descompacte. Nada para instalar.
2. **Escolha seus assistentes.** Um basta para começar; dois ou três é onde o roteamento compensa. Veja [docs/contas-e-ferramentas.md](docs/contas-e-ferramentas.md) para o que é obrigatório, opcional e desnecessário.
3. **Crie um projeto/espaço por projeto** dentro de cada assistente (não um chat gigante misturado).
4. **Cole a instrução permanente** de [templates/instrucao-permanente.pt-BR.md](templates/instrucao-permanente.pt-BR.md) nas instruções do projeto de cada assistente.
5. **Anexe o documento de roteamento** ([docs/roteamento.md](docs/roteamento.md)) como referência do projeto e envie a **mensagem de ativação** de [templates/mensagem-ativacao.pt-BR.md](templates/mensagem-ativacao.pt-BR.md) na primeira conversa.
6. **Rode uma tarefa de teste pequena** e confira se o assistente roteia, precifica e formata como instruído. Corrija a instrução se não fizer.
7. **Crie a central de registros**: uma pasta ou repositório compartilhado com `handoffs/`, `decisoes/` e o [livro de cotas](templates/quota-ledger.csv). Cada entrega chega lá com um [manifesto de handoff](templates/handoff-manifest.md).

Passo a passo completo: [docs/guia-rapido.md](docs/guia-rapido.md).

> As três camadas — instrução permanente + referência anexada + mensagem de ativação — são o que transforma material de leitura em regra permanente do projeto. O caminho simples faz você começar hoje; o completo é o que faz o método ficar.

## O que baixar

| Item | Onde | Precisa? |
|---|---|---|
| Este pacote (documentos + modelos + exemplos) | ZIP no site / repositório | Sim — ele é o método inteiro |
| Conta em um assistente de IA | Site oficial do provedor | Sim — pelo menos uma; planos gratuitos bastam para começar |
| Pasta ou repositório compartilhado | Drive, OneDrive, Notion, GitHub ou pasta local | Sim para equipes; pasta local basta sozinho |
| Assinaturas pagas | Site oficial do provedor | Opcional — decisão sua, com base no uso medido |

## Estrutura do pacote

```text
ruai-dge-public/
├── README.md                  ← versão em inglês
├── README.pt-BR.md            ← você está aqui (português)
├── CHANGELOG.md
├── CITATION.cff
├── LICENSE                    ← resumo da licença dupla (CC BY 4.0 + MIT)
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

## Papéis (adapte ao seu tamanho)

| Papel | Responsabilidade |
|---|---|
| **Product Owner humano** | Dono do escopo, do orçamento, do aceite final e de toda autorização externa. Ninguém aprova em nome dele. |
| **Coordenador** | Faz triagem e roteamento, mantém registro de decisões e livro de cotas atualizados. Pode ser o humano ou um assistente designado. |
| **Operador** | Opera ferramentas conectadas (contas, navegador, agendamento) dentro da faixa autorizada e confere resultados reais. |
| **Executor técnico** | Implementa em repositórios, roda testes e corrige defeitos dentro do escopo aprovado. |
| **Revisor** | Conferência independente proporcional ao risco (obrigatória no nível mais alto de criticidade). |

Trabalha sozinho? Você é os cinco papéis — o método continua ajudando, porque o cartão de roteamento força a decisão antes do gasto.

## Exemplos (em inglês)

- [Freelancer individual](examples/individual-freelancer.md) — uma pessoa, dois assistentes, três clientes.
- [Pequeno negócio](examples/small-business.md) — loja com marketing, atendimento e planilhas.
- [Equipe/empresa](examples/team-company.md) — papéis, faixas de autonomia e central de registros compartilhada.

## Limites honestos

- Isto é um **método com modelos e protocolos**, não software, não uma central automática e não garantia de economia. A economia depende das suas tarefas, planos e disciplina.
- **Limites, nomes de modelos, modos e preços dos provedores mudam.** Confirme sempre as regras atuais nas páginas oficiais de ajuda de cada provedor ou na tela da sua conta antes de rotear trabalho relevante. Este pacote evita de propósito fixar nomes de modelos e números de cota.
- Assistentes podem ignorar instruções. O teste de ativação e a regra da amostra antes do lote existem por isso.
- O RUAI/DGE não substitui as políticas de segurança, jurídicas ou de conformidade da sua organização. Em conflito, vale a regra mais restritiva até o Product Owner decidir.

## Licença

Aberto para pessoas físicas e empresas, inclusive uso comercial, com atribuição. Este pacote tem licença dupla:

- **Documentação** (READMEs, `docs/`, `examples/`): [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CC-BY-4.0.md) — copie, adapte e use comercialmente, creditando Daniel Mota Ferreira Silva.
- **Modelos/templates** (`templates/`): [Licença MIT](LICENSE-MIT.md) — use, copie, modifique e incorpore em produtos comerciais e processos da sua empresa, mantendo o aviso de copyright.

Resumo e escopo: [LICENSE](LICENSE). Nenhum direito de marca é concedido; versões modificadas não devem ser apresentadas como o RUAI/DGE oficial.

## Autor e citação

Criado por **Daniel Mota Ferreira Silva** — https://danielmotaferreira.com.br

Se você usar o RUAI/DGE no seu trabalho, uma citação é bem-vinda; veja [CITATION.cff](CITATION.cff).

## Versão

v1.0.0, 28/12/2026. Mudanças registradas em [CHANGELOG.md](CHANGELOG.md).
