# Redação de design no EGM: autoria de especificações e limites semânticos

*   **Autores:** Jim Quinn ([@quinnjim](https://github.com/quinnjim)), Elise Ewing ([@eewing314](https://github.com/eewing314))
*   **Status:** Vigente
*   **Data:** 2026-06-06

--------------------------------------------------------------------------------

## Visão geral

A **skill de redação de design do EGM** (`/egm-draft`) converte o artefato de ideação (`concepts_brief.md` do
`/egm-brainstorm` ou notas de discussão) em um documento de design formal e vivo, em `docs/designs/`. Ela redige o
documento de forma iterativa, seção por seção, colhendo feedback em cada etapa antes de salvar no disco.

O mais importante é que ela estabelece **limites semânticos** dentro do documento, para viabilizar as revisões
multiagente posteriores (`/egm-review`) e a auditoria automatizada de drift (`/egm-drift-report`).

## O problema

Pedir diretamente a modelos de IA que redijam um design técnico completo em um único prompt produz sérios problemas de
qualidade:

1.  **Alucinação monolítica e saída em bloco de texto**: os modelos despejam blocos gigantes e não estruturados de
    Markdown diretamente no painel de chat, dificultando a revisão e truncando a profundidade técnica.
2.  **Despejo prematuro de código**: em vez de focar em invariantes arquiteturais, fluxos de dados e justificativas em
    nível de arquivo, os modelos geram código auxiliar bruto e difícil de manter.
3.  **Falta de estrutura semântica para as ferramentas posteriores**: sem limites de seção padronizados e rigorosos (por
    exemplo, para distinguir objetivos de alto nível de planos concretos de implementação), os revisores automatizados
    não conseguem dividir as responsabilidades de auditoria.

## Princípios de design

*   **Redação iterativa seção por seção**: os rascunhos são escritos de forma incremental (Visão geral e objetivos ->
    Arquitetura e diagramas -> Alternativas -> Plano de implementação), solicitando feedback do usuário entre as seções.
*   **Entrega Artifact-First**: todo o estado da redação é renderizado em artefatos do painel lateral (`design_draft.md`)
    ou em arquivos persistentes do workspace. Imprimir rascunhos grandes diretamente no fluxo do chat é estritamente
    proibido.
*   **Divisão semântica por design**: os rascunhos são divididos em uma seção conceitual de alto nível (`FeatureRange`) e
    uma seção concreta de execução (`DetailedRange`), para facilitar revisões Peixe-dourado direcionadas posteriormente.
*   **Enumeração exaustiva de arquivos e justificativas**: o plano de implementação deve enumerar cada arquivo a ser
    criado, modificado ou excluído, acompanhado de uma justificativa arquitetural, sem gerar código-fonte bruto.
*   **Marca de proveniência**: os documentos finalizados acrescentam um rodapé padronizado de marca de proveniência, para
    registrar o estado da autoria por IA.

## Arquitetura do sistema e fluxo de trabalho

```mermaid
sequenceDiagram
    autonumber
    actor Human as Software Engineer
    participant Draft as egm-draft Skill
    participant Summary as Artifact: concepts_brief.md / notes
    participant DraftArtifact as Artifact: design_draft.md
    participant Workspace as Workspace File: docs/designs/<FEATURE>.md
    participant Review as egm-review Skill

    Note over Human,Draft: Step 1: Predecessor Context Ingestion
    Human->>Draft: /egm-draft
    Draft->>Summary: Read concepts_brief.md & verify consensus

    Note over Human,Draft: Step 2, 3, 4: High-Level Sections (FeatureRange)
    Draft->>DraftArtifact: Draft Overview, Problem Statement & Goals
    Draft->>DraftArtifact: Append Architecture, Data Flow & Mermaid Diagrams
    Draft->>DraftArtifact: Append Alternatives Considered & Trade-offs
    Draft->>Human: Request Feedback on High-Level Sections

    Note over Human,Draft: Step 5: Detailed Implementation (DetailedRange)
    Draft->>DraftArtifact: Append Detailed Implementation Plan (Files & Rationales)
    Draft->>Human: Request Feedback on Implementation Checklist

    Note over Human,Draft: Step 6: Finalization, Watermark & Handoff
    Draft->>Summary: Reconcile draft against concepts_brief.md
    Draft->>Human: Report contradictions & architectural additions
    Draft->>DraftArtifact: Append Watermark Footer
    Draft->>Workspace: Write docs/designs/<FEATURE>.md
    Draft->>Human: Provide link to spec & recommend /egm-review
    Human->>Review: /egm-review docs/designs/<FEATURE>.md
```

--------------------------------------------------------------------------------

## Protocolo de redação (`/egm-draft`)

O fluxo de trabalho do `/egm-draft` converte o artefato de ideação em um documento de design Markdown vivo:

### Passo 1: ingestão do contexto predecessor

Analisa `concepts_brief.md` (ou `discussion_summary.md` / notas da funcionalidade) do diretório de artefatos (recorrendo
ao diretório temporário ou à raiz do workspace, se necessário) e verifica o consenso do usuário.

### Passo 2: visão geral, problema e objetivos

Redige, em `design_draft.md`, a declaração do problema voltada ao usuário, o valor de negócio, os objetivos e os não
objetivos.

### Passo 3: plano técnico e arquitetura

Acrescenta diagramas de componentes (Mermaid), assinaturas de API e narrativas de fluxo de dados.

### Passo 4: alternativas consideradas

Documenta as alternativas rejeitadas com justificativas concretas de trade-off (latência, complexidade, manutenção),
extraídas da seção `Alternatives Weighed` do brief.

### Passo 5: plano detalhado de implementação

Redige a seção de execução:

*   Checklist unificado de cada arquivo a ser criado, modificado ou excluído.
*   Justificativa arquitetural explícita para cada alteração de arquivo.
*   **Sem código de implementação**: inclui apenas schemas, definições de tipos e pseudocódigo.

### Passo 6: finalização, formatação e registro

*   Confronta o rascunho com o contexto predecessor e pede ao usuário que decida cada contradição. Ela não se autoavalia
    contra o padrão Zoom Out; a Etapa 5 do `/egm-review` faz isso a partir de um contexto novo.
*   Acrescenta um rodapé padronizado de marca de proveniência (*`*Drafted with EGM*`*) separado por um separador de régua
    horizontal (`--------------------------------------------------------------------------------`) depois das perguntas
    abertas finais.
*   Grava o documento em `docs/designs/<FEATURE>.md`.
*   Registra o documento no índice de design: `docs/designs/SITEMAP.md`, se existir; caso contrário,
    `docs/designs/README.md`. Este repositório usa `docs/designs/README.md`; os contribuidores o atualizam conforme
    exigido pelo [CONTRIBUTING.md](../../CONTRIBUTING.md).
*   Formata o Markdown com formatadores padrão de Markdown.
*   Entrega um link clicável e orienta o usuário a executar `/egm-review`.

--------------------------------------------------------------------------------

## Descoberta de limites semânticos

Os documentos de design do EGM são estruturados deliberadamente para permitir que o motor de revisão Peixe-dourado, a
jusante, divida o documento em duas zonas semânticas:

1.  **Intervalo de funcionalidade (`FeatureRange`)**: das linhas 1 até o limite do cabeçalho. Contém a declaração do
    problema de alto nível, os objetivos, a arquitetura e as alternativas. Auditado pelo **Crítico de design**
    (`egm-design`) e pelo **Revisor de compreensão** (`egm-comprehension`).
2.  **Intervalo detalhado (`DetailedRange`)**: do `## Detailed Implementation Plan` até o fim do arquivo (EOF). Contém
    alvos de arquivos, schemas e planos de teste. Auditado pelo **Revisor de prontidão para implementação**
    (`egm-implementation-readiness`) e pelo **Auditor de detalhes da base de código** (`egm-codebase-details`).

Padronizar o cabeçalho `## Detailed Implementation Plan` permite a descoberta automatizada dos limites, sem exigir
configuração manual de intervalos de linhas. As marcas de rodapé final (`*Drafted with EGM*`) no EOF são tratadas como
metadados estruturais inertes e excluídas das auditorias de requisitos durante a revisão e a análise de drift.

## Marca de proveniência

Para dar suporte a um rastreamento leve de proveniência e à inspeção humana, todas as especificações de design do
`/egm-draft` incluem uma marca d'água no rodapé:

```markdown
--------------------------------------------------------------------------------

*Drafted with EGM*
```

*   **Posicionamento delimitado no EOF**: acrescentada ao final absoluto do documento, separada das seções finais
    (`### Open Questions`) por uma linha horizontal.
*   **Melhor esforço e voltada ao futuro**: aplica-se estritamente às especificações novas ou atualizadas daqui em diante;
    não são impostas varreduras retroativas de migração nem pré-submissões bloqueantes aos documentos legados.

--------------------------------------------------------------------------------

## Alinhamento com os padrões

Leia o padrão vinculado para conhecer os seus requisitos.

| Passo de autoria | Padrão aplicável |
| :------------- | :----------------- |
| Esboço da arquitetura | [Padrão Zoom-out](../../resources/document_standards/zoom-out-standard.md) |
| Estrutura do documento | [Padrão de especificação de funcionalidades](../../resources/document_standards/feature-spec-standard.md) |
| Plano detalhado | [Padrão de prontidão para implementação](../../resources/document_standards/implementation-readiness-standard.md) |

--------------------------------------------------------------------------------

## Arquivos de implementação

A capacidade de redação é implementada nos seguintes arquivos de skill e de referência:

| Caminho do arquivo | Tipo | Finalidade e motivo de existência |
| :-------- | :--- | :----------------------------- |
| `skills/egm-draft/SKILL.md` | Definição da skill | Implementa a compilação de Markdown seção por seção do `/egm-draft`, o registro no índice de design e a formatação. |
| `skills/egm-draft/TEST.md` | Testes unitários | Cenários de teste de verificação que validam o fluxo de redação e de finalização. |
| `skills/egm-draft/test_scenarios.yaml` | Benchmark de avaliação | Suíte de avaliação comportamental, localizada junto à skill, que avalia a aderência do modelo ao protocolo de redação. |
| `skills/egm-draft/references/design_doc.md` | Template de documento | Template canônico de documento de design em Markdown, que define as seções obrigatórias e o layout. |
| `resources/execution_instructions.md` | Instruções de execução | Regras centrais de execução que impõem salvaguardas de não gerar código, conformidade silenciosa e ritmo de uma pergunta por vez. |

--------------------------------------------------------------------------------

## Referências

*   Dave Rensin, [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) (Medium, 2026).
*   GitHub, [Especificação do GitHub Flavored Markdown](https://github.github.com/gfm/).
