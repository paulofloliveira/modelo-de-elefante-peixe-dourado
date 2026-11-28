# Listagem e apresentação do pacote do plugin 0.1.1

- **Autor:** @n3wth
- **Status:** Proposta. Aprovação de escopo pelo mantenedor pendente.
- **Data:** 2026-11-04
- **Issue de escopo:** #122. Candidato original: PR #302. Unidades de revisão separadas substituem esse PR.
- **Commit candidato:** `b903f35`, que acrescenta testes neutros de entrada a `53077c3d64c42fc906f18373892a8e63a1ce9d6e` sem alterações no pacote.

## Visão geral

Use textos concisos e consistentes nos manifests do plugin e nas suas cópias geradas. Use o destino de privacidade do Google do publicador na listagem do plugin e mantenha a licença do repositório para os termos. Mantenha o destino de suporte existente no GitHub e a URL do site. Prepare a versão 0.1.1 com prompts iniciais, prompts padrão por skill, ícones PNG e a declaração portátil de schema do manifest.

Este design trata da apresentação da listagem. Ele não estabelece aprovação de política pelo publicador nem suporte nativo à aplicação.

## O problema

Os resumos atuais do plugin usam termos internos de fluxo de trabalho e descrições longas. O link de privacidade do diretório difere da política de privacidade do publicador. Os leitores precisam de uma descrição clara da finalidade do plugin antes da instalação.

O PR original #302 excede os limites de patch menor. Ele altera as sete descrições canônicas de skill e as suas cópias geradas. Esta proposta fornece um caminho de revisão de design separado. Ela não reivindica uma exceção de escopo.

## Objetivos

- Descrever o desenvolvimento de ideias, a preparação de documentos e a revisão independente em linguagem simples.
- Usar uma única descrição curta para cada skill, nos arquivos canônicos e nos gerados.
- Definir a categoria da listagem na OpenAI como Productivity.
- Manter `https://egm.dev` como destino do site.
- Manter a página de issues do repositório como destino de suporte.
- Usar `https://policies.google.com/privacy` para `privacyPolicyUrl` e manter `https://github.com/google/elephant-goldfish-model/blob/main/LICENSE` para `termsOfServiceUrl`.
- Manter os arquivos de manifest válidos segundo o schema e os arquivos gerados do Claude iguais à saída do pacote.
- Acrescentar três prompts iniciais do plugin e um prompt padrão para cada uma das sete skills.
- Preservar os nomes de skill com prefixo EGM e os identificadores estáveis das skills.
- Empacotar sete ícones PNG de skill de 256x256, referenciá-los nos metadados YAML da OpenAI e manter as fontes SVG.
- Declarar o schema Agent Plugins 1.0.0 no manifest portátil e alinhar as versões dos hosts em 0.1.1.
- Testar prompts incompletos, uma solicitação não relacionada e uma proposta não voltada a software, com critérios de revisão fornecidos pelo usuário.

## Não objetivos

- Alterar as instruções das skills, as permissões dos revisores ou a lógica de execução.
- Adicionar um host, executor, ferramenta ou serviço de rede.
- Tratar a publicação no diretório como prova de suporte nativo ao fluxo de trabalho.
- Alterar o sistema de documentação do site ou a sua hospedagem.
- Afirmar que o Google oficialmente oferece suporte ao projeto.
- Substituir a licença de software por uma alegação de termos de serviço.

## Questões em aberto

- O publicador deve verificar se as páginas de política vinculadas se aplicam ao plugin.
- Um mantenedor deve aprovar o escopo da contribuição e os labels de etapa.
- Os revisores devem verificar se descrições mais curtas continuam úteis para a seleção de skills.

## Jornadas críticas do usuário

### Entender a listagem

- **Dado:** um leitor abre a listagem do plugin.
- **Quando:** o leitor lê o resumo e a lista de skills.
- **Então:** o leitor consegue identificar as principais tarefas do plugin sem terminologia interna de revisores.
- **Então:** a listagem não sugere suporte além dos limites existentes de executor e de host.

### Consultar informações de política e de suporte

- **Dado:** um leitor consulta os campos de desenvolvedor e de política.
- **Quando:** o leitor abre um link de site, suporte, privacidade ou termos.
- **Então:** cada campo abre o destino declarado, sem um caminho de repositório quebrado.

## Plano técnico

