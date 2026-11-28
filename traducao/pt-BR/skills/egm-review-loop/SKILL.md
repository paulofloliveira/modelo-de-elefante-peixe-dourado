---
name: egm-review-loop
license: Apache-2.0
disable-model-invocation: true
description: >-
  Executes the Antagonistic-Review process from the Elephant-Goldfish
  Model (EGM) via an automated multi-agent review loop to audit documents
  against qualitative standards and structural templates, and automatically
  apply approved fixes. Use when reviewing design docs, READMEs, feature
  specifications, implementation plans, or verifying document completeness
  and tone.
---

# Revisão Peixe-dourado: Ciclo (Driver de Orquestração)

Ao executar no Codex ou no ChatGPT Work, leia primeiro [Integração com o Codex](../../docs/codex.md).
No Claude Code ou no Cowork, leia primeiro `${CLAUDE_PLUGIN_ROOT}/docs/claude.md`.

## Visão Geral

Esta skill atua como o motor central de orquestração que conduz o ciclo de revisão multiagente. Ela coordena
dois modelos distintos de memória de agentes:

*   **O Peixe-dourado (Auditores Adversariais)**: Subagentes criados em janelas de contexto isoladas e novas, para
    detectar premissas não declaradas sem viés histórico.
*   **O Elefante (Resolvedor Persistente)**: O contexto principal do agente, que guarda o conhecimento institucional
    para avaliar as constatações e aplicar as correções aprovadas.

O driver gerencia a entrada de argumentos, resolve os caminhos dos revisores e dos padrões, reanalisa de forma
incondicional os intervalos de linhas do alvo antes de cada iteração, cria auditores Peixe-dourado especializados e
concorrentes conforme a configuração e coordena com o contexto do Elefante para resolver as constatações.

## Delegação

Um Peixe-dourado roda em um contexto novo, sem histórico de conversa. Crie cada subagente com a ferramenta de
subagente do seu harness (Antigravity: `invoke_subagent`; Claude Code: `Agent`; Codex: `spawn_agent`). Cada
subagente é definido em `agents/<file>.md`, e o `name` do frontmatter (por exemplo `egm-zoom-out`) é o tipo de
subagente a solicitar onde o harness registra subagentes nomeados. Caso contrário, crie um subagente de uso geral e
peça que ele leia primeiro o arquivo de persona. Passe o prompt exatamente como está e aguarde o relatório. Se o
harness não puder aninhar subagentes, use o despacho direto em vez do sintetizador. Veja `docs/harnesses.md`. Se o
harness não tiver nenhuma ferramenta de subagente, pare e informe o usuário: uma revisão no mesmo contexto não é uma
revisão Peixe-dourado.

## Entradas

O chamador ou o usuário fornece exatamente estes parâmetros:

*   **`TargetFile`**: Caminho absoluto ou relativo do documento-alvo.
*   **`SemanticTarget`**: String descritiva do alvo (por exemplo, *"Alvo o bloco H4 com SS-ID 'S1.12'"*), ou `full file`.
*   **`Reviewers`**: Lista de nomes de revisores (nomes curtos ou caminhos).
*   **`Standards`**: Mapeamento de nomes de revisores para nomes de padrões (nomes curtos ou caminhos).
*   **`GoldfishContext`**: Lista de leitura (arquivos de código-fonte, diretórios ou URLs de documentação) fornecida aos
    revisores para estabelecer a base de referência. Uma lista vazia enviada pelo chamador conta como fornecida; não
    peça novamente. Alguns revisores não conseguem abrir URLs; portanto, antes da primeira rodada, salve a página bruta
    de cada URL como um novo arquivo no diretório de trabalho (ou no diretório de artefatos do harness) e passe o
    caminho absoluto dele. Se uma página não puder ser salva, peça ao usuário uma cópia local e encerre o turno; se
    ninguém puder responder, como em uma execução sem interface (headless), deixe-a de fora, informe o usuário e
    continue.

## Lógica de Resolução de Caminhos e Padrões

Ao resolver os nomes em `Reviewers` e `Standards`:

