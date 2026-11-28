# Guia de estilo de revisão do Elephant-Goldfish Model (EGM)

Revise pull requests apenas por defeitos de alta severidade em correção, empacotamento, segurança ou especificação nas linhas alteradas. Nunca publique observações de estilo, banners de resumo ou sugestões especulativas em linhas não tocadas.

## 1. Invariantes do repositório

* **Nomenclatura de skills e agentes**: todo arquivo `skills/<dir>/SKILL.md` deve incluir frontmatter YAML com `name` igual ao nome do diretório (`egm-*`) e uma `description` não vazia. Todo arquivo `agents/<slug>.md` usa um nome de arquivo em snake_case sem o prefixo `egm-` (por exemplo, `agents/design_critic.md`, `agents/implementation_readiness.md`, `agents/zoom_out.md`, `agents/comprehension.md`), enquanto seu `name` no frontmatter usa `egm-*` e inclui uma `description` não vazia.
* **Tabelas GitHub Flavored Markdown**: nunca use linhas de continuação com `:` de várias linhas em tabelas Markdown. Cada linha da tabela deve ficar em uma única linha para que o GitHub a renderize corretamente.
* **Integridade dos links relativos**: todos os links Markdown relativos e âncoras `#heading` internas ao documento devem resolver no disco.
* **Segurança do GitHub Actions (`zizmor`)**: mantenha as `permissions` do fluxo de nível superior mínimas (`{}` ou `contents: read`). Declare escopos de escrita somente no job específico que precisa deles e defina `persist-credentials: false` em `actions/checkout`.
* **Falha silenciosa e precisão dos comentários**: sinalize exceções engolidas, fallbacks de erro sem registro e comentários ou docstrings alterados que contradigam a implementação.

## 2. Registro de regras negativas (não sinalizar)

Não sinalize nenhuma das convenções intencionais do repositório a seguir:

* **Ausência de `$schema` no `plugin.json` da raiz**: o `plugin.json` da raiz omite `$schema` de propósito, para que os parsers do OhMyPi (`omp`) e do OpenCode não rejeitem o manifesto. O manifesto do Copilot CLI em `.plugin/plugin.json` contém `$schema`.
* **Caminhos de arquivos de agentes em snake_case**: arquivos em `agents/` e `.claude-plugin/agents/` não usam o prefixo `egm-` no nome do arquivo (`agents/design_critic.md`, e não `agents/egm-design.md`). Nunca peça aos contribuidores que renomeiem caminhos válidos de agentes em snake_case para `agents/egm-*.md`.
* **SHAs fixos em `.github/workflows/`**: as regras de segurança do repositório exigem pins de SHA de Actions e anotações `zizmor: ignore[...]` com justificativas inline.
* **Limites da consultoria de escopo**: não duplique verificações de escopo ou de template tratadas por `.github/workflows/pr-scope-advisory.yml`.

## 3. Regras de formatação de comentários

* **Abertura direta**: comece todo comentário com `[High]: <resumo do defeito em 1 frase>. <correção em 1 frase>`. Nunca imprima metarrótulos como `BLUF:`, `Bottom line:`, `Summary:` ou `Issue:`.
* **Sugestões commitáveis**: inclua um bloco `suggestion` do GitHub de 1 a 5 linhas somente quando aplicar o bloco corrigir o defeito por completo, sem edições posteriores.
* **Prosa técnica concisa**: mantenha as frases com até 25 palavras, na voz ativa e no presente. Evite travessões, ponto e vírgula, elogios de preenchimento e preâmbulos com contagem de itens.
* **Respeite a contestação do autor**: não reabra nem discuta uma thread depois que um contribuidor ou mantenedor responder `intended`, `by design` ou `won't fix`.