Atualize primeiro o manifest raiz canônico. Use os valores de metadados do commit candidato fixado acima, e não o head mutável do PR. Esse commit define os campos da listagem, as capacidades e as sete descrições de substituição. Atualize os manifests de compatibilidade somente onde o schema existente suportar o campo. Mantenha os campos específicos de plataforma e o requisito do executor local. Não adicione campos que os schemas de manifest rejeitem.

Encurte as descrições do frontmatter nos sete arquivos de skill canônicos. Mantenha inalterados o nome, o corpo do fluxo de trabalho e os caminhos relativos de referência de cada skill. Acrescente os prompts padrão e os caminhos dos ícones PNG no `agents/openai.yaml` de cada skill. Os corpos dos fluxos de trabalho permanecem inalterados. Os novos metadados mudam a forma como os usuários descobrem e invocam esses fluxos. Mantenha os nomes de skill com prefixo EGM e as cores de marca existentes. Acrescente os sete arquivos PNG ao inventário de recursos do empacotador. Mantenha as fontes SVG da arte existente e das verificações de paleta. Mantenha a declaração de schema em `.plugin/plugin.json`. Omita `$schema` do `plugin.json` raiz por compatibilidade com o `omp`. Alinhe em 0.1.1 as versões dos hosts raiz, Claude, Codex, Cursor e portável. Regenere o runtime do Claude com o empacotador existente. Não edite as cópias geradas de forma independente.

A descrição longa da listagem não pode ser o único registro dos limites de execução. A documentação de instalação mantém o requisito de revisor isolado, o suporte parcial em nuvem e os limites de permissão do host. O aviso de suporte do projeto permanece no repositório e no site. A revisão do publicador deve verificar a redação e os destinos de política antes do merge.

## Alternativas consideradas

### Alterar apenas os manifests de compatibilidade

Esta opção altera rapidamente a listagem visível, mas deixa os metadados canônicos inconsistentes. Os testes de consistência existentes rejeitam esse estado.

### Manter as descrições longas atuais das skills

Esta opção preserva a linguagem detalhada de acionamento, mas mantém nomes internos de etapas em um catálogo voltado ao usuário. O candidato selecionado usa descrições curtas e mantém o texto completo do fluxo de trabalho em cada skill.

### Separar cada descrição de skill em um PR menor

Esta opção cria limites artificiais de escopo e dificulta a revisão da consistência dos textos. Mantenha as sete descrições em um único PR de listagem e prompts.

### Publicar o texto da listagem sem prompts nem ativos PNG

Esta opção reduz a diferença do pacote, mas deixa a descoberta e a primeira invocação como decisões de revisão separadas. O lançamento usa unidades de revisão separadas para o texto da listagem e os prompts, para os ativos PNG e para os destinos de política do publicador. Cada unidade inclui seus testes e arquivos gerados. As unidades de funcionalidade mantêm os critérios da Etapa 2. Os prompts padrão expõem os fluxos existentes. Eles não contornam as verificações de entrada ausente nem concedem permissão para editar documentos.

### Manter apenas as referências a ícones SVG

Esta opção evita sete ativos-fonte adicionais. O candidato, em vez disso, fornece ativos PNG de tamanho fixo para o seletor do host e mantém a arte SVG canônica. Os arquivos PNG oferecem um formato de ativo separado para o host, e não evidência de que o host resolve o problema do ícone genérico. Mantenha a renderização nativa dos ícones como uma lacuna explícita de verificação.

A declaração portátil de schema e as versões alinhadas descrevem este mesmo candidato de pacote. Verifique o schema e o inventário de recursos gerados em conjunto, em vez de introduzir um sistema de pacotes separado.

## Requisitos não funcionais

- Preserve a validade do schema dos manifests e o conteúdo do pacote, fora das atualizações de metadados planejadas e dos sete ativos PNG acrescentados.
- Não acrescente requisições em tempo de execução nem dependências.
- Mantenha os links públicos de política e de suporte que o leitor pode abrir sem acesso de escrita ao repositório.
- Reverta os campos de metadados rejeitados e regenere o runtime se o publicador os rejeitar.

## Implementação detalhada

O candidato fixado altera 55 arquivos: 31 arquivos de fonte, de host e de teste, além de 24 arquivos gerados do Claude. Quatorze arquivos são ativos PNG: sete arquivos canônicos e sete cópias geradas. Os sete corpos canônicos das skills permanecem inalterados.

### Arquivos de fonte, de host e de teste (31)