*   **Nomes Curtos de Revisores**: Mapeie o nome curto do revisor (por exemplo, `design_critic`, `structural`, `style`,
    `implementation_readiness`, `codebase_details`, `comprehension`, `zoom_out`) para `agents/{name}.md`. O arquivo de
    persona define as obrigações centrais, os vetores de auditoria e o formato de saída do revisor.
*   **Nomes Curtos de Padrões**: Mapeie o nome curto do padrão (por exemplo, `feature-spec-standard`,
    `implementation-readiness-standard`, `zoom-out-standard`, `heilmeier-standard`, `re-implementation-standard`) para
    `resources/document_standards/{name}.md`.
*   **Caminhos Personalizados**: Se o nome contiver uma barra (`/`), trate-o como um caminho absoluto ou relativo ao
    workspace e leia-o diretamente.

## Fluxo de Execução

### Etapa 1: Entrada e UX de Configuração

Avalie as entradas fornecidas (`TargetFile`, `SemanticTarget`, `Reviewers`, `Standards`, `GoldfishContext`).

1.  **Identificar Entradas Ausentes**: Determine quais parâmetros obrigatórios estão ausentes.
2.  **Integração Interativa**:
    *   Se **todas** as entradas estiverem presentes, prossiga para a Etapa 2.
    *   Se **algumas ou todas** as entradas estiverem ausentes, solicite interativamente ao usuário **somente as entradas
        ausentes**, uma por vez, por mensagens no chat.
3.  **Recomendações de Revisores**:
    *   *Especificações de funcionalidade*: Recomende `design_critic` (mapeado para
        `resources/document_standards/feature-spec-standard.md`) e `structural` (mapeado para
        `resources/document_standards/feature-spec-standard.md`).
    *   *Planos de implementação*: Recomende `implementation_readiness` (mapeado para
        `resources/document_standards/implementation-readiness-standard.md`) e `codebase_details`.
4.  **Confirmar a Configuração**: Exiba o plano consolidado (Alvo, Revisores e Padrões mapeados) e peça ao usuário que
    confirme antes de prosseguir.

### Etapa 2: O Ciclo de Afinamento (Iterativo)

Execute a sequência a seguir em um laço contínuo:

#### 2.1 Resolução Incondicional do Alvo

Antes de cada iteração, reanalise de forma incondicional `TargetFile`, lendo-o e usando a string estável
`SemanticTarget` (por exemplo, localizando o cabeçalho do alvo), para determinar dinamicamente os números absolutos
atualizados das linhas inicial e final. Isso garante precisão absoluta, mesmo se o arquivo tiver sido editado em
rodadas anteriores. (Se o modo `full file` for especificado, confirme os limites completos de linhas do arquivo.)

#### 2.2 Execução do Enxame de Revisão

1.  **Criar o Enxame de Subagentes**:
    Crie subagentes para executar a revisão:
    *   **Despacho Hierárquico (Sintetizador)**: Crie o subagente sintetizador intermediário (`agents/synthesizer.md` /
        `egm-synthesizer`). O sintetizador cria o enxame de revisores Peixe-dourado em paralelo, deduplica as
        constatações, escreve o artefato do relatório e devolve uma única mensagem de resumo à conversa principal, para
        evitar poluição do contexto raiz. Passe a ele a regra de Revisores com Falha abaixo e o `GoldfishContext`, e diga
        que entregue esses arquivos a cada revisor. Seu resumo deve informar um status, `completed` ou `not run`, para
        cada revisor solicitado.
    *   **Despacho Direto (Enxame Plano)**: Alternativamente, crie diretamente um subagente para cada revisor solicitado
        em `Reviewers`. Instrua cada subagente a ler primeiro sua definição de persona em `agents/{name}.md` e, em seguida,
        a auditar `TargetFile` no intervalo de linhas resolvido contra seu padrão designado em
        `resources/document_standards/`, fornecendo o `GoldfishContext`.
    *   Cada revisor produz constatações com severidade (🔴 Blocker, 🟡 Major, 🟢 Nit), números de linha, descrições de
        discrepância e justificativas.
