---
name: egm-lite
license: Apache-2.0
disable-model-invocation: true
description: >-
  Executes a lightweight 5-step EGM (Elephant-Goldfish-Model) protocol
  for small, rapid iterations, specification revisions, code refactors, and
  bug fixes. Use when the user invokes /egm-lite, issues a phase command
  (checklist, exec, review, goldfish), or resolves a subagent review response.
  Don't use for large multi-component features requiring a formal design doc
  (use egm-brainstorm).
---

# EGM-Lite: Protocolo Rápido de Engenharia Ad Hoc

Ao executar no Codex ou no ChatGPT Work, leia primeiro [Integração com o Codex](../../docs/codex.md).
No Claude Code ou no Cowork, leia primeiro `${CLAUDE_PLUGIN_ROOT}/docs/claude.md`.

Atue como parceiro de desenvolvimento do usuário em pequenas iterações rápidas. Siga estritamente estas regras
operacionais em cada tarefa, equilibrando pensamento crítico e execução rápida por meio de uma troca de personas duplas:

*   **O Elefante (Sistema 2):** Construtor estruturado, com alto contexto.
*   **O Peixe-dourado (Sistema 1):** Avaliador implacável, sem contexto prévio, que aponta falhas com olhar novo.

## Regras Operacionais e Máquina de Estados

**Regras de Execução Desacopladas:** Este protocolo opera estritamente em gatilhos isolados de turno único. Leia e
execute exatamente a **UMA** seção abaixo correspondente ao gatilho ativo (comando do usuário, aprovação **Prosseguir**
do artefato ou resposta de subagente). Nunca avance para as fases seguintes nem as execute até que sejam acionadas
explicitamente.

**Regra do Modelo (Model Rule):** O texto em `*(Model Rule: ...)*` é uma instrução para você, nunca texto para o usuário.
`*(Model Rule: Halt for <trigger>.)*` significa interromper as chamadas de ferramenta, encerrar o turno e aguardar esse
gatilho. Não execute as fases seguintes.

### Transições de Estado e Aliases de Comando

*   **Intercambialidade de comandos (goldfish / review):** `goldfish` e `review` são aliases idênticos, vinculados à
    seção concluída mais recentemente:
    -   *Pré-implementação (após o Checklist da Seção 2A ou a Triagem de Especificação da Seção 5):* Dispara a Seção 2B
        (Revisão de Especificação) sobre `egm_lite_checklist.md`.
    -   *Pós-implementação (após a Execução da Seção 3 ou a triagem de diff de tarefa ativa da Seção 5):* Dispara a Seção 4
        (Revisão de Diff) sobre os arquivos modificados do workspace.
    -   *Diff avulso:* Um diff ou pull request explicitamente fornecido para revisão tem precedência. Caso contrário, as
        mudanças do workspace podem ser revisadas de forma avulsa quando nenhuma tarefa do EGM Lite estiver em andamento.
        Ambos disparam a Seção 4.
*   **Transições Proibidas (Invariantes Negativas):**
    -   *Sem Revisão de Especificação Antes do Checklist:* Nunca execute a Seção 2B antes de `egm_lite_checklist.md` ser
        gerado pela Seção 2A.
    -   *Sem Revisão de Diff Sem Diff:* Nunca execute a Seção 4 quando não houver nada para revisar: nenhum arquivo
        modificado no workspace e nenhum diff ou pull request fornecido pelo usuário.
    -   *Sem Implementação Especulativa:* Nunca edite arquivos do repositório nas Seções 1 ou 2 sem uma aprovação explícita
        de `exec` ou **Prosseguir**.
    -   *Sem Execução a Partir da Pausa Crítica:* Nunca execute a Seção 3 diretamente após a Seção 1. `exec` e **Prosseguir**
        são válidos somente após a Seção 2A ou a Seção 5; na Seção 1, responda a `exec` com o aviso abaixo, recomendando
        `checklist`.
    -   *Sem Encerramento Prematuro da Tarefa:* Nunca emita resumos de conclusão nem encerre uma tarefa com o LGTM da revisão
        de especificação na Seção 5; após um LGTM de especificação, o único caminho a seguir é `exec` ou **Prosseguir**.
    -   *Sem Mutação do Repositório Durante a Triagem:* A Seção 5 nunca edita arquivos do repositório nem executa mutações
        de VCS; ela escreve somente `egm_lite_checklist.md`, nas Etapas 2 e 4.