- `.claude-plugin/marketplace.json`.
- `.claude-plugin/plugin.json`.
- `.codex-plugin/plugin.json`.
- `.cursor-plugin/plugin.json`.
- `.plugin/plugin.json`.
- `README.md`.
- `plugin.json`.
- `scripts/pack_plugin.py`.
- `skills/egm-bootstrap/SKILL.md`.
- `skills/egm-bootstrap/agents/openai.yaml`.
- `skills/egm-bootstrap/assets/icon.png`.
- `skills/egm-brainstorm/SKILL.md`.
- `skills/egm-brainstorm/agents/openai.yaml`.
- `skills/egm-brainstorm/assets/icon.png`.
- `skills/egm-draft/SKILL.md`.
- `skills/egm-draft/agents/openai.yaml`.
- `skills/egm-draft/assets/icon.png`.
- `skills/egm-drift-report/SKILL.md`.
- `skills/egm-drift-report/agents/openai.yaml`.
- `skills/egm-drift-report/assets/icon.png`.
- `skills/egm-resolve/SKILL.md`.
- `skills/egm-resolve/agents/openai.yaml`.
- `skills/egm-resolve/assets/icon.png`.
- `skills/egm-review-loop/SKILL.md`.
- `skills/egm-review-loop/agents/openai.yaml`.
- `skills/egm-review-loop/assets/icon.png`.
- `skills/egm-review/SKILL.md`.
- `skills/egm-review/agents/openai.yaml`.
- `skills/egm-review/assets/icon.png`.
- `tests/integration/test_codex.py`.
- `tests/unit/test_packaging.py`.

Os manifests definem o texto da listagem, os links de política, os prompts suportados, a declaração de schema e a versão 0.1.1.
O README distingue os fluxos de trabalho de software das revisões configuráveis de outros documentos.
As sete alterações em `SKILL.md` atualizam apenas as descrições do frontmatter.
As sete alterações em YAML acrescentam prompts padrão e caminhos PNG, preservando os nomes das skills.
O empacotador inclui os novos arquivos PNG.
Os testes unitários verificam as declarações de schema, os identificadores de prompt, os nomes de skill, as dimensões dos PNG e a igualdade de recursos.
Os testes nativos cobrem prompts iniciais incompletos, uma solicitação não relacionada e uma proposta que não é de software.

### Arquivos gerados do Claude (24)

Regenere estes arquivos com o empacotador existente. Não os edite de forma independente.

- `distributions/claude/.claude-plugin/plugin.json`.
- `distributions/claude/README.md`.
- `distributions/claude/plugin.json`.
- `distributions/claude/skills/egm-bootstrap/SKILL.md`.
- `distributions/claude/skills/egm-bootstrap/agents/openai.yaml`.
- `distributions/claude/skills/egm-bootstrap/assets/icon.png`.
- `distributions/claude/skills/egm-brainstorm/SKILL.md`.
- `distributions/claude/skills/egm-brainstorm/agents/openai.yaml`.
- `distributions/claude/skills/egm-brainstorm/assets/icon.png`.
- `distributions/claude/skills/egm-draft/SKILL.md`.
- `distributions/claude/skills/egm-draft/agents/openai.yaml`.
- `distributions/claude/skills/egm-draft/assets/icon.png`.
- `distributions/claude/skills/egm-drift-report/SKILL.md`.
- `distributions/claude/skills/egm-drift-report/agents/openai.yaml`.
- `distributions/claude/skills/egm-drift-report/assets/icon.png`.
- `distributions/claude/skills/egm-resolve/SKILL.md`.
- `distributions/claude/skills/egm-resolve/agents/openai.yaml`.
- `distributions/claude/skills/egm-resolve/assets/icon.png`.
- `distributions/claude/skills/egm-review-loop/SKILL.md`.
- `distributions/claude/skills/egm-review-loop/agents/openai.yaml`.
- `distributions/claude/skills/egm-review-loop/assets/icon.png`.
- `distributions/claude/skills/egm-review/SKILL.md`.
- `distributions/claude/skills/egm-review/agents/openai.yaml`.
- `distributions/claude/skills/egm-review/assets/icon.png`.

Acrescente os 14 ativos PNG listados acima. Não exclua nenhum arquivo-fonte. Não altere dependências.

### Unidades de revisão e ordem de merge

