# EGM Brainstorm: ideação upstream sem documento e refutação com múltiplas lentes

*   **Autor:** Brian Suchy ([@briansuchy](https://github.com/briansuchy))
*   **Status:** Vigente
*   **Data:** 2026-07-31

--------------------------------------------------------------------------------

## Visão geral

A **skill EGM Brainstorm** (`/egm-brainstorm`) é uma forma rápida de validar ideias. Ela deve ser usada no
início, quando a pessoa ainda não sabe qual solução quer. Ela dá acesso antecipado a um enxame Peixe-dourado
para conceitos "ainda imaturos" e pode ser usada antes de qualquer discussão formal de design.

## O problema

Redigir documentos formais de design técnico cedo demais no ciclo de ideação leva a dois modos de falha principais:

1.  **Comprometimento prematuro com hipóteses falhas**: quando desenvolvedores escrevem documentos completos de
    design para ideias em estágio inicial, investem esforço considerável em detalhar uma premissa que pode nem ser
    necessária.

2.  O brainstorming comum em chats de IA, sem revisão adversarial, corre o risco de bajulação (sycophancy).

## Arquitetura do sistema e fluxo de trabalho

```mermaid
sequenceDiagram
    autonumber
    actor Human as Software Engineer
    participant Brainstorm as egm-brainstorm Skill
    participant Synth as Synthesizer Persona (Mode: BRAINSTORM)
    participant Swarm as 7-Lens Goldfish Swarm
    participant Artifact as Artifact: concepts_brief.md

    Human->>Brainstorm: /egm-brainstorm (Raw Feature Idea)
    loop Multi-Turn Chat Drilling
        Brainstorm->>Human: Open-ended probing questions (no multiple-choice modals)
        Human->>Brainstorm: Clarifications & constraints
    end
    Brainstorm->>Human: Summarize anchored hypothesis & confirm readiness
    Human->>Brainstorm: Confirm ready for shootdown
    Brainstorm->>Synth: invoke_subagent (Mode: BRAINSTORM, FeatureConcept)
    Synth->>Swarm: Parallel shootdown across 7 lenses
    Swarm-->>Synth: Raw critiques & feasibility risks
    Synth->>Artifact: write_to_file (concepts_brief.md)
    Synth-->>Brainstorm: send_message (Completion & artifact link)
    Brainstorm->>Human: Highlight top objections & invite iteration
    Human->>Brainstorm: Refine or handoff to /egm-draft
```

### 1. Passo 1: aprofundamento aberto do problema

*   A skill evita deliberadamente modais estruturados de perguntas de múltipla escolha (`ask_question`) durante a
    ideação inicial, forçando uma exploração aberta no chat ao longo de vários turnos.
*   Investiga o gargalo raiz, os sistemas consumidores, os invariantes rígidos e inegociáveis e os não objetivos
    explícitos.
*   Constrói uma hipótese ancorada de 2 a 3 frases e exige aprovação humana explícita antes de criar o enxame de
    subagentes.

### 2. Passo 2: as 7 lentes de brainstorming Peixe-dourado

A persona `synthesizer` cria sete subagentes Peixe-dourado concorrentes para auditar o conceito a partir de
perspectivas distintas e conflitantes:

| Lente / persona | Objetivo central | Pergunta-chave questionada |
| :------------- | :------------- | :---------------------- |
| **1. Contrário / YAGNI** | Minimização de complexidade | *Bibliotecas, APIs ou serviços existentes conseguem resolver isso sem código novo?* |
| **2. Economia de custo e recursos** | Orçamento e escalonamento da infraestrutura | *Qual é o pico de QPS, a pegada de memória, a carga de armazenamento ou o custo em tokens em escala?* |
| **3. UX e ergonomia do desenvolvedor** | Usabilidade e sobrecarga cognitiva | *A CLI/API é intuitiva? As mensagens de erro são acionáveis, ou isso adiciona atrito para o desenvolvedor?* |
| **4. Migração e compatibilidade** | Segurança do lançamento e defasagem de versões | *Como os clientes/dados existentes migram? Isso quebra formatos serializados ou o armazenamento persistente?* |
| **5. Observabilidade e SRE** | Telemetria e depurabilidade | *As operações são rastreáveis com tracing distribuído? As métricas de monitoramento e os alertas são acionáveis para o plantão?* |
| **6. Dívida técnica e manutenção** | Manutenibilidade de longo prazo | *Isso introduz máquinas de estado fortemente acopladas que virarão dívida técnica em 2 anos?* |
| **7. Catalisador inventivo** | Eliminação de contradições e transformações inventivas | *Qual trade-off fundamental este design aceita como inevitável? Como podemos resolver esse conflito usando transformações de software comprovadas para alcançar o Resultado Final Ideal sem compromissos?* |

### 3. Passo 3: síntese em `concepts_brief.md`

O synthesizer consolida o feedback das múltiplas lentes em `concepts_brief.md`, no diretório de artefatos do painel
lateral ou no workspace local:

*   Resumo executivo e enquadramento do problema
*   Análise de múltiplas lentes e matriz de riscos
*   Limites de escopo (objetivos versus não objetivos)
*   Principais decisões arquiteturais

### 4. Passo 4: refinamento iterativo e passagem

O engenheiro revisa o brief, trata as objeções principais e decide se deve:

*   Abandonar a ideia por completo.
*   Continuar refinando a hipótese com novas passadas de refutação Peixe-dourado.
*   Passar para o **`/egm-draft`** (quando o conceito estiver concreto e pronto para a redação formal do documento
    de design).

## Arquivos de implementação e componentes referenciados

A capacidade de brainstorm é implementada por meio da definição central da skill e delega diretamente ao enxame
compartilhado de subagentes do EGM e aos padrões de documentos:

### Arquivos centrais da skill

| Caminho do arquivo | Tipo | Finalidade e motivo de existência |
| :-------- | :--- | :----------------------------- |
| `skills/egm-brainstorm/SKILL.md` | Definição da skill | Implementa o fluxo de trabalho do `/egm-brainstorm`, o aprofundamento aberto em múltiplos turnos, a delegação da refutação e a finalização do brief. |
| `skills/egm-brainstorm/TEST.md` | Testes unitários | Cenários de teste de verificação que validam o fluxo de ideação e de crítica com múltiplas lentes do brainstorm. |
| `skills/egm-brainstorm/test_scenarios.yaml` | Benchmark de avaliação | Suíte de benchmark que avalia o fluxo de ideação e de crítica com múltiplas lentes do brainstorm. |

### Personas e componentes de infraestrutura referenciados

O enxame de refutação da ideação depende da orquestração intermediária e das personas Peixe-dourado especializadas
definidas em `agents/` e nos padrões de documentos:

*   **Orquestração intermediária**:
    [`agents/synthesizer.md`](../../agents/synthesizer.md) (`Mode: BRAINSTORM`) coordena a distribuição paralela
    e compila `concepts_brief.md`.
*   **Personas Peixe-dourado das 7 lentes**:
    *   [`agents/zoom_out.md`](../../agents/zoom_out.md): lente Contrário / YAGNI.
    *   [`agents/design_critic.md`](../../agents/design_critic.md): lente de economia de custo, cota e recursos.
    *   [`agents/comprehension.md`](../../agents/comprehension.md): lente de UX e ergonomia do desenvolvedor.
    *   [`agents/implementation_readiness.md`](../../agents/implementation_readiness.md): lente de migração e
        compatibilidade.
    *   [`agents/codebase_details.md`](../../agents/codebase_details.md): lente de observabilidade e depurabilidade
        (SRE).
    *   [`agents/structural.md`](../../agents/structural.md): lente de manutenibilidade e dívida técnica.
    *   [`agents/inventive_catalyst.md`](../../agents/inventive_catalyst.md): lente de eliminação de contradições e
        transformações inventivas.
*   **Padrões referenciados**: avalia os conceitos contra
    [`zoom-out-standard.md`](../../resources/document_standards/zoom-out-standard.md)
    e [`heilmeier-standard.md`](../../resources/document_standards/heilmeier-standard.md).

## Referências

*   Dave Rensin, [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) (Medium, 2026).
*   DARPA, [O Catecismo de Heilmeier](https://www.darpa.mil/about/heilmeier-catechism).
