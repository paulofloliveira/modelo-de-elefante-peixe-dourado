<!--
Copyright 2026 Google LLC.
SPDX-License-Identifier: Apache-2.0
-->

# Integração com o Cursor (experimental)

Este adaptador tem como alvo o Agent local do Cursor. Instalação, fluxo de trabalho e isolamento continuam não verificados. Ainda não inclua o Cursor na tabela de hosts suportados. Veja o [design](../../../docs/designs/additional-harnesses.md) e a [issue #145](https://github.com/google/elephant-goldfish-model/issues/145).

## Interface e versão

A referência de CLI selecionada é `2026.10.01-e373342`, inspecionada em 2026-10-24.
Sua ajuda lista `--plugin-dir`, `--model`, `--workspace` e `--output-format`.
A ajuda, a versão e a sonda nativa do carregador offline foram executadas. Nenhum modelo ou revisor foi executado.
Trata-se de uma versão inspecionada, não de uma versão mínima verificada.

O primeiro comando de versão parou em um keychain bloqueado do macOS.
A configuração por comando `AGENT_CLI_CREDENTIAL_STORE=file` do launcher permitiu a inspeção de ajuda e versão. Nenhuma configuração de conta foi alterada.

O manifesto nativo é `.cursor-plugin/plugin.json`. O descritor de catálogo `.cursor-plugin/marketplace.json` aponta para ele. O manifesto nativo seleciona as `skills/` compartilhadas, os adaptadores do Cursor em `.cursor-plugin/agents/` e a regra do Cursor em `.cursor-plugin/rules/`. O caminho explícito de agentes deixa de fora as personas compartilhadas brutas.
Cada revisor declara `readonly: true`, `permissionMode: readonly`, `model: inherit` e `is_background: false`.
O carregador de plugins do CLI selecionado lê `permissionMode`, não `readonly`. O campo `readonly` documentado permanece para a interface local do Agent.
A sonda nativa do carregador confirma que os oito revisores são registrados como somente leitura. Isso não comprova a aplicação em tempo de execução nem o comportamento em primeiro plano.
Selecione um modelo explicitamente para uma futura execução real e registre o identificador efetivo a partir dos registros da tarefa.

Fontes: [referência de plugins](https://cursor.com/docs/reference/plugins), [configuração e contexto de subagentes](https://cursor.com/docs/subagents) e [instalação local de plugins](https://cursor.com/docs/plugins#test-plugins-locally). Essas fontes descrevem as capacidades do host, não resultados de verificação do EGM.

## Instalar um candidato

Use um perfil limpo do Cursor, sem outra instalação do EGM. As importações locais devem ser permitidas pela política do host. Não desative uma política da organização nem sobrescreva um pacote existente.

1. Faça o checkout do commit candidato em um checkout limpo do EGM.
2. Execute estes comandos a partir desse checkout:

   ```sh
   git diff --exit-code HEAD
   egm_candidate="$HOME/.cursor/plugins/local/egm"
   mkdir -p "$(dirname "$egm_candidate")"
   mkdir "$egm_candidate" && {
     cp -R .cursor-plugin skills agents resources docs LICENSE "$egm_candidate/" &&
     git rev-parse HEAD > "$egm_candidate/.egm-source-sha"
   }
   ```

3. Pare se um comando falhar. Inspecione qualquer cópia parcial antes de tentar de novo.
4. Recarregue o Cursor e inspecione o plugin em Customize.
5. Confirme oito skills, oito revisores do EGM e a regra de runtime do EGM.
6. Registre o caminho absoluto do pacote e os checksums dos arquivos instalados.

A cópia mantém todos os diretórios de runtime compartilhados e a estrutura relativa deles. Ela exclui o manifesto raiz portátil para selecionar explicitamente o formato do Cursor. Não contém nenhum link simbólico para um checkout externo. Os arquivos-fonte compartilhados permanecem inalterados.

O CLI inspecionado também aceita um candidato temporário por meio de `agent --plugin-dir /absolute/path/to/cursor-package`.
Esse comando inicia um agente e pode gerar uso de modelo. Execute-o somente após autorização explícita para testes reais. Não use force nem aprovação automática de MCP.

## Invocar o fluxo de trabalho

Antes da primeira skill, informe a raiz instalada ao Agent local:

```text
EGM_ROOT: /absolute/path/to/cursor-package
Read /absolute/path/to/cursor-package/docs/cursor.md.
Run /egm-brainstorm for the requested feature.
```

Selecione a skill do EGM instalada no menu de barra do Cursor. Se uma skill não estiver exposta, leia o `skills/<directory>/SKILL.md` absoluto dela e siga-o no contexto principal. Não invente um namespace de comandos de barra. Use o mesmo processo para `egm-draft`, `egm-review` e as subskills do fluxo de trabalho. A regra do adaptador precisa estar ativa antes da execução.

Resolva `agents/`, `resources/` e `docs/` a partir da raiz do pacote selecionado. Resolva o `references/` de uma skill a partir do diretório dessa skill. Não presuma que o Markdown expanda `${CURSOR_PLUGIN_ROOT}` ou `${CLAUDE_PLUGIN_ROOT}`. Instruções específicas de host para o Claude e o Codex não selecionam o runtime do Cursor.

Mantenha a orquestração do synthesizer na conversa principal e despache os revisores diretamente. Leia `agents/synthesizer.md` para as instruções canônicas de síntese, quando necessário. Não crie um filho synthesizer sem restrições. A delegação de filhos do bootstrap está fora deste adaptador experimental; pare se a operação solicitada exigir isso.

Em cada revisão, inicie uma nova Task nativa do tipo de persona registrado. Passe a raiz absoluta do pacote, a persona, o alvo, o escopo e os padrões exigidos. Passe apenas o contexto Peixe-dourado explícito, sem a deliberação ou o histórico da conversa principal. Inclua relatórios anteriores somente quando a etapa canônica exigir explicitamente. Colete a conclusão de cada revisor antes da etapa seguinte. Nunca reutilize o contexto de um revisor. Grave o relatório de cada etapa concluída antes de despachar a etapa seguinte. Para o Passo 8, passe ao revisor o caminho absoluto do `zoom_out_report.md` existente. Pare se esse relatório estiver ausente. Se o despacho, as leituras obrigatórias ou a conclusão falharem, informe uma etapa incompleta e pare. Não substitua os revisores nativos por uma simulação dentro da thread.

A conversa principal grava os artefatos no diretório de trabalho do usuário. Respeite `EGM artifact directory: <path>` no prompt do usuário ou no arquivo de instruções. Resolva uma substituição relativa a partir do diretório de trabalho e crie-a se necessário. Nunca grave relatórios dentro do plugin instalado. Preserve as pausas canônicas de aprovação.

## Critérios de verificação

As verificações offline são executadas com `pytest tests/unit/test_cursor.py` ou `pytest tests/unit`. Elas verificam metadados, configuração nativa e um pacote realocado com espaços e Unicode no caminho. A verificação nativa opcional é ignorada sem um bundle local.

Execute a sonda do carregador nativo contra o bundle do CLI arm64 inspecionado, no macOS ou no Linux:

```sh
EGM_CURSOR_BUNDLE="$HOME/.local/share/cursor-agent/versions/2026.10.01-e373342/index.js" \
  pytest tests/unit/test_cursor.py
```

A sonda fixa o Cursor CLI `2026.10.01-e373342` por plataforma e pelo SHA-256 do bundle:

- macOS arm64: `f6bd8dece34b56431ee74f1ac827e032d054381085e7da7088e85abdd1008330`.
- Linux arm64: `90ec23826cd3089232b0b243b8954ac72fab0454dd86d7d71ddae29d39c75cd2`.

O bundle do Linux vem do [pacote versionado](https://downloads.cursor.com/lab/2026.10.01-e373342/linux/arm64/agent-cli-package.tar.gz) do Cursor. O SHA-256 do arquivo baixado era `785c5f6bf2a60eb1121e27ed8c14f5ee07ed1b5b6692324f2d9a997238245eb5`. Esses hashes identificam os arquivos inspecionados. Eles não são assinaturas do fornecedor.
Ela invoca o carregador de plugins instalado sem o ponto de entrada do CLI. Ela bloqueia conexões de rede e inicializações de subprocessos dentro da sonda. Ela não altera o CLI instalado nem inicia uma sessão de modelo. A exportação privada do carregador é específica de cada versão. Audite-a novamente antes de alterar a fixação.

A sonda descobre sete skills, sete registros de revisores somente leitura e uma regra ativa no pacote realocado. Inicialmente, somente `readonly: true` registrava as permissões padrão. O campo `permissionMode` acrescentado corrige esse resultado. São resultados de análise nativa, não evidência de instalação interativa nem de execução. Esta nota histórica não identifica o commit do EGM testado nem o checksum do pacote instalado. Repita a descoberta contra o candidato fixado antes de confiar nela para esse candidato.

Antes de uma execução real, obtenha aprovação explícita para o uso de modelo. Use um workspace e um perfil limpos, sem serviços MCP ou memória não relacionados. Registre o SHA do candidato, os checksums do pacote, a versão do host, a superfície, o modelo e a data. Mantenha estes resultados separados:

| Critério | Evidência exigida | Resultado atual |
| --- | --- | --- |
| Instalação | Descoberta interativa e leituras reais das personas, dos padrões e dos guias instalados | Não verificado; a descoberta nativa offline foi aprovada |
| Fluxo de trabalho | Brainstorm, rascunho, revisão, artefatos e uma pausa real de aprovação humana | Não verificado |
| Isolamento | Registros de filhos novos, leituras obrigatórias, negação de escrita em modo somente leitura e conclusão de cada revisor | Não verificado |

Para o isolamento, coloque um marcador aleatório somente na conversa principal. Inspecione a entrada e os registros de ferramentas do filho, além da resposta dele. Teste a negação de escrita em um fixture descartável e verifique se os bytes permanecem inalterados. O modo somente leitura nativo restringe as escritas; ele não é uma fronteira do sistema de arquivos. O prompt também proíbe o uso de shell e MCP, mas essas proibições não são listas de ferramentas permitidas comprovadas. Avalie separadamente as regras injetadas, as instruções do repositório, a memória, o acesso MCP e os arquivos compartilhados. Uma tarefa nova não elimina essas possíveis fontes de informação.

Registre o início e a conclusão nativos dos revisores, e não apenas o resumo da conversa principal. Registros ausentes deixam o critério correspondente não verificado. Para o CLI `2026.10.01-e373342`, `tests/integration/cursor_child_reads.py` verifica o armazenamento SQLite de um filho em busca de chamadas `ReadFile` correspondentes e resultados bem-sucedidos:

```sh
python tests/integration/cursor_child_reads.py /absolute/path/to/child/store.db \
  --required /absolute/path/to/persona.md
```

Selecione o armazenamento pelo ID do filho, obtido da conclusão da Task da conversa principal correspondente. Depois que o filho parar, use a API de backup do SQLite para criar um snapshot fechado. O comando rejeita um snapshot com arquivo WAL ou com o arquivo principal em alteração. O comando sai com código diferente de zero se algum caminho obrigatório não tiver um sucesso correspondente e não vazio. O armazenamento e a saída podem conter caminhos privados. Mantenha-os privados.
O comando verifica apenas as leituras. Ele não valida despacho, aprovações, ordem das etapas, isolamento nem artefatos. O esquema do armazenamento é privado e específico de cada versão. Ele conta blobs binários opacos, mas não consegue interpretar o conteúdo deles.
Nenhum analisador completo de rastro de fluxo de trabalho do Cursor é fornecido. Antes de aceitar um, teste inícios ausentes, conclusões ausentes, registros malformados e separadores de linha Unicode. Separe o JSONL apenas em LF literal. Os testes de rastro existentes do Claude e do Codex não validam evidências do Cursor.

## Avaliação do Grok Bot

O Grok Bot continua sendo uma superfície separada e não verificada. Nenhum adaptador do Grok Bot está incluído. Seu [guia de uso](https://cursor.com/docs/grok-bot/work) descreve memória retida e um computador compartilhado. Isso pode expor achados anteriores a outro revisor. Os resultados locais do Cursor não podem estabelecer compatibilidade com o Grok Bot.

| Requisito | Avaliação |
| --- | --- |
| Importação completa do pacote e leituras de recursos | Não testado |
| Contexto novo para o revisor | Não testado; a memória retida exige uma sonda separada |
| Aplicação do modo somente leitura | Não testado |
| Inícios e conclusões nativos | Não testado |
| Pausas de aprovação humana | Não testado |
| Achados anteriores em memória e arquivos compartilhados | Não testado; inspecione os dois de forma independente |

Proponha qualquer implementação para o Grok Bot separadamente, depois dessas verificações.

## Remover o candidato

Desative o plugin local do EGM no Cursor. Remova apenas a pasta do candidato que você criou e, em seguida, recarregue o Cursor. Mantenha os artefatos do workspace e as evidências de verificação.
