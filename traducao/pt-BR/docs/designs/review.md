# Protocolo de revisão Peixe-dourado e motor de resolução do EGM

*   **Autores:** Brandon Tearse ([@tearseb](https://github.com/tearseb)), Brian Suchy ([@briansuchy](https://github.com/briansuchy)), Sean Stappas ([@seanstappas](https://github.com/seanstappas))
*   **Status:** Vigente
*   **Data:** 2026-06-10

--------------------------------------------------------------------------------

## Visão geral

O **Protocolo de Revisão Peixe-dourado** é o motor de verificação do Elephant & Goldfish Model (EGM). Ele submete
rascunhos de especificações de design a testes de estresse, usando subagentes de IA isolados e sem contexto prévio
("Peixe-dourado"), que avaliam o documento contra rubricas qualitativas rigorosas.

Este documento especifica:

1.  O pipeline de revisão em múltiplas etapas (`/egm-review`).
2.  O driver de orquestração da revisão (`egm-review-loop`).
3.  O catálogo completo das personas revisoras especializadas.
4.  O mapeamento para os padrões de documentos e as rubricas de avaliação (`resources/document_standards/`).
5.  O motor interativo de resolução (`egm-resolve`).

## O problema

A autorrevisão feita pelo LLM autor sofre de forte viés de confirmação. Quando a mesma janela de contexto redige e
revisa um plano:

1.  **Pontos cegos persistem**: o modelo presume que o contexto que mantém na memória é óbvio no texto, deixando passar
    premissas não declaradas e termos não definidos.
2.  **Mascaramento de alucinações**: premissas inválidas sobre APIs feitas durante a discussão ficam sem teste contra o
    código-fonte real.
3.  **Aprovação prematura da implementação**: planos de implementação sem caminhos de arquivos concretos ou estratégias
    de teste são aprovados sem o devido escrutínio.

O modelo Peixe-dourado mitiga isso ao criar subagentes novos e sem estado, que leem apenas o documento-alvo e os
arquivos de código-fonte explicitamente referenciados.

## Arquitetura do pipeline de revisão (`/egm-review`)

O pipeline completo de revisão executa cinco fases sequenciais de avaliação:

```mermaid
flowchart TD
    Start([Target Design Doc]) --> Step5["Step 5: Initial Strategic Review (Zoom Out + Inventive Catalyst)"]
    Step5 --> Gate5{Pass / Abort?}
    Gate5 -- Abort --> FixArch[Refactor Architecture]
    Gate5 -- Pass --> Step6[Step 6: Comprehension Test]
    Step6 --> Gate6{Gaps Found?}
    Gate6 -- Yes --> UpdateContext[Clarify Definitions / Context]
    Gate6 -- No --> Step7[Step 7: Critic Review]
    Step7 --> Loop7[egm-review-loop: design_critic + structural + style]
    Loop7 --> Resolve7[egm-resolve]
    Resolve7 --> Step8[Step 8: Intermediate Zoom Out Review]
    Step8 --> Gate8{YAGNI / Bloat Found?}
    Gate8 -- Yes --> PruneBloat[Prune Defensive Over-Engineering]
    Gate8 -- No / Resolved --> Step9[Step 9: Implementation Readiness Test]
    Step9 --> Loop9[egm-review-loop: implementation_readiness + codebase_details + style]
    Loop9 --> Resolve9[egm-resolve]
    Resolve9 --> Done([Ready for Human Peer Review])
```

### Detalhamento das etapas

1.  **Passo 5: revisão estratégica inicial (verificação de altitude e de contradições)**:
    *   *Alvo*: documento completo.
    *   *Personas*: [`zoom_out`](../../agents/zoom_out.md) (Arquiteto cético), [`inventive_catalyst`](../../agents/inventive_catalyst.md) (Catalisador inventivo).
    *   *Padrões*: `zoom-out-standard.md` (para `zoom_out`), catálogo de padrões embutido (para `inventive_catalyst`).
    *   *Foco*: valida o enquadramento do problema, rejeita funcionalidades especulativas (YAGNI), identifica contradições
        técnicas, sugere resoluções baseadas em padrões e verifica a reutilização da infraestrutura existente antes de
        investir em passadas de revisão detalhadas.
2.  **Passo 6: teste de compreensão (verificação de autossuficiência)**:
    *   *Alvo*: `FeatureRange` versus `DetailedRange`.
    *   *Persona*: [`comprehension`](../../agents/comprehension.md) (Leitor ingênuo).
    *   *Padrão*: autossuficiência de base.
    *   *Foco*: lê o documento sem nenhum contexto prévio. Identifica pré-requisitos ausentes, siglas não explicadas e
        lacunas conceituais.
3.  **Passo 7: revisão crítica (teste de estresse antagonista)**:
    *   *Alvo*: `FeatureRange` (arquitetura de alto nível).
    *   *Personas*: [`design_critic`](../../agents/design_critic.md), [`structural`](../../agents/structural.md), [`style`](../../agents/style.md).
    *   *Padrão*: `feature-spec-standard.md` (para `design_critic` e `structural`).
    *   *Foco*: investiga pontos únicos de falha (SPOFs), limites de escala, modos de falha e casos de borda.
4.  **Passo 8: revisão intermediária de Zoom Out (poda pós-crítica)**:
    *   *Alvo*: documento completo.
    *   *Persona*: [`zoom_out`](../../agents/zoom_out.md) (Arquiteto cético).
    *   *Padrão*: `zoom-out-standard.md`.
    *   *Foco*: auditoria incremental centrada nas adições, modificações e mitigações defensivas introduzidas durante as
        revisões de Compreensão e de Crítica. Elimina complexidade especulativa e elementos de YAGNI antes do
        planejamento das tarefas, evitando, ao mesmo tempo, sinalizar de novo decisões aceitas no Passo 5.
5.  **Passo 9: teste de prontidão para implementação (verificação de acionabilidade)**:
    *   *Alvo*: `DetailedRange` (`## Detailed Implementation Plan`).
    *   *Personas*: [`implementation_readiness`](../../agents/implementation_readiness.md), [`codebase_details`](../../agents/codebase_details.md), [`style`](../../agents/style.md).
    *   *Padrão*: `implementation-readiness-standard.md` (para `implementation_readiness` e `codebase_details`).
    *   *Foco*: verifica se cada arquivo tocado está listado como um limite de escrita explícito, relativo ao repositório,
        com justificativa; se as assinaturas de API correspondem à realidade atual da base de código; e se existem
        planos de teste passo a passo.

--------------------------------------------------------------------------------

## Catálogo de personas revisoras

Todos os prompts das personas revisoras ficam em [`agents/`](../../agents/):

| Arquivo da persona | Título do papel | Responsabilidades principais |
| :----------- | :--------- | :-------------------- |
| [`agents/zoom_out.md`](../../agents/zoom_out.md) | Arquiteto cético | Audita sobre-engenharia, YAGNI e complexidade desnecessária. Pesquisa a base de código por utilitários existentes para evitar reinvenção. |
| [`agents/comprehension.md`](../../agents/comprehension.md) | Leitor ingênuo | Presume nenhum conhecimento prévio. Identifica jargões não definidos, contexto de sistema presumido e diagramas arquiteturais ausentes. |
| [`agents/design_critic.md`](../../agents/design_critic.md) | Crítico analítico de design | Avalia a confiabilidade do sistema, os limites de escala, os riscos operacionais, a recuperação de falhas e a justificativa dos trade-offs. |
| [`agents/implementation_readiness.md`](../../agents/implementation_readiness.md) | Auditor de tech lead | Garante que os planos de implementação contenham instruções inequívocas e determinísticas, listas completas de arquivos e etapas de verificação. |
| [`agents/codebase_details.md`](../../agents/codebase_details.md) | Auditor da base de código | Faz referência cruzada entre caminhos, classes e assinaturas de funções citados e o código-fonte atual, para evitar drift e APIs alucinadas. |
| [`agents/structural.md`](../../agents/structural.md) | Validador de layout | Impõe a hierarquia padrão de cabeçalhos, a formatação de tabelas e a conformidade com o template do documento. |
| [`agents/style.md`](../../agents/style.md) | Editor técnico de texto | Remove enchimento conversacional, impõe um tom factual e objetivo, calibra ressalvas defensivas (`DROP` / `CALIBRATE` / `RELOCATE` / `KEEP`) e garante a aderência aos padrões de escrita técnica concisa. |
| [`agents/inventive_catalyst.md`](../../agents/inventive_catalyst.md) | Catalisador inventivo | Aplica princípios do TRIZ para identificar contradições técnicas, falsos compromissos e resoluções baseadas em padrões. |
| [`agents/synthesizer.md`](../../agents/synthesizer.md) | Sintetizador de revisão | Cria revisores em paralelo, deduplica achados, formata links de arquivos e grava artefatos de relatório consolidados. |

--------------------------------------------------------------------------------

## Padrões de documentos e rubricas (`resources/document_standards/`)

Os revisores avaliam os rascunhos contra os padrões versionados listados nos
[recursos compartilhados de runtime](../../resources/README.md). Leia o padrão real para conhecer seus requisitos. O
detalhamento das etapas acima associa cada revisão aos seus padrões; ele não substitui essas rubricas.

--------------------------------------------------------------------------------

## O motor interativo de resolução (`egm-resolve`)

Quando os revisores Peixe-dourado concluem a auditoria, o **Motor de Resolução do Elefante** ingere a lista plana de
achados e gerencia a triagem interativa.

### 1. Avaliação e categorização

Para cada achado, o Elefante determina:

*   **`PROPOSE FIX`**: a crítica é válida. Gera strings de substituição exatas ou edições estruturais.
*   **`CONTEST`**: a crítica é inválida ou se baseia em um mal-entendido. Cita evidências concretas da base de código
    que defendem o texto atual.
*   **`ESCALATE`**: a crítica é inválida, mas apenas um conhecimento externo aos arquivos revisados a refuta. O usuário
    decide. O Elefante não acrescenta um contexto que só um revisor sem contexto prévio precisa.
*   **`DECLINE`**: o achado é um Nit. Ele é registrado e não corrigido.

Uma contestação deve citar evidências que o revisor poderia ler. Lacunas de compreensão não podem ser contestadas, e as
severidades não podem ser alteradas sem uma contestação.

### 2. Modos de triagem do usuário

O engenheiro revisa `goldfish_review_report.md` por meio de quatro modos de interação:

*   **Aceitação automática**: aplica em lote todas as sugestões `PROPOSE FIX` e pula os itens `CONTEST`.
*   **Detalhamento interativo**: percurso sequencial, item por item, no chat, com explicações detalhadas e possibilidade
    de sobrepor a decisão.
*   **Comentários no artefato**: comentários inline no artefato, analisados e aplicados pelo Elefante. (Recomendado)
*   **Pedidos coringa**: pausa a revisão para responder perguntas ad hoc ou executar comandos exploratórios antes de
    retomar a triagem.

### 3. Iteração e controle por pontos de checagem

Depois que as correções são aplicadas, o loop apresenta um ponto de checagem obrigatório, perguntando ao usuário se deve
executar mais uma passada de revisão ou concluir o fluxo de trabalho. Achados contestados ou registrados sem correção
permanecem resolvidos ao longo das rodadas. Um achado corrigido é reaberto se uma revisão posterior o levantar
novamente. Uma rodada é limpa quando seus resultados não contêm nenhum Blocker ou Major pendente. O processo se encerra
após duas rodadas limpas consecutivas, ou quando o engenheiro interrompe o loop. Ao chegar a 5 rodadas, ou quando um novo
achado seria resolvido revertendo uma correção anterior, o loop pede ao engenheiro que aceite, continue ou volte à
redação.

## Arquivos de implementação

| Caminho do arquivo | Tipo | Finalidade e motivo de existência |
| :-------- | :--- | :----------------------------- |
| `skills/egm-review/SKILL.md` | Definição da skill | Ponto de entrada que orquestra o pipeline de revisão em múltiplas etapas (Zoom Out $\rightarrow$ Compreensão $\rightarrow$ Crítica $\rightarrow$ Zoom Out intermediário $\rightarrow$ Prontidão). |
| `skills/egm-review/TEST.md` | Testes unitários | Cenários de teste de verificação que testam o fluxo em múltiplas etapas do `/egm-review` e o controle por pontos de checagem. |
| `skills/egm-review/test_scenarios.yaml` | Benchmark de avaliação | Suíte de benchmark que avalia a precisão e a abrangência (recall) das revisões do modelo. |
| `skills/egm-review-loop/SKILL.md` | Definição da skill | Driver central de revisão que gerencia a criação assíncrona de subagentes e a coleta dos achados. |
| `skills/egm-review-loop/TEST.md` | Testes unitários | Cenários de teste de verificação que testam o despacho do loop de revisão Peixe-dourado. |
| `skills/egm-review-loop/test_scenarios.yaml` | Benchmark de avaliação | Suíte de benchmark que avalia o despacho do loop de revisão Peixe-dourado. |
| `skills/egm-resolve/SKILL.md` | Definição da skill | Motor de resolução do Elefante, que gerencia a triagem entre `CONTEST` e `PROPOSE FIX` e as correções automatizadas. |
| `skills/egm-resolve/TEST.md` | Testes unitários | Cenários de teste de verificação que validam a categorização dos achados e o loop de resolução. |
| `skills/egm-resolve/test_scenarios.yaml` | Benchmark de avaliação | Suíte de benchmark que avalia a precisão da resolução e das propostas de correção do modelo. |
| `agents/*.md` | Prompts de persona | Instruções de prompt de sistema para os 8 revisores Peixe-dourado e para o Synthesizer. |
| `resources/document_standards/*.md` | Padrões de documentos | Rubricas de avaliação e padrões para especificações de funcionalidades, prontidão para implementação e simplicidade. |

## Referências

*   Dave Rensin, [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) (Medium, 2026).
*   DARPA, [O Catecismo de Heilmeier](https://www.darpa.mil/about/heilmeier-catechism).
