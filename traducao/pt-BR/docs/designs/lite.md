# EGM-Lite: Protocolo de Engenharia Ad-Hoc Rápida

*   **Autor:** Jonathan Njeunje ([@njeunje](https://github.com/njeunje))
*   **Status:** Atual
*   **Data:** 2026-11-10

--------------------------------------------------------------------------------

## Visão geral

O **EGM-Lite** (`/egm-lite`) adapta o Elephant-Goldfish Model (EGM) para pequenas iterações rápidas, revisões de especificação, refatorações de código e correções de bugs, sem exigir um ciclo de vida completo de múltiplos documentos. Ele impõe uma máquina de estados desacoplada de 5 fases, com **troca explícita de personas Elefante e Peixe-dourado**: **Fase 1: Pausa de crítica** (Elefante (Crítico)), **Fase 2: Checklist leve de execução** (Elefante (Planejador)), seguida de uma **Revisão de especificação** (Peixe-dourado (Revisor de especificação via subagente)) que o usuário pode pular, **Fase 3: Execução contida no escopo** (Elefante (Construtor)), **Fase 4: Revisão adversarial do diff** (Peixe-dourado (Revisor via subagente)) e **Fase 5: Ponto de resolução pós-revisão** (Elefante (Resolvedor)).

## O problema

Executar o ciclo de vida completo do EGM (`/egm-brainstorm` -> `/egm-draft` -> `/egm-review`) para pequenas mudanças introduz sobrecarga de processo desnecessária. Por outro lado, a execução sem restrições do agente tende a:

1.  Edições de código sem fundamento, sem verificar os contratos a montante.
2.  Abstrações especulativas e refatorações fora do escopo (YAGNI).
3.  Autovalidação que mascara casos de borda e regressões.

O EGM-Lite oferece um meio-termo guiado, com critérios de verificação isolados e entrega rápida.

## Não objetivos

- Substituir o ciclo completo de design do EGM para mudanças arquiteturais.
- Realizar uma revisão no mesmo contexto quando um revisor isolado não estiver disponível.
- Expandir a implementação além do checklist aprovado ou tornar a revisão obrigatória.

## Arquitetura do sistema e máquina de estados desacoplada

As transições entre fases ocorrem estritamente mediante comandos explícitos do usuário e conclusão assíncrona de subagentes:

*   **Referências de código e navegação na IDE**: todas as fases vinculam arquivos locais, símbolos e intervalos de linhas referenciados usando links clicáveis, e citam contratos externos por meio de consultas de símbolo ou de definição.
*   **Blockquotes `> **BLUF:**` em linguagem simples**: fases que exigem um `> **BLUF:**` abrem com um blockquote conciso de um único parágrafo (seguido de `---`), que informa a conclusão em linguagem simples e a ação recomendada, sem IDs brutos, literais de código ou links de linha.
*   **Gatilhos de fase desacoplados**: as transições ocorrem estritamente por comandos do usuário. A Fase 1 leva somente ao checklist. A partir do checklist, o desenvolvedor pode seguir por um atalho para a Fase 3 (`exec`), sem revisão de especificação, e revisar o resultado depois. A revisão de especificação da Fase 2B e a revisão do diff da Fase 4 (`review` / `goldfish`) são revisões Peixe-dourado que o usuário pode pular; nenhuma das duas é obrigatória.
*   **Controle adaptativo**: a Fase 2A verifica o checklist contra critérios fixos de complexidade e recomenda a revisão de especificação para mudanças não triviais, ou execução direta para as rotineiras. O desenvolvedor escolhe; a recomendação nunca acrescenta uma etapa obrigatória.
*   **Roteamento de comandos e aviso de estado**: `review` e `goldfish` são aliases vinculados à fase concluída mais recentemente. Após a triagem da Fase 2A ou da especificação na Fase 5, eles iniciam a revisão de especificação da Fase 2B. Após a triagem do diff da Fase 3 ou da Fase 5, ou sem tarefa em andamento sobre um diff existente, eles iniciam a revisão de diff da Fase 4. Um comando fora de ordem (uma revisão sem nada a revisar, ou uma revisão de especificação antes de existir um checklist) retorna um aviso de estado `> **BLUF:**` que indica o próximo comando válido.
*   **Guarda de integridade de subagentes**: as Fases 2B e 4 exigem uma ferramenta de subagente isolada e com contexto novo (`invoke_subagent`). Em ambientes de agente único, sem capacidade de subagentes, o protocolo para e informa o desenvolvedor, em vez de executar uma autorrevisão enviesada, no mesmo contexto.
*   **Postura não bajuladora**: todas as fases começam com riscos técnicos, trade-offs ou defeitos, e proíbem adjetivos lisonjeiros ou desculpas educadas.

```mermaid
flowchart TD
    Start(["/egm-lite &lt;task&gt;"]) --> CritiquePause
    CritiquePause["Phase 1: Critique Pause<br/><i>(Elephant Critic)</i>"]

    CritiquePause -->|"checklist"| ChecklistPhase

    subgraph SpecStage ["Specification & Planning (Adaptive Gating)"]
        direction TB
        ChecklistPhase["Phase 2A: Checklist<br/><i>(Elephant Planner)</i>"]
        SpecReview["Phase 2B: Spec Review<br/><i>(Goldfish Subagent)</i>"]
        SpecResolution["Phase 5: Spec Triage<br/><i>(Elephant Resolver)</i>"]

        ChecklistPhase -->|"review / goldfish"| SpecReview
        SpecReview -->|"Findings / LGTM"| SpecResolution
        SpecResolution -->|"checklist"| ChecklistPhase
        SpecResolution -->|"review / goldfish"| SpecReview
    end

    subgraph DiffStage ["Implementation & Diff Review"]
        direction TB
        ExecPhase["Phase 3: Scope-Contained Execution<br/><i>(Elephant Builder)</i>"]
        DiffReview["Phase 4: Adversarial Diff Review<br/><i>(Goldfish Subagent)</i>"]
        DiffResolution["Phase 5: Diff Triage<br/><i>(Elephant Resolver)</i>"]

        ExecPhase -->|"review / goldfish"| DiffReview
        DiffReview -->|"Findings / LGTM"| DiffResolution
        DiffResolution -->|"exec"| ExecPhase
    end

    ChecklistPhase -->|"exec / Proceed"| ExecPhase
    SpecResolution -->|"exec / Proceed"| ExecPhase
    DiffResolution -->|"checklist"| ChecklistPhase
    DiffResolution -->|"LGTM, or all findings contested"| Done(["Complete"])
    ExecPhase -->|"no review requested"| Done
    ExistingDiff(["review / goldfish on an existing diff"]) --> DiffReview
```

### Fase 1: Pausa de crítica (`/egm-lite`)

*   **Persona**: Elefante (Crítico), adversarial e cético. Ele trabalha com o contexto completo da conversa, por isso é um Elefante; as revisões Peixe-dourado sem contexto prévio são executadas nas Fases 2B e 4.
*   **Embasamento e BLUF**: inspeciona os arquivos-alvo, os chamadores ou testes diretos, qualquer `README.md` de diretório existente ou documento citado pelo usuário, e as definições do repositório antes de propor soluções, começando com um `> **BLUF:**` que indica se a abordagem está pronta para `checklist` ou bloqueada.
*   **Rastreamento de contratos**: marca as premissas com `[⚠️ UNVERIFIED]` (contratos não testados) ou `[⏳ ACK]` (agendadas para teste empírico).
*   **Alternativas consideradas**: quando existirem várias abordagens viáveis, documenta os trade-offs em `egm_lite_alternatives.md` (iniciado por um `> **BLUF:**` sobre a opção recomendada e seu trade-off) e vincula o artefato no chat, sem discussão inline (omitindo-o em tarefas triviais ou de caminho único).
*   **Ponto de controle de conclusão**: interrompe a execução e aguarda o comando `checklist`. Um comando `exec`, `review` ou `goldfish` nesse ponto retorna um aviso de estado que direciona o usuário a gerar um checklist primeiro.

### Fase 2: Checklist leve de execução e revisão de especificação

#### Fase 2A: Geração do checklist (`checklist`)

*   **Persona**: Elefante (Planejador), estruturado e metódico.
*   **Geração de artefato**: grava ou atualiza `egm_lite_checklist.md`, estruturado em três seções canônicas:
    1.  *Alvos e tarefas*: itens de checklist ordenados como caixas de seleção GFM (`- [ ]`), vinculando caminhos exatos de arquivos, intervalos de linhas ou comandos de ferramentas, com justificativas breves.
    2.  *Exclusões pré-revisão*: limites de escopo explicitamente acordados e suprimidos da revisão.
    3.  *Justificativas de CONTEST aceitas*: falsos positivos resolvidos, mantidos entre os ciclos de iteração para evitar sinalizações de revisão redundantes.
*   **Controle de especificação (controle adaptativo)**: avalia o checklist contra critérios fixos de complexidade (dois ou mais arquivos de código de produção, async/concorrência, APIs públicas ou as tags `[⚠️ UNVERIFIED]` / `[⏳ ACK]`) e abre o controle com um `> **BLUF:**` que recomenda a revisão de especificação (`goldfish` ou `review`) para tarefas não triviais, ou indica que a execução direta (`exec`) é razoável para correções rotineiras e edições apenas de documentação.
*   **Ponto de controle de conclusão**: oferece os dois comandos em todos os casos e interrompe a execução até que o usuário digite `goldfish` / `review`, ou clique em **Proceed** / digite `exec`.

#### Fase 2B: Revisão de especificação sem estado (`goldfish` / `review`)

*   **Persona**: Peixe-dourado (Revisor de especificação via subagente), auditor isolado e sem contexto prévio.
*   **Isolamento de subagente**: inicia um subagente isolado (papel "Goldfish Specification Reviewer") e injeta no prompt o conteúdo markdown completo de `egm_lite_checklist.md`. Em uma nova revisão a partir da Fase 5, atualiza primeiro o checklist com as revisões acordadas. Se nenhuma ferramenta de subagente com contexto novo estiver disponível, para e oferece `exec` / **Proceed** sobre o checklist.
*   **Rubrica de revisão de especificação**: impõe um contrato de saída estritamente binário (`[✅ LGTM]` quando não há achados) em quatro dimensões, pulando as exclusões pré-revisão e as justificativas `CONTEST` aceitas, e proibindo verificações de AST ou de diff de código, já que nada foi implementado ainda:
    1.  *Contenção de escopo e YAGNI*: os alvos permanecem dentro da tarefa e não acrescentam abstrações não solicitadas.
    2.  *Marcação de contratos e invariantes*: dependências externas e limites não testados carregam `[⚠️ UNVERIFIED]` ou `[⏳ ACK]`.
    3.  *Casos de borda e modos de falha*: tratamento de erros, timeouts e condições de limite são mapeados.
    4.  *Aplicabilidade do plano de testes*: os alvos de teste ou as etapas de validação empírica são concretos e executáveis.
*   **Ponto de controle de conclusão**: interrompe a execução após iniciar o subagente e aguarda a resposta assíncrona dele.

### Fase 3: Execução contida no escopo (`exec`)

*   **Persona**: Elefante (Construtor), implementador focado.
*   **Inicialização do artefato**: após um checklist concluído ou uma especificação verificada (da Fase 2A, da Fase 2B ou de um LGTM de especificação na Fase 5), lê `egm_lite_checklist.md` diretamente, sem recriá-lo. No atalho a partir da Fase 5, com revisões ou correções acordadas, cria ou atualiza primeiro `egm_lite_checklist.md`, antes de modificar qualquer arquivo ou executar comandos.
*   **Imposição de limites**: aplica quaisquer comentários inline deixados em `egm_lite_checklist.md` e executa somente os itens e alvos aprovados no checklist, em código, especificações ou documentos de design; lógica especulativa zero.
*   **Padrões de código**: acrescenta comentários inline em blocos de lógica não óbvios ou complexos.
*   **Verificação de testes e autorreparo**: executa testes locais que cobrem os alvos afetados, com convergência monotônica autônoma (não se aplica, ou usa um linter, para edições apenas de documentação).
*   **Progresso do checklist**: atualiza `egm_lite_checklist.md` marcando as tarefas concluídas com `- [x]` depois que a verificação de testes passa, começando com um `> **BLUF:**` em interrupções por escalonamento, autorreparos autônomos ou resumos de múltiplos arquivos, e omitindo-o em execuções limpas de alvo único.
*   **Ponto de controle de conclusão**: solicita `review` ou `goldfish` e interrompe a execução com uma restrição negativa estrita, proibindo as fases seguintes até que sejam acionadas. A revisão do diff é uma revisão Peixe-dourado que o usuário pode pular: o controle a recomenda sempre que a Fase 3 tiver editado arquivos, e o usuário pode encerrar a tarefa sem ela.

### Fase 4: Revisão adversarial do diff (`review` / `goldfish`)

*   **Persona**: Peixe-dourado (Revisor via subagente), auditor isolado e sem contexto prévio.
*   **Entrada**: executa após a triagem do diff da Fase 3 ou da Fase 5, ou sem tarefa em andamento sobre um diff existente (alterações do workspace, ou um diff ou pull request fornecido pelo usuário). Sem nada a revisar, retorna um aviso de estado.
*   **Isolamento de subagente**: avalia o diff limpo do VCS contra o checklist em um contexto novo de subagente, iniciado como "Goldfish Reviewer" (`invoke_subagent`, `Agent` ou `spawn_agent`; para se nenhuma ferramenta de subagente com contexto novo estiver disponível), sem viés conversacional, pulando as exclusões pré-revisão e as justificativas `CONTEST` aceitas registradas no checklist e suprimindo implicâncias de estilo.
*   **Rubrica de revisão de diff**: impõe um contrato de saída estritamente binário (somente achados versus `[✅ LGTM]` explícito quando não há achados) em cinco dimensões. Para diffs apenas de documentação, as três primeiras são substituídas por verificações de consistência factual em relação ao checklist aprovado, clareza, higiene de links e comprimento de linha em markdown:
    1.  *Segurança de threads e de estado*: condições de corrida, deadlocks, mutações assíncronas.
    2.  *Condições de limite*: verificações de nulo, erros de off-by-one, erros não tratados.
    3.  *Cobertura de testes e auditoria de regressão*: cobertura de testes unitários de todos os novos ramos.
    4.  *Auditoria YAGNI*: remoção de abstrações desnecessárias.
    5.  *Auditoria de contratos e tags*: verificação de que as tags `[⚠️ UNVERIFIED]` e `[⏳ ACK]` foram testadas e removidas.
*   **Ponto de controle de conclusão**: interrompe a execução após iniciar o subagente e aguarda a resposta assíncrona dele.

### Fase 5: Ponto de resolução unificado pós-revisão (resposta do subagente)

*   **Persona**: Elefante (Resolvedor), triagem contextual.
*   **Roteamento da resposta**: usa a fase que iniciou a revisão (Fase 2B ou Fase 4, identificada pelo papel do subagente) para decidir se está tratando uma resposta de revisão de especificação ou de revisão de diff.
*   **Triagem estritamente sem mutação**: o Elefante Resolvedor opera estritamente em modo de apresentação somente leitura e está proibido de modificar arquivos-fonte da aplicação durante a triagem. As correções aprovadas são preparadas em `egm_lite_checklist.md`, para serem executadas em um turno posterior de `exec` ou `checklist`.
*   **Triagem de achados (`PROPOSE FIX` versus `CONTEST`)**: cruza os achados do subagente com a base de código ou a especificação, sem fazer edições de código nem mutações de VCS, abrindo com um `> **BLUF:**` encabeçado por **`[🛠️ X FIX | 🛡️ Y CONTEST]`**, antes de apresentar itens numerados e marcados por prioridade (`[X] [PY]`, por exemplo `[1] [P0]`, `[2] [P0]`, `[3] [P3]`) em uma lista estruturada com marcadores ou em uma tabela comparativa compacta, ordenados dentro de cada grupo por severidade decrescente (`P0` > `P1` > `P2` > `P3`, independentemente de lacunas entre níveis), agrupando os patches `PROPOSE FIX` antes dos falsos alarmes `CONTEST` apoiados na base de código (ignorados por padrão).
*   **Ponto de controle de conclusão e sincronização**:
    *   *Pré-implementação (revisão de especificação)*: uma aprovação limpa, ou o usuário confirmando que todos os achados foram contestados ou descartados, carimba o checklist com `Verified [✅ LGTM]` e solicita `exec` / **Proceed**. Ele nunca encerra a tarefa. Achados remanescentes solicitam `checklist` para revisar, `exec` para implementar, ou `goldfish` / `review` para nova revisão.
    *   *Pós-implementação (revisão de diff)*: uma aprovação limpa, ou o usuário confirmando que todos os achados foram contestados ou descartados, abre com um `> **BLUF:**` encabeçado por **`[✅ LGTM]`** e resume os arquivos modificados e os testes aprovados; caso contrário, solicita `checklist` (ou `exec` pelo atalho) se restarem falhas.

## Arquivos de implementação

A capacidade EGM-Lite é implementada nos seguintes arquivos do pacote:

| Caminho do arquivo | Tipo | Finalidade e razão de existir |
| :-------- | :--- | :----------------------------- |
| `skills/egm-lite/SKILL.md` | Definição da skill | Implementa a máquina de estados desacoplada de 5 fases com controle adaptativo (`/egm-lite` -> `checklist` -> revisão de especificação (o usuário pode pulá-la) -> `exec` -> `review` -> resolução). |
| `skills/egm-lite/agents/openai.yaml` | Metadados do host | Declara a interface de extensão, os nomes de exibição e o estilo de marca para OpenAI/Codex. |
| `skills/egm-lite/assets/icon.svg` | Arte vetorial | Ícone autocontido de 24x24 com duas faces (Spark), em conformidade com o sistema de design do EGM. |
| `skills/egm-lite/TEST.md` | Testes unitários | Cenários de verificação que testam o controle das fases desacopladas e a troca de personas. |
| `skills/egm-lite/test_scenarios.yaml` | Benchmark de avaliação | Suíte de benchmark que avalia a aderência do modelo ao protocolo EGM-Lite de 5 fases. |

### Plano de verificação

O protocolo EGM-Lite é validado por suítes determinísticas de avaliação comportamental (`skills/egm-lite/test_scenarios.yaml`), checklists de protocolo (`skills/egm-lite/TEST.md`) e testes unitários (`pytest tests/unit`).

A verificação impõe seis invariantes comportamentais centrais:

1.  **Máquina de estados e controle de pausas (Fases 1 e 2):** verifica que operações que alteram estado pausam para confirmação do usuário (`checklist`, depois `exec` ou **Proceed**), que `egm_lite_checklist.md` é inicializado com caixas de seleção GFM e que arquiteturas concorrentes são registradas em `egm_lite_alternatives.md`.
2.  **Execução contida no escopo e convergência (Fase 3):** verifica que as edições de código permanecem estritamente dentro dos itens aprovados do checklist, que os testes locais executam com convergência monotônica autônoma e que as tarefas concluídas são marcadas com `- [x]`.
3.  **Isolamento de subagente com contexto novo (Fase 4):** impõe separação real de contexto por meio de uma ferramenta de subagente com contexto novo (`invoke_subagent`), recusando revisões Peixe-dourado no mesmo contexto e pulando as exclusões pré-revisão acordadas com o usuário.
4.  **Contrato binário de revisão (Fase 4):** verifica que qualquer defeito suprime estritamente o LGTM e gera achados priorizados (`P0`–`P3`), enquanto as aprovações limpas começam com um `> **BLUF:**` explícito com `[✅ LGTM]`.
5.  **Triagem pós-revisão e sincronização (Fase 5):** valida a triagem somente de apresentação (`[🛠️ X FIX | 🛡️ Y CONTEST]`), a persistência das justificativas `CONTEST` no checklist e o fechamento do ciclo.
6.  **Controle adaptativo e roteamento de comandos (Fases 2A, 2B e 5):** verifica que a Fase 2A oferece `exec` e `goldfish` / `review` com uma recomendação para mudanças não triviais, que o subagente de revisão de especificação recebe o checklist e a Rubrica de revisão de especificação, que um LGTM de especificação solicita `exec` sem encerrar a tarefa e que um comando fora de ordem retorna um aviso de estado.

#### Execução de testes

```bash
# Run unit tests, packaging validation, and harness discovery
pytest tests/unit

# Validate markdown link integrity
pytest tests/unit/test_link_integrity.py
```

## Referências

*   [Arquitetura do framework EGM](architecture.md)
*   [Protocolo de revisão Peixe-dourado e motor de resolução do EGM](review.md)
*   [Redação de design do EGM](draft.md)
*   [Ícones de skills compartilhados](skill_icons.md)
*   [Diretrizes de testes](../../TESTING.md)
