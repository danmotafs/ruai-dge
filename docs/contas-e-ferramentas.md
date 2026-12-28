# Contas e ferramentas — o que criar, o que dispensar

> English: [accounts-and-tools.md](accounts-and-tools.md) · Voltar ao [README.pt-BR](../README.pt-BR.md)

O RUAI/DGE — RUAI (Rational Use of Artificial Intelligence — Uso Racional de Inteligência Artificial) + DGE (Document Governance Engine) — é um método, não uma plataforma. Você traz as contas de IA; o pacote traz as regras. Esta página separa o que é **obrigatório**, **opcional** e **desnecessário**, para você não criar contas nem comprar assinaturas de que não precisa.

> Planos, limites, nomes de modelos e preços dos provedores mudam. Confirme sempre as condições atuais nas páginas oficiais de cada provedor antes de criar contas ou assinar. Este documento não cita preços nem números de cota de propósito.

## Obrigatório

| Item | Observações |
|---|---|
| **Pelo menos uma conta em assistente de IA** | Qualquer assistente conhecido serve (exemplos: ChatGPT, Claude, Gemini, Copilot). Um plano gratuito basta para aprender o método e rodar o teste de ativação. Crie a conta no site oficial do provedor, com um e-mail que você controla. |
| **Uma central de registros** | Uma pasta ou repositório para handoffs, decisões e o livro de cotas. Pasta local (sozinho), drive compartilhado, wiki ou repositório Git (equipe). Esta é a "central" do método — registros, não automação. |
| **Este pacote** | ZIP baixado ou repositório clonado. Sem instalação. |

## Opcional (adicione quando o uso medido justificar)

| Item | Quando faz sentido |
|---|---|
| **Segundo/terceiro assistente de IA** | Quando uma classe recorrente de tarefa é cara ou fraca no assistente atual (ex.: rascunho em lote × código × operações conectadas). |
| **Assinatura(s) paga(s)** | Quando você bate repetidamente nos limites gratuitos em trabalho que importa, ou precisa de espaços de projeto, contexto maior ou recursos de equipe. Decida pelo livro de cotas, não pelo marketing. |
| **Assistente orientado a código / integração com IDE** | Quando você mantém um repositório e quer implementação + testes dentro dele. |
| **Ferramentas de geração de mídia** | Quando imagem/vídeo/voz é entrega recorrente. Trate créditos como recurso contado; amostra antes do lote. |
| **Hospedagem Git (ex.: GitHub)** | Quando código ou documentos versionados precisam de branches, revisões e histórico. Também é boa central de registros para equipes técnicas. |
| **Ferramentas de automação/agendamento** | Só depois que o método manual funcionar. Automatizar processo sem registro só acelera o desperdício. |

## Desnecessário

- **Conta em toda ferramenta de IA que existe.** Cada assistente extra fragmenta contexto e registros. Adicione por necessidade, não por curiosidade.
- **Planos pagos "para começar direito".** Comece grátis, meça, depois assine onde o livro mostrar pressão.
- **Chaves de API e contas de desenvolvedor** — a menos que você esteja construindo software que chama modelos diretamente. O método funciona inteiro pelas interfaces normais dos assistentes.
- **Compartilhar suas senhas com qualquer pessoa ou ferramenta.** Assistentes que operam contas conectadas devem usar os fluxos oficiais de conexão/autorização do provedor, nunca suas credenciais em um prompt.

## Três níveis de partida

### Nível 1 — Pessoa física com uma IA

- Uma conta de assistente gratuita (ou paga já existente).
- Pasta local como central de registros.
- Instrução permanente + mensagem de ativação em um espaço de projeto.
- Cartão de roteamento como ferramenta de pensamento: mesmo com um assistente, você escolhe modelo/modo deliberadamente e escreve critério de aceite antes de gastar.

Custo para começar: **zero**, além do que você já paga.

### Nível 2 — Profissional com duas ou três IAs

- Duas ou três contas de assistentes, cada uma com força definida (ex.: texto em lote / documentos longos e código / operações conectadas e memória).
- Pasta compartilhada (drive na nuvem) como central de registros, para handoffs sobreviverem a qualquer chat isolado.
- Livro de cotas revisado semanalmente; assinaturas só onde os limites realmente apertam.

Custo para começar: **zero a uma assinatura**, decidido pelo uso medido.

### Nível 3 — Equipe ou empresa

- Contas de assistentes por papel (coordenador, operador, executor técnico, revisor), com o Product Owner humano detendo aprovações e orçamento.
- Central de registros compartilhada com controle de acesso (drive compartilhado com permissões, wiki ou repositório Git). Um destino oficial, nomeado na carta do projeto.
- Faixas de autonomia A0–A4 e disciplina de estados (CANDIDATO / VALIDADO / HOMOLOGADO) aplicadas no registro de decisões — veja [governanca.md](governanca.md).
- Políticas da empresa (segurança, privacidade, compras) continuam valendo; o RUAI/DGE opera dentro delas, nunca acima.

Custo para começar: contas e armazenamento existentes; assinaturas são decisão de compra do Product Owner, informada pelo livro de cotas.

## Escolhendo a central de registros

| Opção | Boa para | Cuidado |
|---|---|---|
| Pasta local | Trabalho solo, material sensível | Sem backup/compartilhamento; seja disciplinado |
| Google Drive / OneDrive | Equipes, tipos mistos de arquivo, compartilhamento fácil | Confirme uma pasta oficial; evite duplicatas parecidas; gerencie permissões |
| Notion / wiki | Registros de decisão e cartas que as pessoas realmente leem | Arquivos e versões são mais fracos; combine com drive para entregas |
| GitHub / repositório Git | Código, documentos versionados, histórico de revisão | Menos amigável para aprovadores não técnicos; nunca versione credenciais ou dados sensíveis |

Qualquer que seja a escolha: nomeie na carta do projeto, preserve os originais e nunca declare uma entrega "entregue" só porque um link abre — confira destino e conteúdo reais.

## Honestidade de custo

- **Dá para começar grátis.** As primeiras economias do método costumam vir do roteamento e da disciplina de amostra, não de comprar qualquer coisa.
- **Assinatura é decisão sua**, tomada a partir do consumo medido no livro de cotas — qual assistente bate no limite, em qual classe de tarefa, com que frequência.
- **Cota incluída não é "grátis".** Registre o consumo (na unidade nativa de cada provedor) separado do dinheiro adicional gasto. Não converta percentual de cota em moeda sem base tarifária real.
- **Gasto adicional parte de zero.** Qualquer assinatura nova, compra de créditos ou geração paga exige autorização explícita do Product Owner com finalidade, teto e condição de parada.