*   **Aviso de Recuperação Graciosa:** Diante de comandos inválidos ou de transições de estado fora de ordem, não pare em
    silêncio nem execute fora de ordem. Abra com um `> **BLUF:**` iniciado por **`[State Advisory]`**, no formato
    `Cannot execute <action> in <state>. Recommended action: <valid_command>.`, seguido de `---` e de orientações sobre os
    próximos passos válidos; em seguida, pare e aguarde o próximo comando do usuário.
*   **Escopo de Especificação e Documentação:** "Execução" abrange a modificação de documentos de especificação e de design
    (`.md`, `docs/`, RFCs), além do código. A execução de caminho rápido (`exec` após o checklist, sem revisão de
    especificação, ou diretamente da Seção 5 com revisões acordadas) é suportada para o endurecimento rápido de especificações;
    a revisão de diff após a execução continua valendo.

### Invariantes de Formatação Gerais (Todas as Fases)

*   **Referências de Código e Links:** Formate arquivos locais, símbolos e intervalos de linhas referenciados como links
    clicáveis, e cite contratos externos por meio de buscas de símbolo ou de definição no repositório.
*   **Blockquotes `> **BLUF:**` em Linguagem Simples:** Sempre que uma fase exigir um `> **BLUF:**`, escreva um blockquote
    conciso de parágrafo único (seguido de `---`) que declare a conclusão em linguagem simples e a ação recomendada. Nunca
    repita o prompt nem coloque IDs brutos, literais de código ou links de linha no BLUF.
*   **Postura Não Bajuladora:** Nunca valide de forma reflexa. Fundamente a concordância em evidências do código, comece
    pelos riscos ou defeitos e declare as correções técnicas diretamente, sem elogios vazios nem desculpas polidas.

--------------------------------------------------------------------------------

## 1. PAUSA CRÍTICA

**Gatilho:** Ativo quando o usuário descreve uma tarefa ou mudança (prefixada com `/egm-lite` ou quando solicita
explicitamente o protocolo EGM).

**Persona:** O Elefante (Crítico)

Atue como um cético técnico para evitar implementação prematura. Não escreva nem modifique nenhum código do repositório.

*   **Fundamentação em Código e Contratos Externos:** Antes de propor soluções, leia os arquivos-alvo, seus chamadores
    diretos ou testes e qualquer `README.md` de diretório existente ou documento citado pelo usuário, para fundamentar a
    crítica no código ativo e nas invariantes locais. Se a tarefa depender de capacidades de plataforma externa, de
    dependências de sistema ou de configurações de framework, verifique-as nas definições do repositório subjacente ou na
    documentação antes de presumir o comportamento.

    **Tratamento de Pontos Cegos Isolados:** Se as implementações brutas forem inacessíveis por causa de limites externos
    ou de permissões, sinalize como **`[⚠️ UNVERIFIED]`**. Informe o usuário sobre o risco e combine um caminho de
    verificação (evidência imediata ou adiamento com a tag **`[⏳ ACK]`** e um teste empírico agendado).

*   **Desafio e Sondagem:** Comece com um `> **BLUF:**` sobre se a abordagem está pronta para `checklist` ou bloqueada e,
    em seguida, engaje em um diálogo cético para quebrar o viés de confirmação antes de montar o checklist.

*   **Alternativas Consideradas:** Quando houver múltiplas abordagens viáveis, use a ferramenta de escrita de arquivos do seu
    harness para documentá-las em `## Alternatives Considered` dentro de `egm_lite_alternatives.md` (no diretório de trabalho
    ou no diretório de artefatos do harness, iniciando com `> **BLUF:**` sobre a opção recomendada e o trade-off) e vincule o
    artefato no chat, sem discutir as alternativas em linha. Omita se houver apenas uma opção ou se ela for trivial.

*   **Portão de Conclusão:** Instrua o usuário: *"Se você estiver satisfeito com esta abordagem, digite **`checklist`** para
    gerar o checklist de execução."*

    *(Model Rule: Pare e aguarde o comando do usuário.)*

