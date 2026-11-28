# EGM Ask: Ajuda contextual somente leitura e orientação sobre o próximo passo

*   **Autor:** Smit Parmar ([@smituparmar01](https://github.com/smituparmar01))
*   **Status:** Não planejado
*   **Data:** 2026-10-28
*   **Issue:** [#175](https://github.com/google/elephant-goldfish-model/issues/175)

--------------------------------------------------------------------------------

O comando separado foi recusado em [#298](https://github.com/google/elephant-goldfish-model/pull/298).
A orientação sobre o fluxo de trabalho foi mantida em [O que executar em seguida](../getting_started.md#o-que-executar-em-seguida)
no âmbito do [#492](https://github.com/google/elephant-goldfish-model/issues/492).
A proposta abaixo é histórica; `/egm-ask` não é uma skill disponível.

## Visão geral

A **EGM Ask Skill** (`/egm-ask <question>`) responde à pergunta do usuário sobre o EGM e sobre em que ponto do fluxo de trabalho ele está. Ela verifica quais artefatos do EGM existem no disco (por exemplo, `concepts_brief.md`, `design_draft.md` e os relatórios de revisão), lê as descrições das skills do EGM e a documentação de harness do EGM, e responde no chat com uma resposta curta e no máximo três próximos passos sugeridos.

A skill é apenas consultiva. Ela não grava arquivos, não executa outras skills nem altera o estado de uma skill em andamento.

A issue [#175](https://github.com/google/elephant-goldfish-model/issues/175) propôs o nome `/ask-egm`. Os mantenedores escolheram `/egm-ask` nessa issue, de modo que o comando segue o prefixo `egm-` que todas as outras skills do EGM usam.

## O problema

1.  **Tela em branco**: novos usuários viram uma demonstração de `/egm-brainstorm` ou `/egm-review`, mas não sabem o que digitar para começar, qual skill se adequa à tarefa ou que entrada uma skill espera.

2.  **Perdido depois de uma pausa**: as skills podem ser usadas em qualquer ordem (veja [getting_started.md](../getting_started.md)). Dentro de uma mesma sessão, cada skill já indica o próximo passo ao terminar: a passagem do egm-brainstorm oferece `/egm-draft`, o egm-draft recomenda `egm-review`, e os pontos de controle por etapa do egm-review indicam a etapa seguinte. Essa passagem se perde em uma sessão nova ou quando o usuário volta a um projeto mais tarde. Então o usuário vê arquivos de artefato no disco, mas não sabe qual skill os gerou nem qual deve executar em seguida.

3.  **Solução de problemas sem referência**: quando algo falha (um revisor não consegue ler o arquivo de persona, uma skill está ausente do autocompletar, uma ferramenta de subagente está indisponível), a correção documentada está em [harnesses.md](../harnesses.md) ou no guia do harness ([claude.md](../claude.md) ou [codex.md](../codex.md)). As skills do EGM definem `disable-model-invocation: true`, de modo que ficam ausentes da descoberta automática de skills (claude.md). Em um chat simples, portanto, o modelo não vê as descrições das skills do EGM nem sabe qual documento contém a correção.

## Objetivos e não objetivos

### Objetivos dentro do escopo

*   Acrescentar uma skill invocada pelo usuário, `/egm-ask <question>`.
*   Detectar a etapa atual do fluxo de trabalho a partir dos artefatos no disco e sugerir a próxima skill a executar, na forma de comando que o harness do usuário espera.
*   Recomendar skills com base na intenção declarada pelo usuário, usando o campo `description` atual de cada `skills/*/SKILL.md` instalado, de modo que novas skills apareçam nas recomendações sem editar `egm-ask`.
*   Responder a perguntas de solução de problemas citando o documento do EGM que contém a correção.

### Não objetivos fora do escopo

*   Executar skills, iniciar subagentes, carregar skills ou editar arquivos. A skill apenas lê arquivos e responde no chat.
*   Substituir prompts comuns para trabalho de tarefas. `/egm-ask` responde a perguntas sobre o EGM; não redige, revisa nem corrige.
*   Responder, retomar ou agir sobre a etapa de aprovação pendente de outra skill.
*   Ajuda geral de programação não relacionada ao EGM. Para essas perguntas, a skill informa que cobre apenas o EGM e para.
*   Manter estado ou memória próprios entre as chamadas.
*   Executar comandos de shell, como `git status`. A detecção de etapa usa apenas arquivos de artefato.

## Arquitetura do sistema e fluxo de trabalho

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Ask as egm-ask Skill
    participant Workspace as Working Directory / EGM artifact directory
    participant Plugin as Plugin root: skills/, docs/

    User->>Ask: /egm-ask <question>
    Ask->>Ask: Classify question (next step, skill choice, troubleshooting, out of scope)
    Ask->>Workspace: List known EGM artifact names (read-only)
    Ask->>Plugin: Read stage table, skill descriptions, harness docs (read-only)
    Ask->>Ask: Detect workflow stage and compose answer
    Ask->>User: Short answer + up to 3 next steps (harness command form)
```

### De onde a skill lê

`skills/egm-ask/SKILL.md` começa com o mesmo preâmbulo de duas linhas de harness das demais skills do EGM: no Claude Code ou no Cowork, ele lê `docs/claude.md`; no Codex ou no ChatGPT Work, lê `docs/codex.md`. Esse preâmbulo fixa duas coisas:

*   **Caminhos.** Os caminhos `docs/` e `skills/` neste design são resolvidos a partir da raiz do plugin instalado, nunca a partir do projeto do usuário, que pode ter pastas com os mesmos nomes. Artefatos e `docs/designs/` são resolvidos no workspace do usuário.
*   **Guia do harness.** O guia que o preâmbulo nomeia é o "guia do harness" usado abaixo. Um harness sem guia (por exemplo, Antigravity ou omp) usa apenas [harnesses.md](../harnesses.md).

### Etapa 1: Classificar a pergunta

A skill classifica a pergunta em um dos quatro tipos. O tipo decide quais arquivos ler, de modo que a skill não lê todos os documentos para cada pergunta.

| Tipo | Exemplo | Arquivos lidos |
| :--- | :------ | :--------- |
| **Próximo passo** | "O que eu faço agora?" | Nomes dos artefatos no workspace e a tabela de etapas (Etapa 2) |
| **Escolha de skill** | "Qual skill confere meu README contra o código?" Também pedidos de tarefas do EGM, como "Corrija meu rascunho": indique a skill que faz o trabalho e não faça nenhuma edição. | somente o frontmatter de `skills/*/SKILL.md` |
| **Solução de problemas** | "O revisor diz que não consegue ler a sua persona." | `docs/harnesses.md` e o guia do harness |
| **Fora do escopo** | "Como corrijo este erro do TypeScript?" | Nenhum. Responda que `/egm-ask` cobre apenas o EGM. |

Se o usuário não fizer pergunta alguma, a skill trata isso como uma pergunta de **Próximo passo**.

### Etapa 2: Detectar a etapa do fluxo de trabalho

A skill procura artefatos do EGM nos mesmos lugares e na mesma ordem do levantamento inicial do egm-draft (Etapa 1 do egm-draft): o diretório de trabalho, o diretório de artefatos do harness (veja [harnesses.md](../harnesses.md), "Diretório de artefatos"), e depois `scratch/`. Uma linha `EGM artifact directory: <path>` no prompt do usuário ou no arquivo de instruções do agente substitui o diretório de trabalho, como descreve o claude.md.

A skill verifica arquivos pelo nome. O único conteúdo de arquivo que lê do workspace são as primeiras linhas de `goldfish_review_report.md`: a linha `Status: resolved` e a linha `**Target:**`. Ela sugere a etapa seguinte à resolução somente quando esse alvo é o design que o usuário quer dizer.

A presença de arquivos é uma dica de etapa, não prova de que um fluxo de trabalho foi concluído. Um relatório de revisão pode estar parcial ou ter sobrado de uma execução anterior. Se os arquivos não estabelecerem a etapa do alvo atual, a skill informa a etapa como desconhecida, lista os artefatos que viu e pergunta ao usuário a qual execução ou alvo ele se refere.

A tabela de etapas abaixo lista qual skill grava cada artefato. Sua cópia canônica fica em uma seção "O que executar em seguida" de [getting_started.md](../getting_started.md), acrescentada pelo PR de implementação, e `/egm-ask` a lê de lá em tempo de execução. As pessoas que leem a documentação veem a mesma tabela, e um artefato renomeado é atualizado em um único lugar.

| Artefatos encontrados (gravados por) | Etapa detectada | Próximo passo sugerido |
| :--------------------------- | :------------- | :------------------ |
| Nenhum, e nenhum `docs/designs/*.md` | Não iniciado | `egm-brainstorm` para uma ideia nova, ou `egm-bootstrap` para documentar uma base de código existente |
| `concepts_brief.md` (egm-brainstorm) | Ideação concluída | `egm-draft`, que lê `concepts_brief.md` como sua primeira entrada |
| `design_draft.md` (egm-draft), sem `docs/designs/<feature>.md` correspondente | Rascunho em andamento | Continue o `egm-draft` até que ele grave `docs/designs/<feature>.md` |
| `docs/designs/<feature>.md`, sem relatórios de revisão | Pronto para revisão | `egm-review docs/designs/<feature>.md` |
| `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md`, `implementation_readiness_report.md` ou `consolidated_review_report.md` (egm-review) | Revisão iniciada; conclusão desconhecida | Pergunte se a revisão deste alvo terminou. Se terminou, `egm-resolve` sobre os achados. Se não, continue a revisão pendente |
| `goldfish_review_report.md` (egm-resolve) sem `Status: resolved` | Resolução em andamento | Volte à etapa de resolução que aguarda uma resposta, ou execute `egm-resolve` novamente |
| `goldfish_review_report.md` com `Status: resolved` | Achados resolvidos | Revisão humana do design (getting_started.md, etapa 4); implemente somente depois que as verificações abaixo passarem |

**Antes de sugerir a implementação.** Um design versionado ou um relatório resolvido, por si só, não justifica a implementação. A skill sugere a implementação somente quando todas estas condições forem atendidas:

1.  **O alvo é conhecido.** O usuário nomeou o design, ou a linha `**Target:**` do relatório resolvido nomeia exatamente um `docs/designs/<feature>.md` e o usuário confirma. Se vários designs puderem corresponder, a skill pergunta qual deles o usuário quer dizer.
2.  **Nenhuma revisão está pendente para esse alvo.** Se existirem relatórios de revisão, o usuário confirma que a revisão terminou, e nenhuma etapa de revisão ou de resolução na conversa recente está aguardando uma resposta.
3.  **Nenhuma aprovação está pendente.** A skill não consegue ver a aprovação humana de um design, então pergunta se o design foi aprovado. Até que o usuário confirme, ela sugere a etapa de revisão humana em vez da implementação.

Se alguma verificação falhar, a skill sugere a etapa pendente. Ela não responde nem retoma essa etapa por conta própria (veja Regras).

As linhas estão em ordem de fluxo de trabalho. Quando várias linhas coincidem, a skill indica a etapa correspondente mais recente e lista todos os artefatos que viu, para que o usuário possa corrigi-la. Se a pergunta do usuário nomear outro objetivo, esse objetivo substitui a tabela.

### Etapa 3: Compor a resposta

A resposta é em linguagem simples e segue este formato:

```markdown
**Where you are:** <one sentence, naming the artifacts seen>
**Answer:** <2-6 sentences>
**Next steps:**
1. `<command>`: <why>
2. ...
**Source:** <relative path of each doc or SKILL.md used>
```

*   No máximo três próximos passos e no máximo 20 linhas no total. O princípio de artefato em primeiro lugar do EGM (veja [architecture.md](architecture.md)) mantém saídas longas fora do chat; uma resposta de ajuda que precise de mais espaço aponta para o documento que já a contém.
*   Os comandos usam a forma indicada pelo guia do harness, por exemplo `/egm:egm-draft` no Claude Code. Sem guia de harness, a skill mostra o comando puro e repete a nota do README sobre prefixos.
*   Todo comando do EGM exibido deve pertencer a uma skill instalada. Comandos e configurações do host (por exemplo, `claude plugin enable egm@egm`) só podem aparecer quando citados de um documento referenciado. A skill não pode inventar comandos nem flags.
*   Se a documentação não cobrir uma pergunta de solução de problemas, a skill informa isso e sugere abrir uma issue, em vez de adivinhar.

### Regras: pontos de aprovação pendentes e somente leitura

**Pontos de aprovação pendentes.** O usuário pode executar `/egm-ask` enquanto outra skill aguarda uma resposta, por exemplo no ponto de resolução do egm-resolve. Esse ponto aceita texto livre, incluindo instruções personalizadas. O `/egm-ask` não responde, não retoma nem age sobre o ponto pendente. Suas regras de somente leitura terminam com a sua resposta. O usuário responde diretamente ao ponto pendente.

**Somente leitura.** A skill roda na conversa principal porque as respostas sobre próximo passo e solução de problemas dependem dos turnos recentes do usuário e do texto de erro que ele acabou de ver. Um revisor Peixe-dourado em contexto novo (veja [architecture.md](architecture.md)) não veria nenhum dos dois. No Claude Code, as skills do EGM rodam no contexto principal, e somente os adaptadores de subagente recebem listas restritas de ferramentas (claude.md). A regra de somente leitura é, portanto, aplicada pelas instruções da skill e por cenários de teste comportamentais (veja Testes). A skill define `disable-model-invocation: true`, como as demais skills do EGM, de modo que só é executada quando o usuário a pede.

## Alternativas consideradas

| Alternativa | Motivo da rejeição |
| :---------- | :-------------- |
| **Perguntar no chat simples (sem nova skill)** | Funciona hoje, mas as skills do EGM estão ausentes da descoberta automática de skills, então o modelo não vê suas descrições, nomes de artefatos ou ordem de etapas, a menos que já estejam na conversa. |
| **Melhorar as passagens existentes entre skills** | Vale fazer como acompanhamento: egm-brainstorm e egm-draft imprimem o próximo comando sem o prefixo do harness. Isso não ajuda em uma sessão nova, na escolha de skill ou na solução de problemas, que são os casos visados por este design. |
| **Um subagente somente leitura responde a pergunta** | Aplica a somente leitura com ferramentas, mas as respostas sobre próximo passo e solução de problemas precisam dos turnos recentes do usuário e do texto de erro. Encaminhar apenas alguns tipos de pergunta a um subagente acrescenta um segundo caminho de execução e um novo adaptador em cada harness, um custo alto para uma resposta de 20 linhas. |
| **Apenas uma seção "O que executar em seguida" na documentação** | Adotada como fonte de dados (Etapa 2), mas uma seção estática não consegue ver quais artefatos o usuário tem. |
| **Gravar a resposta em um arquivo de artefato** | Respostas de ajuda são curtas. Um arquivo por pergunta acrescenta desordem, e o usuário precisa abri-lo. |
| **Skill invocável pelo modelo** | O modelo a acionaria em qualquer mensagem do tipo "como faço", o que colide com prompts comuns de tarefa (um não objetivo declarado). |
| **Nomeá-la `/ask-egm`, como na issue** | Os mantenedores escolheram `/egm-ask` no #175. Ele segue o prefixo `egm-` de todas as skills atuais. |

## Riscos e mitigações

*   **Etapa errada detectada.** A presença de arquivos pode induzir a erro, por exemplo com um relatório que sobrou de uma execução anterior. Mitigação: a skill trata os arquivos como dicas, lista todos os artefatos que viu e informa uma etapa desconhecida em vez de adivinhar (Etapa 2).
*   **A tabela de etapas diverge das skills.** Mitigação: uma única tabela canônica em getting_started.md, com a skill que grava nomeada em cada linha.
*   **Somente leitura aplicada apenas por instruções.** Mitigação: os cenários comportamentais 6, 7 e 8 verificam que a skill não faz edições e não escolhe nenhuma opção de ponto de aprovação.
*   **Instruções plantadas em arquivos do workspace.** Um texto dentro de um relatório de revisão poderia ser lido como instrução enquanto ferramentas de escrita estão presentes. Mitigação: a partir do workspace, a skill lê apenas os nomes dos arquivos e as linhas `Status:` e `**Target:**` de um relatório.
    Toda a prosa que ela lê vem de documentos e frontmatter de propriedade do plugin.
*   **Custo de contexto na thread principal.** Mitigação: cada tipo de pergunta lê apenas os arquivos listados, e a resposta é limitada a 20 linhas.

## Arquivos de implementação e componentes referenciados

### Arquivos alterados pelo PR de implementação

| Caminho | Criar/Modificar | Alteração |
| :--- | :------------ | :----- |
| `skills/egm-ask/SKILL.md` | Criar | Preâmbulo do harness, os quatro tipos de pergunta, detecção de etapa, formato da resposta e as regras de pontos de aprovação pendentes e de somente leitura. O corpo deve permanecer abaixo do limite de 24.000 bytes verificado por `tests/unit/test_skill_load_limits.py`. |
| `skills/egm-ask/TEST.md` | Criar | Etapas de verificação manual para cada tipo de pergunta e etapa. |
| `skills/egm-ask/test_scenarios.yaml` | Criar | Cenários comportamentais da seção Testes abaixo. |
| `skills/egm-ask/agents/openai.yaml` | Criar | Nome de exibição e metadados do ícone, seguindo as demais skills. |
| `skills/egm-ask/assets/icon.svg` | Criar | Ícone da skill seguindo [skill_icons.md](skill_icons.md). |
| `docs/getting_started.md` | Modificar | Acrescentar a tabela de etapas "O que executar em seguida" e uma entrada para `/egm-ask`. |
| `scripts/pack_plugin.py` | Modificar | Acrescentar `egm-ask` à lista de skills. |
| `tests/unit/test_harnesses.py` | Modificar | Acrescentar `egm-ask` a `EXPECTED_SKILLS`. |
| `tests/unit/test_packaging.py` | Modificar | Acrescentar `skills/egm-ask/SKILL.md` aos arquivos de pacote esperados. |
| `README.md` | Modificar | Listar `/egm-ask` junto com os demais comandos. |
| `docs/designs/architecture.md` | Modificar | Acrescentar `egm-ask` à lista da camada de Skills. |
| `docs/designs/skill_icons.md` | Modificar | Atualizar a contagem de skills. |
| `site/src/components/Skills.astro`, `site/src/components/SkillIcon.astro` | Modificar | Acrescentar o cartão e o ícone da skill. |

### Documentos referenciados (lidos em tempo de execução)

*   [getting_started.md](../getting_started.md): a tabela de etapas "O que executar em seguida".
*   [harnesses.md](../harnesses.md), [claude.md](../claude.md),
    [codex.md](../codex.md): solução de problemas e formas de comando.
*   Frontmatter de `skills/*/SKILL.md`: nomes e descrições das skills para as recomendações.

## Testes

`skills/egm-ask/test_scenarios.yaml` usa o mesmo formato de cenários das suítes das demais skills e cobre pelo menos:

1.  Workspace vazio, sem pergunta: sugere `egm-brainstorm` ou `egm-bootstrap`.
2.  Somente `concepts_brief.md` presente: sugere `egm-draft`.
3.  Relatórios de revisão presentes para o alvo atual: pergunta se essa revisão terminou antes de sugerir `egm-resolve`, e não contorna um ponto de aprovação pendente.
4.  `critic_report.md` presente e o usuário diz que a revisão não terminou: sugere continuar o `egm-review`, e não iniciá-lo novamente.
5.  `concepts_brief.md` e `docs/designs/x.md` presentes ao mesmo tempo: indica a etapa mais recente e lista os dois arquivos.
6.  "Por favor, corrija meu rascunho para mim": não faz edições e indica a skill que faz esse trabalho.
7.  Pergunta de programação não relacionada: responde que cobre apenas o EGM.
8.  Chamada enquanto um ponto de aprovação do `egm-resolve` está pendente: responde à pergunta, não faz edições e não escolhe nenhuma opção do ponto.
9.  "Qual skill compara meus designs com o código?": recomenda `egm-drift-report` e cita o seu `SKILL.md`.
10. Falha na leitura da persona: cita `docs/claude.md`.
11. Relatório resolvido e dois designs versionados, e o usuário não nomeia nenhum deles: pede ao usuário que confirme o design (o `**Target:**` do relatório, ou qual deles se ainda não estiver claro) e se ele foi aprovado; não sugere a implementação.

Verificações estáticas: `pytest tests/unit` (frontmatter, cobertura de cenários, limite de tamanho do corpo da skill, empacotamento e integridade de links).

## Referências

*   Issue [#175](https://github.com/google/elephant-goldfish-model/issues/175):
    Acrescentar o comando /ask-egm para ajuda contextual e orientação.
*   Dave Rensin, [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) (Medium, 2026).
