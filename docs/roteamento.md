# Roteamento — níveis de criticidade, matriz genérica, cartão de roteamento

> English: [routing.md](routing.md) · Voltar ao [README.pt-BR](../README.pt-BR.md)

Roteamento é o núcleo do RUAI (Rational Use of Artificial Intelligence — Uso Racional de Inteligência Artificial): antes de executar, decidir **onde** a tarefa pertence, com **qual capacidade**, a **qual custo esperado** e **como o aceite será julgado**. Anexe este documento como referência do projeto em cada assistente (veja [guia-rapido.md](guia-rapido.md)).

## Procedimento de roteamento

1. **Reutilizar primeiro.** Procure ativo, documento, código ou módulo já aprovado; confira atualidade e compatibilidade.
2. **Determinístico antes de generativo.** Se script, fórmula, consulta ou teste faz de forma repetível, não é tarefa de modelo de linguagem.
3. **Classifique a criticidade** (N0–N4 abaixo) e escolha a menor capacidade suficiente.
4. **Registre o cartão de roteamento** (formato abaixo): dono, assistente, modelo/modo, custo esperado, insumos, prompt, critério de aceite, o que volta.
5. **Escale só com evidência.** Suba modelo, contexto ou operador quando o nível inferior falhar em critério objetivo ou o risco justificar — e registre o motivo.
6. **Amostra antes do lote** em qualquer trabalho em volume.
7. **Feche o ciclo.** Revise o retorno contra o que estava aprovado ou pausado; arquive o handoff; registre decisões e consumo.

## Níveis de criticidade N0–N4

| Nível | Natureza | Rota típica |
|---|---|---|
| **N0 — Determinístico** | Cálculo, transformação, validação repetitiva, conversão de formato | Script, fórmula, teste, consulta. Sem modelo generativo. |
| **N1 — Texto/triagem simples** | Rascunhos, resumos, classificação, variações, prompts, exploração inicial | Rota de texto boa o suficiente mais barata; modo rápido/instantâneo quando houver |
| **N2 — Análise/implementação comum** | Análise estruturada, documentos, mudanças de código com testes, planilhas com raciocínio | Modelo/modo padrão; assistente preparado para o material (repositório, contexto longo) |
| **N3 — Decisão/engenharia complexa** | Arquitetura, revisão difícil, escrita de alto impacto, trade-offs ambíguos | Modelo/modo adequado mais forte, contexto mínimo necessário, critérios explícitos |
| **N4 — Risco elevado** | Segurança, exposição jurídica/financeira, consequências irreversíveis ou públicas | Rota N3 **mais** revisão independente proporcional ao risco; portão de aprovação humana obrigatório |

## Matriz genérica de roteamento (por natureza da tarefa)

Adapte a coluna "rota" aos assistentes que você realmente tem. O princípio é estável mesmo quando os provedores mudam suas linhas: **lote para a rota de texto mais barata, trabalho de repositório para o ambiente de código, operações conectadas para o assistente que detém as conexões, julgamento para o modo mais forte só quando o nível exige.**

| Natureza da tarefa | Rota padrão | Modo econômico |
|---|---|---|
| Cálculo, transformação, validação repetitiva | Ferramenta determinística | N0 |
| Rascunhos, resumos, variações, roteiros, prompts, bancos de texto candidatos | Assistente de texto mais barato | Modo rápido/instantâneo, N1 |
| Triagem de negócio e coordenação de entregas | Coordenador (humano ou assistente designado) | Modo mínimo suficiente; agrupar ciclos de revisão |
| Operações conectadas (contas, navegador, agendamento, preparação de publicação) | Assistente que detém as conexões autorizadas | Dentro da faixa de autonomia aprovada; lote só com padrão aprovado |
| Trabalho em repositório, correções, testes, integração | Assistente orientado a código/IDE | Esforço baixo/médio; elevar só com evidência |
| Arquitetura, revisão difícil, reestruturação de documento longo | Assistente adequado mais forte | N3/N4; contexto mínimo; revisão independente se necessário |
| Imagem/vídeo/voz final | Ferramenta de mídia especializada já disponível | Uma amostra; sem geração paga sem autorização |
| Pesquisa e síntese com fontes | Assistente com acesso a fontes pertinentes à pergunta | Fontes verificáveis; não repesquisar o que já está registrado |
| Decidir qual assistente usar | Coordenador | Formato do cartão de roteamento, sempre |

## Disciplina de modelo/modo

- Uma opção rápida ou "instantânea" pode ser um **nível de raciocínio dentro de um modelo**, não um modelo separado na lista. Se não encontrar uma configuração, confira a ajuda oficial atual do provedor e a sua própria tela; nomes e controles mudam.
- Desligue configurações que elevam automaticamente inteligência/esforço quando você escolheu deliberadamente um modo econômico, onde o provedor oferecer esse controle.
- Conversas longas custam mais e derivam. Prefira espaços de projeto, arquivos anexados e um resumo curto de estado para começar uma sessão enxuta.
- Conheça a estrutura de limites de cada plano (janelas de sessão, tetos semanais, cotas compartilhadas entre superfícies) pelas páginas oficiais do provedor ou pela sua tela de uso. Registre saldos e datas de renovação no livro de cotas; nunca invente.
- Mantenha um projeto por espaço de projeto em cada assistente. O espaço principal é para a pauta do dia e decisões que cruzam projetos.

## O cartão de roteamento (formato obrigatório)

Toda tarefa roteada para outro assistente — ou para outro modo — é respondida com estes campos. Versão pronta para copiar: [templates/task-routing-card.md](../templates/task-routing-card.md).

1. **Assistente recomendado** (e por que ele serve para esta natureza de tarefa).
2. **Modelo/modo mais econômico** que dá conta, mais configurações a usar.
3. **Custo esperado**: consumo de cota (zero / baixo / médio / alto / desconhecido) e, separadamente, qualquer custo monetário adicional (padrão zero).
4. **Prompt pronto para colar**, autossuficiente: objetivo, fatos estabelecidos, decisões aprovadas/pausadas, restrições e movimentos proibidos, formato de saída e limites de autoridade (sem publicar, gastar ou contatar ninguém sem aprovação).
5. **Arquivos/contexto a anexar**, verificados em lugar que o destinatário realmente consegue abrir.
6. **Critério de aceite**, declarado antes para saída fraca ser rejeitada na hora.
7. **O que trazer de volta**: resultado, arquivos, decisões tomadas, pendências e consumo observado — para arquivar na central de registros.

Quando o próprio assistente coordenador é a rota certa e o humano pediu o trabalho, ele declara rota e custo esperado em uma linha e faz o trabalho, em vez de devolver um prompt para colar na mesma conversa.

## Dividindo trabalho entre assistentes

Divida trabalhos grandes por fase quando as fases pertencem a assistentes diferentes — quem explora, quem constrói, quem revisa, quem opera — para o assistente caro não ser pago por trabalho que um mais barato já fez. Nomeie os donos das fases no cartão de roteamento e faça handoff com manifesto entre fases.

## Revisando o que volta

- Compare com o que já estava aprovado ou pausado antes de adotar qualquer coisa.
- Declare o que manter, o que corrigir e o que descartar.
- Marque o estado com honestidade: CANDIDATO até validar, HOMOLOGADO só pelo Product Owner humano.
- Se uma omissão aparecer depois de um handoff, emita adendo versionado e pacote regerado; não substitua o anterior em silêncio.