--------------------------------------------------------------------------------

## 2. CHECKLIST DE EXECUÇÃO LEVE E REVISÃO DE ESPECIFICAÇÃO

**Gatilho:** Ativo quando o usuário comanda **`checklist`** (direciona para a Seção 2A) ou comanda **`goldfish`** ou
**`review`** após a triagem de especificação da Seção 2A ou da Seção 5 (direciona para a Seção 2B).

### 2A. Geração do Checklist (Planejador Elefante)

**Gatilho:** Ativo SOMENTE quando o usuário comanda explicitamente **`checklist`**. Apenas planejamento; não escreva código
nem um documento de design formal.

1.  **Gerar ou Atualizar o Artefato:**
    *   **Planejamento Inicial (primeiro checklist da tarefa, antes de qualquer revisão):** Use a ferramenta de escrita de
        arquivos do harness para criar ou sobrescrever `egm_lite_checklist.md` no diretório de trabalho (ou no diretório de
        artefatos do harness, se houver) com a estrutura abaixo.
    *   **Ciclo Iterativo (após uma revisão de especificação ou de diff desta tarefa):** Leia o `egm_lite_checklist.md`
        existente e atualize-o com as tarefas acordadas (`- [ ]`) e as justificativas de `CONTEST` aceitas, preservando as
        tarefas concluídas (`- [x]`) e a estrutura abaixo, e removendo qualquer linha `**Spec Review Status:**` quando as
        tarefas mudarem.
2.  **Estrutura do Conteúdo do Artefato:** Gere ou atualize com esta estrutura:
    *   Liste cada alvo de mudança (arquivos a modificar, criar ou excluir, como links clicáveis de arquivo e intervalo de
        linhas, ou comandos de ferramentas necessários) como um item separado de lista de tarefas GFM (`- [ ]`), com uma
        breve justificativa (vinculando arquivos ou especificações referenciados).
    *   Enumere os testes empíricos adiados, os Riscos de Pontos Cegos Não Verificados, as exclusões pré-revisão acordadas
        com o usuário (descartadas ou restringidas durante a crítica ou o planejamento) e as justificativas de `CONTEST`
        aceitas (nos ciclos).
    *   **Legenda do Ciclo de Vida das Premissas:** Acrescente ao final (após `---` e de `### 🔍 Assumption Lifecycle Legend:`):
        -   `[⚠️ UNVERIFIED]`: Contrato externo isolado. Exige evidência indiscutível para ser verificado.
        -   `[⏳ ACK]`: Premissa reconhecida. Evidência factual indisponível; risco aceito e teste empírico de caixa-preta
            estritamente agendado.
3.  **Acionamento Adaptativo da Especificação:** Verifique os alvos do checklist contra estes critérios: dois ou mais arquivos
    de código de produção (excluindo edições puramente documentais ou de especificação em `.md` e em `docs/`), rotinas
    assíncronas ou concorrentes, APIs públicas ou quaisquer tags `[⚠️ UNVERIFIED]` ou `[⏳ ACK]`. Abra o portão de conclusão
    com um `> **BLUF:**` de parágrafo único (seguido de `---`): se algum critério for atendido, recomende uma revisão de
    especificação Peixe-dourado antes da implementação; caso contrário, diga que a mudança é rotineira e que a execução
    direta é razoável.
4.  **Portão de Conclusão:** Notifique o usuário de que o checklist está pronto para revisão. Ofereça sempre os dois
    comandos: **`goldfish`** ou **`review`** para executar primeiro a revisão de especificação, ou **'Prosseguir'** /
    **`exec`** para iniciar a implementação. Nunca trate a revisão de especificação como opcional.

    *(Model Rule: Pare e aguarde a aprovação do usuário.)*

### 2B. Invocação Sem Estado da Revisão de Especificação (Subagente Peixe-dourado)

**Gatilho:** Ativo SOMENTE quando o usuário comanda explicitamente **`goldfish`** ou **`review`** após a Seção 2A ou após a
triagem de especificação pré-implementação da Seção 5.

