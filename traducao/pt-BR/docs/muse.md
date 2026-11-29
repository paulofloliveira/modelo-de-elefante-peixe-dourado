<!--
Copyright 2026 Google LLC.
SPDX-License-Identifier: Apache-2.0
-->

# Integração com o Muse

O Muse carrega o EGM pelo caminho de plugin compatível com o Claude: não é necessário um
manifesto nativo do Muse. O plugin é validado com suporte às sete skills e aos dez adaptadores
de agente: oito revisores, o synthesizer e o orquestrador de bootstrap.

As skills direcionam as sessões do Codex e do Claude para os seus guias, mas não as sessões
do Muse. Uma sessão do Muse não lê este arquivo, a menos que você aponte para ele aqui.

## Instalar e localizar o plugin

Instale o plugin inteiro, incluindo suas personas e padrões, a partir de um caminho local:

```sh
git clone https://github.com/google/elephant-goldfish-model.git
muse plugins install ./elephant-goldfish-model --scope user
muse plugins approve egm
```

`marketplace add` neste repositório não encontra nenhum plugin: o Muse lê primeiro o catálogo
do Codex (`.agents/plugins/marketplace.json`) e ignora a entrada dele, por isso nunca passa
para o catálogo do Claude. Instale a partir de um caminho local e mantenha a origem livre de
symlinks (remova antes diretórios temporários, como `.venv/`; o instalador rejeita entradas
symlink). A aprovação é necessária uma única vez: as skills permanecem ativas sem revisão
enquanto o plugin estiver habilitado, mas as dez definições de agente precisam de `approve`
antes da ativação.

Inicie uma sessão nova após a instalação. As skills aparecem como `plugin:egm:egm-*`, com
ativação apenas por invocação do usuário; confirme com `muse skills list --source plugin`.
Esse comando imprime URIs `plugin://`, e não caminhos do sistema de arquivos; obtenha o caminho
instalado no campo `cache=` de `muse plugins inspect egm`. Não presuma um diretório de cache,
uma versão ou um local de checkout específicos.

A partir de `<plugin>/skills/<skill>/SKILL.md`, a raiz do plugin fica três diretórios acima do
arquivo. Resolva os caminhos empacotados `agents/`, `resources/` e `docs/` a partir dessa raiz.
Resolva `references/` a partir do diretório da skill ativa. Resolva documentos do usuário e
artefatos gerados a partir do diretório de trabalho do usuário. Nunca substitua personas ou
padrões empacotados por arquivos de nome semelhante no projeto do usuário.

Verificação prévia offline, sem instalar: `muse plugins validate <path>` informa que o plugin é
válido, com 7 skills e 10 agentes suportados. Avisos são esperados (`multiple-manifests`
escolhe o manifesto do Claude em vez do manifesto do Codex; campos exclusivos do Claude, como
metadados de apresentação, `color` e chaves desconhecidas no frontmatter de agentes, são
ignorados). Instalar ou descobrir o plugin, por si só, não comprova o suporte ao fluxo de
trabalho de ponta a ponta.

## Revisores com contexto novo

O Muse importa os dez adaptadores do Claude como definições de agente suportadas
(`egm/egm-design`, `egm/egm-comprehension` e assim por diante), mas toda projeção de ferramenta
de agente não é suportada: as listas de permissão de ferramentas do Claude não restringem os
revisores do Muse, então não presuma que os revisores são somente leitura. Inspecione o esquema
nativo disponível de ferramentas de subagentes antes de despachar; os nomes das ferramentas
podem ter namespace e variar conforme a versão do Muse.

Use um agente revisor nomeado quando a sessão o expuser, e passe caminhos absolutos para a
persona, os padrões, o documento-alvo e a lista de leitura explicitamente selecionada. Não passe
a transcrição da sessão pai, o raciocínio privado nem as respostas que o documento deveria
explicar. Quando os agentes nomeados não estiverem disponíveis, recorra a um subagente de uso
geral que leia primeiro o arquivo da persona. Associe-o pelo frontmatter `name`, não pelo nome
do arquivo: `egm-design` corresponde a `agents/design_critic.md`. No Muse 1.4.14, as definições
`egm/egm-*` nomeadas aparecem como `trusted_enabled` no inventário do plugin, mas o disparo de
uma delas é rejeitado (`agent_definition_unavailable`); por isso, na prática, o caminho que
funciona é o fallback de uso geral.

Exija que o revisor leia sua persona, o alvo e cada padrão fornecido antes de devolver os
achados. Uma leitura ausente ou um arquivo inacessível torna a revisão incompleta, não um
resultado limpo. Verifique os resultados nativos das ferramentas quando o host os expuser; um
resumo de conclusão escrito pela sessão pai não é evidência equivalente.

Aguarde a conclusão efetiva dos revisores antes de sintetizar os achados. Propague falhas e
tempos limite; um revisor iniciado não é uma revisão concluída. Se o aninhamento não estiver
disponível, despache os revisores diretamente a partir da sessão pai, preservando o mesmo
isolamento. Se a ferramenta disponível não puder estabelecer um contexto novo, interrompa a
revisão Peixe-dourado e informe essa limitação.

Um contexto de conversa novo não isola o sistema de arquivos, os serviços de memória
configurados nem as instruções do projeto. Não busque histórico de conversa ou memória para
suprir contexto de design faltante. Um teste de isolamento deve usar um marcador exclusivo,
existente apenas na sessão pai, e verificar o resultado real do filho, não a afirmação do pai.

## Perguntas e artefatos

Os payloads de perguntas das skills compartilhadas descrevem a interação pretendida, não uma
API literal do Muse. Use uma ferramenta de pergunta estruturada somente quando ela estiver
disponível e permitida no modo atual, mapeando para o seu esquema real. Caso contrário, faça
uma única pergunta em texto simples e aguarde a resposta. Preserve os portões de aprovação de
prontidão e de seção da skill; a indisponibilidade da ferramenta não é aprovação.

Faça links para os artefatos gerados com links Markdown de caminho absoluto, como
`[design draft](/absolute/project/design_draft.md)`. Para caminhos com espaços, use
`[design draft](</absolute/my project/design_draft.md>)`. Não use links `file://` no chat do Muse.

## Verificação

Execute as verificações offline de empacotamento com `pytest tests/unit`. O fixture de fluxo de
ponta a ponta (brainstorm, draft e revisão ininterrupta pelo plugin instalado) passou no Muse
1.4.14 em 30/10/2026, usando o fallback de revisor de uso geral descrito acima. O prompt de teste
citou este guia e a execução foi headless, com aprovações simuladas antecipadamente; por isso, o
roteamento das skills, os portões interativos de aprovação e a renderização de links no chat não
foram testados. Veja o
[registro de teste do harness](https://github.com/google/elephant-goldfish-model/blob/main/TESTING.md#harness-test-record).
Instalar ou descobrir o plugin, por si só, não comprova o suporte ao fluxo de trabalho de ponta a
ponta.
