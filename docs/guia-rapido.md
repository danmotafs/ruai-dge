# Guia rápido — RUAI/DGE em uma sentada

> English: [quickstart.md](quickstart.md) · Voltar ao [README.pt-BR](../README.pt-BR.md)

Objetivo: ao fim deste guia, pelo menos um assistente de IA estará roteando tarefas pelas regras do RUAI/DGE, e você terá um lugar onde os registros se acumulam. RUAI significa Rational Use of Artificial Intelligence (Uso Racional de Inteligência Artificial); DGE, Document Governance Engine. São dois caminhos: o simples leva um minuto e não exige configuração; o completo (15 a 30 minutos) transforma o método em regra permanente.

## Caminho simples — 1 minuto, um passo

1. **Baixe o ZIP** no site ou no repositório.
2. **Anexe o ZIP** em uma conversa da IA que você já usa.
3. **Cole o prompt de começar aqui** de [templates/prompt-comecar-aqui.pt-BR.md](../templates/prompt-comecar-aqui.pt-BR.md) como sua mensagem (uma versão curta está impressa no [README.pt-BR](../README.pt-BR.md)).

A IA lê o pacote, assume o papel de coordenadora, faz no máximo 3 perguntas (suas IAs/planos, seu projeto ou primeira tarefa, onde guardar os registros), propõe sua tabela de roteamento inicial e entrega o primeiro cartão de roteamento. Você já está usando o método.

Limite honesto: o anexo vale para aquela conversa. Ele não garante que a IA aplique o método em conversas futuras. Quando quiser que ele fique — uso contínuo, vários projetos, uma equipe — faça o caminho completo abaixo: a instrução permanente é o que transforma a leitura de uma conversa em regra do projeto.

## Caminho completo — transformar em regra permanente

### Passo 0 — Baixe o pacote

Baixe o ZIP no site (ou clone o repositório) e descompacte em um lugar que você encontre depois, por exemplo `Documentos/ruai-dge/`. Não há nada para instalar nem executar.

### Passo 1 — Escolha seus assistentes

Comece com o que você já tem. O método funciona com um assistente e compensa com dois ou três.

- **Um assistente:** você já ganha triagem, disciplina de modelo/modo, critério de aceite e registros.
- **Dois ou três assistentes:** o roteamento fica real — rascunho em lote na rota de texto mais barata, código/documentos longos no assistente preparado para isso, operações conectadas naquele que detém suas contas.
- **Mais de três:** só adicione um novo assistente quando uma classe recorrente de tarefa estiver mal atendida pelo conjunto atual. Cada assistente extra é outra cota, outro contexto, outro lugar onde registros se espalham.

Exemplos de assistentes intercambiáveis: ChatGPT, Claude, Gemini, Copilot e ferramentas similares. O RUAI/DGE não depende de nenhum deles. Quais contas criar (e quais não criar) está em [contas-e-ferramentas.md](contas-e-ferramentas.md).

### Passo 2 — Crie um projeto por projeto, em cada assistente

Dentro de cada assistente, crie um projeto/espaço/área de trabalho separado para cada projeto real que você toca (o nome exato varia por provedor). Deixe um espaço principal só para a pauta do dia e decisões que cruzam projetos.

Por quê: misturar projetos em um fio só faz cada prompt seguinte carregar contexto sem relação, o que custa cota e convida a erros entre projetos.

### Passo 3 — Cole a instrução permanente

Abra [templates/instrucao-permanente.pt-BR.md](../templates/instrucao-permanente.pt-BR.md), preencha os campos entre colchetes (seu nome/organização, seus assistentes, sua central de registros) e cole nas **instruções do projeto** (às vezes chamadas de instruções do sistema, instruções personalizadas ou prompt do projeto) de cada assistente.

Esta é a camada 1 de 3. É a regra permanente; sem ela, todo o resto é material de leitura de uma conversa só.

### Passo 4 — Anexe o documento de roteamento

