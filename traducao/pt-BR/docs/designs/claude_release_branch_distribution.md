# Distribuição por branch de release do Claude

*   **Autor:** [@n3wth](https://github.com/n3wth)
*   **Status:** Rascunho
*   **Data:** 2026-10-29. Revisado em 2026-11-09: a Fase 6 foi dividida, e a Fase 6a pode ser executada primeiro.

## Visão geral

O diretório do Claude é o catálogo de plugins da Anthropic. O portal de submissão desse diretório analisa uma pasta de plugin em um repositório do GitHub. Hoje essa pasta, `distributions/claude`, contém o runtime do Claude, isto é, o pacote do plugin que os usuários instalam. `scripts/pack_plugin.py` a gera, e o repositório a commita na `main`. Este design interrompe esse commit. Depois que um mantenedor publica um release e dispara o publicador a partir da `main`, o publicador verifica o `egm-claude-<version>.zip` atestado e adiciona o conteúdo dele como um único commit em um branch gerado, `release/claude`. O diretório rastreia esse branch.

## Descrição do problema

Uma pasta gerada commitada exige sincronização manual com a fonte dela. O teste de atualidade detecta drift, mas não o regenera. A pasta foi adicionada em f91dccb. De lá até f0ba151, `git log --oneline f91dccb..f0ba151 -- README.md .claude-plugin agents
skills docs` lista 48 commits de fonte. `git log --oneline f91dccb^..f0ba151 --
distributions/claude` lista 38 commits da pasta, incluindo f91dccb.

`test_published_claude_runtime_is_current` compara cada byte da pasta com um build novo. Ele roda nas pull requests, então só detecta drift em relação a uma `main` que já está desatualizada. A PR #208 ("docs: note Antigravity (agy CLI) also requires /egm: prefix") alterou o `README.md` e foi mergeada sem regenerar a pasta. O teste agora falha na `main` e em todas as pull requests abertas, incluindo as do Dependabot. Trata-se de evidência histórica de f0ba151, não da `main` atual: o README empacotado foi sincronizado depois, e o #209 está fechado. A suíte offline atual passa. Uma sincronização pontual não impede o próximo drift.

### Restrições do portal do diretório

Fonte: Anthropic, [Envie seu plugin](https://claude.com/docs/plugins/submit), consultado em 2026-10-29.

*   O portal lê um repositório do GitHub, um caminho de plugin opcional (a pasta que contém `.claude-plugin/plugin.json`) e um branch ou tag rastreado opcional. Ele analisa cada novo commit do branch ou da tag rastreada. Ele não aceita um ZIP para listagem no diretório.
*   Uma organização tem uma submissão por repositório e caminho de plugin. Uma organização não pode alterar o repositório nem o caminho do plugin depois de enviar. Ela pode alterar o branch ou a tag rastreados nas configurações do plugin.
*   Se `plugin.json` define `version`, aumentá-la a cada release.
*   A etapa Validate do portal, executada em 2026-10-29 contra `google/elephant-goldfish-model`, caminho de plugin `distributions/claude`, branch `main` em f0ba151, passou com 6 avisos e 9 retenções de política. Uma retenção de política envia uma versão a um revisor. O autor não enviou nada.

## Objetivos

1.  A `main` não contém nenhuma cópia gerada do runtime do Claude.
2.  O diretório vê uma nova versão somente quando um mantenedor publica um release.
3.  A subárvore do plugin em `release/claude` contém exatamente os arquivos do `egm-claude-<version>.zip` atestado do release. O workflow não os reconstrói. A subárvore é a raiz do branch ou o caminho fixo da submissão existente.
4.  Uma pull request não pode falhar porque uma pasta gerada está desatualizada.
5.  Pull requests continuam falhando se o construtor do runtime estiver quebrado.

Os objetivos 1 e 4 passam a valer depois da Fase 6a (veja Implantação e reversão). Até lá, a cópia commitada e o teste dela permanecem. A latência entre o release e a listagem, da qual o objetivo 2 depende, não é medida (veja Questões em aberto).

## Não objetivos

*   Alterar o conteúdo do runtime ou do pacote da OpenAI.
*   Alterar a atestação do release, o `SHA256SUMS` ou o fluxo de release em rascunho.
*   Enviar ao diretório. Um mantenedor faz isso no portal.
*   Resolver as retenções de política do portal sobre nome, publicador e ícone.
*   Oferecer suporte a hosts que não sejam o Claude neste branch.

## Questões em aberto

1.  **Submissão existente e layout** (responsável: @n3wth; condiciona a Fase 4 e a Fase 6a): alguém já enviou este repositório ao diretório, de qualquer organização ou pelo formulário anterior do Console em `platform.claude.com/plugins/submissions`? O portal recusa uma segunda submissão para o mesmo repositório e caminho de plugin vinda de outra organização. A primeira submissão fixa o caminho do plugin. Este design usa, por padrão, a raiz de `release/claude`, com caminho de plugin vazio. Se existir uma submissão com o caminho de plugin `distributions/claude`, selecionar esse prefixo antes da publicação e preservá-lo durante toda a implantação. Qualquer outro caminho existente exige uma atualização do design antes da Fase 4. A conta do autor não tem submissão para este repositório. Esse fato não responde à pergunta para outras organizações. Antes de a Fase 6a ser mergeada, um mantenedor com a permissão Directory na organização do Google verifica o portal de desenvolvedores e o formulário anterior do Console, e registra o resultado na [#387](https://github.com/google/elephant-goldfish-model/issues/387).
    **Resposta para a Fase 6a (2026-11-09, @n3wth):** o plugin não foi enviado ao diretório. Pessoas podem tê-lo instalado pelo catálogo do marketplace. Essas instalações mantêm a cópia em cache até a versão mudar (veja Riscos). Esta resposta vem do conhecimento do proprietário. Fazer a verificação no portal antes da Fase 4.
2.  **Momento da análise pelo portal**: quanto tempo depois de um push o diretório analisa o novo commit? O portal documenta uma verificação agendada e um webhook de push opcional, mas nenhum intervalo, por isso a latência entre o release e a listagem não está quantificada.
3.  **Política da organização** (respondida pela Fase 4): uma política de Actions no nível da organização limita as escritas do `GITHUB_TOKEN`? O autor não consegue ler essa configuração. Um fork descartável em uma conta pessoal fez push do branch com o mesmo workflow, mas um fork não herda a política da organização.

## Jornadas críticas do usuário (CUJs)

### CUJ 1: o mantenedor publica um release

*   **Dado que**: um PR de release aumentou `version` nos manifestos de plugin listados em `docs/releases.md`. Existe uma tag `vMAJOR.MINOR.PATCH` na `main`. **Prepare draft release** (`release.yml`) gerou um rascunho com ZIPs atestados.
*   **Quando**: o mantenedor revisa e publica o rascunho e, em seguida, dispara **Publish Claude runtime branch** a partir da `main` com a tag do release.
*   **Então**: o workflow verifica a atestação, valida o arquivo antes da extração e adiciona um commit ao `release/claude`. O diretório analisa esse commit como uma nova versão.

### CUJ 2: o contribuidor altera um arquivo de fonte

*   **Dado que**: uma pull request aberta edita o `README.md` ou uma skill.
*   **Quando**: a pull request é testada e mergeada.
*   **Então**: nenhuma pasta gerada precisa ser atualizada. O `release/claude` não muda até o próximo release.

### CUJ 3: a verificação falha

*   **Dado que**: uma destas condições é verdadeira. O ZIP do Claude do release não tem atestação válida de `release.yml` na `main`. A versão do manifesto dele difere da tag. O release é um rascunho ou um pré-release.
*   **Quando**: o workflow é executado.
*   **Então**: o workflow falha antes de fazer push. O `release/claude` mantém a versão anterior, e o mantenedor vê uma execução com falha.

### CUJ 4: publicar manualmente um release existente

*   **Dado que**: um release existe, mas o `release/claude` não o contém. As causas incluem a primeira publicação do branch, um disparo omitido ou um push que falhou.
*   **Quando**: um mantenedor executa o workflow a partir da `main` com a tag.
*   **Então**: o branch ganha o commit desse release. Se o branch já tiver conteúdo idêntico, a execução informa isso e não altera nada.

## Arquitetura proposta

```mermaid
flowchart TD
  A[Maintainer publishes release and dispatches from main] --> B[Verify attestation and validate archive]
  B --> C[Safely extract validated regular files]
  C --> D[One commit on release/claude]
  D --> E[Directory portal scans the branch]
```

### Gatilho

`.github/workflows/publish-claude-branch.yml` roda somente em `workflow_dispatch`, com uma entrada `tag`. O código do workflow e do publicador deve vir da `main`, nunca de uma tag de release. Antes do checkout, exigir que `github.ref` seja igual a `refs/heads/main`; fazer o checkout explicitamente desse mesmo commit resolvido da main. O workflow verifica se a tag corresponde a `vMAJOR.MINOR.PATCH` e se o release não é um rascunho nem um pré-release. Ele também verifica se o commit marcado é um ancestral de `origin/main` (isso exige `fetch-depth: 0`). Registrar o commit confiável do workflow da main separadamente da tag de release e da fonte de build atestada.

Um evento `release` selecionaria o workflow e o código da tag, que podem estar desatualizados. Por isso, ele não é um gatilho com permissão de escrita neste design. O procedimento de release documentado inclui o disparo explícito a partir da main após a publicação.

### Verificar e extrair

`release.yml` gera os ZIPs do runtime na `main` e os atesta com as atestações de artefato do GitHub. Uma atestação é uma declaração assinada de que determinada execução de workflow produziu determinado arquivo. As notas de release orientam os usuários a verificá-la com `gh attestation verify`.

O novo workflow baixa o único asset de release `egm-claude-*.zip` e executa a mesma verificação com `--signer-workflow <repo>/.github/workflows/release.yml` e `--source-ref refs/heads/main`. Guardar o digest verificado da atestação, o SHA real da fonte e a identidade da execução do build. Rejeitar proveniência ausente ou ambígua. Registrar tanto o commit da tag quanto a fonte real atestada; não apresentar o primeiro como uma afirmação de proveniência. Em seguida, o workflow valida o ZIP inteiro antes de criar qualquer arquivo extraído. Ele não executa `pack_plugin.py`. Os bytes publicados são os bytes atestados, então o design não precisa presumir que o construtor produza saída idêntica em outro runner.

A validação do arquivo rejeita caminhos absolutos, componentes `..`, caminhos de unidade ou UNC, barras invertidas, bytes NUL, caminhos duplicados ou com colisão de maiúsculas e minúsculas, e conflitos entre arquivo e diretório. Rejeitar links simbólicos e tipos especiais de arquivo. Rejeitar mais de 4.096 entradas ou mais de 64 MiB de dados descompactados declarados no total, antes de ler os dados das entradas, e impor esse limite de bytes durante a leitura. Verificar o CRC de cada entrada. Esses limites estão acima do tamanho atual do runtime e exigem uma mudança de design para serem aumentados. Falhar de forma restritiva diante de metadados não suportados. Somente depois que todas as entradas passarem, gravar os arquivos regulares em um novo diretório de staging privado, usando caminhos relativos validados. Nunca chamar um extrator de ZIP irrestrito. Verificar novamente os caminhos e os bytes em staging antes de montar um commit. Qualquer falha remove o staging e deixa o branch remoto inalterado.

### Commit do branch

`scripts/publish_runtime_branch.py` recebe o ZIP, um novo diretório de staging, a tag, o commit marcado, a proveniência verificada, o caminho de plugin configurado, o remoto e o nome do branch. Seu contrato:

| Regra | Comportamento |
|---|---|
| Entradas | A tag deve corresponder a `vMAJOR.MINOR.PATCH` sem zeros à esquerda. Cada identidade de commit deve ter 40 dígitos hexadecimais minúsculos. A proveniência deve incluir o digest SHA-256 verificado e a identidade da execução do build. O prefixo do plugin deve ser vazio ou `distributions/claude`. Violações geram `ValueError`. |
| Arquivo | Validar o arquivo inteiro antes de qualquer extração, usando as proteções acima. A pasta em staging deve conter os mesmos caminhos e bytes do ZIP. |
| Manifesto | `.claude-plugin/plugin.json` deve existir na pasta, e o `version` dele deve ser igual à tag sem o `v`. |
| Busca do branch | `git ls-remote --exit-code` com saída 0 busca a ponta com `--depth=1`. Saída 2 inicia um branch órfão. Qualquer outra saída gera `RuntimeError`. |
| Repetição | Se os caminhos e bytes do ZIP sob o prefixo configurado forem iguais à árvore do branch, o script retorna sem fazer commit. Essa verificação ocorre antes da regra de Ordem, por isso repetir o release mais recente tem sucesso. |
| Ordem | O script recusa uma versão inferior à do branch. Também recusa a mesma versão com conteúdo diferente. As versões são comparadas como trios de inteiros. |
| Commit | Um commit como `github-actions[bot]`, com assunto `Release <tag>`. O corpo registra `Tagged-commit`, `Attested-source`, `Artifact-digest`, `Build-run` e `Publisher-commit` separadamente das saídas verificadas do workflow. A ancestralidade da tag não é proveniência do artefato. |
| Push | `git push origin HEAD:refs/heads/<branch>` sem force. Uma falha do Git gera `RuntimeError` com a mensagem do Git. |
| Bytes | Toda chamada ao Git é executada com `core.autocrlf=false` e `core.safecrlf=false`, para que os bytes commitados sejam iguais aos bytes do ZIP em qualquer plataforma. |

A árvore contém apenas os arquivos do ZIP sob o prefixo de plugin selecionado. O caminho padrão do manifesto é `.claude-plugin/plugin.json`; para uma submissão existente de `distributions/claude`, ele é `distributions/claude/.claude-plugin/plugin.json`. Rejeitar uma mudança de prefixo depois da primeira publicação do branch. Cada commit armazena uma cópia completa de cerca de 250 kB, então o histórico cresce cerca de 250 kB por release.

### Tratamento de falhas e ordem

*   Uma verificação com falha, uma divergência de versão, uma versão anterior, um rascunho ou pré-release, ou um push recusado faz o job falhar. O branch permanece inalterado. O mantenedor corrige a causa e executa o job novamente ou executa o workflow manualmente.
*   Um grupo de concorrência executa as publicações uma de cada vez e não cancela uma execução em andamento. O GitHub mantém uma execução em andamento e uma pendente por grupo, e uma execução pendente mais recente substitui uma mais antiga. Se dois releases forem publicados em um intervalo curto, o GitHub pode ignorar o mais antigo. Então, a regra de versão anterior recusa a reexecução da tag mais antiga, que é o resultado pretendido.
*   Não há force push nem exclusão. Para corrigir um release ruim, publicar uma versão superior.

### Segurança

*   O workflow define `permissions: {}` no topo. A verificação e a extração usam um job somente leitura. Um job de push separado recebe `contents: write`, consome somente os arquivos verificados em staging e a proveniência, e repete as verificações de caminho e de bytes. Nenhum dos dois jobs executa código da tag ou do arquivo extraído. Ambos usam o mesmo commit protegido do workflow da branch main.
*   O workflow fixa as actions pelo SHA do commit, como fazem os outros workflows. A tag passa por uma variável de ambiente. O workflow a compara com uma expressão regular antes do uso. O workflow não usa segredos além do token do job. O token chega ao Git como um `http.extraheader` mascarado, definido por variáveis de ambiente para uma etapa, e o checkout não persiste credenciais.
*   A atestação vincula o `release/claude` a um ZIP que o `release.yml` gerou na `main`. Ela não vincula o ZIP ao commit apontado pela tag, e o `docs/releases.md` permite que a fonte atestada seja diferente da tag. Quem pode criar uma tag já tem acesso de escrita. Este design aceita essa diferença e registra as duas identidades explicitamente, em vez de rotular o commit marcado como a fonte atestada. Ele depende da ruleset de tags `v*` listada nesta seção.
*   O design não garante que somente este workflow possa fazer push. As rulesets do GitHub restringem por ator, não por workflow. Um mantenedor com acesso de escrita pode fazer push de um commit comum no `release/claude`, e o portal o analisa como uma versão.
*   Um mantenedor aplica estas configurações na Fase 3, que termina antes do início da Fase 4. A primeira é uma ruleset no `release/claude` que bloqueia exclusões e atualizações que não sejam fast-forward. A segunda é uma ruleset nas tags `v*` que limita quem pode criá-las. Hoje só o branch padrão tem ruleset, e não há regras para tags.

### O que permanece na main

`scripts/pack_plugin.py`, `scripts/prepare_release.py` e os testes deles permanecem na `main`. Se o construtor quebrar, uma pull request continua falhando por meio de `test_runtime_bundle_is_complete_and_reproducible` em `tests/unit/test_packaging.py`, que constrói os dois runtimes, e por meio de `tests/integration/test_claude.py`. Nenhum dos dois compara com uma cópia commitada.

## Alternativas consideradas

### Alternativa A: manter a cópia commitada e regenerá-la com um bot

*   **Prós**: o caminho do plugin continua `distributions/claude` na `main`.
*   **Contras**: um bot precisa de permissão para fazer push na `main`, o que a ruleset do branch padrão proíbe sem um bypass. Se o portal rastrear a `main`, cada commit do bot vira uma versão analisada. Pull requests paralelas que alteram as mesmas entradas entram em conflito nos arquivos gerados.
*   **Motivo da rejeição**: ela adiciona acesso de escrita à `main` e análises extras do diretório para resolver um problema que desaparece quando a cópia não é commitada.

### Alternativa B: regenerar em um hook de pre-commit

*   **Prós**: os commits locais incluem uma pasta atualizada. Nenhuma mudança no lado do servidor.
*   **Contras**: adiciona uma etapa de instalação para cada contribuidor, e alguns a pularão. Hoje, um teste com falha é o único aviso para regenerar a pasta, e isso não impediu o drift.
*   **Motivo da rejeição**: o CI ainda precisa pegar o que o hook deixa passar, então uma pasta desatualizada ainda pode fazer pull requests falharem.

### Alternativa C: enviar a raiz do repositório

*   **Prós**: nada a gerar.
*   **Contras**: o diretório analisa a pasta inteira, incluindo o site, os testes, os workflows e os documentos de contribuição que o pacote do runtime deixa de fora. Cada merge na `main` vira uma versão analisada.
*   **Motivo da rejeição**: muda o que o diretório revisa e lista.

### Alternativa D: enviar o ZIP do release ou rastrear uma tag

*   **Prós**: os ZIPs já existem e são atestados.
*   **Contras**: o diretório não aceita ZIP. Uma tag rastreada permanece no seu commit até a configuração mudar, e o `docs/releases.md` proíbe mover uma tag. Cada release exigiria, portanto, uma edição manual de configurações.
*   **Motivo da rejeição**: o envio de ZIP não é possível, e rastrear tags acrescenta uma etapa manual a cada release.

### Alternativa E: reconstruir a partir da tag e comparar com o ZIP

*   **Prós**: uma segunda verificação independente do ZIP atestado.
*   **Contras**: adiciona um segundo caminho de build e presume que o construtor gera bytes idênticos em outra imagem de runner, algo que os testes do repositório só verificam em um ambiente. Uma divergência falsa bloquearia releases.
*   **Motivo da rejeição**: a atestação já vincula o ZIP ao build que o `release.yml` executou. A verificação extra acrescenta um modo de falha e nenhuma garantia nova.

### Alternativa F: colocar as etapas do Git no workflow e eliminar o script

*   **Prós**: menos arquivos. Nenhum Python entre o workflow e o Git.
*   **Contras**: etapas de shell em YAML não podem ser executadas na suíte de testes unitários. As proteções contra versões anteriores, a mesma versão com outro conteúdo, quebras de linha e um push recusado não teriam teste no Ubuntu nem no Windows.
*   **Motivo da rejeição**: o script tem testes unitários que rodam nos dois sistemas operacionais e um ensaio em um fork. O shell em YAML não tem nenhum dos dois.

### Alternativa G: manter a cópia commitada até as Fases 2 a 5 terminarem

*   **Prós**: as instalações do marketplace mantêm o runtime da lista de permissões. A implantação mantém uma única ordem.
*   **Contras**: cada alteração em um arquivo de fonte empacotado ainda exige regeneração manual, e o teste de atualidade continua fazendo falhar as pull requests que a omitem (veja Descrição do problema). As Fases 2 a 5 não têm cronograma e dependem da Questão em aberto 1 e de mudanças de configuração feitas por um mantenedor.
*   **Motivo da rejeição**: o custo continua por um tempo desconhecido. A exclusão não depende do publicador quando não existe submissão.

A Alternativa C rejeita a raiz do repositório para o diretório, porque o diretório revisa e lista aquilo que analisa. O catálogo do marketplace é um canal diferente: ele copia arquivos para o cache de plugins do usuário e não lista nada. O catálogo usava a raiz do repositório antes da [#347](https://github.com/google/elephant-goldfish-model/pull/347).

## Riscos e mitigações

| Risco | Mitigação ou aceitação |
|---|---|
| As 9 retenções de política impedem uma versão de ser listada até que um revisor as libere. | Aceito. Este design não as altera. |
| Uma submissão existente usa um caminho de plugin diferente. | A Questão em aberto 1 (submissão existente e layout) condiciona a Fase 4 e a Fase 6a. |
| O intervalo de análise do portal não está documentado, então a latência é desconhecida (Questão em aberto 2). | Aceito. Medir na Fase 5 e registrar aqui. |
| Uma publicação com falha ou recusada depois de um release estar público deixa o diretório na versão anterior. | Aceito. A execução com falha é o sinal (CUJ 3). Nenhum alerta extra é adicionado. |
| Um release equivocado chega ao diretório. | Veja Tratamento de falhas e ordem. |
| Alguém com acesso de escrita faz push de um commit ruim para o `release/claude`. | Veja Segurança. O design aceita pushes comuns feitos por quem tem acesso de escrita. |
| Os novos testes ainda não foram executados em um runner Windows contra a `main`. | Eles passaram em `windows-2025` em um fork (veja Plano de verificação). A primeira execução no repositório real é a verificação. |
| Entre as Fases 4 e 6a, o `release/claude` leva um `docs/releases.md` empacotado que ainda descreve a pasta commitada. | Aceito. O próximo release após a Fase 6a corrige isso. Esta linha se aplica somente quando a Fase 6a é executada depois da Fase 4. |
| Depois da Fase 6a, uma instalação pelo marketplace copia o repositório inteiro, incluindo o site e os testes, e não o runtime da lista de permissões. | Aceito. O catálogo usava `"source": "./"` antes de [#347](https://github.com/google/elephant-goldfish-model/pull/347). Ambas as fontes instalam o conteúdo da `main`, então nenhum conteúdo não lançado se torna acessível. Os ZIPs do runtime continuam na lista de permissões. |
| Depois da Fase 6a e antes da Fase 4, nenhum branch contém um runtime que o portal do diretório possa analisar. | Aceito. Nesse caso, não existe submissão, e a Fase 4 cria o branch antes de qualquer submissão. |
| A causa da falha no Cowork em [#322](https://github.com/google/elephant-goldfish-model/issues/322) não foi verificada. | O gate da Fase 6a exige uma verificação de sincronização do Cowork antes do merge. |
| Clientes que instalaram a partir de `./distributions/claude` mantêm a cópia em cache enquanto `version` permanecer igual. | Aceito. A próxima mudança de versão os atualiza a partir da raiz do repositório. |

## Implantação e reversão

| Fase | Mudança | Gate antes da próxima fase |
|---|---|---|
| 1 | Confirmar que a `main` atual passa na suíte offline; o drift histórico do README já foi corrigido e o #209 está fechado. | Os testes unitários passam no SHA da main registrado. |
| 2 | Fazer o merge da pull request que adiciona o script, os testes e o workflow. | Os testes e a análise de workflows do repositório passam. Nenhum dos arquivos dela entra no pacote do runtime, então o teste de atualidade não é afetado. |
| 3 | Um mantenedor adiciona as duas rulesets acima. | As rulesets aparecem nas configurações do repositório. |
| 4 | Depois que a Questão em aberto 1 for respondida, configurar o prefixo fixo do plugin e disparar a partir da main com a tag do release mais recente. | A subárvore selecionada é igual ao ZIP do release, as identidades de proveniência são registradas, e a etapa Validate do portal passa para esse repositório, branch e caminho de plugin exatos. |
| 5 | Para uma nova submissão, usar o caminho validado na Fase 4. Para uma submissão existente, preservar o repositório e o caminho de plugin dela e alterar apenas o branch rastreado para `release/claude`. | O portal aceita a análise no caminho selecionado, e o proprietário confirma que a listagem agora rastreia o branch gerado. |
| 6a | Uma pull request exclui `distributions/claude` e o teste de atualidade, restaura a fonte do catálogo e faz as edições da Fase 6a descritas no Plano detalhado de implementação. | Os testes unitários passam. Adicionar uma cópia do branch da pull request como marketplace seguido de `claude plugin install egm@egm` tem sucesso. Um mantenedor adiciona um fork cujo branch padrão contém a mudança como marketplace no Claude Cowork, e o marketplace sincroniza. |
| 6b | Uma pull request faz as edições da Fase 6b, que descrevem o publicador. | Depois do próximo release, o `release/claude` ganha o commit desse release. |

A Fase 4 seleciona o layout; a Fase 5 preserva essa escolha.

### Ordem da Fase 6a

A Fase 6b sempre vem depois da Fase 5. A Fase 6a tem duas posições permitidas:

*   **Uma submissão ao diretório rastreia `distributions/claude` na `main`.** A Fase 6a não pode começar até que a Fase 5 tenha verificado essa submissão no branch gerado. Manter o mesmo prefixo `distributions/claude` no `release/claude` permite excluir a cópia gerada da `main`; isso não altera o caminho de plugin da submissão.
*   **Não existe submissão ao diretório.** A Fase 6a pode ser executada depois da Fase 1 e antes das Fases 2 a 5. A Questão em aberto 1 precisa ter uma resposta registrada antes.

A Fase 6a pode ser executada primeiro porque a cópia commitada tem um custo em cada mudança. A [#347](https://github.com/google/elephant-goldfish-model/pull/347) apontou o catálogo do marketplace para `distributions/claude`. Ela atribui a falha de sincronização do Cowork em [#322](https://github.com/google/elephant-goldfish-model/issues/322) a dois manifestos do Claude abaixo da raiz do catálogo: o manifesto da raiz e o manifesto da pasta commitada. A Fase 6a remove o segundo manifesto e restaura `"source": "./"`. A alternativa está em Alternativas consideradas (Alternativa G).

A reversão das Fases 1 a 4 consiste em desativar o workflow, pedir a um mantenedor que remova a ruleset de `release/claude` e excluir o branch. O branch é gerado e não contém nada que não esteja em um release. Depois da Fase 5, a recuperação só avança (veja Tratamento de falhas e ordem). Um caminho de plugin errado exige uma nova submissão. Quando existe uma submissão, restaurar a pasta commitada depois da Fase 6a não restaura a listagem antiga, porque a submissão não aponta mais para ela. Quando não existe submissão, a reversão da Fase 6a consiste em reverter a pull request dela. A reversão restaura a pasta, o teste de atualidade e a fonte de catálogo da [#347](https://github.com/google/elephant-goldfish-model/pull/347). Se a verificação do Cowork falhar depois do merge, reverter a pull request.

## Recursos adicionais

*   Anthropic, [Envie seu plugin](https://claude.com/docs/plugins/submit) e [Publique no diretório](https://claude.com/docs/directory/publish).
*   Anthropic, [Checklist de pré-envio do plugin](https://claude.com/docs/plugins/pre-submission-checklist).
*   [Empacotamento do runtime](runtime_packaging.md), [Releases](../releases.md), [Pacotes do diretório](../directory.md).

## Plano detalhado de implementação

### Arquivos-alvo a criar ou modificar

#### 1. `scripts/publish_runtime_branch.py` (Criar, Fase 2)

*   **Tipo / escopo**: script Python, apenas com a biblioteca padrão.
*   **Alterações propostas**: `validate_and_extract(archive, staging)` valida todas as entradas antes de gravar arquivos. `verify_archive(folder, archive)` verifica novamente a árvore em staging, e `publish` impõe o contrato de branch acima. A linha de comando recebe os caminhos do arquivo e do staging, a tag, o commit marcado, o registro de proveniência verificado, o remoto, o branch (padrão `release/claude`) e o prefixo de plugin configurado. Ele valida, extrai, verifica e, então, publica. Ele imprime `Published <tag> on <branch>` ou `Already current: <tag> on <branch>`.

#### 2. `.github/workflows/publish-claude-branch.yml` (Criar, Fase 2)

*   **Tipo / escopo**: workflow do GitHub Actions chamado **Publish Claude runtime branch**, disparado somente a partir da main, com verificação somente leitura e um job de push separado, com permissão de escrita, em `ubuntu-24.04`.
*   **Alterações propostas**: estas etapas são executadas em ordem nos dois jobs.

| Etapa | Comportamento |
|---|---|
| Guarda | Exigir `workflow_dispatch` e `github.ref == refs/heads/main` antes de qualquer checkout ou uso de entrada não confiável, nos dois jobs. |
| Checkout | Fixar `actions/checkout` pelo SHA. Usar explicitamente o SHA protegido do workflow da main, `fetch-depth: 0` e `persist-credentials: false`. Nunca fazer checkout da tag para executar código do publicador. |
| Resolver tag | Receber `inputs.tag` por meio de `env`. Validar a sintaxe de versão semântica, resolver o commit dela e exigir ancestralidade na main. Registrar o commit da tag e o commit do publicador separadamente. |
| Baixar e verificar | Exigir um release publicado que não seja pré-release. Baixar exatamente um ZIP correspondente do Claude. Verificar a atestação com o workflow signatário aprovado e a referência de fonte da main; guardar o digest verificado, o SHA real da fonte e a identidade da execução do build. Rejeitar saída de verificação incompleta ou ambígua. |
| Validar e preparar staging | No job somente leitura, validar o arquivo inteiro antes da extração e, em seguida, gravar somente arquivos regulares validados no staging privado. Verificar os caminhos e bytes em staging contra o arquivo. Passar o arquivo, o staging e a proveniência por meio de um artefato de job com digest verificado. |
| Publicar | No job com permissão de escrita, verificar novamente o digest do artefato, os bytes do staging, a proveniência, a versão do manifesto e o prefixo fixo. Montar o cabeçalho de token mascarado por meio de `GIT_CONFIG_*` somente para a etapa de push. Executar somente o código protegido do publicador da main. |

O workflow define `permissions: {}` no nível superior, permissões de leitura no job de verificação e `contents: write` somente no job de push. Um único grupo de concorrência, `publish-claude-branch`, tem `cancel-in-progress: false`.

#### 3. `tests/unit/test_publish_runtime_branch.py` (Criar, Fase 2)

*   **Tipo / escopo**: testes unitários contra um repositório bare local. O workflow não tem teste além dos linters e da execução manual.
*   **Alterações propostas**: cada caso verifica que o remoto permanece inalterado quando espera uma falha.
    *   A primeira release cria o branch com o autor bot, o assunto e os campos de proveniência separados para tag, fonte, digest, execução e publicador, e sem linha de coautor.
    *   Os bytes CRLF e LF são preservados.
    *   Uma release posterior avança em fast-forward, mantém o pai e remove os arquivos excluídos.
    *   Conteúdo idêntico não publica nada.
    *   O histórico não relacionado que já está no branch é mantido.
    *   `verify_archive` rejeita arquivos alterados, extras e ausentes, e uma entrada corrompida.
    *   Antes de qualquer gravação da extração, rejeitar path traversal, caminhos absolutos e de unidade, barras invertidas, entradas duplicadas ou com colisão de maiúsculas e minúsculas, links simbólicos, arquivos especiais, colisões entre arquivo e diretório, quantidade ou tamanho excessivo de entradas e verificações de CRC com falha. Verificar que o staging e o remoto permanecem inalterados.
    *   `publish` rejeita as tags `1.2.3`, `v01.2.3` e `v1.2.3;echo`, o commit `abc`, uma versão de manifesto diferente da tag e uma pasta sem manifesto. Também rejeita uma versão inferior à do branch, a mesma versão com outro conteúdo e uma versão malformada já presente no branch.
    *   Um remoto inacessível gera `RuntimeError("git ls-remote failed")`.
    *   Um hook `pre-receive` que recusa o push gera `RuntimeError("git push failed")` (ignorado no Windows, que não tem um shell POSIX).
    *   Um build real publica na raiz e em `distributions/claude` em repositórios separados. Uma mudança posterior de prefixo é rejeitada.
    *   As guardas do workflow rejeitam disparos a partir de tag ou de branch que não seja a main, antes do checkout. Falha na verificação impede o job de escrita. O código da tag nunca é executado. SHAs distintos da tag e da fonte atestada permanecem distintos nos metadados do commit resultante.
    *   A linha de comando publica, repete como operação sem efeito e sai com código diferente de zero em uma pasta adulterada.

#### 4. Alterações das Fases 6a e 6b (Modificar ou excluir)

*   **Tipo / escopo**: uma pull request para a Fase 6a. Uma pull request para a Fase 6b.
*   **Fase 6b**: as edições de `docs/directory.md` e `docs/releases.md` abaixo, e a primeira edição de `docs/designs/runtime_packaging.md`, descrevem o publicador. Quando a Fase 6a é executada antes da Fase 4, escrever um texto provisório nesses três lugares: informar que a `main` não contém runtime gerado e que a publicação no diretório segue este design. Em seguida, a Fase 6b aplica o texto abaixo.
*   **Fase 6a** faz todas as demais alterações desta lista.
*   **Alterações propostas**:
    *   Excluir `distributions/claude/`.
    *   `.claude-plugin/marketplace.json`: restaurar `"source": "./"`. A raiz do repositório contém `.claude-plugin/plugin.json`.
    *   `tests/unit/test_harnesses.py`: em `test_marketplace_resolves_shared_package`, esperar que a fonte do catálogo do Claude resolva para a raiz do repositório. Verificar que a raiz contém exatamente um manifesto do Claude. Não pesquisar as pastas `.git`, `.claude`, de ambiente virtual ou `node_modules`, que podem conter outros checkouts.
    *   `.gemini/styleguide.md`: remover o invariante "Runtime Bundle Parity" e a entrada "Checked-In `distributions/claude/` Runtime Tree".
    *   `docs/designs/ask.md` e `docs/designs/triz_integration.md`: remover a etapa que regenera `distributions/claude`.
    *   Em `tests/unit/test_packaging.py`, excluir `test_published_claude_runtime_is_current`. `build` e `ROOT` continuam em uso, e nenhuma importação fica sem uso.
    *   `docs/directory.md`: substituir as cinco primeiras frases do parágrafo que começa com "For Anthropic, the generated runtime is checked in" (até "Do not commit ZIPs.") por: "For Anthropic, dispatching the publisher from `main` after a release adds the runtime to `release/claude`. In the directory portal, use repository `google/elephant-goldfish-model` with tracked branch `release/claude` and the fixed plugin path validated in rollout. Preserve an existing submission's path. Do not commit the runtime or ZIPs to `main`." Manter as frases sobre a OpenAI.
    *   `docs/releases.md`: alterar o passo 2 para "Run `pytest tests/unit`. Include any migration notes in the PR." Alterar o passo 6 para: "Publish the draft manually only after review. Then dispatch **Publish Claude runtime branch** from `main` with the released tag to add it to `release/claude`. If it fails, fix the cause and run it again from `main` with the tag. Directory publication is separate." A numeração não muda. Este arquivo está no pacote do runtime. Se alguém o editar antes de a pasta ser excluída, o teste de atualidade falha. Ele é o único arquivo empacotado entre os listados.
    *   `docs/designs/runtime_packaging.md`: substituir o parágrafo que começa com "Generate `distributions/claude` from the same builder" por "Publish the Claude runtime to `release/claude` from the attested release archive. See [Claude release-branch distribution](claude_release_branch_distribution.md)."
    *   `docs/designs/runtime_packaging.md`: também alterar "overwrite refusal, reproducibility, and generated freshness" para "overwrite refusal, and reproducibility". `docs/designs/releases.md` permanece sem alterações.
    *   `docs/designs/skill_icons.md`: substituir "Regenerate `distributions/claude`; do not edit its copies independently." por "Do not edit generated copies independently."
    *   Executar `grep -rn "distributions/claude" . --exclude-dir=.git
        --exclude=claude_release_branch_distribution.md
        --exclude=plugin_listing_presentation.md` antes e depois. O segundo arquivo excluído é um registro de uma mudança concluída. Os resultados esperados antes são `.claude-plugin/marketplace.json`, `.gemini/styleguide.md`, `docs/directory.md`, `docs/releases.md`, `docs/designs/ask.md`, `docs/designs/runtime_packaging.md`, `docs/designs/skill_icons.md`, `docs/designs/triz_integration.md`, `tests/unit/test_harnesses.py`, `tests/unit/test_packaging.py` e arquivos abaixo de `distributions/claude/`. Depois não deve haver nenhum.

### Plano de verificação

*   **Compilação/build**: não se aplica. O script é interpretado.
*   **Testes unitários**: executar `pytest tests/unit` no Ubuntu e no Windows contra a integração atual da main. A falha histórica em f0ba151 e as execuções em fork abaixo não estabelecem o status da implementação revisada. O #209 está fechado; não usar o merge dele como dependência de implantação.
*   **Análise estática e linting**: `actionlint` e `zizmor` não relatam nada sobre o workflow, incluindo `zizmor --persona=auditor`. A análise de segurança do Actions do repositório é executada na pull request.
*   **Requisito de cobertura de testes**: toda guarda implementada deve ter um teste que falhe quando for removida. As verificações de mutação do autor, de 2026-10-29, cobriram o protótipo anterior, não as fronteiras de confiança revisadas da extração e do workflow.
*   **E2E/integração**: o autor executou essas verificações históricas do protótipo em 2026-10-29 e excluiu o fork. Elas não verificam o workflow revisado de dois jobs somente da main, o extrator seguro, o prefixo alternativo nem os campos de proveniência. A Etapa 2 deve executar novamente as verificações desses contratos revisados antes da implantação.
    *   Localmente, contra o release v0.1.0 do repositório real: a verificação da atestação passou, e o ZIP de 63 entradas foi publicado em um repositório bare de testes como um único commit. Uma repetição não gerou commit.
    *   Em um fork descartável com o Actions habilitado e o token padrão somente leitura, as execuções deram estes resultados. O workflow Tests passou em `ubuntu-24.04` e `windows-2025`. **Prepare draft release** atestou os ZIPs. Publicar um release cuja tag não tinha o workflow não o disparou. Uma execução manual criou o `release/claude` a partir de v0.1.0. Uma tag fora da main falhou na verificação da tag. Uma repetição informou "Already current". Publicar um rascunho v0.1.1 disparou o workflow pelo evento de release e avançou o branch em fast-forward com um pai. Cada árvore do branch era igual ao ZIP do release correspondente. Os logs da execução não continham token.
    *   No mesmo fork, com a versão final do script e do workflow, o workflow recusou um pré-release na etapa de download. Uma repetição de v0.1.1 foi uma operação sem efeito. O script recusou v0.1.0 depois de v0.1.1. Cada uma dessas execuções deixou o branch inalterado. O workflow Tests passou nos dois sistemas operacionais.
    *   A etapa Validate do portal, no `release/claude` do fork na raiz do repositório, com caminho de plugin vazio, passou. Ela relatou 96 arquivos, 6 avisos e 6 retenções de política. As retenções que citam o proprietário `google` não apareceram porque o proprietário do fork é uma conta pessoal.
    *   Não executado: um push para o repositório real e a etapa Validate do portal sobre o `release/claude` do repositório real. A Fase 4 fornece as duas verificações.

*Redigido com o EGM (Elephant-Goldfish Model). Revisado após três revisões do EGM em 2026-10-29. A divisão da Fase 6 foi revisada com `/egm-review-loop` em 2026-11-09.*
