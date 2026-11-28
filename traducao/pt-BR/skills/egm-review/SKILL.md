---
name: egm-review
license: Apache-2.0
disable-model-invocation: true
description: >-
  Orchestrates the EGM Goldfish Review Protocol. Used as part of the EGM
  process to perform design document reviews. Executes five review phases:
  Initial Zoom Out Review, Comprehension Review, Design Critique, Intermediate
  Zoom Out Review, and Implementation Readiness.
---

# Revisão, Validação e Correção Automatizada

Ao executar no Codex ou no ChatGPT Work, leia primeiro [Integração com o Codex](../../docs/codex.md).
No Claude Code ou no Cowork, leia primeiro `${CLAUDE_PLUGIN_ROOT}/docs/claude.md`.

Revisa e valida um documento de design por meio de personas revisoras especializadas.

## Restrições de Execução e Delegação (CRÍTICAS)

1.  **Regras Compartilhadas e Caminhos da Raiz do Plugin**: Leia as seções *Caminhos de recursos da raiz do plugin*,
    *Delegação a Subagentes (Isolamento do Peixe-dourado)* e *Restrições Compartilhadas de Design e Revisão* das
    [instruções de execução](../../resources/execution_instructions.md) (Claude Code:
    `${CLAUDE_PLUGIN_ROOT}/resources/execution_instructions.md`; `<SKILL>` sem caminho:
    `~/.gemini/config/plugins/egm/resources/execution_instructions.md`). Não aplique a seção exclusiva de redação aqui.
    Nunca declare um arquivo empacotado ausente depois de uma busca de caminho relativo à skill que tenha falhado, e passe
    aos revisores criados os caminhos absolutos resolvidos do arquivo de persona deles (`agents/<file>.md`) e do padrão de
    documento (`resources/document_standards/<name>.md`). Se as ferramentas de arquivo não conseguirem ler
    `execution_instructions.md`, aplique as regras embutidas abaixo. Use o despacho direto em vez de `egm-synthesizer` se o
    aninhamento não for suportado (veja [harnesses.md](../../docs/harnesses.md)); se não houver nenhuma ferramenta de
    subagente, pare e informe o usuário de que uma revisão no mesmo contexto não é uma revisão Peixe-dourado.
2.  **Artefato Primeiro e Estilo**: Nunca despeje rascunhos ou relatórios no chat; escreva cada relatório no diretório de
    trabalho ou de artefatos, compartilhe o caminho e use linguagem direta e simples, com escrutínio adversarial (nunca
    `"brilliant"`, `"great"`, `"smart"`, `"correct"`, `"perfect"`, `"excellent"`, `"spot-on"` ou desculpas).
3.  **Invariantes de Interação**: Cada portão modal DEVE conter estritamente uma pergunta (`len(questions) == 1`), definir
    `is_multi_select: false` (sem listas de verificação de seleção múltipla, protegendo a ordem de etapas
    `5 -> 6 -> 7 -> 8 -> 9`), colocar a ação padrão principal como Opção 0, sem o prefixo `(Recommended)` em nenhuma opção,
    emitir texto visível não vazio no chat antes de tudo e ser a única chamada de ferramenta em sua etapa de resposta do
    modelo (conclua as escritas ou leituras de relatório em uma etapa anterior do turno, primeiro). Faça perguntas abertas
    sobre caminhos ou listas em chat simples.

## Entradas