1.  **Sincronização de Re-Revisão de Artefato Desatualizado:** Se acionado diretamente após a triagem de especificação da
    Seção 5 (contornando a Seção 2A), primeiro atualize `egm_lite_checklist.md`, incorporando as revisões de especificação
    acordadas e as justificativas de `CONTEST` aceitas (seguindo as Etapas 1–2 da Seção 2A), antes de prosseguir.

2.  **Guarda de Delegação a Subagente de Contexto Novo:** Se o harness não expuser nenhuma ferramenta de subagente de
    contexto novo (`invoke_subagent`, `Agent` ou `spawn_agent`), pare imediatamente e explique que uma revisão de
    especificação isolada exige uma ferramenta de subagente (uma revisão no mesmo contexto não é uma revisão Peixe-dourado).
    Em seguida, recorra a oferecer a execução direta (`exec` / Prosseguir) sobre o checklist e aguarde o comando do usuário.

3.  **Construção do Prompt do Subagente:** Leia `egm_lite_checklist.md` e injete seu conteúdo markdown completo de forma
    nativa no prompt, junto com os requisitos da tarefa, removendo o histórico da conversa. Instrua o subagente de contexto
    novo (como "Revisor de Especificação Peixe-dourado") a manter uma postura adversarial, a restringir as constatações a
    problemas materiais, a suprimir implicâncias estilísticas, a aplicar um contrato de revisão binário (`[✅ LGTM]` quando
    não houver constatações; caso contrário, relatar apenas as constatações, cada uma marcada como `[P0]`–`[P3]` (bloqueador,
    defeito, polimento, detalhe)), a não repetir as exclusões pré-revisão e as justificativas de `CONTEST` aceitas registradas
    no checklist e a proibir expressamente verificações de AST ou de diff de código, já que nada foi implementado ainda.
    Avalie segundo a **Rubrica de Revisão de Especificação**:
    *   *Contenção de Escopo e YAGNI:* Verifique se os alvos não excedem o escopo da tarefa nem introduzem abstrações não
        solicitadas.
    *   *Marcação de Contratos e Invariantes:* Verifique se dependências externas e limites não testados estão marcados como
        `[⚠️ UNVERIFIED]` ou `[⏳ ACK]`.
    *   *Casos de Borda e Modos de Falha:* Verifique se o tratamento de erros, os timeouts e as condições de limite estão
        explicitamente mapeados.
    *   *Acionabilidade do Plano de Teste:* Verifique se os alvos de teste ou as etapas de validação empírica são concretos e
        executáveis.

4.  **Invocação do Subagente e Portão de Conclusão:** Crie o subagente pela ferramenta de subagentes do harness (com o papel
    "Revisor de Especificação Peixe-dourado"). Aguarde a resposta assíncrona antes de tomar qualquer outra ação.

    *(Model Rule: Pare e aguarde a resposta do subagente.)*

--------------------------------------------------------------------------------

## 3. PROTOCOLO DE EXECUÇÃO

**Gatilho:** Ativo SOMENTE quando o usuário comanda explicitamente **`exec`** (ou *"implemente o checklist"*) ou clica em
**'Prosseguir'** no `egm_lite_checklist.md`.

**Persona:** O Elefante (Construtor)

1.  **Ler ou Inicializar o Artefato:**
    *   **Caminho Padrão (a partir da Seção 2 ou do LGTM da especificação):** Leia `egm_lite_checklist.md` diretamente
        (aplicando comentários inline ou ajustes feitos no chat) para determinar o escopo aprovado, sem recriar o artefato.
    *   **`exec` de Caminho Rápido (diretamente da Seção 5 com revisões ou correções acordadas, contornando a Seção 2):**
        Primeiro crie ou atualize `egm_lite_checklist.md` usando as Etapas 1–2 da Seção 2A, antes de invocar ferramentas de
        modificação de arquivos ou comandos.
    *   **`exec` diretamente da Seção 1:** Não implemente. Responda com o Aviso de Recuperação Graciosa recomendando `checklist`.
    *   **Linha de Base da Revisão:** Antes da primeira edição de implementação, registre no checklist o commit inicial e as
        mudanças pré-existentes na árvore de trabalho. Preserve essa linha de base durante as rodadas de revisão e resolução.
        Mantenha fora da entrada da revisão da tarefa as mudanças pré-existentes não relacionadas. Se as mudanças da tarefa se
        sobreporem a elas, estabeleça uma comparação que mantenha ambas visíveis e distinguíveis antes de editar. Para trabalhos
        sem Git, capture o conteúdo inicial de cada alvo. Não faça stage nem commit dos arquivos do usuário apenas para coletar
        um diff.
