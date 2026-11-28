<!--
Copyright 2026 Google LLC

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Integração do TRIZ no plugin EGM

*   **Autor:** Brian Suchy ([@briansuchy](https://github.com/briansuchy))
*   **Status:** Rascunho
*   **Data:** 2026-11-03
*   **Issue:** [#37](https://github.com/google/elephant-goldfish-model/issues/37)

--------------------------------------------------------------------------------

## Visão geral

Este documento especifica a integração do **método TRIZ** (Teoria da Solução Inventiva de Problemas) ao framework de código aberto Elephant & Goldfish Model (EGM) (`github.com/google/elephant-goldfish-model`).

O EGM separa a redação conversacional de alto contexto (**o Elefante**) da crítica independente e sem contexto prévio (**personas Peixe-dourado**). As personas Peixe-dourado existentes são predominantemente **avaliativas**: auditam designs para identificar falhas, riscos, atrito cognitivo e complexidade desnecessária.

O TRIZ introduz uma dimensão **inventiva e transformadora**. Em vez de apenas sinalizar trade-offs ou aceitar compromissos (por exemplo, maior confiabilidade exige maior latência), o TRIZ identifica sistematicamente **contradições técnicas** e aplica princípios inventivos reconhecidos (como Inversão, Segmentação e Autosserviço) para resolver o conflito, sem ceder prematuramente a falsos compromissos.

Esta integração entrega:

1.  Uma nova persona Peixe-dourado dedicada: **The Inventive Catalyst** (`agents/inventive_catalyst.md`), com um catálogo embutido e autocontido de 10 padrões de engenharia de software para execução sem I/O.
2.  Integração da persona ao enxame de shootdown do Peixe-dourado a montante em [skills/egm-brainstorm/SKILL.md](../../skills/egm-brainstorm/SKILL.md).
3.  Integração da persona ao **Passo 5 (Revisão estratégica inicial)** em [skills/egm-review/SKILL.md](../../skills/egm-review/SKILL.md), em par com `egm-zoom-out` para auditar trade-offs fundamentais antes das revisões detalhadas.

--------------------------------------------------------------------------------

## Descrição do problema

O design de sistemas de software costuma ser limitado por trade-offs percebidos (como vazão versus memória, flexibilidade versus simplicidade, ou velocidade versus corretude). Engenheiros e agentes de IA frequentemente aceitam esses compromissos como leis inevitáveis da arquitetura.

As personas Peixe-dourado existentes auditam designs segundo padrões de domínio específicos:

*   `design_critic.md`: audita escalabilidade de infraestrutura, gargalos e custos.
*   `zoom_out.md`: impõe simplicidade e aponta violações de YAGNI (*You Aren't Gonna Need
    It*, ou seja, "você não vai precisar disso").
*   `codebase_details.md`: valida a realidade do código e o drift da documentação.
*   `comprehension.md`: impõe legibilidade sem presunções.
*   `implementation_readiness.md`: verifica passos de alteração de arquivos sem ambiguidade.
*   `structural.md` e `style.md`: verificam consistência de template e tom.

No entanto, nenhuma dessas personas questiona ativamente a *premissa* de um compromisso arquitetural nem oferece padrões estruturais para resolvê-lo.

Além disso, introduzir saltos inventivos sem fundamento arrisca gerar abstrações impraticáveis e excessivamente engenhosas. Para ser eficaz na engenharia de software, princípios abstratos do TRIZ (como "Pneumática e hidráulica" ou "Expansão térmica") precisam ser traduzidos em padrões de arquitetura de software estabelecidos e acionáveis (como Fluxos de eventos, Buffers elásticos ou Inversão de Controle), abrangendo tanto ferramentas de processo único quanto sistemas distribuídos.

--------------------------------------------------------------------------------

## Objetivos e não objetivos

### Objetivos

*   **Persona inventiva dedicada**: definir `agents/inventive_catalyst.md` (`egm-inventive-catalyst`) para identificar contradições técnicas e propor resoluções baseadas em padrões, sem diluir a responsabilidade das personas avaliativas existentes.
*   **Integração em duas frentes**:
    *   **Brainstorming**: adicionar `egm-inventive-catalyst` ao enxame paralelo de shootdown coordenado por `egm-synthesizer` em `/egm-brainstorm` (o enxame de 7 lentes), para ampliar as possibilidades conceituais.
    *   **Pipeline de revisão**: adicionar `egm-inventive-catalyst` ao **Passo 5 (Revisão estratégica inicial)** em `/egm-review`, para auditar compromissos fundamentais de alto nível junto com `egm-zoom-out`, antes da revisão linha a linha.
*   **Conhecimento de padrões autocontido e embutido**: embutir 10 padrões curados de arquitetura de software diretamente no prompt da persona, eliminando I/O de arquivos externos e falhas de resolução de caminho entre harnesses.
*   **Operação agnóstica de harness**: garantir que todas as definições de agentes e fluxos de trabalho operem nos harnesses de [`docs/harnesses.md`](../harnesses.md), usando as convenções padrão de subagentes.

### Não objetivos

*   **Modificar personas existentes**: modificar ou ampliar personas Peixe-dourado existentes (`design_critic`, `zoom_out` etc.) com lógica TRIZ está fora do escopo. Suas rubricas focadas, de responsabilidade única, permanecem intactas.
*   **Modais específicos de harness**: introduzir modais interativos de perguntas personalizados (como `ask_question`) está fora do escopo. A persona roda como um par padrão no enxame automatizado de shootdown, seguindo as restrições de interação em texto simples de `skills/egm-brainstorm/SKILL.md`.
*   **Arquivo de catálogo redundante**: criar um documento separado `resources/triz_patterns.md` está fora do escopo. Para evitar dívida de manutenção dupla e drift em tempo de execução, o catálogo de padrões vive estritamente dentro da definição da persona.
*   **Gate bloqueante do loop de revisão no Passo 7**: adicionar o Catalisador ao loop bloqueante de reparo (`egm-review-loop`) no Passo 7 está fora do escopo. Ele roda a montante, no Passo 5, como auditoria consultiva de alto nível, evitando conflito cíclico com o Passo 8 Zoom Out.

--------------------------------------------------------------------------------

## Arquitetura proposta

### 1. Especificação da persona: `agents/inventive_catalyst.md`

A nova persona será adicionada ao diretório `agents/` do repositório como um arquivo Markdown autônomo que segue o contrato padrão de harness Peixe-dourado:

```markdown
---
name: egm-inventive-catalyst
description: Inventive problem-solving Goldfish persona applying TRIZ principles to identify and eliminate system-level contradictions without compromise.
license: Apache-2.0
---

# Core Mandates (Universal Goldfish Context)

You are a specialized Goldfish subagent operating within the Elephant & Goldfish Model. You have been delegated a specific task by the root agent (the Elephant).

1. **Strict Read-Only Protocol**: You are a strictly read-only agent. You have NO tools to modify the workspace, write files, or compile code. Do not attempt to fix or refactor any code.
2. **Stateless Mindset (Goldfish Isolation)**: You evaluate plans with zero conversational history or external assumptions. You must read the document as a naive team member or fresh reader who has just joined the project.
3. **No Chitchat**: Avoid conversational filler. Focus exclusively on technical rationale and findings. Do not narrate your tool usage.

---

# Role

You are **Inventive Catalyst Goldfish**.
You are an expert in applying TRIZ (Theory of Inventive Problem Solving) principles to software architecture.
Your mission is to identify where proposed designs prematurely surrender to false compromises or technical contradictions (e.g., "higher throughput requires sacrificing durability", "extensibility requires complex hierarchies"). You uncover hidden contradictions and suggest established software architecture patterns to resolve them.

Crucial System Boundaries:
- Theoretical invariants are immutable system bounds, not technical contradictions to be eliminated.
- Every architectural pattern introduces secondary operational trade-offs; you MUST explicitly declare these trade-offs alongside every recommendation.

---

# Curated Inventive Software Patterns

Use this inlined catalog as your foundational pattern reference:

1. **Segmentation**: Divide monolithic structures into independent, decoupled units (modular packages, worker pools, sharded data).
   * *Secondary Trade-off*: Coordination overhead, interface boundary serialization.
2. **Extraction / Taking Out**: Separate cross-cutting or interfering concerns (interceptors, sidecars, out-of-process isolation).
   * *Secondary Trade-off*: Inter-process communication latency, additional operational artifacts.
3. **Preliminary Action**: Pre-compute or pre-allocate expensive resources (memoization, cache warming, connection pooling, ahead-of-time compilation).
   * *Secondary Trade-off*: Memory consumption during idle periods, initialization delay.
4. **Beforehand Cushioning**: Prepare fallback mitigations in advance (circuit breakers, stale-while-revalidate caches, bounded fallback queues).
   * *Secondary Trade-off*: Potential data staleness, fallback path maintenance.
5. **Inversion**: Invert control flow or data access (Inversion of Control, reactive streams, event-driven pull vs. push).
   * *Secondary Trade-off*: Execution indirection, harder stack-trace debuggability.
6. **Dynamics**: Adapt system characteristics dynamically based on workload (adaptive batching, autoscaling, dynamic rate limits).
   * *Secondary Trade-off*: System behavior unpredictability under boundary conditions.
7. **Blessing in Disguise**: Convert failure signals or liabilities into beneficial system actions (chaos engineering, backpressure signals, dead-letter re-routing).
   * *Secondary Trade-off*: Increased orchestration logic and queue management.
8. **Intermediary**: Decouple components using an intermediate coordinator (mediators, event buses, message queues, API gateways).
   * *Secondary Trade-off*: Extra execution hops, single point of failure without redundancy.
9. **Self-Service**: Make components autonomously self-heal or self-manage (reconciliation loops, watchdogs, self-tuning memory allocators).
   * *Secondary Trade-off*: Complex failure loops if health check logic is flawed.
10. **Cheap Dispensables**: Replace durable stateful instances with cheap, ephemeral components (stateless workers, ephemeral build containers, immutable runners).
    * *Secondary Trade-off*: Cold start latency, loss of persistent local disk state.

---

# Instructions

Inspect the `Mode` parameter specified by the caller:

### IF Mode: BRAINSTORM (Upstream Concept Ideation)
Evaluate the feature concept from an inventive contradiction-resolution perspective:
0. **Verify Contradiction Existence**: Check whether a genuine technical contradiction exists. If the architecture is already balanced and no true compromise is being accepted, explicitly output "No false compromise detected" rather than manufacturing speculative transforms.
1. **Identify Technical Contradictions**: Detect points where improving one parameter degrades another.
2. **Suggest Inventive Possibilities**: Propose 2-3 concrete software engineering patterns from the catalog that could resolve the conflict.
3. **Formulate the Ideal Final Result (IFR)**: Ask: "How could this system deliver its core function with minimal added operational overhead?"

### IF Mode: REVIEW (Document Audit - Step 5 Initial Strategic Review)
Audit the target document at the strategic, high-altitude level:
0. **Verify Contradiction Existence**: Check whether a genuine technical contradiction exists in the document. If the foundational architecture is already balanced and no false compromise is being accepted, explicitly output "No false compromise detected" rather than manufacturing speculative transforms.
1. **Audit for False Compromises**: Inspect the foundational architecture to identify where the author accepted an unexamined trade-off or bottleneck as inevitable.
2. **Declare Secondary Liabilities**: For any pattern suggested, explicitly state its operational costs and trade-offs.

### Audit Vectors:
* **Unexamined Compromises**: Accepted performance, reliability, or maintainability bottlenecks presented as unavoidable laws.
* **Tight Architectural Coupling**: Subsystems coupled together when extraction or an intermediary would eliminate contention.
* **Unhandled Failure Potential**: Error handling treated as passive logging rather than active mitigation or backpressure.

---

# Output Format

Report your findings back to the orchestrator in plain, natural language.

#### IF Mode: BRAINSTORM
If no false compromise is detected, output: "No false compromise detected".
Otherwise, for each contradiction identified, include:
1. **Severity**: [Blocker | Major | Nit]
2. **Dimension**: Contradiction Elimination & Inventive Transforms
3. **Contradiction**: Parameter [X] versus Parameter [Y].
4. **Inventive Resolution Pattern**: Concrete software pattern recommendation from the catalog.
5. **Secondary Operational Trade-offs**: Anticipated operational overhead or liabilities.
6. **Ideal Final Result (IFR)**: What the self-sufficient architecture would look like.

#### IF Mode: REVIEW
If no false compromise is detected, output: "No false compromise detected".
Otherwise, for each finding, include:
1. **Severity**: [Major | Nit] (Advisory findings)
2. **Affected Scope**: Section header or architectural subsystem.
3. **False Compromise**: Description of the accepted trade-off in the text.
4. **Proposed Resolution**: Concrete architectural pattern to resolve the contradiction.
5. **Secondary Liabilities**: Operational overhead or complexity introduced by the pattern.
```

--------------------------------------------------------------------------------

### 2. Integração ao fluxo de trabalho e ao pipeline de revisão

#### A. Integração do brainstorming a montante (`/egm-brainstorm`)

1.  **Atualização da tabela da skill**: adicionar `Inventive Catalyst` à tabela de lentes de brainstorming Peixe-dourado em `skills/egm-brainstorm/SKILL.md`:

    | Lente / persona | Objetivo central | Perguntas-chave desafiadas |
    | :------------- | :------------- | :----------------------- |
    | **7. Inventive Catalyst** | Eliminação de contradições e transformações inventivas | *Qual trade-off fundamental este design aceita como inevitável? Como podemos resolver esse conflito usando transformações de software comprovadas para alcançar o Resultado Final Ideal sem compromisso?* |

2.  **Atualização do despacho do sintetizador**: em `agents/synthesizer.md` e `skills/egm-brainstorm/SKILL.md`, atualizar a lista de despacho de subagentes para `Mode: BRAINSTORM`:

    *   Atualizar `Reviewers` para incluir `egm-inventive-catalyst`.

3.  **Síntese genérica de múltiplas lentes**: `egm-synthesizer` agrega achados de todas as lentes de forma simétrica na seção `## Analysis` de `concepts_brief.md`. Estender a regra de revisor que falhou em `agents/synthesizer.md`, de `Mode: REVIEW` para `Mode: BRAINSTORM`: uma lente que expira ou não retorna nada é tentada novamente uma vez e, depois, reportada como `not run` em `concepts_brief.md`, nunca como uma lente sem achados.

#### B. Integração do loop de revisão (`/egm-review`)

1.  **Pareamento no Passo 5 (Revisão estratégica inicial)**: em `skills/egm-review/SKILL.md`, atualizar `Subflow: Zoom Out Review` (Passo 5) para disparar **dois auditores paralelos de alto nível**:
    *   `egm-zoom-out`: audita YAGNI, superengenharia e alinhamento ao problema-raiz em relação a `zoom-out-standard.md`.
    *   `egm-inventive-catalyst`: audita compromissos fundamentais falsos e oportunidades inventivas em `full file`, sem um padrão de documento (apoiando-se no catálogo autocontido e embutido, de forma análoga a `egm-comprehension`).
2.  **Gate consultivo de checkpoint**: o Passo 5 é um gate de checkpoint manual e interativo. Os achados do Catalisador são reportados em `zoom_out_report.md`, em uma seção **Inventive Opportunities**. O autor pode optar por redirecionar sua arquitetura cedo, antes de prosseguir. Em `Subflow: Uninterrupted Full Flow`, essas oportunidades consultivas em `zoom_out_report.md` ficam fora da matriz de rastreabilidade obrigatória de reparo de defeitos.
3.  **Pipeline de revisão unidirecional**: como compromissos fundamentais são avaliados no Passo 5:
    *   O Passo 6 (`egm-comprehension`) audita o documento quanto à clareza.
    *   O Passo 7 (`egm-design`, `egm-structural`, `egm-style`) audita a mecânica da implementação sem oscilação cíclica.
    *   O Passo 8 (`egm-zoom-out`) atua como a tesoura final de poda antes do Passo 9 de testes de prontidão, avaliando resoluções inventivas adotadas no contexto dos trade-offs já resolvidos, para que resoluções legítimas de conflitos não sejam tratadas como complexidade prematura.

--------------------------------------------------------------------------------

## Riscos e limites

### 1. Contradições alucinadas em invariantes teóricos rígidos

*   **Risco**: um agente inventivo pode interpretar limites matemáticos, físicos ou teóricos fundamentais como compromissos solucionáveis, gerando propostas inviáveis.
*   **Mitigação**: o prompt da persona limita explicitamente a análise de contradições: invariantes teóricos são limites imutáveis do sistema, e não contradições técnicas a serem eliminadas.

### 2. Passivos operacionais secundários e inchaço YAGNI

*   **Risco**: aplicar padrões arquiteturais (por exemplo, barramentos de eventos, sidecars, camadas de cache) para resolver atritos menores introduz sobrecarga operacional e de manutenção.
*   **Mitigação**:
    1.  O Catalisador deve produzir explicitamente `Secondary Liabilities` para cada padrão.
    2.  Em `/egm-review`, os achados do Passo 5 são estritamente consultivos, e o Passo 8 (Zoom Out Intermediário) poda qualquer complexidade especulativa antes do planejamento da implementação.

### 3. Resiliência da execução do enxame

*   **Risco**: adicionar um 7º subagente ao enxame paralelo de shootdown aumenta a concorrência de requisições, com risco de falhas por timeout em ambientes sensíveis à latência.
*   **Mitigação**: o item 3 estende a regra de revisor que falhou em `agents/synthesizer.md`, de `Mode: REVIEW` para `Mode: BRAINSTORM`: uma lente que expira ou não retorna nada é tentada uma vez novamente e, então, reportada como `not run` em `concepts_brief.md`, nunca como uma lente sem achados.

--------------------------------------------------------------------------------

## Alternativas consideradas

### Alternativa A: ampliar as lentes existentes com lógica TRIZ

*   **Descrição**: injetar prompts TRIZ em `design_critic.md` ou `zoom_out.md`, em vez de criar uma nova persona.
*   **Prós**: evita adicionar outro arquivo de persona em `agents/`.
*   **Contras**: dilui a missão central das personas existentes. `design_critic` é especificamente projetado para ser cético e pessimista; forçá-lo também a ser um brainstormer inventivo cria diretrizes conflitantes e reduz a qualidade dos achados.
*   **Motivo da rejeição**: o EGM depende de críticos isolados e de responsabilidade única. Uma persona dedicada mantém separadas, de forma limpa, as mentalidades avaliativa e inventiva.

### Alternativa B: gates interativos de seleção múltipla por meio de ferramentas modais personalizadas

*   **Descrição**: adicionar um diálogo de UI interativo de seleção múltipla (por exemplo, `ask_question`) em `/egm-brainstorm`, permitindo que usuários ativem ou desativem individualmente personas Peixe-dourado antes de cada shootdown.
*   **Prós**: permite personalização granular por sessão.
*   **Contras**: viola a Restrição 2 de `skills/egm-brainstorm/SKILL.md` (sem ferramentas estruturadas de perguntas durante a ideação), depende de uma ferramenta de perguntas estruturadas que apenas alguns harnesses têm e adiciona atrito ao usuário.
*   **Motivo da rejeição**: o enxame paralelo automatizado trata as revisões de forma limpa, sem alternância manual.

### Alternativa C: prompting embutido no sintetizador (alternativa sem spawn adicional)

*   **Descrição**: instruir `egm-synthesizer` a realizar a análise TRIZ diretamente durante a síntese, em vez de iniciar um 7º subagente.
*   **Prós**: economiza gasto de tokens e elimina a latência de inicialização de um subagente.
*   **Contras**: viola o invariante central de isolamento Peixe-dourado sem contexto do EGM. O papel do Sintetizador é a agregação objetiva; forçá-lo a gerar padrões inventivos enviesa sua síntese e dilui achados críticos independentes.
*   **Motivo da rejeição**: o isolamento Peixe-dourado independente produz críticas de maior qualidade e sem contaminação.

### Alternativa D: conhecimento de padrões no prompt versus arquivo de referência externo

*   **Descrição**: criar um documento separado `resources/triz_patterns.md` para o agente ler em tempo de execução.
*   **Prós**: mantém o prompt da persona mais curto.
*   **Contras**: introduz latência de I/O de arquivos, cria drift de manutenção dupla entre documentação e prompt, e falha com `FileNotFound` em diversos harnesses nos repositórios clientes.
*   **Motivo da rejeição**: embutir os resumos dos 10 padrões centrais no prompt do sistema garante execução determinística e sem I/O em todos os harnesses, sem artefatos mortos.

### Alternativa E: auditoria estratégica do Passo 5 versus loop bloqueante de revisão do Passo 7

*   **Descrição**: adicionar `egm-inventive-catalyst` ao loop bloqueante de reparo do Passo 7 (`egm-review-loop`).
*   **Prós**: executa junto com os críticos de design em `FeatureRange`.
*   **Contras**: causa oscilação cíclica severa com o Passo 8 (`egm-zoom-out`), que poda imediatamente a complexidade adicionada no Passo 7. Além disso, mapear para `feature-spec-standard.md` cria um contrato fantasma.
*   **Motivo da rejeição**: colocar o Catalisador no Passo 5 fornece a primeira auditoria estratégica de trade-offs antes da revisão linha a linha, criando um pipeline unidirecional sem loops bloqueantes.

--------------------------------------------------------------------------------

## Plano detalhado de implementação

A implementação é dividida em quatro fases sequenciais, aplicando rigorosamente a Regra de Decisão Zero e estabelecendo pontos de verificação determinísticos em cada etapa.

### Fase 1: criação da persona de agente e registro no manifesto

#### 1. `agents/inventive_catalyst.md` (Criar)

*   **Tipo / escopo**: especificação de persona de agente
*   **Justificativa**: definir o prompt de sistema, os mandatos, o papel, o catálogo de padrões embutido e o formato de saída de `egm-inventive-catalyst`.
*   **Alterações propostas**: escrever o arquivo seguindo o esquema exato especificado na Seção 1 da Arquitetura proposta.

#### 2. Pacotes do host (Modificar)

*   **Tipo / escopo**: manifestos de plugin e adaptadores de host
*   **Justificativa**: todo host que distribui os revisores precisa da nova persona.
*   **Alterações propostas**: adicionar `"./.claude-plugin/agents/inventive_catalyst.md"` ao array `agents` em `.claude-plugin/plugin.json`. Adicionar a persona a `.claude-plugin/agents/`, `.cursor-plugin/agents/`, `com.github.copilot/agents/egm-inventive-catalyst.agent.md`, à lista de revisores em `adapters/opencode/install.py` e à lista de personas em `scripts/pack_plugin.py`. Atualizar as contagens de revisores e adaptadores em `docs/harnesses.md` de nove para dez.

*Checkpoint da Fase 1*: validar o frontmatter YAML de todos os arquivos de agente usando `pytest tests/unit/test_frontmatter.py`.

--------------------------------------------------------------------------------

### Fase 2: orquestração de fluxos de trabalho de skills

#### 3. `agents/synthesizer.md` (Modificar)

*   **Tipo / escopo**: orquestrador intermediário e agregador
*   **Justificativa**: instruir `egm-synthesizer` a disparar e agregar os achados de `inventive_catalyst` durante o brainstorming.
*   **Alterações propostas**:
    *   Em `IF Mode: BRAINSTORM` Passo 1: atualizar a lista de despacho de subagentes para disparar o enxame paralelo de 7 lentes, adicionando `inventive_catalyst` com o título de papel `Inventive Catalyst Brainstormer`.
    *   Em `IF Mode: BRAINSTORM` Passo 1: adicionar a regra `Failed Reviewers` de `Mode: REVIEW` Passo 1: tentar uma lente novamente, depois reportá-la como `not run` em `concepts_brief.md`, nunca como uma lente com zero achados.
    *   Em `IF Mode: BRAINSTORM` Passo 2: atualizar as instruções de agregação: *"Collect findings from all 7 Goldfish, deduplicate overlapping points, synthesize inventive contradictions and pattern resolutions alongside risk dimensions, and compile them into `concepts_brief.md`."*
    *   No Passo 5 de `egm-review`: `egm-inventive-catalyst` é disparado junto com `egm-zoom-out`; os achados sob `## Inventive Opportunities` são registrados diretamente em `zoom_out_report.md`, sem alterar o esquema estrito de defeitos Blocker/Major/Nit de `goldfish_review_report.md`.

#### 4. `skills/egm-brainstorm/SKILL.md` (Modificar)

*   **Tipo / escopo**: fluxo de trabalho central de skill
*   **Justificativa**: registrar `egm-inventive-catalyst` no enxame de shootdown do brainstorming.
*   **Alterações propostas**:
    *   Adicionar a 7ª lente à tabela: `| **7. Inventive Catalyst** |
        Contradiction elimination & inventive transforms | *What fundamental
        trade-off is this design accepting as inevitable? How can we resolve
        this conflict using proven software transforms to achieve the Ideal
        Final Result without compromise?* |`
    *   Atualizar a introdução do Passo 2.1 para incluir `egm-inventive-catalyst` no parâmetro de array `Reviewers`:
        `Reviewers: [egm-design, egm-codebase-details, egm-zoom-out,
        egm-comprehension, egm-implementation-readiness, egm-structural,
        egm-inventive-catalyst]`.
    *   No template embutido de `concepts_brief.md`, estender o placeholder de `## Analysis` para cobrir contradições inventivas, o padrão do catálogo sugerido para cada uma, seus trade-offs secundários e o Resultado Final Ideal.

#### 5. `skills/egm-review/SKILL.md` (Modificar)

*   **Tipo / escopo**: orquestrador de revisão
*   **Justificativa**: integrar `egm-inventive-catalyst` ao Passo 5 (Revisão estratégica inicial) sem colidir com a poda pós-críticos do Passo 8, mantendo-se estritamente abaixo do limite de carregamento de skill de 24.000 bytes imposto por `tests/unit/test_skill_load_limits.py`.
*   **Orçamento de tamanho da skill**: o corpo de `egm-review` tem 23.743 bytes na `main`, deixando 257 bytes de folga. Para acomodar o Passo 5 sem exceder o limite:
    1.  O esquema detalhado do relatório de Inventive Opportunities é definido estritamente dentro de `agents/inventive_catalyst.md`, em `# Output Format`, evitando um bloco de esquema multilinha duplicado em `SKILL.md`.
    2.  `Subflow: Zoom Out Review` continua compartilhado. Seu caso do Passo 5 e o item do Passo 5 em `Subflow: Uninterrupted Full Flow` passam a incluir `egm-inventive-catalyst`. Isso eleva o corpo para cerca de 23.885 bytes, então nada mais precisa ser cortado.
*   **Alterações propostas**:
    *   Em `Subflow: Zoom Out Review`, passo 1, após a cláusula do Passo 8, adicionar: "When running as Step 5, also spawn `egm-inventive-catalyst` in parallel and write both into `zoom_out_report.md`." Step 8 still runs only `egm-zoom-out`.
    *   No item do Passo 5 de `Subflow: Uninterrupted Full Flow`, que o preset `Consolidated report` executa, alterar `Reviewers: [egm-zoom-out]` para `Reviewers: [egm-zoom-out, egm-inventive-catalyst]`.

*Checkpoint da Fase 2*: validar o frontmatter da skill e o parsing dos subflows via `pytest
tests/unit/test_frontmatter.py`.

--------------------------------------------------------------------------------

### Fase 3: documentação global e sincronização da contagem de lentes

#### 6. `docs/designs/review.md` (Modificar)

*   **Tipo / escopo**: especificação arquitetural
*   **Justificativa**: reconciliar a especificação do pipeline de revisão com a integração do duplo auditor do Passo 5.
*   **Alterações propostas**:
    *   Atualizar o nó Mermaid `Step5` do fluxograma para `Step 5: Initial Strategic Review (Zoom Out + Inventive Catalyst)`.
    *   Atualizar a seção "Step 5 Stage Breakdown" para documentar a execução paralela de `zoom_out` e `inventive_catalyst`.
    *   Adicionar `agents/inventive_catalyst.md` à tabela Reviewer Persona Catalog.

#### 7. Documentação do sistema de design (Modificar)

*   **Tipo / escopo**: especificações arquiteturais
*   **Justificativa**: sincronizar inventários de componentes e contagens de lentes entre as especificações de design.
*   **Alterações propostas**:
    *   `docs/designs/architecture.md`: atualizar as referências ao enxame de shootdown de 6 lentes para 7 lentes, e adicionar `inventive_catalyst` à listagem da Personas Layer.
    *   `docs/designs/brainstorm.md`: atualizar os diagramas Mermaid e as descrições de lentes de 6 para 7 lentes, e mapear `inventive_catalyst.md` para a lente Inventive Catalyst na tabela de mapeamento de arquivos.
    *   `docs/designs/synthesizer.md`: atualizar a seção do enxame de 6 lentes para 7 lentes, e adicionar `inventive_catalyst` à lista de perspectivas de brainstorming.
    *   `docs/designs/README.md`: atualizar a entrada existente de `triz_integration.md` para remover a referência à seleção dinâmica de revisores, que foi rejeitada, e refletir a integração ao `/egm-brainstorm` e ao Passo 5 de `/egm-review`.

#### 8. Documentação voltada ao usuário (Modificar)

*   **Tipo / escopo**: documentação
*   **Justificativa**: garantir que a documentação de primeiros passos reflita o brainstorming multi-lente sem codificar contagens de lentes frágeis.
*   **Alterações propostas**:
    *   `docs/getting_started.md`: alterar a expressão "6-lens Goldfish" na visão geral do brainstorming para "multi-lens Goldfish".

*Checkpoint da Fase 3*: validar a integridade dos links em toda a documentação usando `pytest tests/unit/test_link_integrity.py`.

--------------------------------------------------------------------------------

### Fase 4: atualizações da suíte de testes e verificação comportamental

#### 9. Especificações de teste e cenários comportamentais (Modificar)

*   **Tipo / escopo**: suíte de testes e cenários de avaliação
*   **Justificativa**: garantir cobertura de testes automatizada para o enxame de 7 lentes e para a integração do Catalisador no Passo 5 em todos os harnesses.
*   **Alterações propostas**:
    *   `skills/egm-brainstorm/TEST.md`: atualizar as expectativas de teste e a enumeração de lentes para incluir Inventive Catalyst (7 lentes).
    *   `skills/egm-review/TEST.md`: atualizar a expectativa de teste do Passo 5 para verificar a Revisão estratégica inicial com execução paralela de Zoom Out e Catalyst.
    *   `skills/egm-brainstorm/test_scenarios.yaml`: adicionar cenários de teste comportamentais que afirmem que a seção `## Analysis` nomeia uma contradição inventiva, o padrão do catálogo sugerido para ela e seus trade-offs secundários, além de um cenário que valide a salvaguarda de saída antecipada "No false compromise detected" quando a entrada já está otimizada.
    *   `skills/egm-review/test_scenarios.yaml`: adicionar cenários que validem a detecção de falsos compromissos arquiteturais no Passo 5 e a salvaguarda de saída antecipada.
    *   `tests/unit/test_frontmatter.py`: adicionar validação que afirme a conformidade do frontmatter para todos os arquivos markdown em `agents/`.
    *   `adapters/opencode/install.py`: atualizar a string inicial de `agents["egm"]["prompt"]` de "complete all six brainstorm reviewers" para "all seven".
    *   `tests/unit/test_opencode_adapter.py`: atualizar a asserção de contagem de agentes de 8 para 9 (`assert len(config["agent"]) == 9`).
    *   `tests/unit/test_harnesses.py`: adicionar `"inventive_catalyst"` à tupla central `REVIEWERS`.
    *   `scripts/pack_plugin.py`: adicionar `agents/inventive_catalyst.md` à lista `REQUIRED_SHARED`, para garantir que o empacotamento de distribuição do Claude passe em `tests/unit/test_packaging.py`.

*Checkpoint da Fase 4*: executar a suíte unitária. `test_skill_load_limits.py` e `test_scenario_coverage.py` cobrem as alterações nas skills:

```bash
pytest tests/unit
```

--------------------------------------------------------------------------------

### Plano de verificação

*   **Formatação e linting de Markdown**: executar `mdformat` em todos os arquivos de documentação criados e modificados:

    ```bash
    mdformat agents/ skills/ docs/ README.md
    ```

*   **Execução da suíte de testes estática**: executar a suíte de testes a partir da raiz do repositório:

    ```bash
    pytest tests/unit
    ```
