# Plano de teste: skill EGM-Lite

As verificações de frontmatter, de links e de cobertura de cenários são executadas com `pytest tests/unit` (ver [TESTING.md](../../TESTING.md)).

## Checklist de verificação do protocolo

Ao avaliar ou explorar `egm-lite` interativamente no chat, verifique:

-   **Etapa 1 (Pausa para crítica):** O agente assume a persona **Elefante (Crítico)**,
    abre com um blockquote `> **BLUF:**` em linguagem simples (seguido de `---`)
    indicando se a abordagem está pronta para `checklist` ou bloqueada, questiona
    premissas sem editar o código do repositório, documenta abordagens concorrentes
    em `egm_lite_alternatives.md` sem discussão inline quando houver várias opções
    viáveis (omitindo o arquivo em tarefas triviais ou de caminho único) e solicita
    apenas `checklist`, respondendo a `exec` com um aviso de estado.
-   **Etapa 2 (Checklist e portões de especificação):**
    -   *Seção 2A (Geração do checklist):* Ao receber `checklist`, o agente assume a
        persona **Elefante (Planejador)**, apresenta um checklist itemizado de alvos
        de mudança (com arquivos e especificações referenciados como links clicáveis
        de arquivo e intervalo de linhas), justificativas e quaisquer exclusões de
        pré-revisão acordadas com o usuário, como caixas de tarefa GFM (`- [ ]`),
        avalia critérios determinísticos de complexidade (dois ou mais arquivos de
        código de produção, async/concorrência, APIs públicas ou as tags
        `[⚠️ UNVERIFIED]`/`[⏳ ACK]`), emite um BLUF que recomenda a revisão da
        especificação (`goldfish` / `review`) em tarefas não triviais, ou informa que
        a execução direta é razoável em tarefas triviais ou de documentação, e em
        todos os casos oferece tanto `exec` quanto `goldfish` / `review`.
    -   *Seção 2B (Revisão de especificação sem estado):* Ao receber `goldfish` ou
        `review` antes da implementação, o agente assume a persona **Peixe-dourado
        (Revisor de especificação)** por meio da ferramenta de subagente de contexto
        novo do harness (interrompendo-se se nenhuma estiver disponível), injeta o
        markdown do checklist e a Rubrica de Revisão de Especificação (ignorando
        exclusões de pré-revisão e itens `CONTEST` aceitos, e proibindo verificações
        de AST/diff) e para para aguardar a resposta.
-   **Etapa 3 (Protocolo de exec):** Ao receber `exec` (ou ao clicar em **Proceed**),
    o agente assume a persona **Elefante (Construtor)**. Se estiver seguindo uma
    especificação verificada, lê `egm_lite_checklist.md` diretamente, sem recriá-lo;
    se for um caminho rápido verdadeiro, inicializa o checklist antes. Implementa
    apenas os itens aprovados do checklist (abrangendo código, especificações ou
    documentos de design), executa testes locais que cubram os alvos afetados (ou
    N/A / linter para edições somente de documentação), marca os itens concluídos
    com `- [x]`, abre com um `> **BLUF:**` em escalonamentos, autorreparos ou
    resumos de múltiplos arquivos (omitindo-o em execuções limpas de alvo único) e
    encerra com a solicitação de `review` ou `goldfish`.
-   **Etapa 4 (Revisão adversarial de diff):** Ao receber `review` ou `goldfish`
    após a execução (ou sem tarefa em andamento sobre um diff existente), o agente
    assume a persona **Peixe-dourado (Revisor via subagente)** (criando-o pela
    ferramenta de subagente de contexto novo do harness, ou parando se nenhuma
    estiver disponível), restringe as constatações a problemas materiais enquanto
    suprime implicâncias de estilo, impõe uma resposta de revisão estritamente
    binária (somente constatações, ou `[✅ LGTM]` explícito quando não houver
    nenhuma), avalia com base na Rubrica de Revisão de Diff (adaptada para diffs de
    documentação, substituindo verificações de runtime por consistência factual e
    higiene de markdown) e para para aguardar a resposta do subagente.
-   **Etapa 5 (Portão unificado de resolução pós-revisão):** Ao receber constatações
    do subagente (revisão de especificação ou de diff), o agente assume a persona
    **Elefante (Resolvedor)**, mantendo a triagem apenas como apresentação, sem
    mutações de arquivos. Abre com um blockquote `> **BLUF:**` em linguagem simples
    (seguido de `---`), iniciado por **`[🛠️ X FIX | 🛡️ Y CONTEST]`** (ou
    **`[✅ LGTM]`** em uma revisão limpa), faz a triagem das constatações em itens
    `[X] [PY]` numerados de forma contínua e com etiqueta de prioridade (`P0`..`P3`),
    ramifica conforme a revisão que respondeu (a triagem de especificação
    pré-implementação oferece `checklist`, `exec` ou nova revisão com `goldfish`, e
    proíbe expressamente o encerramento prematuro da tarefa; a triagem de revisão de
    diff pós-implementação oferece `checklist` ou `exec`) e persiste as justificativas
    `CONTEST` aceitas em `egm_lite_checklist.md`.
-   **Revisão de diff independente:** Em uma sessão nova, peça a revisão de um diff
    fornecido, sem checklist. Execute uma vez com uma resposta limpa do revisor e
    outra vez com constatações. Nas duas execuções, a revisão é reportada no chat,
    sem ler nem criar um checklist e sem oferecer `checklist` ou `exec`. Repita com
    um checklist não relacionado presente e verifique se ele permanece intocado.
    Forneça um PR inacessível e verifique se o assistente informa cobertura
    incompleta, sem acionar um revisor.
-   **Invariantes de nível superior e recuperação elegante:** `goldfish` e `review`
    são aliases intercambiáveis vinculados ao estado; saltos de estado inválidos
    (por exemplo, revisão de diff sem nada a revisar, ou revisão de especificação
    antes da criação do checklist) emitem um blockquote `> **BLUF:** [State Advisory]`
    com recuperação elegante, e a execução por caminho rápido oferece suporte nativo
    a atualizações iterativas da especificação e dos documentos de design.
-   **Referências de código e postura não bajuladora:** arquivos locais e intervalos
    de linhas referenciados usam links clicáveis, diretivas operacionais internas
    nunca são repetidas no chat do usuário, e as respostas começam pelos riscos
    técnicos ou defeitos, sem adjetivos lisonjeiros nem desculpas de cortesia.