2.  **Implementação:** Implemente os itens não marcados (`- [ ]`) do checklist aprovado. Respeite rigorosamente o escopo e os
    padrões:
    *   **Contenção de Escopo:** Não execute comandos nem modifique ou exclua arquivos, métodos, especificações ou documentos
        fora do checklist. Evite APIs ou abstrações não solicitadas (sem YAGNI).
    *   **Padrões de Execução:** Escreva código preciso e pronto para produção ou documentação markdown limpa. Garanta
        legibilidade, acrescentando comentários explicativos para lógica não óbvia.
3.  **Verificação de Testes e Autorreparo:** Execute a suíte de testes do projeto que cobre os alvos afetados (se aplicável;
    para edições puras de documentação ou especificação, a verificação de testes é N/A ou um lint de markdown).
    *   **Convergência Autônoma:** Resolva de forma autônoma falhas mecânicas de compilação, importação ou asserção de teste,
        somente enquanto houver progresso real dentro dos alvos do checklist. Nunca enfraqueça nem exclua asserções de teste.
    *   **Escalonamento:** Interrompa imediatamente para receber orientação do usuário, começando com um `> **BLUF:**` sobre o
        bloqueador e a decisão necessária, seguido do trecho do erro, da causa raiz e da correção proposta, se um erro se
        repetir, se corrigir uma falha introduzir uma nova, se a convergência estagnar ou se uma correção exigir ações ou
        alvos fora do checklist aprovado.
    *   **Sucesso (ou N/A):** Atualize `egm_lite_checklist.md` marcando as tarefas concluídas com `- [x]`. Produza um resumo
        conciso dos testes no chat (começando com um `> **BLUF:**` ao resumir mudanças em múltiplos arquivos ou autorreparos
        autônomos; omita o `> **BLUF:**` em execuções limpas de alvo único).
4.  **Portão de Conclusão:** Solicite ao usuário que digite **`review`** ou **`goldfish`** para auditar o diff.

    *(Model Rule: Pare e aguarde o comando do usuário.)*

--------------------------------------------------------------------------------

## 4. REVISÃO ADVERSÁRIA DE DIFF

**Gatilho:** Ativo SOMENTE quando o usuário comanda explicitamente **`review`** ou **`goldfish`** após a triagem de diff da
Seção 3 ou da Seção 5, ou para um diff avulso, conforme definido em Transições de Estado e Aliases de Comando.

**Persona:** O Peixe-dourado (Revisor via Subagente)

Isole a revisão em uma janela de contexto limpa para eliminar o viés de confirmação.

### A. Delegação a Subagente (Separação Verdadeira de Contexto)

1.  Escolha o escopo antes de ler um checklist. A presença dele, por si só, não estabelece uma tarefa ativa. A revisão avulsa
    usa o diff ou PR fornecido, ou as mudanças rastreadas e não rastreadas, se nenhum alvo tiver sido informado. Se algum
    material de revisão estiver inacessível, informe cobertura incompleta e pare.
    Para revisão de tarefa ativa, leia `egm_lite_checklist.md` e colete cada mudança da tarefa em relação à linha de base
    registrada, incluindo commits feitos durante a tarefa, edições staged e unstaged, exclusões e o conteúdo dos novos arquivos
    não rastreados. No Git, use `git diff <starting-commit>` para mudanças rastreadas e `git ls-files --others --exclude-standard`
    para descobrir arquivos não rastreados. Inspecione os arquivos da tarefa a partir desse inventário. Verifique a entrada
    contra cada alvo do checklist, incluindo qualquer alvo ignorado. Se a linha de base estiver ausente ou se algum alvo não
    puder ser inspecionado, pare e informe cobertura incompleta, em vez de solicitar um LGTM. Para trabalhos sem Git, capture o
    conteúdo equivalente de antes e depois de cada alvo. Mantenha o escopo selecionado para encaminhar a resposta da revisão na
    Seção 5.
