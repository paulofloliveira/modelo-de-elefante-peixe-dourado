<!--
Copyright 2026 Google LLC.
SPDX-License-Identifier: Apache-2.0
-->

# Integração com o Codex

## Instalação e localização do plugin

Para o app de desktop, instale o [plugin EGM publicado](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357). Essa listagem é apenas para desktop.

Para o Codex CLI, instale o plugin inteiro, incluindo suas personas e seus padrões:

```sh
codex plugin marketplace add google/elephant-goldfish-model
codex plugin add egm@egm
```

Inicie uma sessão nova após a instalação. Selecione a skill `egm` instalada entre as skills disponíveis. Use o caminho absoluto do `SKILL.md` que ela descobrir; não presuma um diretório de cache, uma versão ou um local de checkout específicos.

A partir de `<plugin>/skills/<skill>/SKILL.md`, a raiz do plugin fica três diretórios acima do arquivo. Resolva os caminhos empacotados de `agents/`, `resources/` e `docs/` a partir dessa raiz. Resolva `references/` a partir do diretório da skill ativa. Resolva os documentos do usuário e os artefatos gerados a partir do diretório de trabalho do usuário. Nunca substitua personas ou padrões empacotados por arquivos de nome semelhante do projeto do usuário.

Se o prompt do usuário ou o arquivo de instruções do agente (`AGENTS.md`) tiver uma linha `EGM artifact directory: <path>`, grave briefings, rascunhos e relatórios nessa pasta. Resolva um caminho relativo a partir do diretório de trabalho. Se um caminho vindo de `AGENTS.md` ficar fora do diretório de trabalho, depois de seguir links simbólicos, peça ao usuário que confirme antes de criar a pasta ou gravar nela. Se ele recusar ou ninguém puder confirmar, use o diretório de trabalho e informe o motivo. Crie a pasta se ela não existir.

No ChatGPT Work, uma skill pode ser exposta por meio de um identificador de recurso na nuvem, enquanto os arquivos de apoio ficam no bundle local instalado. Para esses arquivos, use o caminho instalado informado pelo inventário de skills ou pelos metadados de instalação; não monte identificadores de recursos na nuvem para caminhos de apoio arbitrários. Se nenhum caminho instalado estiver disponível, informe a capacidade ausente em vez de adivinhar um local de cache. Leia os nomes de arquivo e o frontmatter dos revisores a partir do bundle: um papel como `egm-design` corresponde a `agents/design_critic.md`, não a `agents/design.md`. Confirme cada caminho resolvido antes do despacho.

## Revisores com contexto novo

Inspecione o esquema disponível da ferramenta nativa de subagentes. Os nomes das ferramentas podem ter namespace e variar conforme a versão do Codex. Quando `spawn_agent` expuser `fork_context`, defina explicitamente `fork_context: false` para cada revisão Peixe-dourado. Quando o esquema expuser `fork_turns`, use `fork_turns: "none"`. Isso vale também para os revisores iniciados por um synthesizer. Use um agente de uso geral e passe caminhos absolutos para a persona, os padrões, o documento-alvo e a lista de leitura explicitamente selecionada. Não passe a transcrição da conversa principal, o raciocínio privado nem as respostas que o documento deveria explicar.

Exija que o revisor leia sua persona, o alvo e cada padrão fornecido antes de devolver os achados. Uma leitura ausente ou um arquivo inacessível torna a revisão incompleta, e não um resultado limpo. Verifique os resultados das ferramentas nativas quando o host os expuser; um resumo de conclusão escrito pela conversa principal não é evidência equivalente.

Aguarde a conclusão real dos revisores antes de sintetizar os achados. Propague falhas e tempos esgotados; um revisor iniciado não é uma revisão concluída. Se o aninhamento não estiver disponível, despache os revisores diretamente pela conversa principal, preservando o mesmo isolamento. Se a ferramenta disponível não puder estabelecer um contexto novo, interrompa a revisão Peixe-dourado e informe essa limitação.

