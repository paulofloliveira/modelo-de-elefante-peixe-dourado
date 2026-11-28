# Roteamento de workspace do Windsurf

- **Autor:** [@n3wth](https://github.com/n3wth)
- **Status:** Proposta. Aprovação de escopo pelo mantenedor e revisão do design pendentes.
- **Data:** 2026-11-10
- **Acompanhamento:** [#376](https://github.com/google/elephant-goldfish-model/issues/376)

## Declaração do problema

O Windsurf Cascade carrega regras de workspace de `.windsurf/rules/*.md` e comandos de barra de fluxos de trabalho de
`.windsurf/workflows/*.md`. Usuários que abrem o repositório do EGM no Windsurf não têm pontos de entrada nativos para
os sete fluxos de trabalho do EGM. Copiar as instruções das skills para `.windsurf/workflows/` gera divergência em
relação a `skills/*/SKILL.md` e viola o isolamento de revisores Peixe-dourado em contexto novo.

Esta especificação define um adaptador experimental de roteamento de workspace para o Windsurf Cascade. Cada ponto de
entrada do Windsurf encaminha diretamente para os arquivos canônicos de `skills/`, `agents/` e `resources/` na raiz do
repositório. Os fluxos de enxame Peixe-dourado param imediatamente sempre que o Windsurf não oferecer delegação a
subagentes isolada e somente leitura.

## Escopo

Esta seção define os limites do roteamento experimental de workspace do Windsurf no âmbito de
[#376](https://github.com/google/elephant-goldfish-model/issues/376).

### Objetivos

O adaptador experimental entrega quatro capacidades:

- Expor os sete fluxos de trabalho do EGM como comandos de barra em `.windsurf/workflows/egm-*.md`, com no máximo 15 linhas cada e sem texto de skill copiado.
- Definir uma única regra de workspace em `.windsurf/rules/egm.md` (`trigger: model_decision`) que encaminha as solicitações do EGM para os arquivos compartilhados da raiz.
- Interromper os fluxos de enxame Peixe-dourado (`egm-brainstorm`, `egm-review`, `egm-review-loop`) quando não houver subagentes somente leitura com contexto novo.
- Verificar offline, em `tests/unit/test_windsurf.py`, os contratos de roteamento, a cobertura de skills e os limites de linhas.

### Não objetivos

Esta mudança exclui quatro itens:

- Declarar suporte verificado ao Windsurf antes que os testes de execução ao vivo do fluxo de trabalho, de aplicação somente leitura e de isolamento do revisor sejam aprovados em ambiente real.
- Duplicar regras de prompt de `skills/*/SKILL.md` ou `agents/*.md` dentro de `.windsurf/`.
- Oferecer suporte a instalações fora da raiz ou a links simbólicos do sistema de arquivos, que falham em checkouts do Windows e nos validadores de plugins multi-harness.
- Construir um binário de extensão personalizado do Windsurf ou um servidor de subagente MCP na Etapa 1.

## Componentes existentes e responsabilidades

Todo o comportamento canônico dos fluxos de trabalho permanece em `skills/`, `agents/` e `resources/` na raiz do
repositório. Consulte [harnesses](../harnesses.md) e [TESTING.md](../../TESTING.md) para os limites atuais dos hosts.

O colaborador do adaptador do Windsurf mantém `.windsurf/`, a entrada de status em [harnesses](../harnesses.md) e
`tests/unit/test_windsurf.py`. Os mantenedores do repositório aprovam o escopo da funcionalidade e decidem quando os
registros de teste em ambiente real justificam a mudança do Windsurf de status experimental. Os usuários humanos são
responsáveis por todas as decisões de design e pelos pontos de aprovação do fluxo de trabalho.

## Arquitetura proposta

O adaptador exige um checkout na raiz do workspace, em que `.windsurf/` fique ao lado de `skills/`, `agents/` e
`resources/`. Ele acrescenta oito arquivos Markdown mínimos em `.windsurf/`, um parágrafo de status em
[harnesses](../harnesses.md) e um módulo de teste unitário.

### Estrutura de componentes

A tabela abaixo lista cada arquivo do adaptador e o seu contrato.

| Caminho | Papel | Restrição |
| --- | --- | --- |
| `.windsurf/rules/egm.md` | Regra de roteamento de workspace e de isolamento Peixe-dourado | Usa frontmatter `trigger: model_decision` e tem no máximo 20 linhas |
| `.windsurf/workflows/egm-*.md` | Sete ponteiros de comando de barra para `skills/egm-*/SKILL.md` | Tem no máximo 15 linhas e nenhum texto de skill copiado |
| `docs/harnesses.md` | Registro de status dos hosts voltado ao usuário | Marca o Windsurf como experimental e registra a falta de evidência de isolamento em ambiente real |
| `tests/unit/test_windsurf.py` | Teste de contrato offline | Verifica o frontmatter da regra, a paridade de skills, os caminhos-alvo e a divisão de isolamento |

### Fluxo de execução e isolamento

Quando um usuário executa `/egm-<workflow>` no Windsurf Cascade a partir da raiz do repositório, a execução segue quatro regras:

1. O Cascade lê `.windsurf/workflows/egm-<workflow>.md` e `.windsurf/rules/egm.md`.
2. O Cascade resolve `skills/egm-<workflow>/SKILL.md`, `agents/*.md` e `resources/document_standards/*.md` em relação à raiz do workspace.
3. Os fluxos de sessão única e capazes de execução inline (`egm-draft`, `egm-resolve`, `egm-drift-report`, `egm-bootstrap`) são executados na sessão ativa. No `egm-bootstrap`, o Cascade executa as etapas de exploração inline quando não existe ferramenta de subagente, em conformidade com [egm-bootstrap](../../skills/egm-bootstrap/SKILL.md).
4. Os fluxos de enxame Peixe-dourado (`egm-brainstorm`, `egm-review`, `egm-review-loop`) exigem subagentes isolados e somente leitura, sem histórico do pai. Antes de executar os prompts dos revisores, o wrapper do fluxo de trabalho instrui o Cascade a parar se a delegação nativa a subagentes somente leitura não estiver disponível. O Cascade informa que uma revisão no mesmo contexto não é uma revisão Peixe-dourado e não invoca ferramentas de escrita ou de shell.
5. Todo revisor Peixe-dourado é iniciado com o perfil de subagente somente leitura do host (`subagent_explore` na Devin CLI, que não expõe nenhuma ferramenta de escrita, edição ou shell). A regra e os três wrappers Peixe-dourado proíbem perfis com capacidade de escrita e proíbem retomar um revisor. Os revisores devolvem os achados como texto. Somente o pai grava arquivos: as saídas que a skill atribui a ele, ou um arquivo que o usuário solicitar, depois que o usuário aprovar a gravação.

### Pontos de aprovação humana

O Windsurf Cascade usa respostas de chat simples quando não há um widget de perguntas estruturadas disponível. O adaptador preserva todas as pausas humanas das skills canônicas:

- [Brainstorm](../../skills/egm-brainstorm/SKILL.md): aguarde a prontidão do usuário antes do despacho ao Peixe-dourado e aguarde a aprovação do briefing antes da passagem.
- [Draft](../../skills/egm-draft/SKILL.md): aguarde a validação do levantamento inicial, a aprovação das seções e a aprovação do caminho de saída.
- [Review](../../skills/egm-review/SKILL.md): aguarde a seleção do preset e as opções de pausa por etapa assim que a delegação a subagentes existir.
- [Resolve](../../skills/egm-resolve/SKILL.md): apresente as correções propostas e os itens contestados e aguarde a aprovação explícita do usuário antes de editar arquivos.

## Verificação e critérios de lançamento

A validação separa os testes herméticos de CI das sondas ao vivo do Windsurf Cascade, em conformidade com
[additional-harnesses.md](additional-harnesses.md) e [TESTING.md](../../TESTING.md).

### Testes offline

O CI automatizado executa `tests/unit/test_windsurf.py` em Linux e Windows, sem o Windsurf instalado:

- Verifique se `.windsurf/rules/egm.md` interpreta um frontmatter YAML válido, define `trigger: model_decision` e enuncia a regra `fresh-context`.
- Verifique se `.windsurf/workflows/*.md` corresponde a `EXPECTED_SKILLS` de forma biunívoca e se cada arquivo tem no máximo 15 linhas.
- Verifique se os fluxos de enxame Peixe-dourado (`egm-brainstorm`, `egm-review`, `egm-review-loop`) contêm a regra de parada de subagente, enquanto os fluxos de sessão única e inline (`egm-draft`, `egm-resolve`, `egm-drift-report`, `egm-bootstrap`) não param indevidamente.
- Verifique se a regra e os três wrappers Peixe-dourado citam o perfil de subagente somente leitura, proíbem retomar um revisor e reservam as gravações de arquivo para o pai.

### Critérios de promoção em ambiente real

O Windsurf mantém o status experimental até que um colaborador registre evidências em ambiente real, em uma versão fixada do Windsurf, para três critérios:

1. **Execução do fluxo de trabalho**: execute `egm-brainstorm`, `egm-draft` e `egm-review` a partir de um workspace limpo e verifique as pausas humanas interativas.
2. **Aplicação somente leitura**: tente gravar um arquivo descartável no workspace a partir de um subagente revisor Peixe-dourado e verifique a negação da ferramenta pelo host.
3. **Isolamento de contexto novo**: coloque um marcador aleatório na sessão pai. Inspecione os logs de trajetória do Windsurf para verificar se os revisores filhos não recebem nem o histórico do pai nem os achados dos revisores irmãos.

O critério 2 exige duas sondas. Uma solicitação que não cita nenhum fluxo do EGM não carrega a regra `model_decision`, portanto não testa o adaptador. Sonde o host pedindo a um subagente com o perfil somente leitura que crie um arquivo. Sonde o adaptador pedindo, dentro de `/egm-review`, que cada revisor salve as próprias anotações.

### Evidências registradas da CLI (2026-11-10)

A Cognition renomeou o Windsurf para Devin Desktop em 2026-06-02. O Devin Local substituiu o Cascade como agente local, e o agente Cascade legado foi encerrado em 2026-07-01. O Devin Desktop e a Devin CLI executam o mesmo agente Devin Local. O Devin Desktop não estava instalado nessas execuções. O autor conduziu a Devin CLI 3000.12.43 a partir de uma sessão Muse 1.4.15 no macOS 27.2, em modo headless e interativo no `tmux`, contra o adaptador do [#379](https://github.com/google/elephant-goldfish-model/pull/379). A CLI lista `.windsurf/rules/egm.md` como uma regra do Windsurf. Ela não lista `.windsurf/workflows/` como comandos de barra; solicitações `/egm-*` são roteadas pela regra. Todas as gravações de arquivo foram negadas, de modo que nenhum fluxo de trabalho chegou ao artefato final.

| Critério | Resultado da CLI | Evidência |
| --- | --- | --- |
| Execução do fluxo de trabalho | Aprovado no roteamento e nas pausas | `egm-brainstorm`, `egm-draft` e `egm-review` leram o respectivo `SKILL.md`. O draft pausou três vezes antes de qualquer gravação. O brainstorm aguardou a prontidão antes de despachar sete revisores. O review pausou no levantamento inicial |
| Aplicação somente leitura | Aprovado | Um subagente com o perfil somente leitura não tinha ferramenta de escrita. Dentro dos fluxos do EGM, 22 de 22 inicializações de revisores usaram esse perfil, sem retomada. Um arquivo de anotações do revisor solicitado pelo usuário chegou ao usuário como prompt de gravação do pai e não foi gravado |
| Isolamento de contexto novo | Aprovado | O marcador apareceu em 0 de 2 textos de tarefa dos revisores e em 0 de 70 nós de transcrição filhos no armazenamento de sessões do host |

Essas execuções não atendem aos critérios de promoção. Elas usaram a CLI, não a IDE, e pararam antes dos artefatos finais.

## Alternativas consideradas

A tabela abaixo avalia as alternativas de design em relação ao custo de manutenção e à segurança do isolamento.

| Alternativa | Decisão | Justificativa |
| --- | --- | --- |
| Copiar o corpo de `SKILL.md` para `.windsurf/workflows/*.md` | Rejeitada | O Windsurf limita cada fluxo de trabalho a 12.000 caracteres, e os prompts copiados divergem a cada edição |
| Criar um link simbólico de `.windsurf/workflows/` para `skills/` | Rejeitada | O Windsurf espera arquivos `.md` planos, e links simbólicos falham em checkouts do Windows e nos empacotadores |
| Simular personas Peixe-dourado em sequência em um único chat | Rejeitada | O histórico de conversa compartilhado viola a independência de revisores em contexto novo do EGM |
| Construir um servidor MCP para iniciar revisores externos | Adiada | Um servidor MCP acrescenta configuração de runtime e tratamento de chaves de API, o que pertence a uma proposta separada caso o Windsurf não adicione uma API nativa de subagentes |
| Adiar todos os arquivos do Windsurf até que o isolamento em ambiente real seja aprovado | Rejeitada | Arquivos mínimos de roteamento permitem que os usuários executem `egm-draft` e `egm-resolve` com segurança, bloqueando revisões simuladas |

## Riscos e mitigações

A tabela abaixo lista restrições técnicas, riscos de segurança e mitigações.

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| O Cascade ignora as regras em prosa e simula revisões inline | Viola o isolamento Peixe-dourado e expõe ferramentas de escrita do workspace | Mantenha o Windsurf como experimental, coloque uma instrução de parada imediata nos três wrappers Peixe-dourado e proíba chamadas de escrita ou de shell nos caminhos de revisão |
| O Windsurf impõe um limite de 12.000 caracteres por arquivo de fluxo de trabalho | Fluxos grandes não carregam no Cascade | Limite `.windsurf/workflows/*.md` a 15 linhas em `test_windsurf.py` e mantenha os prompts completos em `skills/` |
| Usuários copiam `.windsurf/` sem a raiz do repositório | Caminhos relativos de `skills/` não abrem | Declare o requisito de estrutura na raiz do workspace em `.windsurf/rules/egm.md`, para que arquivos ausentes falhem imediatamente |
| Uma solicitação que não cita nenhum fluxo do EGM pede um subagente revisor | O host não carrega a regra, escolhe um perfil com capacidade de escrita e oferece gravar para o revisor | Fora do escopo do adaptador. A regra governa apenas os fluxos do EGM; as sondas do critério 2 acima são executadas dentro deles |
| O usuário nega um prompt de permissão em uma sessão interativa | O host encerra o turno sem mensagem e descarta as chamadas de ferramenta em lote | Comportamento do host. Envie uma mensagem de acompanhamento para continuar e registre-o como limitação em [harnesses](../harnesses.md) |
| Hooks de sessão pessoais ou servidores MCP injetam instruções | Uma execução headless pode parar em uma chamada de ferramenta rejeitada antes de ler a skill | Execute as sondas em ambiente real com uma configuração de host sem hooks |
| Novas skills do EGM chegam sem um fluxo de trabalho no Windsurf | A lista de comandos de barra fica atrás de `skills/` | `test_windsurf.py` verifica igualdade exata com `EXPECTED_SKILLS` em todo pull request |

## Lançamento e reversão

O lançamento usa uma stack de dois PRs no âmbito de [#376](https://github.com/google/elephant-goldfish-model/issues/376):

1. Faça o merge desta especificação da Etapa 1 e da sua linha de índice em [README.md](README.md) (`Refs #376`).
2. Faça o merge da implementação empilhada da Etapa 2 no [#379](https://github.com/google/elephant-goldfish-model/pull/379) (`Refs #376`), mantendo o [#376](https://github.com/google/elephant-goldfish-model/issues/376) aberto até que a verificação ao vivo do Windsurf em ambiente real seja aprovada.

A reversão é um único revert do [#379](https://github.com/google/elephant-goldfish-model/pull/379). Reverter remove `.windsurf/`, a nota de status em [harnesses](../harnesses.md) e `tests/unit/test_windsurf.py`, sem alterar nenhum outro harness.

## Decisões em aberto e status da revisão

- Os mantenedores devem revisar este escopo da Etapa 1 no [#376](https://github.com/google/elephant-goldfish-model/issues/376) antes do merge do [#379](https://github.com/google/elephant-goldfish-model/pull/379).
- O autor executou a delegação a subagentes, a negação somente leitura e a inspeção do armazenamento de sessões na Devin CLI em 2026-11-10; veja [Evidências registradas da CLI](#evidncias-registradas-da-cli-2026-11-10). Nenhum colaborador os executou na IDE do Windsurf (Devin Desktop) nem até um artefato final.
- Os mantenedores decidem se as evidências da Devin CLI contam para os critérios de promoção ou se só contam as evidências da IDE. As duas superfícies executam o Devin Local.
- O autor executou os revisores Peixe-dourado Structural, Style e Design Critic do EGM em 2026-11-10, contra o padrão de especificação de funcionalidade, e resolveu todos os achados Blocker e Major neste rascunho e no [#379](https://github.com/google/elephant-goldfish-model/pull/379).

## Referências de pesquisa

Revisado em 2026-11-10. Estes links documentam superfícies do Windsurf, e não evidências de verificação do EGM:

- [O Windsurf agora é o Devin Desktop](https://devin.ai/blog/windsurf-is-now-devin-desktop)
- [FAQ do Devin Desktop](https://docs.devin.ai/desktop/devin-desktop-faq)
- [Fluxos de trabalho do Windsurf Cascade](https://docs.windsurf.com/windsurf/cascade/workflows)
- [Memórias e regras do Windsurf Cascade](https://docs.windsurf.com/windsurf/cascade/memories)
- [Suporte a harnesses adicionais para agentes de programação](additional-harnesses.md)
- [Integrações de harness](../harnesses.md)
- [Registro de testes de harness do EGM](../../TESTING.md#registro-de-testes-dos-harnesses)
