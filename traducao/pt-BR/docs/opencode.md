<!-- Copyright 2026 Google LLC. SPDX-License-Identifier: Apache-2.0 -->

# Integração com o OpenCode V1 (experimental)

Este adaptador tem como alvo o OpenCode CLI **1.18.29**, com as interfaces V1 `task` e `permission`. Ele não tem como alvo as interfaces V2 `subagent` ou `permissions`.
Verificações de instalação não comprovam suporte a fluxo de trabalho nem a isolamento.
A aprovação dos mantenedores, os fluxos de trabalho reais e a verificação de isolamento continuam pendentes na [#146](https://github.com/google/elephant-goldfish-model/issues/146).
A arquitetura proposta está em [o design de harnesses adicionais](../../../docs/designs/additional-harnesses.md).

## Instalação

Use Python 3.10+ e um sistema de arquivos POSIX com links simbólicos. Selecione um commit candidato fixo antes da instalação. Mantenha a instalação no caminho original.
O instalador copia as árvores completas de recursos canônicos. Ele não altera a configuração global nem a do projeto.
Ele recusa um destino já existente. Use um novo destino para cada candidato.

```sh
git rev-parse HEAD
python3 adapters/opencode/install.py /absolute/egm-opencode-candidate
opencode --version
```

Exija a versão `1.18.29` antes de iniciar. Instale exatamente essa versão, se necessário:

```sh
npm install --prefix /absolute/opencode-v1 opencode-ai@1.18.29
/absolute/opencode-v1/node_modules/.bin/opencode --version
```

Inspecione o `opencode.json` e o `installation.json` gerados antes do uso. Este último registra a identidade do pacote e os hashes SHA-256 de todos os arquivos empacotados.
A configuração nativa contém oito comandos, oito revisores e o agente principal `egm`. Os aliases nativos das skills usam os nomes do frontmatter canônico e apontam para os diretórios de skills inalterados.

Inicie o OpenCode a partir do diretório do projeto com a configuração candidata:

```sh
OPENCODE_CONFIG=/absolute/egm-opencode-candidate/opencode.json opencode --agent egm
```

Chamadas de modelo exigem autorização separada do usuário. A instalação e as verificações de versão não exigem chamadas de modelo.
Selecione `egm` antes de usar as skills nativas. Outros agentes principais não recebem as instruções de despacho deste adaptador.
Para o texto de revisão, use uma mensagem comum em vez de um comando de barra. Por exemplo:

```text
Use the egm-review skill to review /absolute/path/design.md.
```

Cole o material nessa mensagem comum ou salve-o em um arquivo para o agente ler.
Os comandos gerados `/egm-brainstorm`, `/egm-draft` e `/egm-review` mantêm a sintaxe nativa de comandos do OpenCode. Os argumentos deles não são texto literal: o OpenCode avalia marcadores de shell (um ponto de exclamação seguido de um comando entre crases) antes de as permissões de ferramentas do agente serem aplicadas. Não cole material de revisão não confiável nos argumentos de comandos de barra. Cercas de Markdown não desativam esse pré-processamento.

Para desinstalar, encerre as sessões e remova somente este diretório candidato. Remova também a substituição de variável de ambiente dele.

## Caminhos e despacho

Use a raiz absoluta do bundle no prompt gerado. Resolva `agents/`, `resources/` e `docs/` a partir dessa raiz. Resolva `references/` a partir do diretório canônico da skill, depois de resolver o alias dela. Resolva os arquivos do usuário a partir do diretório do projeto. Nunca substitua as personas empacotadas por arquivos do projeto.

Despache os revisores diretamente a partir de `egm`, com a ferramenta `task` da V1. Defina `subagent_type` com o nome canônico do frontmatter da persona. Forneça `description` e `prompt`. Omita `task_id` para criar uma sessão nova. Use tarefas em primeiro plano. Não ative o despacho em segundo plano nem reutilize a sessão de um revisor. O agente principal faz a síntese e grava os relatórios; nenhum adaptador de synthesizer aninhado está instalado. A delegação a workers e scouts do bootstrap está fora do escopo deste adaptador. Embora todas as oito skills sejam descobríveis, a lista de tarefas permitidas contém apenas os oito tipos de revisores. Pare se o bootstrap exigir um orquestrador ou scout; não substitua um revisor nem simule o worker ausente.

Passe caminhos absolutos para a persona, o alvo, os padrões e as fontes selecionadas. Não passe o histórico da conversa principal, o raciocínio privado nem a memória. Forneça caminhos de relatórios anteriores somente quando a etapa canônica exigir, como `zoom_out_report.md` para o Passo 8 (Zoom Out Intermediário). Leia relatórios anteriores somente quando forem fornecidos explicitamente e exigidos pela etapa canônica. Não recupere histórico, memória ou achados anteriores de revisores que não tenham sido solicitados. Exija todas as leituras especificadas e a conclusão real das tarefas antes da síntese. Informe um início, uma conclusão, uma leitura obrigatória ou um resultado malformado ausente como incompleto. Pare se a delegação nativa não estiver disponível. Nunca simule revisores Peixe-dourado na conversa principal.

Quando o brainstorm vier antes do rascunho, conclua primeiro todos os sete revisores do brainstorm. Sintetize os achados deles em `concepts_brief.md` antes de redigir. Na revisão, grave o relatório de cada etapa concluída antes de iniciar a etapa seguinte. Antes do Passo 8, verifique se `zoom_out_report.md` existe no diretório de artefatos. Passe o caminho absoluto dele ao revisor. Pare se o relatório estiver ausente.

Os revisores negam todas as ferramentas, exceto `read` e `glob`. O `grep` é negado porque suas buscas contornam as regras `read` por arquivo do host, incluindo as exclusões de `.env`. Use leituras de arquivos permitidas para o contexto da revisão. A V1 associa leituras de recursos MCP e listagens de recursos à permissão `read`. As regras `read` do revisor permitem leituras locais e depois negam `mcp:*`. Isso nega leituras `mcp:<server>:<uri>` e listagens de recursos ou templates `mcp:<server>:*`. Os nomes das ferramentas de recursos MCP podem continuar visíveis; o acesso a esses recursos é negado na verificação de permissão. A exceção de diretório externo do adaptador cobre apenas o bundle instalado. O OpenCode também adiciona acesso ao diretório de saída das ferramentas na configuração resolvida do agente. Comandos de shell, edições, ferramentas de rede, ferramentas MCP, skills e delegação continuam negados. O agente principal solicita permissão para outras ferramentas, inclusive gravações. Para um alvo externo, mova um fixture para o projeto ou revise separadamente uma alteração de permissão restrita.

Respeite `EGM artifact directory: <path>` no prompt do usuário ou nas instruções carregadas. Resolva um diretório de saída relativo a partir do diretório do projeto. Caso contrário, mantenha os nomes de arquivo canônicos de saída e o diretório de trabalho padrão. Preserve cada ponto de aprovação de prontidão, de seção e de etapa. Faça uma única pergunta em texto simples quando a ferramenta nativa de perguntas não estiver disponível. Aguarde a resposta do usuário. Ferramentas ausentes e o tempo decorrido não constituem aprovação.

## Limites da verificação

O OpenCode mescla as configurações personalizada, global, do projeto e gerenciada. Inspecione a configuração efetiva antes de uma execução; configurações posteriores podem sobrepor essas permissões. Use um perfil limpo e um projeto descartável para a verificação. Inspecione separadamente as instruções herdadas, os plugins, os serviços MCP, a memória e os arquivos compartilhados. A configuração de ferramentas somente leitura não é isolamento de processo nem de sistema de arquivos. Uma sessão filha nova, por si só, não comprova o isolamento Peixe-dourado.

Execute as verificações offline:

```sh
pytest tests/unit/test_opencode_adapter.py
pytest tests/unit
```

Estes testes verificam a instalação, a identidade dos recursos, a configuração nativa e a recusa em sobrescrever arquivos. Eles não simulam registros de conclusão do host nem comprovam a aplicação pelo host. Nenhum teste real com modelo roda no CI comum.

A sonda nativa do OpenCode, de escopo limitado, usa um modelo local roteirizado, e não um modelo real. Ela verifica o despacho nativo para filhos, um marcador da conversa principal e a negação de uma leitura sintética de `.env`. Ela exige o executável fixado do OpenCode 1.18.29 Linux x64.

```sh
npm ci --ignore-scripts --prefix tests/integration/opencode-ci
python tests/integration/opencode_native_probe.py \
  --source . \
  --opencode tests/integration/opencode-ci/node_modules/opencode-linux-x64/bin/opencode \
  --output /tmp/egm-opencode-probe-new
```

Escolha um caminho de saída que não exista. Uma sonda aprovada não comprova o comportamento com modelo real, fluxos de trabalho completos nem isolamento geral dos revisores.

Em 2026-10-24, o OpenCode `1.18.29` aceitou a configuração gerada por meio de `debug config` e `debug agent egm-style`. O conjunto de ferramentas histórico dos revisores habilitava `read`, `glob` e `grep`. O candidato atual nega `grep` para preservar a restrição de leitura de `.env`. O comando `debug skill` descobriu as sete skills a partir dos caminhos do candidato instalado. Esses comandos não fizeram chamadas de modelo. Esse resultado não comprova a execução de tarefas nem a aplicação de permissões em tempo de execução. Diretórios XDG separados não impediram que skills do diretório pessoal fossem descobertas. Um perfil de verificação limpo também precisa considerar esses locais. Esta nota histórica não identifica o commit do EGM testado nem o checksum do bundle instalado. Repita a descoberta contra o candidato fixado antes de confiar nela para esse candidato.

Antes de qualquer afirmação de suporte, autorize explicitamente e conclua estas verificações:

1. Registre o SHA do candidato, os hashes instalados, a versão do host, o identificador do modelo, a superfície e a data.
2. Execute brainstorm, rascunho e revisão com uma pausa real de aprovação humana.
3. Retenha os inícios e as conclusões nativos dos revisores, as leituras obrigatórias e os artefatos produzidos.
4. Teste a negação de escrita em um arquivo descartável e inspecione as permissões efetivas do filho.
5. Coloque um marcador aleatório somente na conversa principal e inspecione o contexto e a saída do filho.
6. Informe os resultados de instalação, fluxo de trabalho e isolamento separadamente. Marque as evidências ausentes como não verificadas.

Para o OpenCode 1.18.29, o verificador offline confere uma sessão filha exportada com o rastro JSONL da conversa principal correspondente. Informe cada caminho absoluto POSIX exigido:

```sh
opencode export <child-session-id> > child.json
python tests/integration/opencode_trace_verifier.py \
  --parent-trace parent.jsonl --child-export child.json \
  --require /absolute/path/to/agents/zoom_out.md \
  --require /absolute/path/to/target.md \
  --require /absolute/path/to/standard.md
```

O verificador compara as identidades nativas de sessão filha e pai, a conclusão da tarefa e a janela de tempo, o tipo de revisor e os IDs de mensagem e de sessão de cada chamada de ferramenta. Ele exige uma tarefa nova, sem `task_id`. Exige uma leitura de arquivo não vazia e bem-sucedida para cada caminho informado, antes da resposta final do filho. Ele associa essa resposta ao resultado da tarefa na conversa principal.
Evidência ausente, conflitante, malformada ou não suportada faz a verificação falhar. Os registros JSONL da conversa principal são separados em LF literal, e não em separadores Unicode. Isso não verifica todos os caminhos obrigatórios, a menos que quem chama informe todos eles. Não comprova a cobertura do arquivo inteiro, a autenticidade da transcrição, o isolamento de contexto nem que um fluxo de trabalho em execução parou ao faltar evidência. Não trate o resumo da conversa principal nem a ausência de um marcador como evidência suficiente de isolamento.

## Fontes da interface

Revisado em 2026-10-24. As fontes versionadas definem a interface deste adaptador:

- [Configuração de agentes da V1](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/web/src/content/docs/agents.mdx)
- [Configuração da V1 e ordem de mesclagem](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/web/src/content/docs/config.mdx)
- [Descoberta de skills da V1](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/web/src/content/docs/skills.mdx)
- [Sintaxe de comandos da V1](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/web/src/content/docs/commands.mdx)
- [Pré-processamento de comandos da V1](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/opencode/src/session/prompt.ts)
- [Implementação da tarefa na V1](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/opencode/src/tool/task.ts)
- [Avaliador de permissões da V1](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/opencode/src/permission/index.ts)
- [Caminhos de permissão de recursos MCP da V1](https://github.com/anomalyco/opencode/blob/v1.18.29/packages/opencode/src/session/tools.ts)
- [Guia oficial atual de agentes](https://opencode.ai/docs/agents/)