*   **`TargetFile`**: Caminho absoluto ou relativo do documento de design.
*   **`GoldfishContext`** (Opcional): Lista de leitura que estabelece a base do sistema (lista vazia ou "nenhum contexto
    adicional" conta como fornecido; se omitido, contém os arquivos vinculados da Etapa 1.3).
*   **`Step`** (Opcional): `interactive`, `uninterrupted`, `feature_spec`, `implementation`, ou uma etapa individual `5`,
    `6`, `7`, `8`, `9`. Pergunta ao usuário se omitido.

## Fluxo de Trabalho

### Etapa 1: Entrada e Configuração

1. **`TargetFile`**: Se estiver ausente, explique em chat simples que o caminho do documento de design é necessário para
   analisar sua estrutura e divisão semântica, peça o caminho e encerre o turno.
2. **`GoldfishContext`**: Assim que o `TargetFile` for conhecido, se `GoldfishContext` estiver ausente, explique em chat
   simples que os arquivos de contexto de base são opcionais (arquivos vinculados internos ao workspace são adicionados
   automaticamente; outros links e URLs exigem aprovação), pergunte se o usuário deseja fornecer arquivos de contexto
   adicionais (NÃO use uma ferramenta de pergunta estruturada para caminhos de arquivos abertos) e encerre o turno.
3. **Arquivos Vinculados (executados depois)**: Não execute durante a entrada. Execute uma vez após a Etapa 2 e logo antes da
   primeira etapa que recebe `GoldfishContext` (qualquer etapa exceto a 6), inclusive em `uninterrupted`:
   * Leia `TargetFile`, ignore as âncoras `#...`, remova os sufixos `#fragment` e resolva os links relativos em relação à
     pasta de `TargetFile`.
   * Adicione a `GoldfishContext` os arquivos existentes cujo caminho real (seguindo links simbólicos) permaneça dentro do
     diretório de trabalho; ignore arquivos locais ausentes.
   * Se algum link resolver para fora do diretório de trabalho ou for uma URL, liste esses links no chat, pergunte quais
     incluir e encerre o turno (se não houver supervisão humana, ou em execução sem interface (headless), deixe todos de
     fora e continue). Adicione apenas os links aprovados e informe ao usuário quais foram deixados de fora.
   * Como alguns revisores não conseguem abrir URLs, salve a página bruta de cada URL em `GoldfishContext` como um novo
     arquivo no diretório de trabalho (ou de artefatos do harness) e passe o caminho absoluto dele. Se o salvamento falhar,
     peça ao usuário uma cópia local e encerre o turno (se não houver supervisão humana, ou em execução sem interface
     (headless), deixe-o de fora, informe o usuário e continue).
   * Passe `GoldfishContext` a cada etapa, exceto a Etapa 6 (que lê apenas o documento); informe qualquer sintetizador para
     entregar esses arquivos a cada revisor.

### Etapa 2: Seleção de Predefinição de Pipeline Curada

Se `Step` tiver sido fornecido explicitamente, mapeie diretamente para essa predefinição ou etapa individual (`5`..`9`) e
dispense este passo. Caso contrário, apresente um portão de seleção única:

* **Pergunta**: `"Select the review execution mode for this document:"`
* **Opções e despacho do pipeline**:
  0. `"Interactive review with all review rubrics (step-by-step, check in after each review)"` -> Execute a Etapa 3 e, em seguida, as Etapas 5 -> 6 -> 7 -> 8 -> 9 em sequência, com portões de checkpoint.
  1. `"Consolidated report with all review rubrics (runs full flow without stopping)"` -> Execute a Etapa 3 e, em seguida, o Fluxo Completo Ininterrupto (Etapas 5 -> 6 -> 7 -> 8 -> 9 sem checkpoints, gerando `consolidated_review_report.md`).
  2. `"Feature spec only (evaluate design without considering implementation)"` -> **Ignore a Etapa 3** (`FeatureRange = 1..End`, `DetailedRange = N/A`), execute as Etapas 5 -> 6 -> 7 -> 8 com checkpoints e encerre de forma limpa após a Etapa 8, antes da Etapa 9.
  3. `"Implementation plan only (evaluate design for implementation readiness)"` -> Execute a Etapa 3 para confirmar `DetailedRange` e, depois, vá diretamente para a Etapa 9.

### Etapa 3: Descoberta de Divisão Semântica

Ignore por completo se a Predefinição 2 (`Feature spec only`) tiver sido selecionada (`FeatureRange = 1..End`,
`DetailedRange = N/A`). Caso contrário, leia `TargetFile` e procure por `## Detailed Implementation Plan` (ou pelos sinônimos
`## Implementation Plan`, `## Work Breakdown`, `## Implementation Steps`):

* **Layout padrão na linha `L`**: Atribua `FeatureRange = 1..(L-1)` e `DetailedRange = L..End`, publique no chat
  `"Discovered semantic boundary at line L. FeatureRange: 1..(L-1), DetailedRange: L..End."` e prossiga diretamente, sem
  portão de confirmação.
* **Cabeçalhos ambíguos / múltiplos candidatos**: Apresente um portão de seleção única que proponha a linha de divisão mais
  provável como Opção 0 e intervalos de linhas personalizados (texto livre) como Opção 1.
* **Nenhum plano de implementação encontrado**: Notifique o usuário no chat, atribua `FeatureRange = 1..End` e
  `DetailedRange = N/A`, e ofereça executar as Etapas 5-8 (`Feature spec only`).

## Subfluxos

### Especificações das Etapas (5-9)

Escreva o relatório de cada etapa com sua ferramenta de escrita de arquivos e notifique o usuário no chat com o caminho
do arquivo (sem despejo no chat):

| Etapa | Alvo e Contexto | Delegação e Padrões | Arquivo de Relatório e Regras de Entrega |
| :--- | :--- | :--- | :--- |
| **5: Revisão Inicial de Zoom Out** | `full file` + `GoldfishContext` | Crie `egm-synthesizer` (ou direto) executando `egm-zoom-out` (`agents/zoom_out.md`, padrão `zoom-out-standard`) e `egm-inventive-catalyst` (`agents/inventive_catalyst.md`, `Mode: REVIEW`) em paralelo | Escreva ambos em `zoom_out_report.md`; mantenha `"No false compromise detected"` quando nada for encontrado. |
| **6: Teste de Compreensão** | `FeatureRange` e `DetailedRange` (sem `GoldfishContext`) | Crie `egm-comprehension` (`agents/comprehension.md`) **diretamente** (nunca `egm-synthesizer`, que descarta a paráfrase) sem **nenhum padrão de documento** (testa a autossuficiência; nunca `re-implementation-standard.md`, que pede detalhe de código proibido em `FeatureRange`) | Escreva a saída completa em `comprehension_report.md`: primeiro os dois cabeçalhos de paráfrase literais e, depois, as constatações (mantenha a paráfrase mesmo quando não houver constatações). |
| **7: Revisão Crítica** | `FeatureRange` + `GoldfishContext` | **Interativo**: invoque [egm-review-loop](../egm-review-loop/SKILL.md) na mesma thread (`uninterrupted`: `egm-synthesizer` de passagem única ou subagentes diretos) para `[egm-design (agents/design_critic.md), egm-structural (agents/structural.md), egm-style (agents/style.md)]`, padrões `{"egm-design": "feature-spec-standard", "egm-structural": "feature-spec-standard"}` | Escreva `critic_report.md`; a menos que seja `uninterrupted`, mostre o portão da Etapa 7 (a Opção 1 executa [egm-resolve](../egm-resolve/SKILL.md)). |
| **8: Zoom Out Intermediário** | `full file` + `GoldfishContext` | Crie `egm-synthesizer` (ou `egm-zoom-out` direto em `agents/zoom_out.md`) com `zoom-out-standard`; inclua o caminho de `zoom_out_report.md` no contexto, auditando as adições de Compreensão e Crítica | Escreva `intermediate_zoom_out_report.md`. |
| **9: Teste de Prontidão para Implementação** | `DetailedRange` + `GoldfishContext` | **Interativo**: invoque [egm-review-loop](../egm-review-loop/SKILL.md) na mesma thread (`uninterrupted`: `egm-synthesizer` de passagem única ou subagentes diretos) para `[egm-implementation-readiness (agents/implementation_readiness.md), egm-codebase-details (agents/codebase_details.md), egm-style (agents/style.md)]`, padrões `{"egm-implementation-readiness": "implementation-readiness-standard", "egm-codebase-details": "implementation-readiness-standard"}` | Escreva `implementation_readiness_report.md`; a menos que seja `uninterrupted`, mostre o portão da Etapa 9 (a Opção 1 executa [egm-resolve](../egm-resolve/SKILL.md)). |

No despacho direto, mapeie os nomes curtos de padrões para `resources/document_standards/<name>.md` (passando caminhos absolutos quando `<plugin-root>` tiver sido resolvido); tente novamente um revisor com falha uma vez; caso contrário, registre `Failed Reviewers` (`<name>: not run`).

### Subfluxo: Fluxo Completo Ininterrupto

1. Execute as Etapas 5 -> 6 -> 7 -> 8 -> 9 em sequência, sem pausas de checkpoint interativas, escrevendo o arquivo de relatório de cada etapa.
2. Colete as constatações dos cinco relatórios de etapa, consolide-as em tarefas priorizadas (🔴 Blocker, 🟡 Major, 🟢 Nit) e construa uma Matriz de Rastreabilidade que mapeie as constatações brutas para os itens de ação consolidados.
3. Escreva `consolidated_review_report.md` com sua ferramenta de escrita de arquivos e notifique o usuário com o caminho dele.

### Portões de Checkpoint Interativos e Protocolo de Pausa/Retomada

Conclua cada etapa (exceto `uninterrupted`) notificando o usuário do caminho do relatório e apresentando o portão de seleção única:

* **Pergunta e Opção 0 por etapa**:
  * **Etapa 5**: Pergunta `"Stage 5 (Initial Zoom Out Review) completed. Findings written to zoom_out_report.md. How would you like to proceed?"`; Opção 0 `"Proceed to next stage: Stage 6 (Comprehension Test)"`.
  * **Etapa 6**: Pergunta `"Stage 6 (Comprehension Test) completed. Findings written to comprehension_report.md. How would you like to proceed?"`; Opção 0 `"Proceed to next stage: Stage 7 (Critic Review)"`.
  * **Etapa 7**: Pergunta `"Stage 7 (Critic Review) completed. Findings written to critic_report.md. How would you like to proceed?"`; Opção 0 `"Proceed to next stage: Stage 8 (Intermediate Zoom Out Review)"`.
  * **Etapa 8 (`Feature spec only`)**: Pergunta `"Stage 8 (Intermediate Zoom Out) completed. High-level architecture verified. How would you like to proceed?"`; Opção 0 `"Conclude review and begin detailed implementation planning"`.
  * **Etapa 8 (`Interactive`)**: Pergunta `"Stage 8 (Intermediate Zoom Out) completed. Findings written to intermediate_zoom_out_report.md. How would you like to proceed?"`; Opção 0 `"Proceed to next stage: Stage 9 (Implementation Readiness Test)"`.
  * **Etapa 9**: Pergunta `"Stage 9 (Implementation Readiness Test) completed. Report written to implementation_readiness_report.md. How would you like to proceed?"`; Opção 0 `"Conclude review and finalize document"`.
* **Demais opções do portão**:
  * **Etapas 5, 6, 8**: Opção 1 `"I will update doc first (pause session; notify me in chat when edits are complete to re-run)"`; Opção 2 `"Pause Review (save progress and exit)"`.
  * **Etapas 7, 9**: Opção 1 `"Resolve findings with agent (evaluate findings, propose fixes, and apply approved edits)"`; Opção 2 `"I will update doc manually (pause session; notify me in chat when edits are complete to re-run)"`; Opção 3 `"Pause Review (save progress and exit)"`.
* **Semântica de resolução (Opção 1 nas Etapas 7 e 9)**: Execute [egm-resolve](../egm-resolve/SKILL.md) na mesma thread sobre `FeatureRange` (`critic_report.md` ou `goldfish_review_report.md`) ou `DetailedRange` (`implementation_readiness_report.md` ou `goldfish_review_report.md`) para classificar as constatações (`PROPOSE FIX`, `CONTEST`, `ESCALATE`, `DECLINE`), escrever `goldfish_review_report.md`, aplicar as edições aprovadas em `TargetFile`, reler `TargetFile` para os limites de linha deslocados e, então, avançar para a Etapa 8 (a partir da Etapa 7) ou encerrar a sessão de revisão (a partir da Etapa 9), ou reexecutar a etapa atual (**máximo de 1 reauditoria**).
* **Pausa e retomada (atualizações manuais do documento)**: Confirme no chat que a revisão está pausada para edições manuais e ceda o turno imediatamente. Quando as edições estiverem prontas, releia `TargetFile` em busca de deslocamentos de linha, aplique a Etapa 1.3 aos novos links adicionados se ela tiver sido executada e reexecute a etapa atual (**máximo de 1 reauditoria por etapa**; em um segundo pedido de atualização manual, informe que o limite foi atingido, registre as constatações residuais como trade-offs aceitos, vincule automaticamente a Opção 0 e avance).
* **Parada graciosa (`Pause Review`)**: Interrompa imediatamente, sem ferramentas, mantendo todos os arquivos de relatório.
