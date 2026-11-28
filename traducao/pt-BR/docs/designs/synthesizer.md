# Persona Synthesizer do EGM (orquestração de enxame e agregação de saídas)

*   **Autor:** Brian Suchy ([@briansuchy](https://github.com/briansuchy))
*   **Status:** Vigente
*   **Data:** 2026-07-31

--------------------------------------------------------------------------------

## Visão geral

A **Persona Synthesizer do EGM** (`synthesizer`) é uma camada intermediária de orquestração, responsável por
iniciar vários subagentes e deduplicar o feedback entre eles. Ela consolida o feedback dos diversos subagentes
iniciados pelas skills do EGM e evita o inchaço da janela de contexto em runtimes que suportam subagentes
aninhados (por exemplo, Antigravity).

## O problema

Gerenciar diretamente um enxame de revisão com vários agentes a partir da conversa principal do usuário traz
desafios:

1.  **Poluição de contexto e inchaço de tokens**: criar de 6 a 12 revisores em paralelo diretamente na sessão
    raiz inunda a janela de contexto principal com milhares de tokens de saídas brutas e prolixas das
    ferramentas e com a conversa intermediária dos subagentes, degradando a capacidade de raciocínio do modelo.
2.  **Críticas redundantes e sobrepostas**: vários revisores que examinam o mesmo documento costumam identificar
    o mesmo problema subjacente a partir de perspectivas levemente diferentes (por exemplo, estrutural versus
    design). A saída sem filtro sobrecarrega o engenheiro humano com achados duplicados.
3.  **Formatação inconsistente de links**: subagentes sem estado costumam construir links de arquivos relativos
    inconsistentes ou quebrados.
4.  **Interrupção do fluxo do chat**: despejar os rastros brutos da revisão no chat do usuário viola o princípio
    Artifact-First de UX.

## Arquitetura do sistema e fluxo de dados

```mermaid
sequenceDiagram
    autonumber
    participant Elephant as Root Elephant Context
    participant Synth as Synthesizer Persona (Intermediate Orchestrator)
    participant Swarm as Goldfish Swarm (A/B Parallel Subagents)
    participant Artifact as Artifact File (goldfish_review_report.md)

    Elephant->>Synth: invoke_subagent (TargetFile, Reviewers, Standards)
    Note over Synth: Inspect Mode: REVIEW vs BRAINSTORM
    Synth->>Swarm: invoke_subagent (Concurrent A/B Subagents)
    Note over Swarm: Independent Audits in Zero-Context Windows
    Swarm-->>Synth: Return raw findings & critiques
    Note over Synth: Deduplicate, Triage (Blocker/Major/Nit), Normalize Links
    Synth->>Artifact: write_to_file (goldfish_review_report.md)
    Synth-->>Elephant: send_message (Completion summary & artifact link)
```

## Modos de operação

O synthesizer opera em dois modos distintos, conforme o contexto da invocação:

### 1. `Mode: REVIEW` (auditoria do documento)

*   **Criação redundante de subagentes (amostragem A/B)**: inicia duas instâncias independentes de cada revisor
    solicitado (por exemplo, `Hostile Design Critic A` e `Hostile Design Critic B`) para maximizar a abrangência
    dos achados (recall) e eliminar lacunas de avaliação não determinísticas.
*   **Imposição do título do papel**: os papéis dos subagentes recebem obrigatoriamente o sufixo `Auditor`,
    `Reviewer` ou `Critic`, para deixar clara a observabilidade nos painéis de execução.
*   **Triagem por severidade**: classifica todos os achados agregados em três níveis:
    *   🔴 **Blocker**: falhas arquiteturais, pontos únicos de falha (SPOFs) não tratados, alvos de arquivo
        ausentes ou dependências não resolvíveis.
    *   🟡 **Major**: tratamento de erros incompleto, premissas de escala não declaradas ou planos de verificação
        ausentes.
    *   🟢 **Nit**: problemas menores de clareza, inconsistências de terminologia ou discrepâncias de formatação.
*   **Normalização de links**: constrói links Markdown limpos para todas as linhas referenciadas:
    `[path:Lstart-end](path#Lstart-Lend)`.
*   **Emissão de artefato**: grava o relatório consolidado em `goldfish_review_report.md` (ou `zoom_out_report.md` /
    `comprehension_report.md`).

--------------------------------------------------------------------------------

### 2. `Mode: BRAINSTORM` (ideação de conceitos)

*   **Enxame de 7 lentes**: cria agentes de brainstorm em paralelo sob sete perspectivas: `Skeptical Architect`,
    `Codebase Grounding Auditor`, `UX & Ergonomics`, `Naive Comprehension`, `Implementation Feasibility`,
    `Structural Design` e `Inventive Catalyst (Contradiction Resolution)`.
*   **Síntese de conceitos**: agrega ideias divergentes, destaca riscos ocultos, identifica oportunidades de
    reutilizar a infraestrutura existente e compila um artefato `concepts_brief.md` unificado.

--------------------------------------------------------------------------------

## Contrato de comunicação entre agentes

1.  **Parâmetros de entrada**:
    *   `TargetFile`: caminho absoluto do documento-alvo.
    *   `LineRange`: limites das linhas-alvo (ou `full file`).
    *   `Reviewers`: array com os nomes curtos das personas revisoras.
    *   `Standards`: mapeamento chave-valor de revisores para arquivos Markdown de padrões.
    *   `GoldfishContext`: lista de leitura complementar para a base de referência do revisor.
2.  **Contrato de saída**:
    *   O synthesizer nunca deve emitir o texto completo do relatório no chat nem via `send_message`.
    *   Ele grava o relatório em disco usando ferramentas de escrita de arquivos.
    *   Retorna uma única mensagem via `send_message` contendo:
        *   Total de achados por severidade.
        *   Link limpo para o artefato gerado.

## Arquivos de implementação

| Caminho do arquivo | Tipo | Finalidade e motivo de existência |
| :-------- | :--- | :----------------------------- |
| `agents/synthesizer.md` | Prompt de persona | Prompt de sistema e lógica operacional da persona de orquestração `synthesizer`. |
| `.claude-plugin/agents/synthesizer.md` | Adaptador do Claude Code | Registra o synthesizer no Claude Code, carrega a persona e define as permissões de ferramentas dele. |

## Referências

*   Dave Rensin, [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) (Medium, 2026).
