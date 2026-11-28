<!-- Copyright 2026 Google LLC. SPDX-License-Identifier: Apache-2.0 -->

# Integração com o GitHub Copilot CLI

Adaptador experimental para a [issue #147](https://github.com/google/elephant-goldfish-model/issues/147).
A execução do fluxo de trabalho e o isolamento dos revisores continuam não verificados. Este guia não comprova suporte ao Copilot no VS Code nem ao agente em nuvem.

## Interface e instalação

A versão de referência offline é o GitHub Copilot CLI **1.0.82**.
Use o `plugin.json` raiz existente, no formato Agent Plugins 1.0. Os perfis específicos do Copilot ficam em `com.github.copilot/agents/`. A issue [#375](https://github.com/google/elephant-goldfish-model/issues/375) acompanha a descoberta experimental de workspace do GitHub Copilot no VS Code.
`.vscode/settings.json` usa duas configurações de compatibilidade obsoletas.
`chat.agentSkillsLocations` mapeia `skills`.
`chat.agentFilesLocations` mapeia `com.github.copilot/agents`. As skills, as personas e os padrões compartilhados continuam em `skills/`, `agents/` e `resources/`.

Use um checkout completo em um commit candidato fixo. Mantenha esse checkout enquanto a sessão estiver em execução. Não copie somente `skills/` nem instale apenas o diretório de perfis. O manifesto raiz tem precedência sobre o manifesto de compatibilidade do Claude. Não são necessários hooks, servidores MCP nem manifesto substituto do Copilot.

Defina `EGM_ROOT` com o caminho absoluto do checkout candidato:

```sh
EGM_ROOT=/absolute/path/to/elephant-goldfish-model
git -C "$EGM_ROOT" rev-parse HEAD
copilot --version
COPILOT_OFFLINE=true copilot --plugin-dir "$EGM_ROOT" plugin list
```

O último comando deve listar `egm` em plugins externos. Ele verifica o registro, não a execução dos revisores. Para um perfil separado, defina `COPILOT_HOME` com um novo diretório. Isso não desativa todas as skills de nível de usuário nem as instruções do projeto. Inspecione os inventários do host antes de qualquer teste real.

Após autorização explícita para uso de modelo, inicie o Copilot a partir do projeto-alvo:

```sh
copilot --plugin-dir "$EGM_ROOT" --add-dir "$EGM_ROOT" --agent egm:egm
```

Na primeira mensagem, informe a raiz absoluta do pacote e a skill solicitada:

```text
EGM package root: /absolute/path/to/elephant-goldfish-model
Read that package's docs/copilot.md and run egm-brainstorm.
EGM artifact directory: .dev/docs
```

Use `egm-draft` ou `egm-review` nas solicitações seguintes. Forneça o documento-alvo da revisão. Use o agente de entrada `egm:egm` para que o mapeamento do host seja carregado antes de uma skill. Selecionar um revisor como sessão principal não estabelece um contexto Peixe-dourado novo. Verifique `/agent` quanto a conflitos de nome antes do uso; perfis pessoais podem sobrepor os perfis do pacote.

O caminho offline verificado usa `--plugin-dir`. A instalação persistente por meio de `copilot plugin install` continua não verificada. A ajuda da versão 1.0.82 não documenta a instalação por caminho local, embora a documentação atual do GitHub a documente. Não presuma que uma interface de comando mais recente funcione nesta versão.

## Caminhos dos recursos

Resolva a raiz do pacote a partir do checkout montado ou do inventário nativo de plugins. Para um `skills/<skill>/SKILL.md` encontrado, suba três diretórios pai. Leia o guia e a skill canônica a partir dessa raiz antes de delegar.

- Resolva `agents/`, `resources/` e `docs/` a partir da raiz do pacote.
- Resolva o `references/` de uma skill a partir do diretório dessa skill.
- Resolva os documentos do usuário a partir do diretório de trabalho do projeto.
- Passe caminhos absolutos aos revisores, incluindo a raiz do pacote, o alvo e os padrões.
- Preserve espaços e caracteres Unicode nos caminhos. Não separe caminhos por espaços em branco.
- Pare se algum recurso obrigatório estiver indisponível. Nunca substitua por um arquivo do projeto.

`<EGM_ROOT>` em um perfil é um caminho fornecido pela tarefa, não uma expansão de variável de ambiente. Este adaptador não presume que o Copilot expanda variáveis dentro do corpo de arquivos Markdown.

## Delegação nativa

Use a ferramenta nativa de delegação de agentes personalizados do Copilot. Inspecione o esquema que ela expõe. Selecione o perfil registrado pelo ID com namespace; não invente argumentos de ferramenta. Mapeie cada nome de persona canônico para `egm:<name>` na delegação nativa. O perfil de entrada permite `agent` para delegação e `edit` para artefatos. Cada revisor permite apenas `read` e `search`. Os revisores não podem delegar nem gravar relatórios.

| Perfil | Persona canônica |
| --- | --- |
| `egm:egm-design` | `agents/design_critic.md` |
| `egm:egm-codebase-details` | `agents/codebase_details.md` |
| `egm:egm-comprehension` | `agents/comprehension.md` |
| `egm:egm-implementation-readiness` | `agents/implementation_readiness.md` |
| `egm:egm-structural` | `agents/structural.md` |
| `egm:egm-style` | `agents/style.md` |
| `egm:egm-zoom-out` | `agents/zoom_out.md` |
| `egm:egm-inventive-catalyst` | `agents/inventive_catalyst.md` |

Inicie um novo filho nativo para cada invocação de revisor, inclusive em revisões repetidas. Use uma tarefa que contenha apenas o modo solicitado, o alvo, os intervalos de linhas, a persona, os padrões e a lista de leitura explícita. Não encaminhe a conversa, a justificativa privada, a memória nem as respostas que o alvo deveria explicar. Não recupere o histórico da conversa principal nem a memória. Leia relatórios de revisores anteriores somente quando forem fornecidos explicitamente na lista de leitura e exigidos pela etapa canônica do fluxo. Não recupere outros achados anteriores. Por exemplo, o Passo 8 (Zoom Out Intermediário) exige que quem chama inclua na lista de leitura o caminho absoluto de `zoom_out_report.md`. Não encaminhe outros achados anteriores.

Use o despacho direto para as etapas de síntese das skills compartilhadas. Leia o `agents/synthesizer.md` canônico para a seleção de revisores e o formato do relatório. A sessão principal reúne os resultados e grava os artefatos. Não tente delegação aninhada nem registre um synthesizer sem restrições. Os workers de bootstrap estão fora do escopo verificado deste adaptador.

Mantenha `include-custom-instructions: false` para os revisores. A documentação atual do GitHub descreve essa configuração para filhos delegados, não para agentes selecionados como sessão principal. A aplicação dessa configuração na versão local não foi verificada. Uma janela de contexto separada, por si só, não comprova que instruções, memória ou arquivos compartilhados estejam isolados.

Aguarde a conclusão nativa de cada revisor antes da síntese. Verifique as leituras de recursos obrigatórias nos registros do host, quando disponíveis. Um filho ausente, uma falha de leitura, um tempo esgotado ou uma ferramenta negada tornam essa etapa incompleta. Pare e informe a limitação. Nunca simule um filho nem trate achados ausentes como resultado aprovado.

## Pontos de aprovação humana e artefatos

Siga as etapas de aprovação e a ordem das etapas da skill canônica. Use uma única pergunta em texto simples e aguarde quando não houver ferramenta de pergunta estruturada. A ausência de ferramenta não concede aprovação. Não ative o autopilot para contornar esses pontos de aprovação.

Grave os artefatos no diretório de trabalho, a menos que o usuário informe `EGM artifact directory: <path>`. Resolva os caminhos relativos dos artefatos a partir desse diretório de trabalho. Preserve os nomes de arquivo da skill e informe os caminhos finais. Mantenha a gravação de artefatos na sessão principal; os revisores devolvem apenas achados.

## Validação e limites restantes

Execute `pytest tests/unit/test_copilot_adapter.py` e `pytest tests/unit` offline. Os testes específicos do host verificam perfis, resolução de caminhos e preservação dos recursos canônicos em um pacote realocado. Eles não chamam nenhum modelo.

Com o CLI 1.0.82 instalado, inclua sua verificação nativa de descoberta offline:

```sh
EGM_COPILOT_OFFLINE=1 pytest tests/unit
```

Em 2026-10-24, o CLI 1.0.82 carregou os oito perfis e as sete skills do pacote montado. O teste usa um `COPILOT_HOME` descartável e `COPILOT_OFFLINE=true`. Ele inicia o CLI instalado com `--headless --stdio` e, em seguida, chama estas operações nativas do protocolo do SDK, sem enviar nenhum prompt:

1. `session.create` cria uma sessão com um provedor local que rejeita requisições.
2. `session.agent.list` retorna oito registros `source: plugin` com caminhos absolutos dos perfis.
3. `session.skills.list` retorna oito skills habilitadas com caminhos absolutos canônicos.
4. `session.destroy` remove a sessão.

O teste verifica os IDs exatos, os caminhos, as listas de ferramentas, `userInvocable: false` nos revisores e definições MCP de agentes vazias. O provedor local recebe **zero requisições**. O nome de modelo `gpt-4.1` é apenas metadado da sessão; nenhum modelo é executado. Não é necessário nenhum mapeamento adicional no manifesto.

O binário do CLI macOS arm64 inspecionado tem SHA-256
`948a5e69d924559fdfb2292d9cd8584b8fba28f8fd0349eeefc18711225e340f`.

Registros nativos representativos, com a raiz local abreviada como `<package>`:

```json
{"id":"egm:egm-design","source":"plugin","path":"<package>/com.github.copilot/agents/egm-design.agent.md","tools":["read","search"],"userInvocable":false,"mcpServers":{}}
{"name":"egm-review","commandName":"egm:egm-review","source":"plugin","path":"<package>/skills/egm-review/SKILL.md","enabled":true}
```

O comando `skill list` isolado omitiu as skills montadas nesta versão. A saída dele não é um inventário do carregador de sessão. O `plugins list --help` local também informa que a inspeção de agentes personalizados exige uma sessão. O inventário nativo do SDK resolve essa lacuna de descoberta sem executar modelo.

A descoberta não comprova a execução das skills, a negação de escrita nem o isolamento de contexto. O inventário RPC não expõe a aplicação de `include-custom-instructions`. Esta nota histórica não identifica o commit do EGM testado nem o checksum do pacote instalado. Repita a descoberta contra o candidato fixado antes de confiar nela para esse candidato.

Antes de qualquer afirmação de suporte, execute os cenários de brainstorm, rascunho e revisão do `test_scenarios.yaml` de cada skill, com autorização explícita para uso de modelo. Registre estes resultados separadamente:

1. Instalação: SHA do candidato, identidade do pacote, recursos completos e perfis carregados.
2. Fluxo de trabalho: versão do host, identificador do modelo, data, início e conclusão dos filhos nativos, leituras obrigatórias, caminhos dos artefatos e uma pausa real de aprovação humana.
   Use o formato de registro acima.
3. Isolamento: um marcador aleatório exclusivo da conversa principal, o contexto real do filho, as instruções injetadas, a exposição de memória e MCP, e as tentativas de gravação em um fixture descartável.

Inspecione os registros de ferramentas para verificar a negação de escrita. A promessa de um revisor não é uma imposição. Se os registros não estiverem disponíveis, mantenha o resultado como não verificado. O acesso de leitura a arquivos compartilhados pode expor achados anteriores; contexto novo não é um sandbox de sistema de arquivos.

## Referências oficiais

- [Formato do plugin e precedência](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
- [Agentes personalizados e herança de instruções](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli)
- [Ferramentas de agentes e aliases](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [Referência de comandos do CLI](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference)
- [Operações oficiais do protocolo do SDK](https://github.com/github/copilot-sdk/blob/main/python/copilot/generated/rpc.py)

Essas referências descrevem capacidades. Elas não são evidência de teste de runtime do EGM.