2.  **Consolidar as Constatações**: Reúna todas as constatações dos revisores em uma única `FindingsList` plana. Dê a cada
    constatação um id estável (`<reviewer>-<round>-<n>`) e registre seu revisor, sua severidade e seu escopo afetado.
3.  **Revisores com Falha**: Um revisor que atinge timeout, falha ou não retorna relatório não revisou. Tente novamente uma
    vez. Se falhar de novo, registre-o como **not run** no relatório. Nunca o conte como um revisor com zero constatações.
    Se o resumo do sintetizador não tiver status para um revisor solicitado, registre esse revisor como not run.

#### 2.3 Transferência Agregada para Resolução

1.  Passe `TargetFile`, o intervalo ativo de linhas e a `FindingsList` agregada para o fluxo de trabalho **`egm-resolve`**.
2.  Execute o fluxo de resolução no contexto principal do Elefante:
    *   Categorize as constatações em `CONTEST` vs. `PROPOSE FIX`.
    *   Salve `goldfish_review_report.md` com sua ferramenta de escrita de arquivos.
    *   Apresente o portão interativo de decisão (Aceitação automática, Continuar, Detalhamento interativo).
    *   Aplique as correções textuais aprovadas em `TargetFile` com sua ferramenta de edição de arquivos.

#### 2.4 Verificação de Iteração e Limite de Turno

Revisores novos amostram de forma diferente a cada rodada; por isso, uma rodada sem nenhuma constatação é rara, mesmo
quando o documento melhora. Use estas regras:

*   **Constatações resolvidas**: Uma constatação está resolvida quando foi contestada ou registrada sem correção (risco
    aceito). Mantenha a lista de resolvidas entre as rodadas. Se um novo revisor levantar de novo uma constatação
    resolvida (mesmo escopo afetado, mesmo problema), não a reabra.
*   **Constatações corrigidas**: Uma correção aplicada não resolve a constatação. Se um revisor posterior levantar o mesmo
    problema no mesmo escopo, a correção falhou ou uma edição posterior reintroduziu o problema. Reabra a constatação.
*   **Rodada limpa**: Uma rodada está limpa quando nenhum revisor levanta um Blocker ou Major não resolvido. Nits não
    bloqueiam. Um revisor registrado como not run torna a rodada não limpa. Decida isso a partir dos resultados da revisão,
    antes de aplicar as correções daquela rodada.
*   **Convergido**: Duas rodadas limpas consecutivas. Uma rodada limpa não basta, porque o próximo revisor novo pode
    encontrar uma lacuna diferente no mesmo texto.
*   **Limite**: 5 rodadas.
*   **Oscilação (churn)**: Uma nova constatação está no escopo de uma correção aplicada, e reverter essa correção
    resolveria o problema.

Ao atingir a convergência, vá para a Etapa 3. Ao atingir o limite ou a oscilação, escreva uma lista curta das constatações
abertas, por severidade, e então faça ao usuário uma pergunta: aceitar e prosseguir, continuar além do limite ou devolver o
documento para redação.

**Exigência Crucial de Alternância de Turnos**: Após a fase de resolução terminar para uma determinada rodada, o driver do
ciclo **DEVE** respeitar o checkpoint de alternância de turnos em `egm-resolve`. O driver deve permanecer ocioso entre os
turnos humanos, voltando à Etapa 2.1 somente quando o usuário confirmar explicitamente que deseja executar outra rodada de
revisão.

### Etapa 3: Limite de Saída e Checkpoint Final

Ao concluir (convergido, limite ou oscilação aceitos pelo usuário, ou interrupção manual):

*   **Chamadores programáticos**: Se estiver sendo executado como subfluxo de `egm-review`, saia de forma limpa para devolver
    a execução ao fluxo pai.
*   **Invocações manuais**: Produza um resumo de conclusão no chat: *"O ciclo de revisão foi concluído após [N] rodadas
    ([convergiu | aceito no limite | interrompido]). As constatações abertas estão no relatório. Você gostaria de prosseguir
    para a próxima etapa ou tem alguma dúvida final?"*