Anexe [roteamento.md](roteamento.md) (e, para equipes, [governanca.md](governanca.md)) como **arquivo de referência do projeto** em cada assistente, onde o provedor permitir anexos. Esta é a camada 2: o detalhe para o qual a instrução curta aponta.

### Passo 5 — Envie a mensagem de ativação

Na primeira conversa de cada projeto, envie a mensagem de [templates/mensagem-ativacao.pt-BR.md](../templates/mensagem-ativacao.pt-BR.md), preenchida. Esta é a camada 3: ela faz o assistente confirmar, com as próprias palavras, como vai rotear, precificar e formatar — o que expõe mal-entendidos na hora.

### Passo 6 — Rode uma primeira tarefa de teste

Dê a cada assistente uma tarefa pequena e real e confira três coisas:

1. Ele verificou se a tarefa pertence a ele ou deve ser roteada para outro?
2. Ele indicou o modelo/modo mais econômico e o custo esperado (zero / baixo / médio / alto / desconhecido)?
3. Ele devolveu o resultado com critério de aceite conferido e um "o que trazer de volta" claro?

Se alguma resposta for não, corrija a instrução permanente (seja mais explícito) e teste de novo. Não confie um lote a um assistente antes de ele passar nesse teste.

### Passo 7 — Crie a central de registros

Crie uma pasta ou repositório que seja o único destino oficial dos registros:

```text
central-de-registros/
├── handoffs/        ← um manifesto por entrega (templates/handoff-manifest.md)
├── decisoes/        ← registro de decisões (templates/decision-log.md)
├── quota-ledger.csv ← registro de consumo e custo (templates/quota-ledger.csv)
└── charters/        ← uma carta de projeto por projeto (templates/project-charter.md)
```

Sozinho, uma pasta local basta. Para equipe, use drive compartilhado (Google Drive, OneDrive), wiki (Notion) ou repositório Git (GitHub) — veja [contas-e-ferramentas.md](contas-e-ferramentas.md). Confirme **um** destino oficial; quando existirem várias pastas parecidas e nenhuma confirmada, mantenha os retornos locais e diga isso, em vez de adivinhar.

### Passo 8 — Roteie sua primeira tarefa real

Para a próxima tarefa real, preencha um [cartão de roteamento](../templates/task-routing-card.md) antes de executar:

1. Assistente e modelo/modo mais econômico.
2. Configurações a usar.
3. Custo esperado (cota) e qualquer custo monetário adicional, separadamente.
4. Prompt pronto para colar, autossuficiente.
5. Arquivos/contexto a anexar.
6. Critério de aceite.
7. O que trazer de volta para a central de registros.

Se a tarefa envolver volume (muitos textos, imagens, registros), produza **uma amostra primeiro** e aprove o padrão antes do lote.

### Passo 9 — Registre o resultado

Quando o resultado voltar, revise contra o que já estava aprovado ou pausado — não trate rascunho externo como aprovado. Arquive o manifesto de handoff, registre qualquer decisão e adicione uma linha ao livro de cotas. Marque a entrega como CANDIDATO, VALIDADO ou HOMOLOGADO com honestidade (veja [governanca.md](governanca.md)).

## Hábito semanal (5 minutos)

- Confira a tela de uso de cada assistente; anote saldos e datas de renovação no livro. Nunca adivinhe.
- Revise o registro de decisões: algo aprovado verbalmente que não está escrito?
- Atualize a tabela de roteamento quando plano, modelos ou limites mudarem.

## Erros comuns

- **Parar no caminho simples para uso contínuo.** Anexar o ZIP é um ótimo começo, mas sem instrução permanente e mensagem de ativação, o assistente trata o método como leitura de uma conversa.
- **Um chat gigante para tudo.** Contexto e custo crescem; projetos se contaminam.
- **Lote antes da amostra.** O momento mais barato de corrigir um padrão é na peça número um.
- **Tratar cota como grátis porque o plano é pago.** Consumo incluído continua contado; registre separado do dinheiro adicional gasto.
- **Credenciais ou dados sensíveis em prompts.** Nunca. Veja as regras de privacidade em [governanca.md](governanca.md).
