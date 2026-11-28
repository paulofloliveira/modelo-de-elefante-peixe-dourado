# Harnesses

O EGM é um único conjunto de skills e personas. Este repositório serve como fonte do plugin para cada harness suportado. Nenhum harness recebe uma bifurcação do texto das skills.

## Instalação

| Harness | Instalação |
| --- | --- |
| ChatGPT desktop | Instale o [plugin EGM publicado](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357) (listagem apenas para desktop); veja o [empacotamento](codex.md#testar-um-pacote-local) para testes pessoais |
| Codex desktop | Instale o [plugin EGM publicado](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357) (listagem apenas para desktop) |
| Antigravity CLI | `agy plugin install https://github.com/google/elephant-goldfish-model` |
| Antigravity App | Execute `/plugin` ou veja as [instruções de instalação](#antigravity-app-e-antigravity-for-ides) |
| Antigravity for IDEs | Execute `/plugin` ou veja as [instruções de instalação](#antigravity-app-e-antigravity-for-ides) |
| Antigravity IDE (standalone) | Não suportado; veja as [instruções de instalação](#antigravity-app-e-antigravity-for-ides) |
| Claude Code | `claude plugin marketplace add google/elephant-goldfish-model && claude plugin install egm@egm` |
| Claude Cowork | Instale a partir de claude.ai/plugins ou do painel de plugins do Cowork, pelo marketplace `google/elephant-goldfish-model` |
| Codex CLI | `codex plugin marketplace add google/elephant-goldfish-model && codex plugin add egm@egm` |
| Importação em workspace do ChatGPT | Admin > Plugins > Add > Import marketplace, URL do repositório `https://github.com/google/elephant-goldfish-model`, caminho `.agents/plugins`; os limites de revisão na nuvem continuam valendo |
| omp | `omp plugin marketplace add google/elephant-goldfish-model && omp plugin install egm@egm` |
| Muse | `git clone https://github.com/google/elephant-goldfish-model.git && muse plugins install ./elephant-goldfish-model --scope user && muse plugins approve egm` |

Instale o plugin inteiro. Instaladores que copiam apenas `skills/` quebram o EGM, porque as skills leem `agents/` e `resources/document_standards/` em tempo de execução.

### Antigravity App e Antigravity for IDEs

- **Antigravity App**: execute `/plugin`, peça ao agente `Install https://github.com/google/elephant-goldfish-model` ou instale manualmente em `~/.gemini/config/plugins/egm/` usando os comandos abaixo.
- **Antigravity for IDEs (Extensão para Visual Studio Code)**: execute `/plugin`, peça ao agente `Install https://github.com/google/elephant-goldfish-model` ou instale manualmente em `~/.gemini/config/plugins/egm/` usando os comandos abaixo.
- **Antigravity IDE (Standalone)**: não suportado no momento. Embora o plugin e as skills carreguem de `~/.gemini/config/plugins/egm/`, o Antigravity IDE standalone (testado em macOS e Linux) não expõe a ferramenta de subagente com contexto novo (`invoke_subagent`) exigida para as revisões Peixe-dourado (`/egm-brainstorm` e `/egm-review`).

O Antigravity App e o Antigravity for IDEs compartilham o diretório global de plugins `~/.gemini/config/plugins/<name>/`. Para uma instalação manual nova, sem o CLI `agy`, copie o bundle de runtime completo para `~/.gemini/config/plugins/egm/` (copiar para um diretório de plugin já existente pode deixar arquivos obsoletos; por isso, ao atualizar, remova antes `~/.gemini/config/plugins/egm`):

```sh
git clone https://github.com/google/elephant-goldfish-model.git
cd elephant-goldfish-model
mkdir -p ~/.gemini/config/plugins/egm
cp -R plugin.json README.md LICENSE skills agents resources docs assets ~/.gemini/config/plugins/egm/
```

Recarregue a janela (ou reinicie o Antigravity App) e confirme que `egm` aparece na lista de plugins e que suas skills (`egm-brainstorm`, `egm-draft`, `egm-review`) estão disponíveis. A forma de comando dessas skills no Antigravity App e no Antigravity for IDEs ainda não foi verificada.

## Manifestos

O `plugin.json` da raiz é a fonte canônica da identidade do plugin, da versão, da descrição e dos metadados do publicador. Ele segue o formato portátil Agent Plugins 1.0.0; a chave `$schema` foi omitida porque o omp encaminha os manifestos que a declaram a um validador estrito, que rejeita `disable-model-invocation`. Atualize primeiro os valores compartilhados ali e depois os manifestos de compatibilidade; os testes unitários rejeitam divergências de metadados. Mantenha os campos específicos de cada plataforma nos manifestos existentes até que os testes de instalação justifiquem removê-los.

Os arquivos de marketplace são catálogos de descoberta que apontam para este pacote, não cópias das skills dele. Em especial, `.agents/plugins/` contém o catálogo do Codex, enquanto `agents/` contém as personas dos revisores. Todos os hosts compartilham o mesmo conteúdo de `skills/`, `agents/` e `resources/`.

| Harness | Manifesto | Skills | Subagentes |
| --- | --- | --- | --- |
| Antigravity | `plugin.json` | `skills/` (padrão) | `agents/` (padrão) |
| Claude Code | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | `skills/` (padrão) | adaptadores e orquestradores do Claude listados em `plugin.json` `agents` |
| Claude Cowork | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | `skills/` (padrão) | Os subagentes rodam dentro do Cowork; hooks não se aplicam |
| Codex | `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json` | caminho `skills` | Não incluído; um subagente de uso geral lê o arquivo da persona |
| ChatGPT | `plugin.json`, `.codex-plugin/plugin.json`; `.agents/plugins/marketplace.json` para importação em workspace | caminho `skills` | Detecte as ferramentas nativas na sessão atual; um agente de uso geral lê a persona |
| omp | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` (fallback compatível com o Claude) | `skills/` (padrão) | As personas de `agents/`/`.claude-plugin/agents/` são registradas como agentes `task` nativos |
| Muse | `.claude-plugin/plugin.json` (fallback compatível com o Claude) | `skills/` (padrão) | 10 adaptadores são importados como agentes; projeções de ferramentas não suportadas |

Os prompts das personas ficam em `agents/`, o diretório que o Antigravity varre em busca de subagentes. Cada persona tem um frontmatter com `name` e `description`; por isso, os harnesses que carregam `agents/*.md` registram essas personas como subagentes nomeados (`egm-design`, `egm-zoom-out` e assim por diante).

Ao adicionar uma persona de revisor, crie um adaptador do Claude em `.claude-plugin/agents/` e liste-o em `.claude-plugin/plugin.json`. O adaptador lê a persona compartilhada e define as ferramentas somente leitura e o isolamento de contexto do Claude. Isso evita impor nomes de ferramentas do Claude a outros hosts. No Claude Code, `/plugin` > Errors informará que a pasta `agents/` padrão é ignorada, porque o manifesto define `"agents"`; esse aviso é esperado e inofensivo (veja a [integração com o Claude](claude.md#alerta-do-claude-code-a-pasta-agents-padro--ignorada)).

## Delegação

As skills dizem "iniciar um subagente" e nomeiam uma persona. Cada harness associa essa expressão à sua própria ferramenta:

| Harness | Ferramenta de subagente | Personas nomeadas | Aninhamento |
| --- | --- | --- | --- |
| Antigravity | `invoke_subagent` | Sim | Sim |
| Claude Code | Ferramenta Agent (Task) | Sim | Até 3 níveis por padrão |
| Claude Cowork | Subagentes do Cowork | Sim | Os subagentes rodam dentro do Cowork |
| Codex | Ferramentas nativas de spawn/wait; inspecione o esquema disponível | Não | Detectar em tempo de execução; despacho direto como alternativa |
| ChatGPT | Ferramentas nativas de spawn/wait, quando expostas pela sessão atual de Work | Não | Detectar em tempo de execução; despacho direto como alternativa |
| omp | Ferramenta `task` | Sim | Sim |
| Muse | Subagentes nativos; inspecione o esquema disponível | A criação nomeada foi rejeitada na 1.4.14; alternativa de uso geral verificada | Detectar em tempo de execução; despacho direto como alternativa |

Quando um harness não tem persona nomeada, a skill inicia um subagente de uso geral e manda-o ler antes `agents/<file>.md`. Se um harness não puder aninhar subagentes, use o despacho direto em vez do synthesizer.

Uma revisão Peixe-dourado precisa de um contexto novo. Se um harness não tiver ferramenta de subagente, as skills de revisão param, em vez de rodar no mesmo contexto. Verifique a disponibilidade real das ferramentas, em vez de inferi-la pelo nome do produto. Isso vale para o Antigravity IDE standalone e para os modos do ChatGPT que não expõem delegação nativa com contexto novo.

Contexto novo de conversa não significa que o host omita seus arquivos de instrução. As opções `fork_context: false` e `fork_turns: "none"` do Codex isolam os turnos da conversa principal; elas não comprovam que as instruções do projeto ou do usuário são excluídas. Mantenha as convenções estáveis do workspace nos arquivos de instrução. Declare as premissas de revisão que o Peixe-dourado deve contestar como critérios explícitos de revisão.

## Diretório de artefatos

As skills gravam briefings, rascunhos e relatórios no diretório de trabalho ou, se o harness tiver um diretório de artefatos, para esse diretório. No Claude Code, no Claude Cowork, no Codex e no ChatGPT, você pode indicar outra pasta. Adicione esta linha ao seu prompt ou a um arquivo de instruções do agente que o seu harness carregue (`CLAUDE.md` ou `AGENTS.md`, no projeto ou no nível do usuário):

```text
EGM artifact directory: .dev/docs
```

Um caminho relativo é relativo ao diretório de trabalho. Se um caminho definido em um arquivo de instruções ficar fora do diretório de trabalho, depois de seguir links simbólicos, o EGM pede que você confirme antes de criar a pasta ou gravar nela. Se você recusar ou ninguém puder confirmar, como em uma execução headless, os arquivos vão para o diretório de trabalho. A resposta não é salva, então uma nova sessão pergunta de novo. Um caminho no seu prompt não precisa de confirmação. Os documentos de design e os demais arquivos do projeto não são movidos. O Claude Code lê o `AGENTS.md` de um projeto somente quando o projeto não tem `CLAUDE.md`.

Faça commit das especificações aprovadas em `docs/designs/` e das regras do projeto em `AGENTS.md`. Assim, colegas e agentes usam os mesmos arquivos versionados. Adicione `.dev/docs` ao `.gitignore` somente para manter os rascunhos temporários fora do git antes da aprovação.

## Status de suporte e contribuição com outros harnesses

**Antigravity CLI**, **Claude Code** e **Codex** passam nos fixtures automatizados de instalação e de fluxo de trabalho de ponta a ponta. As evidências de isolamento dos revisores são mais restritas: o isolamento dos turnos da conversa principal e a exclusão das instruções do host são resultados separados.

Os adaptadores de revisores do Claude definem `omitClaudeMd: true`; veja a [integração com o Claude](claude.md#isolamento-dos-revisores). No caso do Codex, a issue [#237](https://github.com/google/elephant-goldfish-model/issues/237) relata que o Codex CLI 0.166.0 forneceu arquivos `AGENTS.md` do projeto e do usuário, apesar de `fork_turns: "none"`. No caso do Antigravity CLI, a mesma issue relata `AGENTS.md` e `GEMINI.md` do projeto no contexto do revisor. São vazamentos de instruções do host relatados, e não evidência de que os turnos da conversa principal vazaram. O teste do Codex e a execução registrada do Antigravity verificam apenas o isolamento dos turnos da conversa principal; nenhum dos dois verifica a exclusão dos arquivos de instrução. Nenhum controle de exclusão específico do host está verificado aqui para o Codex ou o Antigravity.

**Claude Cowork** ([#105](https://github.com/google/elephant-goldfish-model/issues/105)) e **ChatGPT Work** ([#106](https://github.com/google/elephant-goldfish-model/issues/106)) têm caminhos de instalação funcionais, com lacunas abertas na verificação de rastros na nuvem. A orientação de prefixos do README cobre apenas o Antigravity (CLI agy), o Claude Code e o Codex. Para importações de workspace do ChatGPT, as skills são acessadas por `@egm` (veja [ChatGPT](codex.md#chatgpt)); a forma de comando no Claude Cowork ainda não está registrada.

O **omp** ([#186](https://github.com/google/elephant-goldfish-model/issues/186)) tem um caminho de instalação funcional. As skills são invocadas como `/skill:egm-<command>` (o omp registra um comando por skill; ele não tem namespace `/egm-*`). Verificado pela comunidade no omp v18.12.6: as sete skills são descobertas e resolvidas, e todas as nove personas de revisores são registradas como subagentes. Os fixtures de fluxo de trabalho de ponta a ponta ainda não são automatizados para o omp.

No omp, as leituras de `skill://` ficam restritas à pasta de cada skill e rejeitam travessia com `..`; por isso, os recursos da raiz do plugin (`resources/`, `agents/`, `docs/`) não podem ser lidos por caminhos `skill://` ([#455](https://github.com/google/elephant-goldfish-model/issues/455)). Até que um adaptador dedicado para o omp seja incluído na [#186](https://github.com/google/elephant-goldfish-model/issues/186), resolva a raiz física do plugin dois diretórios acima da pasta da skill (por exemplo, por meio de `realpath skill://<name>` ou do caminho físico exibido no cabeçalho de `read skill://<name>`) e leia os recursos da raiz do plugin por caminho absoluto.

O **Muse** (1.4.14) tem um caminho de instalação funcional. `muse plugins validate` informa que o plugin é válido, com as sete skills e os dez adaptadores de agentes suportados; todas as projeções de ferramentas de agentes não são suportadas, então as listas de ferramentas do Claude não restringem os revisores do Muse. Instale a partir de um caminho local; `marketplace add` neste repositório não descobre nenhum plugin, porque o Muse lê primeiro o catálogo do Codex. Os fixtures de fluxo de trabalho de ponta a ponta passaram em 2026-10-30 (brainstorm, rascunho e revisão em modo ininterrupto, com 15 revisores de contexto novo); agentes nomeados `egm/egm-*` não podem ser criados neste runtime, então os revisores usaram a alternativa de uso geral, lendo antes a persona instalada. Veja o [guia do Muse](https://github.com/google/elephant-goldfish-model/blob/main/docs/muse.md). Nenhuma skill direciona ainda uma sessão do Muse para esse guia ([#252](https://github.com/google/elephant-goldfish-model/issues/252)); por isso, aponte a sessão para ele.

O **Windsurf** (renomeado Devin Desktop em 2026-06-02; [#376](https://github.com/google/elephant-goldfish-model/issues/376)) tem roteamento experimental de workspace. Os arquivos de regra e de fluxo de trabalho resolvem diretamente os arquivos compartilhados `skills/*/SKILL.md`, `agents/*.md` e `resources/document_standards/*.md`. Eles não copiam o texto das skills. As revisões Peixe-dourado param se a delegação a subagentes com contexto novo e somente leitura não estiver disponível, e os revisores são iniciados com o perfil de subagente somente leitura do host. A execução do Devin CLI 3000.12.43 em 2026-11-10 foi aprovada em roteamento, pausas humanas, revisores somente leitura e isolamento por marcador da conversa principal, com todas as gravações de arquivo negadas; por isso, nenhum fluxo de trabalho chegou a um artefato final. O Devin Desktop e o Devin CLI executam o mesmo agente, o Devin Local, que substituiu o Cascade. A IDE Devin Desktop continua não testada. O CLI não lista `.windsurf/workflows/` como comandos de barra; pedidos `/egm-*` são roteados pela regra. Negar um prompt de permissão encerra o turno do host sem mensagem; envie uma mensagem de acompanhamento para continuar. Veja o [design](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/windsurf_support.md#recorded-cli-evidence-2026-11-10) para as evidências.

Veja o [registro de testes dos harnesses](https://github.com/google/elephant-goldfish-model/blob/main/TESTING.md#harness-test-record) para as superfícies testadas e os limites.

Recebemos com prazer contribuições de quem quiser ajudar a verificar e ampliar o suporte aos harnesses.

### Como contribuir com suporte a novos harnesses

Um harness só conta como suportado depois que `/egm-brainstorm`, `/egm-draft` e `/egm-review` rodarem de ponta a ponta a partir da instalação do plugin. Ao contribuir com suporte a outro harness:

1. Adicione à raiz do repositório o manifesto ou o arquivo de configuração apropriado (por exemplo, seguindo o padrão de plugin/extensão do harness).
2. Documente os passos de instalação, o mapeamento de manifestos e o mecanismo de delegação neste guia (`docs/harnesses.md`).
3. Verifique que `/egm-brainstorm`, `/egm-draft` e `/egm-review` rodam de ponta a ponta e anexe notas de verificação ou transcrições de execução na descrição do seu pull request (PR), conforme o [modelo de pull request](https://github.com/google/elephant-goldfish-model/blob/main/.github/PULL_REQUEST_TEMPLATE.md).
