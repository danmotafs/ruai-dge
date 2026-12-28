# Governança — faixas de autonomia, estados, aprovações, privacidade

> English: [governance.md](governance.md) · Voltar ao [README.pt-BR](../README.pt-BR.md)

Governança é o que impede o uso racional de IA de virar caos rápido e bem roteado. Quatro mecanismos: **faixas de autonomia** (o que um assistente pode fazer sem perguntar), **estado da entrega** (quão aprovada ela realmente está), **amostra antes do lote** e **regras de privacidade**.

## Faixas de autonomia A0–A4

Atribua uma faixa a cada tarefa antes da execução. Na dúvida, escolha a faixa menor. Faixa concedida para uma tarefa não se transfere para a seguinte.

| Faixa | O assistente pode | Bloqueios |
|---|---|---|
| **A0 — Consulta** | Ler documentos/contas autorizados, inventariar, pesquisar, propor, estimar | Sem escrita externa, sem transações |
| **A1 — Interna e reversível** | Rascunhos/candidatos em pasta já verificada, análise local, amostras, testes não destrutivos, handoffs | Sem publicar, sem ampliar acesso, sem gastar, sem enviar dados não autorizados |
| **A2 — Execução técnica delimitada** | Implementar escopo aprovado em ambiente de desenvolvimento ou branch isolada, rodar testes e correções; commit/push para branch ou pull request só se autorizado | Produção/main, migrações reais, deploys públicos, pagamentos e alterações de acesso exigem autorização separada |
| **A3 — Operação externa delimitada** | Publicar, agendar, alterar configurações comerciais, operar campanhas — só após aprovação explícita de conta, ação, escopo, conteúdo, janela de tempo e orçamento | Nunca inferir permissão de aprovação anterior; revogação encerra o escopo na hora |
| **A4 — Decisão reservada** | O Product Owner humano aprova mudanças de produto, amostras/padrões, aceite de experiência, lançamentos, gastos, contratações/assinaturas, segurança e mudanças relevantes | Nenhum assistente aprova em nome do Product Owner |

**Ponto de partida padrão:** A0/A1. Suba faixas por tarefa, com a autorização registrada no registro de decisões (quem, o quê, escopo, janela, teto de orçamento, condição de parada).

**Regra do dinheiro:** nenhuma despesa nova, crédito pago, upgrade, gasto de campanha ou compromisso financeiro sem autorização explícita com finalidade, teto, moeda, prazo, executor e condição de parada. O consumo de cota já contratada é registrado no livro e respeitado como recurso contado; não é a mesma coisa que gasto adicional, e o gasto adicional parte de zero.

**Condições de parada:** diante de risco de exposição de dados, perda de dados, custo não previsto, envolvimento de credenciais, conflito de escopo, regressão crítica ou instruções contraditórias — pare no ponto seguro e informe o Product Owner. Limite tentativas improdutivas a duas por bloqueio equivalente e devolva com evidência.

## Estado da entrega: CANDIDATO → VALIDADO → HOMOLOGADO

| Estado | Significado | Quem define |
|---|---|---|
| **CANDIDATO** | Produzido, ainda não conferido contra os critérios | Executor |
| **VALIDADO** | Conferido contra critério de aceite, testes ou revisão; evidência anexada | Revisor / coordenador |
| **HOMOLOGADO** | Aceito para uso, publicação ou lançamento | Somente o Product Owner humano |

Regras:

- Nunca apresente candidato como homologado. Em handoffs e nomes de arquivo, declare o estado com clareza.
- Validação é baseada em evidência: saída de teste, checklist, print ou nota de revisão — não "parece bom".
- Aprovação de uma amostra aprova aquele padrão, não variações futuras dele.
- Versões substituídas são mantidas e marcadas como substituídas; nunca sobrescritas em silêncio.

## Amostra antes do lote

Qualquer produção em volume (textos, imagens, vídeos, registros, mensagens) começa com **uma amostra representativa** que o Product Owner aprova antes da replicação. Lote idêntico a padrão já aprovado pode seguir dentro do escopo e limite aprovados; qualquer mudança no padrão exige nova amostra.

Antes de um lote em assistente com cota contada, declare o custo esperado ao lado do saldo restante. Lote que começa perto do limite pode morrer no meio e deixar trabalho parcial sem assistente até a renovação.

## Handoffs e registros (a camada DGE)

- **Um destino oficial** por projeto (pasta/repositório), nomeado na carta do projeto. Se nenhum estiver confirmado, mantenha retornos locais e diga isso.
- **Manifesto em todo handoff**: conteúdo em ordem de leitura, finalidade e estado de cada item, o que foi substituído, correções pendentes conhecidas e onde cada anexo realmente está. Nomear um arquivo não é entregar — o destinatário precisa conseguir abrir.
- **Nomenclatura**: nome descritivo + prefixo/ID do projeto + data + versão + estado, ex.: `relatorio-faturamento_2026-12-28_v02_CANDIDATO.md`.
- **Registro de decisões**: toda aprovação, concessão de faixa, autorização de orçamento e mudança de escopo, com data e quem decidiu. Aprovação verbal é escrita no mesmo dia.
- **Integridade**: confira destino e conteúdo antes de declarar entrega. Link que abre não prova que arquivo, versão e permissões certos estão no lugar.
- **Conflito**: se classificação, identidade, conta ou pasta conflitarem, bloqueie e escale — nunca sobrescreva em silêncio. Se duas regras aprovadas conflitarem, vale a mais restritiva até o Product Owner decidir.

## Privacidade e segurança

- **Nunca** coloque senhas, tokens, chaves de API ou códigos de recuperação em prompts, handoffs, registros de decisão ou pastas compartilhadas.
- **Nunca** cole dados pessoais sensíveis (números de identificação, registros de saúde ou financeiros, dados de clientes/alunos/pacientes) em um assistente ou handoff sem autorização específica registrada e base legal conforme a política da sua organização.
- Classifique o material antes de transferir entre assistentes: público / interno / confidencial / restrito. Confidencial ou acima só se move por canais que sua organização autoriza.
- Acesso mínimo: assistentes e pessoas recebem o mínimo que a tarefa exige. Ampliar acesso é decisão A3/A4, nunca efeito colateral.
- Use os fluxos oficiais de conexão/autorização dos provedores para contas conectadas. Não compartilhe credenciais com ferramentas ou colegas.

## Papéis e responsabilidade

Um dono por entrega. O coordenador roteia e registra; o operador roda ferramentas conectadas dentro da faixa autorizada e confere resultados reais; o executor técnico implementa e testa; o revisor confere proporcionalmente ao risco; o Product Owner humano detém escopo, orçamento e aceite final. Assistentes são executores delegados — a autoridade sempre remonta a uma decisão humana registrada.

## Indicadores simples (opcional, honesto)

Acompanhe só o que dá para medir sem inventar números:

- Taxa de aprovação na primeira entrega (homologadas sem reabertura ÷ primeiras entregas revisadas).
- Taxa de retrabalho (entregas reabertas por defeito ÷ entregas feitas).
- Custo monetário adicional por entrega homologada (só recibos reais).
- Consumo de cota por entrega, na unidade nativa de cada provedor — nunca somado entre provedores, nunca convertido em moeda sem base tarifária.
- Ações não autorizadas: meta zero, registradas na hora se ocorrerem.

Dado ausente é registrado como "não medido", nunca como zero.
