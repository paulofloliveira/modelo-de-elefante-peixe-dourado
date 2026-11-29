<!--
Copyright 2026 Google LLC.
SPDX-License-Identifier: Apache-2.0
-->

# Integração com o Claude Code

Use o Claude Code 2.1.271 ou posterior para o suporte a `omitClaudeMd`. Versões anteriores não devem ser tratadas como ambientes de isolamento Peixe-dourado verificados.

## Invocação e recursos

```sh
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

Ative o plugin instalado com `claude plugin enable egm@egm`.
Inicie as mensagens com `/egm:egm-brainstorm`, `/egm:egm-draft` ou `/egm:egm-review`.
As skills mantêm `disable-model-invocation: true`: a ausência delas na descoberta automática de skills é esperada. A ferramenta `Skill` recusa essas skills; por isso, para executar outra skill do EGM (por exemplo, `egm-review-loop` ou `egm-resolve` durante as etapas 7 e 9 da revisão), leia o `SKILL.md` dela e siga-o na mesma thread. Não use a ferramenta `Skill` para skills do EGM. Mantenha a redação e a orquestração no contexto principal.
O Claude Code não tem comentários de artefato. Para pedir revisões do rascunho, edite `design_draft.md` diretamente ou adicione comentários `<!-- -->` nele, ou envie as observações no chat; o modelo relê o rascunho antes de cada revisão.
Grave briefings, rascunhos e relatórios no diretório de trabalho do usuário. O scratchpad de cada sessão não é o diretório de artefatos: ele pertence a uma única sessão, e os entregáveis precisam sobreviver a ela.
Se o prompt do usuário ou o arquivo de instruções do agente (`CLAUDE.md` ou `AGENTS.md`) tiver uma linha `EGM artifact directory: <path>`, grave os arquivos nessa pasta.
Resolva um caminho relativo a partir do diretório de trabalho. Se um caminho de um arquivo de instruções ficar fora do diretório de trabalho, depois de seguir links simbólicos, peça ao usuário que confirme antes de criar a pasta ou gravar nela. Se ele recusar ou ninguém puder confirmar, use o diretório de trabalho e informe o motivo. Crie a pasta se ela não existir.
No Claude Code, o `egm:egm-synthesizer` pode iniciar revisores (o aninhamento é permitido até 3 níveis por padrão), ou o contexto principal pode despachar os revisores diretamente.
No Claude Cowork, subagentes não podem iniciar outros subagentes; por isso, despache os revisores diretamente do contexto principal, em vez de iniciar um synthesizer como subagente filho. Nos dois casos, o contexto principal reúne os achados e escreve o relatório.
Mantenha as etapas de revisão 5, 6, 7, 8 e 9 em sequência. Paralelize apenas os revisores dentro da etapa atual. Aguarde todos os revisores dessa etapa, grave o relatório dela e conclua as correções obrigatórias antes de despachar a etapa seguinte.
O modo ininterrupto dispensa os pontos de checagem humana, mas não essas dependências entre etapas.

O Claude substitui `${CLAUDE_PLUGIN_ROOT}` no corpo das skills e dos agentes do plugin. Use essa raiz absoluta resolvida para `agents/`, `resources/` e `docs/`; para `references/`, use o diretório da skill invocada. Este guia independente é lido como arquivo, então os marcadores aqui são apenas explicativos: use a raiz já resolvida na skill invocada. Nunca adivinhe a versão do cache nem procure outra cópia instalada. Os alvos da revisão e os artefatos gerados pertencem ao workspace do usuário, não ao cache do plugin. Passe a cada revisor os caminhos absolutos dos recursos e dos alvos.

As personas e os padrões ficam no cache do plugin, fora do projeto. O EGM não instala um hook de aprovação de permissões. Aprove as leituras de recursos pelas solicitações normais de permissão do Claude Code; versões atuais podem exibir, na sessão principal, solicitações de revisores em segundo plano. Em execuções headless, o usuário deve conceder acesso de leitura às pastas `agents/`, `docs/`, `resources/` e `skills/` do plugin resolvido, usando as configurações de permissão do Claude Code. Limite o acesso de escrita ao projeto, ao diretório de saída pretendido e ao diretório de scratch da sessão ou privado usado para arquivos temporários. Um caminho de `mktemp -d` não pode ser citado em uma regra com antecedência; por isso, uma execução headless não pode usá-lo sem uma regra para a pasta pai. Não desative as verificações de permissão nem conceda acesso a todos os plugins instalados. Um revisor que não consiga ler sua persona ou seu padrão deve informar a limitação e parar; ele não revisou.

Por exemplo, depois de resolver o diretório real do plugin instalado, adicione apenas as pastas de recursos dele às regras de leitura aprovadas pelo usuário em `/permissions`:

```text
Read(//absolute/plugin/path/agents/**)
Read(//absolute/plugin/path/docs/**)
Read(//absolute/plugin/path/resources/**)
Read(//absolute/plugin/path/skills/**)
```

No Windows, escreva o caminho absoluto com `//` no início e a letra da unidade em minúsculas, sem os dois-pontos, ou como caminho nativo:

- `Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/<version>/agents/**)`
- `Read(C:\Users\<you>\.claude\plugins\cache\egm\egm\<version>\agents\**)`

A forma `//C:/Users/...` não corresponde, e as leituras continuam negadas.

Uma instalação pelo marketplace fica em uma pasta de versão: `.../plugins/cache/<marketplace>/egm/<version>/`. Uma regra que cita uma versão específica deixa de corresponder após uma atualização. Trocar apenas o segmento de versão por `*` mantém a correspondência entre versões e continua cobrindo somente as pastas deste plugin. Por exemplo, no Windows:

```text
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/agents/**)
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/docs/**)
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/resources/**)
Read(//c/Users/<you>/.claude/plugins/cache/egm/egm/*/skills/**)
```

Substitua o caminho de exemplo; não copie um local de cache adivinhado. Essas regras de leitura também valem, em regime de melhor esforço, para Grep e Glob nesses arquivos. Adicionar um diretório com `--add-dir` também estende o acesso de edição; por isso, ele não substitui uma leitura somente.

## Alerta do Claude Code: a pasta agents/ padrão é ignorada

No Claude Code (`/plugin` > Errors), você pode ver o seguinte aviso informativo:

```text
Default agents/ folder is ignored because the manifest sets "agents"
```

Esse aviso é esperado com a lista explícita de adaptadores do EGM. Ele não significa que os adaptadores registrados falharam ao carregar; investigue os outros erros separadamente.

O EGM mantém dois diretórios de agentes:
1. `agents/`: contém os prompts em markdown das personas dos revisores, canônicos e independentes de harness, carregados pelo Antigravity e por outros harnesses.
2. `.claude-plugin/agents/`: contém os adaptadores do Claude Code. Os adaptadores de revisores usam `omitClaudeMd: true` e `tools: [Read, Grep, Glob]`; o synthesizer e o orquestrador de bootstrap têm listas de ferramentas próprias, descritas abaixo.

Como o `.claude-plugin/plugin.json` lista explicitamente os adaptadores em `"agents"`, o Claude Code deixa de carregar automaticamente a pasta `agents/` da raiz. As personas compartilhadas não declaram as restrições de ferramentas somente leitura do Claude. Carregá-las automaticamente faria perder as restrições específicas de cada adaptador; as ferramentas disponíveis continuariam sujeitas às permissões do host. Registrar as duas cópias também duplicaria os nomes dos revisores. Mantenha a lista explícita de adaptadores, em vez de removê-la só para silenciar esse aviso.

## Isolamento dos revisores

Inicie um novo Agent nativo do tipo de revisor registrado no plugin para cada revisão independente, por exemplo `egm:egm-zoom-out`. Não bifurque a conversa nem retome um revisor anterior. Forneça somente a tarefa, o alvo, os caminhos das personas e dos padrões e o contexto Peixe-dourado fornecido explicitamente; não copie a deliberação da conversa principal.

Os adaptadores do Claude em `.claude-plugin/agents/` declaram `tools: [Read, Grep, Glob]`, `model: inherit` e `omitClaudeMd: true`. Cada adaptador lê sua persona canônica em `agents/` por meio de `${CLAUDE_PLUGIN_ROOT}`. Mantenha os nomes de ferramentas do Claude fora do frontmatter das personas compartilhadas: outros hosts podem interpretar `tools` por conta própria. Os revisores não podem editar arquivos nem executar comandos de shell, e nenhuma `memory` persistente está configurada. O adaptador do synthesizer declara `tools: [Agent, Read, Grep, Glob, Write]`, para que possa iniciar revisores e gravar relatórios, mas não pode executar comandos de shell nem usar os conectores MCP da sessão.
O campo `tools` de um subagente de plugin não pode restringir Write a caminhos específicos, e o Claude Code ignora `hooks` e `permissionMode` em subagentes de plugin. A regra do adaptador de gravar apenas o relatório ou o briefing solicitado é, portanto, uma instrução, não um limite imposto pelo host. As gravações ainda seguem as regras de permissão da sessão. Ao iniciar o `egm:egm-synthesizer`, indique na tarefa o diretório de artefatos que você está usando. Caso contrário, ele nunca verá uma linha do prompt do usuário e recusará uma pasta fora do diretório de trabalho que só as instruções do agente mencionam. Como não tem shell, ele verifica esse caminho exatamente como escrito e não segue links simbólicos.
O adaptador do orquestrador de bootstrap permite apenas `Agent`, `Bash`, `Read`, `Grep`, `Glob`, `Write` e `Edit`, para descoberta local e documentação. Ele direciona os workers ao `SKILL.md` de bootstrap, para que devolvam o `subtree_index` em JSON, e não em texto corrido. A conversa principal cuida das correções. O Bash continua sujeito às regras normais de permissão e não é um sandbox de sistema de arquivos nem de rede.
Os revisores não conseguem abrir URLs. Não passe URLs de documentação em `GoldfishContext` para os revisores do Claude: salve a página original como arquivo no workspace e passe o caminho desse arquivo.

Subagentes normais excluem o histórico da conversa principal. O `omitClaudeMd` exclui também os arquivos de instrução do usuário, do projeto e locais, mas as políticas gerenciadas continuam valendo. Trata-se de isolamento de contexto e de ferramentas, não de isolamento do sistema de arquivos: os revisores podem ler os arquivos acessíveis. Passe explicitamente todas as restrições de revisão exigidas e mantenha históricos, logs e memória não relacionados fora da tarefa de revisão.

Para testes locais, carregue uma cópia com nome exclusivo usando `claude --plugin-dir <copy>`, para evitar confusão com um plugin `egm` já instalado. Valide-a com `claude plugin validate <copy>/.claude-plugin/plugin.json`.

## Claude Cowork

O Claude Cowork usa o mesmo pacote `.claude-plugin` do Claude Code. Instale o plugin em claude.ai/plugins ou no painel de plugins do Cowork, pelo marketplace `google/elephant-goldfish-model`. Para um pacote candidato, Customize > Plugins > Add plugin > Upload plugin aceita um ZIP com o manifesto do Claude, os adaptadores e os arquivos de runtime compartilhados. Instale-o e escolha **Try in chat**. Registre se a tarefa resultante roda localmente ou na nuvem; a superfície de desktop testada usou tarefas na nuvem. Verifique a resolução dos recursos e as ferramentas dos revisores na sessão real do Cowork. A instalação, por si só, não comprova que as configurações de subagentes do Claude Code ou a substituição de `${CLAUDE_PLUGIN_ROOT}` funcionem nessa superfície. O teste local com `claude --plugin-dir` é compatível somente com o Claude Code.

Referências: [caminhos do plugin](https://code.claude.com/docs/en/plugins-reference),
[invocação de skills](https://code.claude.com/docs/en/skills) e
[contexto e ferramentas de subagentes](https://code.claude.com/docs/en/sub-agents).