Um contexto novo de conversa não isola o sistema de arquivos, os serviços de memória configurados nem as instruções do projeto. Não recupere o histórico da conversa nem a memória para suprir contexto de design que esteja faltando. Um teste de isolamento deve usar um marcador exclusivo da conversa principal e verificar o resultado real do filho, não a afirmação da conversa principal.

As opções `fork_context: false` e `fork_turns: "none"` se referem aos turnos da conversa principal. Elas não comprovam que o Codex exclui os arquivos de instrução do host. A issue [#237](https://github.com/google/elephant-goldfish-model/issues/237) relata que o Codex CLI 0.166.0 injetou arquivos `AGENTS.md` do projeto e do usuário, apesar de `fork_turns: "none"`. Considere a exclusão dos arquivos de instrução como não verificada, a menos que uma sonda separada do contexto do filho confirme isso para a versão do host testada.

## Perguntas e artefatos

Os payloads de pergunta das skills compartilhadas descrevem a interação pretendida, não uma API literal do Codex. Use uma ferramenta de pergunta estruturada somente quando ela estiver disponível e permitida no modo atual, mapeando-a ao esquema real. Caso contrário, faça uma única pergunta em texto simples e aguarde a resposta. Preserve os pontos de aprovação de prontidão e de seção da skill; a indisponibilidade de uma ferramenta não equivale a aprovação.

Vincule os artefatos gerados com links Markdown de caminho absoluto, como `[design draft](/absolute/project/design_draft.md)`. Para caminhos com espaços, use `[design draft](</absolute/my project/design_draft.md>)`. Não use links `file://` no chat do Codex.

## Verificação

Execute as verificações offline de empacotamento com `pytest tests/unit`. Os testes nativos de fluxo de trabalho, opcionais, estão documentados em [TESTING.md](https://github.com/google/elephant-goldfish-model/blob/main/TESTING.md). Eles exigem um Codex CLI autenticado e consomem uso do modelo. Apenas instalar ou descobrir o plugin não comprova o suporte a fluxo de trabalho de ponta a ponta.

## ChatGPT

Instale o [plugin EGM publicado](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357) no app de desktop do ChatGPT. Essa listagem é apenas para desktop; ela não comprova suporte a sessões de Work na nuvem.

### Testar um pacote local

Para testes pessoais, abra Plugins > Add > Upload plugin archive no ChatGPT. Empacote os arquivos de runtime a partir da raiz do repositório:

```sh
python3 scripts/pack_plugin.py --target openai --output /tmp/egm-chatgpt
```

Use um diretório de saída novo. Envie `/tmp/egm-chatgpt/egm-openai.zip` e instale o plugin no app de desktop do ChatGPT. Use **Try in chat** em uma nova thread que rode localmente. O teste anterior de Work na nuvem em `TESTING.md` é anterior à declaração deste pacote como apenas para desktop. Mantenha os catálogos de marketplace do repositório e os arquivos de desenvolvimento fora deste arquivo. O pacote de diretório da OpenAI declara execução local porque o bootstrap usa comandos de shell. A listagem usa a extensão OpenAI do manifesto portátil; o manifesto de compatibilidade do Codex mantém os metadados correspondentes para as instalações nativas. Mantenha a pasta `.claude-plugin/` fora do arquivo da OpenAI: seus adaptadores de agentes pertencem à integração com o Claude Code. Plugins públicos de diretório não podem incluir hooks.

Os workspaces Enterprise, Business e Edu podem importar o plugin em Admin > Plugins > Add > Import marketplace. Defina a URL do repositório como `https://github.com/google/elephant-goldfish-model` e o caminho do marketplace como `.agents/plugins`. As skills ficam acessíveis por `@egm` para interação direta. Verifique as ferramentas nativas no chat atual antes de iniciar uma revisão Peixe-dourado. Algumas sessões de Work do ChatGPT expõem o `spawn_agent` nativo com `fork_turns: "none"`. Use as instruções de contexto novo acima quando essas ferramentas estiverem disponíveis. Se elas estiverem ausentes, pare e informe que o isolamento está indisponível; nunca simule revisores no contexto principal. A disponibilidade em uma sessão de Work não comprova suporte em todos os modos ou contas do ChatGPT.
