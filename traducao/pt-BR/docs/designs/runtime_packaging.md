# Empacotamento de runtime

Status: Implementado pelo merge do #136; as evidências nativas nos hosts permanecem separadas.
Autor: @n3wth. Data: 2026-10-24.

Issues relacionadas: #121 e #122. Implementação: #136.

## Problema e escopo

Os usuários precisam de pacotes de runtime com os recursos exigidos por cada host. Um arquivo completo
do repositório também contém arquivos de desenvolvimento e ativos do site.

Gere os pacotes de runtime do Claude e da OpenAI a partir de uma única árvore de origem. Preserve as
permissões normais controladas pelo usuário. Não adicione novos hosts, serviços nem aprovação automática
de permissões. A validação do pacote não estabelece aprovação no diretório nem suporte de runtime.

## Contrato do pacote

Use `scripts/pack_plugin.py`, incorporado pelo merge do #136, como construtor único. `--target claude|openai`
seleciona o host. `--output` seleciona um novo destino. Gere uma pasta `egm-TARGET` e um arquivo
`egm-TARGET.zip`.

Coloque em allowlist os manifestos, as skills, as referências, as personas, os adaptadores nativos, a
documentação exigida, as licenças e os ativos de imagem. Inclua arquivos SVG e PNG em `docs/assets` para as
imagens do README. Exclua o conteúdo do site, testes, workflows, hooks, metadados de marketplace de
desenvolvimento e arquivos não relacionados.

O inventário de alvos é explícito:

- Compartilhado: `plugin.json`, `LICENSE`, `README.md`, `skills/*/SKILL.md`,
  `skills/*/agents/openai.yaml`, ativos e referências das skills, `agents/*.md`,
  `resources/*.md` e `resources/document_standards/*.md`.
- Guias compartilhados: `docs/index.md`, `docs/getting_started.md`, `docs/harnesses.md`,
  `docs/claude.md`, `docs/codex.md`, `docs/faq.md` e `docs/privacy.md`. Inclua `docs/releases.md`,
  adicionado pela preparação do release.
- Imagens compartilhadas: arquivos SVG e PNG em `assets/` e `docs/assets/`.
- Claude: `.claude-plugin/plugin.json`, `.claude-plugin/icon.png` e `.claude-plugin/agents/*.md`.
- OpenAI: `.codex-plugin/plugin.json`.

As constantes `SHARED`, `HOST` e `REQUIRED_SHARED` do construtor implementam este inventário. As
referências obrigatórias devem existir; os arquivos opcionais devem corresponder a esses caminhos.

Mantenha no runtime os guias de instalação, as instruções dos hosts, as personas, as skills e os padrões
de revisão. Exclua os documentos de design do repositório, `TESTING.md`, `CONTRIBUTING.md`, `AI_POLICY.md`
e o template de PR. Os guias incluídos devem apontar para esses documentos de desenvolvimento no GitHub.
Ler a documentação de desenvolvimento exige acesso à rede; executar as skills incluídas não exige. Verifique
os links Markdown relativos nos dois runtimes gerados. Uma edição em documento apenas de desenvolvimento não
pode exigir a regeneração do conteúdo do runtime.

Rejeite symlinks, caminhos fora da árvore de origem, arquivos obrigatórios ausentes, referências de manifesto
não empacotadas ou que não sejam strings, hooks e dependências MCP ou de app não suportadas.
Recuse uma pasta ou arquivo de saída que já exista. Um build com falha pode deixar uma saída parcial;
diagnostique a falha e use um novo destino na próxima tentativa.

Ordene as entradas do arquivo e use timestamps e modos de arquivo fixos. Verifique bytes idênticos no mesmo
ambiente de build. Não alegue reprodutibilidade entre versões de toolchain não testadas.

Não faça commit de um runtime do Claude gerado na `main`. O catálogo do marketplace do Claude instala a partir
da raiz do repositório. A publicação no diretório usa uma branch gerada. Veja
[Distribuição da branch de release do Claude](claude_release_branch_distribution.md).

## Permissões e limites dos hosts

Remova o hook de aprovação automática de permissões. Mantenha as ferramentas delimitadas nos adaptadores nativos
do Claude. As leituras de recursos usam as permissões normais do host. Uma leitura negada deve interromper o
revisor afetado, sem um veredito fabricado.

Os revisores somente leitura do Claude permitem `Read`, `Grep` e `Glob`. O synthesizer também permite `Agent`
e `Write` para delegação e relatórios. O bootstrap permite `Agent`, `Bash`, `Read`, `Grep`, `Glob`, `Write` e
`Edit` para a documentação. Essas listas de ferramentas não estabelecem um sandbox de sistema de arquivos ou
de rede.

Teste o isolamento do contexto pai separadamente do acesso ao sistema de arquivos e das instruções ou memória
adicionadas pelo host. Uma sonda da CLI do Claude não estabelece o comportamento do Cowork. O empacotamento da
OpenAI não estabelece suporte a todos os modos do ChatGPT.

## Validação e lançamento

- Teste o conteúdo obrigatório, a inclusão de imagens, as exclusões, caminhos inseguros, referências ausentes,
  a recusa de sobrescrita e a reprodutibilidade.
- Verifique as leituras de recursos permitidas e negadas contra o runtime gerado.
- Registre o SHA da origem, a identidade do artefato instalado, a versão do host/modelo e os resultados separados
  de instalação, workflow e isolamento.
- Preserve as lacunas de workflow e de isolamento na nuvem em
  [Cowork #105](https://github.com/google/elephant-goldfish-model/issues/105) e em
  [ChatGPT Work #106](https://github.com/google/elephant-goldfish-model/issues/106).
- O design e a implementação #136 já passaram por merge; mantenha as verificações de host com artefatos exatos.
- Coordene os artefatos marcados por meio do [design de releases](releases.md).

A publicação no diretório nas #121 e #122 continua separada. Confirme a conta responsável, os links de políticas,
a autoridade do publicador e os achados do provedor antes da submissão. Feche essas issues somente depois de
verificar a listagem publicada.

## Alternativas e decisões em aberto

Pacotes separados mantidos à mão divergiriam com o tempo. Um ZIP completo do repositório inclui conteúdo de
desenvolvimento desnecessário. Uma allowlist compartilhada mantém os limites do pacote explícitos e revisáveis.

A implementação de empacotamento #136 já passou por merge. A aprovação no diretório nas #121/#122 e a verificação
de host com artefatos exatos continuam separadas dessa implementação.