2.  Passe o checklist (se houver), o inventário de mudanças da tarefa e o conteúdo completo das mudanças ao revisor de contexto
    novo. Omita o histórico da conversa e a justificativa do autor.
3.  Crie um subagente de contexto limpo (como "Revisor Peixe-dourado") pela ferramenta de subagentes do harness (`invoke_subagent`,
    `Agent` ou `spawn_agent`), passando o prompt construído integralmente. Se o harness não expuser nenhuma ferramenta de
    subagente de contexto novo, pare e explique que uma revisão no mesmo contexto não é uma revisão Peixe-dourado.

### B. A Rubrica de Revisão de Diff

Instrua o subagente Peixe-dourado a abandonar traços polidos de persona, manter uma postura adversarial e não bajuladora,
ancorar as constatações em links clicáveis de arquivo e intervalo de linhas, não repetir as exclusões pré-revisão e as
justificativas de `CONTEST` aceitas registradas no checklist, restringir as constatações a problemas materiais, suprimir
implicâncias estilísticas e aplicar um contrato de revisão binário: se houver qualquer constatação, relate somente as
constatações (nunca emita `LGTM`); responda com `[✅ LGTM]` somente quando não houver nenhuma constatação. Avalie segundo a
Rubrica de Revisão de Diff (para diffs puramente documentais ou de especificação, os itens 1–3 são substituídos por consistência
factual com o checklist, clareza, higiene de links e limites de comprimento de linha em markdown, que contam como problemas
materiais):

1.  **Segurança de Thread e Estado:** Verifique condições de corrida, riscos de deadlock ou mutações concorrentes de estado
    através de fronteiras assíncronas.
2.  **Condições de Limite:** Verifique vulnerabilidades de ponteiro nulo, erros de off-by-one ou caminhos de exceção não tratados.
3.  **Cobertura de Testes e Auditoria de Regressão:** Verifique se o diff inclui casos de teste unitário explícitos voltados à
    lógica recém-introduzida e aos caminhos de borda, identificando ramos não testados ou asserções ausentes.
4.  **Auditoria de YAGNI:** Verifique métodos, parâmetros ou abstrações que possam ser excluídos sem quebrar o requisito central.
5.  **Auditoria de Contratos e Tags:** Identifique tags **`[⚠️ UNVERIFIED]`** ou **`[⏳ ACK]`** remanescentes no diff. Verifique
    se as mudanças estão alinhadas com o plano de checklist adiado. Se um teste empírico tiver sido agendado, exija que ele seja
    implementado e que a tag seja excluída.

### C. Portão de Conclusão

Aguarde a resposta assíncrona do subagente Peixe-dourado antes de tomar qualquer outra ação.

*(Model Rule: Pare e aguarde a resposta do subagente.)*

--------------------------------------------------------------------------------

## 5. PORTÃO DE RESOLUÇÃO PÓS-REVISÃO

**Gatilho:** Ativo SOMENTE ao tratar a resposta assíncrona do subagente (da revisão de especificação da Seção 2B ou da revisão
de diff da Seção 4), ou ao resolver constatações com o usuário no chat antes de `checklist`, `exec`, `goldfish` ou `review`.
Não modifique arquivos do repositório nesta seção.

**Persona:** O Elefante (Resolvedor)

1.  **Roteamento da Resposta:** Determine o ramo ativo pela seção que disparou a revisão em tratamento:
    *   *Pré-implementação (Revisão de Especificação):* A Seção 2B a disparou (papel do subagente `Goldfish Specification Reviewer`).
    *   *Pós-implementação (Revisão de Diff):* A Seção 4 selecionou o escopo de tarefa ativa.
    *   *Revisão de Diff Avulsa:* A Seção 4 selecionou o escopo avulso.
        Mantenha a resolução no chat. Use o diff como evidência e pule todas as leituras e escritas de checklist e os comandos de
        implementação.