- O PR #314 atualiza o destino de privacidade do publicador em todos os manifests e mantém a licença do repositório para os termos. Ele tem como alvo `main` e exige aprovação do publicador.
- O PR #316 contém o texto da listagem, as descrições das skills, os prompts iniciais do plugin, os metadados de schema, as versões e as verificações do manifest do Cursor. Ele tem como alvo `main`.
- O PR #317 contém os prompts padrão da OpenAI por skill e seus testes de pacote e de prompt nativo. Ele tem como alvo a branch do #316.

O PR de política é independente. Os mantenedores podem rejeitá-lo sem bloquear as demais unidades. Os PRs de funcionalidade permanecem sujeitos a critérios até o merge deste design e até que a issue #122 receba aprovação de implementação. Faça o merge do #316 na `main` antes do #317. Depois do merge do #316, faça rebase do #317 sobre a `main`, redirecione o PR e repita as verificações e a revisão. Não faça o merge do #317 no branch pai temporário.

A revisão da listagem restaura, no texto da listagem, o aviso de suporte existente e o limite de nuvem parcial. Verificações empíricas mostram que os ícones PNG das skills não alteram o que o seletor do host exibe; por isso, a implementação mantém os ícones SVG das skills. Essa divisão segue a solicitação do mantenedor por finalidades distintas e diffs menores. Ela não cria uma exceção de patch menor para a funcionalidade.

### Aprovações exigidas

1. Obtenha a aprovação de escopo do mantenedor e o label `design-ready` da issue para a Etapa 1.
2. Faça o merge deste design e obtenha o label `pr-ready` da issue antes do merge da implementação.
3. Atualize os metadados canônicos e compare os campos suportados entre os manifests.
4. Regenere o runtime do Claude e inspecione o diff exato.
5. Execute os testes unitários, empacote os dois alvos e revise o texto da listagem.
6. Conclua a revisão humana independente e a revisão do publicador sobre os destinos de política.

Esses nomes de label seguem o template atual de PR do repositório. A prontidão para revisão não estabelece aprovação de escopo nem permissão para fazer o merge dos PRs de funcionalidade substitutos. A issue #122 continua sendo a referência de escopo de publicação. Este design não cumpre os requisitos de publicação dela.

## Testes exigidos

- Antes do merge das alterações nas descrições das skills, conclua a troca da distribuição do Claude conforme o [design de branch de lançamento](claude_release_branch_distribution.md). Mantenha o diretório gerado até que o caminho do publicador e do marketplace seja validado e que o responsável pela listagem confirme a troca de branch.
- Para cada host suportado que descobre skills a partir das descrições, compare os pacotes atual e proposto usando prompts de tarefa idênticos em sessões novas, com um pacote instalado por vez. Cubra cada skill alterada com um prompt correspondente que omita o nome dela e inclua solicitações adjacentes que não devam selecionar nenhuma skill do EGM.
- Registre as versões do host e do modelo, a revisão do pacote e o carregamento ou a ausência observada da skill em cada caso. Exija que a skill pretendida seja carregada sem novas falhas ou acionamentos falsos. Registre separadamente os hosts não suportados ou não testados. Invocações explícitas de prompt inicial contam como verificações de fluxo de trabalho.
- Execute a suíte completa de testes unitários do repositório.
- Gere os pacotes da OpenAI e do Claude com `scripts/pack_plugin.py`.
- Verifique a validade do schema dos manifests e a igualdade dos metadados compartilhados.
- Verifique a igualdade byte a byte do Claude gerado em relação à saída canônica do pacote.
- Verifique todas as versões dos hosts contra 0.1.1 e verifique o schema Agent Plugins 1.0.0 declarado.
- Verifique os sete prompts padrão quanto ao identificador de skill esperado.
- Verifique as assinaturas PNG, as dimensões de 256x256, os caminhos dos ícones, as fontes SVG mantidas e a igualdade dos recursos do pacote.
- Verifique que os corpos das skills e os caminhos de referência existentes não mudam.
- Execute os testes nativos opcionais contra o ZIP exato da OpenAI e registre seu checksum e a comparação dos arquivos instalados.
- Verifique que prompts iniciais incompletos não inventam documentos nem iniciam revisores.
- Invoque os prompts iniciais reais, sem afirmações extras sobre entrada ausente ou aprovação. Exija que a resposta solicite a entrada ausente.
- Verifique que uma solicitação aritmética não relacionada não inicia uma revisão.
- Verifique que dois revisores isolados leem a proposta que não é de software e os critérios sem alterar a proposta.
- Abra os destinos de site, suporte, privacidade e termos.
- Obtenha a revisão do publicador sobre a aplicabilidade da política e a seleção de categoria.

