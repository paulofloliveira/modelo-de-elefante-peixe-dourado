# Arquitetura do EGM e ciclo de vida do sistema

*   **Autores:** Jim Quinn ([@quinnjim](https://github.com/quinnjim)), Elise Ewing ([@eewing314](https://github.com/eewing314)), Dave Rensin ([@drensin](https://github.com/drensin))
*   **Status:** Vigente
*   **Data:** 2026-06-06

--------------------------------------------------------------------------------

## Visão geral

O **Elephant-Goldfish Model (EGM)** é uma implementação de desenvolvimento orientado por especificações (SDD),
baseada em [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874).
Ele enfatiza o uso colaborativo de IA para design e revisão, mantendo especificações técnicas verificadas e versionadas
diretamente na base de código.

Este documento especifica a arquitetura geral do sistema do EGM: seu modelo de componentes, seu fluxo de dados de
ponta a ponta e seu ciclo de vida nos runtimes de agentes de programação.

## O problema

A geração de código por IA, não estruturada e conversacional, sofre de quatro modos de falha sistêmicos:

1.  **Cascatas de alucinação e poluição de contexto**: quando uma única thread de LLM entrevista o desenvolvedor,
    cria o design e escreve o código, o contexto da sessão acumula hipóteses especulativas e viés conversacional.
    O modelo valida as próprias premissas falhas, em vez de detectar erros.
2.  **Implementação prematura ("síndrome do detalhe excessivo")**: agentes de programação tendem a escrever código
    imediatamente em arquivos próximos, contornando a definição da arquitetura de alto nível, as verificações de
    simplicidade (YAGNI) e a reutilização da infraestrutura existente.
3.  **Fadiga do despejo no chat**: apresentar especificações de design com várias páginas ou feedbacks de revisão
    longos diretamente nas janelas de chat polui o histórico da conversa, degrada o desempenho do contexto do LLM e
    cria uma ergonomia ruim para o usuário.
4.  **Drift da documentação**: documentos de design escritos no início do projeto costumam apodrecer conforme o código
    evolui, prejudicando o onboarding de futuros agentes de IA.

## Princípios de design

*   **O Elefante e o Peixe-dourado**:

    *   **O Elefante**: um agente de contexto profundo, carregado com o histórico do sistema, jornadas críticas do
        usuário (CUJs) e mapas da base de código, para explorar requisitos e redigir designs.
    *   **O Peixe-dourado**: revisores subagentes isolados e sem contexto prévio, que avaliam os rascunhos contra
        rubricas, sem acesso a viés de contexto.

*   **Responsabilidade humana**: a IA é uma ferramenta para exploração e revisão; o engenheiro humano é responsável
    pelas decisões arquiteturais e pelos trade-offs, e responde pelo resultado.

*   **Artifact-First UX**: todas as entregas longas (rascunhos, resumos, relatórios de revisão) são renderizadas em
    artefatos Markdown dedicados no painel lateral ou em arquivos do workspace, com pontos de checagem de feedback
    interativos.

*   **Especificações vivas**: os designs são artefatos versionados na árvore de código-fonte (`docs/designs/`),
    monitorados continuamente contra o drift da base de código.

## Arquitetura do sistema e modelo de componentes

O framework EGM de código aberto está organizado em quatro subsistemas desacoplados:

### 1. Camada de skills (`skills/`)
Capacidades modulares de agentes, executáveis por meio de comandos de barra ou de invocação direta:
*   `egm-brainstorm`: enxame de refutação com 7 lentes para a exploração inicial de conceitos.
*   `egm-draft`: compilador de especificações seção por seção.
*   `egm-review`: orquestrador do pipeline de revisão em múltiplas etapas.
*   `egm-review-loop`: despachante concorrente de revisão por subagentes.
*   `egm-resolve`: resolução interativa e aplicação de patches.
*   `egm-drift-report`: fluxo de trabalho de agente que compara especificações e READMEs com o código, por meio das
    ferramentas de busca e leitura de arquivos do host.
*   `egm-bootstrap`: gerador recursivo de documentação da base de código, de baixo para cima.

### 2. Camada de personas (`agents/`)
Instruções de prompt de sistema sem estado para subagentes revisores Peixe-dourado isolados (Compreensão, Crítico de
design, Prontidão de implementação, Auditor de base de código, Validador estrutural, Editor de estilo, Catalisador
inventivo e Synthesizer).

### 3. Padrões de documentos (`resources/document_standards/`)
Os revisores Peixe-dourado carregam as rubricas versionadas listadas nos
[recursos compartilhados de runtime](../../resources/README.md). Esses arquivos definem os requisitos de avaliação;
este design descreve como as camadas os utilizam.

### 4. Documentação viva (`docs/`)
Guias de usuário (`getting_started.md`, `faq.md`) e especificações técnicas de design (`docs/designs/`).

## Ciclo de vida e fluxo de dados de ponta a ponta

O pipeline de desenvolvimento do EGM faz os artefatos passarem por cinco fases disciplinadas:

```mermaid
sequenceDiagram
    autonumber
    actor Human as Software Engineer
    participant Elephant as Elephant (Brainstorm & Draft)
    participant Artifact as Side-Panel Artifact / File
    participant Reviewer as Goldfish Reviewers (Synthesizer)
    participant VCS as Version Control (PR)
    participant Coder as Implementation Agent

    Human->>Elephant: /egm-brainstorm (Multi-Lens Ideation & Shootdown)
    Elephant->>Artifact: Write concepts_brief.md
    Human->>Elephant: /egm-draft
    Elephant->>Artifact: Write docs/designs/FEATURE.md
    Human->>Reviewer: /egm-review docs/designs/FEATURE.md
    Note over Reviewer: Zoom Out -> Comprehension -> Critic -> Zoom Out -> Readiness
    Reviewer->>Artifact: Write review reports & findings
    Human->>Reviewer: Triage & resolve findings (/egm-resolve)
    Human->>VCS: Open Pull Request with FEATURE.md
    VCS-->>Human: Spec Approved & Merged
    Human->>Coder: Implement against FEATURE.md
```

### Fase 1: ideação upstream e refutação com múltiplas lentes (o Elefante)

*   **Comando**: `/egm-brainstorm`
*   **Mecânica**: o Elefante entrevista o engenheiro para ancorar uma hipótese central e, em seguida, cria um enxame
    Peixe-dourado de 7 lentes para derrubar premissas falhas.
*   **Saída**: um brief estruturado escrito em `concepts_brief.md`.

### Fase 2: autoria da especificação e limites semânticos

*   **Comando**: `/egm-draft`
*   **Mecânica**: converte o brief de conceitos (ou as notas da discussão) em um documento técnico de design compatível
    com o EGM, escrito em `docs/designs/<feature>.md`.
*   **Descoberta de limites semânticos**: estabelece um limite claro entre a arquitetura de alto nível
    (`FeatureRange`) e o plano detalhado de implementação (`DetailedRange`), possibilitando revisões direcionadas por
    subagentes.

### Fase 3: verificação isolada (o Peixe-dourado)

*   **Comando**: `/egm-review`
*   **Execução**: executa um pipeline de avaliação em cinco etapas:
    1.  **Passo 5: revisão Zoom Out**: avalia simplicidade, YAGNI e reutilização da base de código contra
        `zoom-out-standard.md`.
    2.  **Passo 6: teste de compreensão**: um leitor ingênuo isolado audita o documento quanto à autossuficiência e a
        conhecimentos de base ausentes.
    3.  **Passo 7: revisão crítica**: avalia o design do sistema, os gargalos de escala e os modos de falha contra
        `feature-spec-standard.md`.
    4.  **Passo 8: Zoom Out intermediário**: reaudita as adições feitas durante as etapas de Compreensão e de Crítica
        contra `zoom-out-standard.md`.
    5.  **Passo 9: teste de prontidão para implementação**: verifica caminhos de arquivos, assinaturas de funções e
        casos de teste contra `implementation-readiness-standard.md`.
*   **Distribuição e coleta de subagentes**: a persona `synthesizer` cria revisores isolados em paralelo, agrega os
    achados brutos, deduplica as sobreposições e grava relatórios Markdown consolidados.

### Fase 4: revisão humana e submissão

*   O engenheiro humano resolve ou rejeita os achados Peixe-dourado usando `/egm-resolve`, atualiza o documento de
    design e envia a especificação por meio de um pull request (PR) para revisão humana por pares.

### Fase 5: implementação e monitoramento de drift

*   **Execução**: agentes de programação implementam o código seguindo estritamente o documento de design aprovado.
    (Aqui não é necessário um Skill.md, porque o documento de design já está completo e detalhado.) 
*   **Limites de escrita por fase**: as fases 1 a 4 (`/egm-brainstorm`, `/egm-draft`, `/egm-review` e `/egm-resolve`)
    devem gravar apenas artefatos de especificação e de revisão: `concepts_brief.md`, `design_draft.md`, os relatórios
    de revisão, o documento de design e `SITEMAP.md`, se ele existir. Elas não devem alterar código-fonte de produção
    nem dependências. Trata-se de uma convenção, e nada a impõe. Quando o Passo 9 (teste de prontidão para
    implementação) passar, a lista `Target Scope & File Boundary` do plano passa a ser o conjunto de arquivos que a
    implementação da Fase 5 pode gravar.
*   **Manutenção**: `/egm-drift-report` é executado periodicamente (por exemplo, semanalmente) para detectar divergências
    entre as implementações da base de código e os documentos de design versionados.

## Protocolo Artifact-First de UX

Para manter a saúde da conversa e evitar a degradação do contexto, todas as skills do EGM seguem o protocolo de UX a
seguir:

1.  **Proibição de despejo no chat**: ferramentas e skills nunca devem despejar propostas grandes, rascunhos ou logs de
    revisão no fluxo principal do chat.
2.  **Emissão de artefatos**: todo conteúdo deve ser gravado diretamente em artefatos dedicados no painel lateral (com
    `RequestFeedback: true` no Antigravity) ou em arquivos persistentes do workspace.
3.  **Pontos de checagem com devolução de turno**: quando for necessário feedback ou triagem do usuário, a skill que
    chama notifica o usuário com uma mensagem concisa apontando para o artefato e devolve a execução.
4.  **Limpeza da fila**: quando o usuário conclui a revisão em um ponto de checagem, a skill que chama limpa os
    marcadores de feedback pendentes.

## Referências

*   Dave Rensin, [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) (Medium, 2026).

## Alternativas consideradas

*   **Revisão monolítica dentro da thread versus pipeline com múltiplos subagentes**:
    *   *Alternativa*: executar os prompts de revisão em sequência dentro da mesma sessão de chat.
    *   *Rejeição*: degradação severa do contexto e viés de confirmação; o modelo valida os próprios erros.
*   **Código direto versus desenvolvimento orientado por especificações**:
    *   *Alternativa*: pedir aos agentes que gerem código diretamente a partir de pedidos de funcionalidades.
    *   *Rejeição*: resulta em maior densidade de comentários por kLOC, implementações duplicadas de utilitários e
        nenhuma memória arquitetural versionada.