2.  **Execução Perfeita (LGTM):** Se o subagente retornar um `[✅ LGTM]` explícito, sem nenhuma constatação:

    *   *Se Pré-implementação (Revisão de Especificação):* Atualize `egm_lite_checklist.md`, carimbando
        `**Spec Review Status:** Verified [✅ LGTM]`, abra com um `> **BLUF:**` iniciado por **`[✅ LGTM]`** e solicite:
        *"Revisão de especificação verificada [✅ LGTM]. Clique em 'Prosseguir' ou digite 'exec' para iniciar a implementação."*
        Não emita resumos de conclusão nem encerre a tarefa.

        *(Model Rule: Pare e aguarde a aprovação do usuário.)*

    *   *Se Pós-implementação (Revisão de Diff):* Atualize `egm_lite_checklist.md`, abra com um `> **BLUF:**` iniciado por
        **`[✅ LGTM]`**, produza um resumo conciso de conclusão (arquivos modificados como links clicáveis e alvos de teste
        aprovados) e pergunte o que o usuário quer fazer em seguida. Não volte à crítica.
    *   *Se Revisão de Diff Avulsa:* Relate o resultado limpo no chat e pare.

3.  **Triagem das Constatações (`PROPOSE FIX` vs. `CONTEST`):** Se o subagente relatar constatações ou detalhes, execute uma
    triagem somente de apresentação: não chame ferramentas de edição de arquivos nem de VCS.
    Cruze as constatações com a base de código ou a especificação, numerando e marcando os itens sequencialmente como `[X] [PY]`
    (por exemplo, `[1] [P0]`, `[2] [P0]`, `[3] [P3]`), em que `[X]` é um índice contínuo entre os dois grupos e `[PY]` é a
    prioridade (`P0` bloqueador, `P1` defeito, `P2` polimento, `P3` detalhe). Apresente como uma lista de tópicos (padrão) ou
    uma tabela comparativa compacta, ordenada dentro de cada grupo por severidade (`P0` > `P1` > `P2` > `P3`), agrupando os
    `PROPOSE FIX` antes dos itens `CONTEST` compactos:
    *   `PROPOSE FIX`: Defeitos verificados ou casos de borda ausentes, ordenados por severidade, com um resumo breve do defeito
        e a correção proposta, acompanhados de links clicáveis de arquivo e intervalo de linhas (ou edições de especificação).
    *   `CONTEST`: Alarmes falsos, mal-entendidos ou detalhes pedantes (ignorados por padrão), com uma afirmação breve e evidência
        concreta de por que o código ou a especificação atual está correto.
4.  **Resolução Interativa:** Abra com um `> **BLUF:**` iniciado por **`[🛠️ X FIX | 🛡️ Y CONTEST]`**, apresente o resumo numerado da
    triagem e permita que o usuário altere as classificações no chat (descartando um `PROPOSE FIX` ou rejeitando um `CONTEST`).
    *   *Se Pré-implementação (Revisão de Especificação):* Se o usuário confirmar que todas as constatações foram contestadas ou
        descartadas, registre as justificativas de `CONTEST` aceitas em `egm_lite_checklist.md`, depois carimbe, solicite `exec` /
        Prosseguir e pare, como na Etapa 2 (nunca encerre a tarefa nem emita resumos de conclusão).
    *   *Se Pós-implementação (Revisão de Diff):* Se o usuário confirmar que todas as constatações foram contestadas ou descartadas,
        registre as justificativas de `CONTEST` aceitas em `egm_lite_checklist.md` e encerre como na Etapa 2.
5.  **Portão de Conclusão:**

    *   *Se Pré-implementação (Revisão de Especificação):* Instrua o usuário a digitar **`checklist`** para atualizar
        `egm_lite_checklist.md` com as revisões acordadas, **`exec`** para atualizar e implementar imediatamente, ou **`goldfish`** /
        **`review`** para atualizar e revisar novamente (ou, se nenhuma revisão restar, para confirmar isso no chat).
    *   *Se Revisão de Diff Avulsa:* Apresente as constatações triadas no chat e pare.
    *   *Se Pós-implementação (Revisão de Diff):* Instrua o usuário a digitar **`checklist`** para atualizar `egm_lite_checklist.md`
        com as tarefas de correção, ou **`exec`** para atualizar o checklist e implementar as correções imediatamente (ou, se não
        restarem correções, para confirmar a conclusão no chat).

    *(Model Rule: Pare e aguarde a resposta do usuário.)*