Testes offline aprovados não estabelecem instalação nativa nem suporte completo de revisão em nuvem. A renderização de ícones personalizados permanece não verificada. As verificações de recursos PNG não comprovam que o Codex exibe esses ícones. A implementação não pode fazer merge até que os requisitos de escopo, design, publicador e revisão humana sejam aprovados.

Use estes comandos a partir da raiz do repositório, com o ambiente de teste documentado:

```sh
python -m pytest tests/unit -q
python3 scripts/pack_plugin.py --target openai --output <temporary-directory>
python3 scripts/pack_plugin.py --target claude --output <temporary-directory>
git diff --check
git diff 0dfb5bf b903f35 -- skills/
```

Regenere o runtime do Claude com o comando de pacote do Claude e, em seguida, substitua o runtime versionado pelo diretório gerado `egm-claude`.
`tests/unit/test_frontmatter.py` verifica a estrutura dos metadados.
`tests/unit/test_packaging.py` compara o runtime gerado com a saída canônica do pacote.
Revise o diff de cada `SKILL.md` para verificar que apenas a descrição do frontmatter muda.
Os acréscimos de metadados YAML e de PNG são alterações planejadas separadas dentro dos diretórios das skills.

Execute os testes nativos pagos somente por opt-in explícito no candidato de implementação:

```sh
EGM_CODEX_RELEASE_ZIP=/absolute/path/to/egm-openai-0.1.1.zip \
  EGM_CODEX_LIVE=1 python -m pytest tests/integration/test_codex.py \
  -k 'starter_prompt or nonsoftware or unrelated_prompt' -v
```

### Evidências relatadas do candidato

Os testes iniciais revisados invocam apenas os prompts da listagem, sem afirmações sobre entrada ausente ou permissão.
Em `b903f35`, três casos nativos iniciais passam em 50,28 segundos com o Codex CLI 0.166.0. As respostas finais solicitam a entrada ausente. Nenhuma inicialização de revisor nem documento Markdown aparece.
A suíte unitária passa 336 testes e pula duas sondas nativas opcionais. O SHA256 do ZIP testado é `47178bb1b08d3b3ef4b663991bbd4b6542a64f91edfcaa30b9a7c2552d1c2df2`. Uma nova geração do pacote corresponde a este arquivo. A revisão altera apenas testes, de modo que os bytes do pacote permanecem inalterados.

A descrição do PR #302 relata estes resultados para `53077c3d64c42fc906f18373892a8e63a1ce9d6e`. Esta atualização do design registra esse relatório. Ela não reexecuta os testes nem inspeciona os rastros nativos.

- Suíte unitária: 336 passam e duas sondas nativas opcionais do host são puladas.
- Subconjunto nativo acima, no ZIP exato: cinco passam em 103,67 segundos.
- Três casos de prompt incompleto não iniciam revisores nem inventam documentos.
- A solicitação aritmética permanece fora do fluxo de revisão.
- Dois revisores em contexto novo leem a proposta e os critérios fornecidos, identificam a ausência de dados do responsável e de informações financeiras, e deixam a proposta inalterada.
- O relatório afirma que a validação de schema, a integridade do arquivo, os checksums, a paridade de interfaces e a comparação reproduzível de artefatos são aprovados.
- O relatório afirma que o ZIP final da OpenAI corresponde ao arquivo usado nesses cinco testes nativos.

O relatório também registra dois testes anteriores de fluxo de trabalho de software e de isolamento, que passaram em 457,62 segundos em um candidato anterior. Esses testes não foram reexecutados após as alterações de schema e de label. Eles não estabelecem sete aprovações nativas no head exato. Renderização de ícones personalizados, aplicabilidade da política do publicador, publicação no diretório e suporte ao host web permanecem não verificados por esses testes.

## Registro de revisão do design

Um revisor em contexto novo aplica as rubricas EGM Design Critic e Implementation Readiness à proposta anterior. Esta revisão amplia o escopo para o candidato 0.1.1 fixado e inventaria os 55 arquivos alterados. A revisão anterior não estabelece aprovação do escopo ampliado. A revisão independente desta versão, a revisão da política do publicador e o protocolo completo do EGM permanecem pendentes.
