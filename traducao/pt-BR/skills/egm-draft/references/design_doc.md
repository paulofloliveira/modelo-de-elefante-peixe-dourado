# [Nome da funcionalidade/projeto]

*   **Autor:** [Nome do autor ou handle do GitHub]
*   **Status:** [Rascunho | Proposto | Em revisão | Aprovado]
*   **Data:** [AAAA-MM-DD]

--------------------------------------------------------------------------------

## Visão geral

<!-- Provide a high-level summary of the feature, the business or technical
problem it solves, and its context within the system. Keep it concise so both
humans and agents can quickly parse the main objective.
-->

## O problema

[Resuma aqui o problema e a solução proposta.]

## Objetivos

<!--
What will this feature achieve? Be specific, measurable, and clear.
These goals represent the absolute criteria for success.
-->

*   Objetivo 1
*   Objetivo 2

## Não objetivos

<!--
Explicitly state what is out of scope. This is crucial to prevent feature creep
and to define strict boundaries for the implementation agent.
-->

*   Não objetivo 1
*   Não objetivo 2

## Questões em aberto

<!--
List unresolved design questions, technical unknowns, or dependencies requiring
investigation. Unanswered questions are retained here across drafting sessions
to preserve conversational memory and prevent future sessions from re-asking
questions that were already discussed. Remove answered questions as they are
resolved.
-->

*   **Questão 1**: [Descrição da incógnita técnica ou da questão em aberto]
*   **Questão 2**: [Descrição da incógnita técnica ou da questão em aberto]

## Jornadas críticas do usuário (CUJs)

<!--
Define the end-to-end user journeys this design enables. Each CUJ must contain:

1. Given: Preconditions, starting state, and environment configurations.
2. When: The trigger, user action, or system event.
3. Then: The expected outcome, verification criteria, and postconditions.
-->

### CUJ 1: [Título da jornada]

*   **Dado**: [Pré-condições]
*   **Quando**: [Ações]
*   **Então**: [Resultados esperados]

### CUJ 2: [Título da jornada]

*   **Dado**: [Pré-condições]
*   **Quando**: [Ações]
*   **Então**: [Resultados esperados]

## Plano técnico (arquitetura)

<!-- Detail the high-level design, architectural choices, system data flows, and
component interactions. Include ASCII or Mermaid diagrams to clearly model the
relationships.
-->

[Explique aqui suas escolhas arquiteturais, estruturas de dados e o mapeamento
dos componentes do sistema.]

```text
[Optional ASCII Architecture Diagram]
```

## Alternativas consideradas

<!-- Document other architectural approaches or designs that were evaluated and
rejected. Explain the pros, cons, and the technical reasoning for why the chosen
plan is superior.
-->

### Alternativa A: [Título da alternativa]

*   **Prós**: [Liste os benefícios]
*   **Contras**: [Liste as desvantagens]
*   **Motivo da rejeição**: [Por que esta opção não foi selecionada (por exemplo, "Rejeitada pelo autor: justificativa técnica"). Não atribua uma rejeição a um mantenedor sem vincular a respectiva issue, discussão ou PR.]

--------------------------------------------------------------------------------

## Requisitos não funcionais

<!-- Analyze non-functional concerns only if they represent critical risks for
this design:

- Security & Privacy: (Data sensitivity, auth/auth, secrets management).
- Performance & Latency: (Execution runtime, storage footprint, LLM token
  overhead).
- Rollout & Rollback: (Feature flags, backward compatibility, rollback
  commands).
-->

[Detalhe aqui os requisitos não funcionais críticos. Se nenhum for crítico, esta
seção pode ser omitida ou indicada como "Nenhum".]

--------------------------------------------------------------------------------

### Recursos adicionais

<!-- Specify the external resources and context that were used during the design
discussion. Optional. If none were provided omit this section.-->

*   Documentos importantes do projeto referenciados
*   Documentos importantes de docs/ referenciados
*   Trabalhos relacionados

### Melhorias futuras

<!-- Specify areas that have room for future improvement here. If none were
provided omit this section.-->

*   **A ideia**: O que poderia ser melhorado?

--------------------------------------------------------------------------------

## Plano detalhado de implementação

<!-- Specify exactly which files must be created or modified. Do not use vague
language or TBDs.
-->

### Arquivos-alvo a criar ou modificar

#### 1. `[Caminho do arquivo 1]` ([Criar | Modificar])

*   **Tipo / escopo**: [por exemplo, serviço Python, biblioteca C++, módulo
    TypeScript, configuração de build]
*   **Mudanças propostas**: [Descreva as novas APIs, assinaturas de classes ou
    funções, ou a lógica de comportamento aqui. Concentre-se nos detalhes mínimos
    necessários para a implementação.]

#### 2. `[Caminho do arquivo 2]` ([Criar | Modificar])

*   **Tipo / escopo**: [por exemplo, teste unitário, driver de teste E2E]
*   **Mudanças propostas**: [Descreva a cobertura de testes, os casos de teste
    esperados ou as asserções de mock.]

### Plano de verificação

<!-- Specify what unit, integration, or manual tests must pass to validate the
implementation. What metrics should be measured to verify success?
-->

*   **Compilação/build**: [por exemplo, `npm run build`, `cargo build`, `make`]
*   **Testes unitários**: [por exemplo, `pytest`, `npm test`, `cargo test`]
*   **Análise estática e linting**: [por exemplo, `eslint`, `ruff check`,
    `golangci-lint`]
*   **Requisito de cobertura de testes**: [por exemplo, cobertura de ramificações
    de 85%+]
*   **E2E/integração**: [por exemplo, comando de teste de integração ou executor de
    avaliação automatizado]

--------------------------------------------------------------------------------

<!-- Provenance: Indicates initial structural drafting via EGM. -->

*Redigido com EGM*
