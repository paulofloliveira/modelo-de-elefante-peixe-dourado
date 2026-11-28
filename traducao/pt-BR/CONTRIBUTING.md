# Contribuindo para o Plugin Elephant-Goldfish Model (EGM)

Damos as boas-vindas a contribuições! Todos ganham quando novas ideias, skills e perspectivas de revisores são compartilhadas com a comunidade de código aberto.

## Em qual trilha está minha mudança?

Escolha uma trilha antes de abrir uma issue ou PR. As regras completas de cada trilha estão em [Trilhas de contribuição e fluxo de trabalho](#trilhas-de-contribuio-e-fluxo-de-trabalho); esta seção aponta para elas.

Para sua primeira contribuição, escolha uma [issue com o label good first issue](https://github.com/google/elephant-goldfish-model/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) que não tenha responsável. Comente na issue dizendo que quer trabalhar nela. Confirme sua [cobertura do CLA do Google](#acordo-de-licena-de-contribuidor-cla) e execute as verificações listadas na issue antes de abrir um PR.

*   **Correção pequena dentro dos limites da Trilha 1:** abra um PR usando o
    [template de PR](.github/PULL_REQUEST_TEMPLATE.md).
*   **Nova funcionalidade, mudança arquitetural ou qualquer coisa acima dos
    limites da Trilha 1:** abra uma
    [issue de proposta de funcionalidade](https://github.com/google/elephant-goldfish-model/issues/new?template=feature_proposal.md)
    e siga as etapas da Trilha 2. Os documentos de design existentes estão listados em
    [docs/designs/README.md](docs/designs/README.md).

**Exemplo:** se um link da documentação estiver quebrado, corrija o destino em um branch, siga a [configuração de testes em TESTING.md](TESTING.md) e execute `pytest tests/unit/test_link_integrity.py`. Abra um PR da Trilha 1 usando o [template de PR](.github/PULL_REQUEST_TEMPLATE.md) e registre o resultado. Uma correção pequena como essa não precisa de issue nem de documento de design prévios.

Para dúvidas de uso, use o [Discussions Q&A](https://github.com/google/elephant-goldfish-model/discussions/categories/q-a).

## Princípios de design

Estes princípios gerais orientam o desenvolvimento do framework EGM:

*   **Humanos respondem pelos resultados**: a IA é parceira de exploração e revisão, mas os engenheiros humanos continuam responsáveis por todas as decisões de design e pelo código.
*   **UX centrada em artefatos**: propostas grandes, rascunhos e revisões pertencem a arquivos dedicados, e não devem ser despejados nos fluxos do chat.
*   **Especificações vivas**: código e especificações de design devem evoluir juntos.

## Trilhas de contribuição e fluxo de trabalho

Escreva um título curto de PR que comece com um verbo de ação. Use capitalização de frase e descreva a mudança. Omita palavras desnecessárias quando o sentido continuar claro. Mantenha artigos como "a" e "the" quando forem necessários para a clareza.
Exemplo: `Explain ignored agents folder warning in Claude Code`.

Adicione os labels aplicáveis: `docs` para documentação, `site` para o site, `ci` para GitHub Actions ou `deps` para dependências. Se você não puder aplicar labels, sugira-os na descrição do PR. Os mantenedores controlam `design-ready` e `pr-ready`. Um PR precisa do label para fazer merge. Você pode abrir o PR antes. A automação gerencia `design-needed` e `triage: passed`.

Todas as contribuições devem cumprir nossa [Política de IA e de contribuição automatizada](AI_POLICY.md): todo pull request exige um autor humano que tenha revisado e testado a mudança. Essa pessoa deve ser capaz de explicá-la por conta própria.

As contribuições seguem um modelo de recebimento em duas trilhas, definido em [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md):

### Trilha 1: Bug Fix / Minor Patch (`<= 100` linhas fora de testes, `< 3` arquivos centrais)
Correções pontuais, correções de digitação e acréscimos de testes que não alterem o comportamento central dos agentes nem toquem 3 ou mais arquivos centrais (`skills/`, `agents/`) podem ser enviados diretamente como Pull Request, sem issue ou documento de design prévio. PRs que excedam esses limites sem um documento de design aprovado recebem um label consultivo (`design-needed`) que recomenda alinhamento em duas etapas.

### Trilha 2: Feature / Architectural Change (alinhamento em duas etapas)
Qualquer nova skill, persona ou mudança que exceda `100` linhas fora de testes (ou que toque `>= 3` arquivos centrais em `skills/` ou `agents/`) segue o processo de Desenvolvimento Orientado a Especificação do EGM:

1.  **Entre em contato e alinhe (`design-ready`)**:
    Antes de investir em uma implementação grande ou em uma especificação completa, abra uma
    [Feature / Architectural Inquiry Issue](https://github.com/google/elephant-goldfish-model/issues/new?template=feature_proposal.md)
    (`.github/ISSUE_TEMPLATE/feature_proposal.md`) descrevendo o enunciado do problema e os `Goals` propostos vs. `Non-Goals`. Recomendamos usar `/egm-brainstorm` para preencher esta seção. Os mantenedores vão revisar e aplicar `design-ready` quando houver alinhamento sobre a direção.

2.  **Redija e revise a especificação de design**:
    Redija uma especificação técnica de design em `docs/designs/<name>.md`. Recomendamos usar `/egm-draft` e registrá-la em [`docs/designs/README.md`](docs/designs/README.md).
    Também recomendamos executar `/egm-review docs/designs/<name>.md` para submeter a proposta a um teste de estresse.

3.  **Envie um Design Doc PR e aguarde `pr-ready`**:
    Você pode abrir este PR antes de `design-ready` ser aplicado. Ele faz merge depois.
    Abra um **Design Doc PR** dedicado contendo `docs/designs/<name>.md`
    e `docs/designs/README.md` (referenciando sua issue alinhada com `Refs #<issue>` em vez de `Closes #<issue>`, para que a issue continue aberta).
    Quando os mantenedores fizerem o merge do Design Doc PR, a especificação é versionada na base de código, e os mantenedores trocam manualmente o label da issue para `pr-ready`.

4.  **Envie o PR de implementação**:
    Abra o PR de implementação (`Closes #<issue>`) referenciando `docs/designs/<name>.md`. Ele faz merge depois que a especificação for integrada e a issue tiver `pr-ready`. Para começar mais cedo, empilhe-o sobre o Design Doc PR como rascunho.

### Pull requests empilhados e tamanho

*   **Stack**: quando um PR depende de outro, use [pull requests empilhados](https://docs.github.com/en/pull-requests/how-tos/stacked-pull-requests) do GitHub.
    O Design Doc PR tem como alvo `main`. O PR de implementação tem como alvo o branch de design e permanece como rascunho até o design receber merge. Use `gh stack submit` ou `gh stack link <PR> <PR>` para PRs abertos. O GitHub não faz merge automático de um PR empilhado. Isso exige branches no repositório upstream. Contribuidores de fork podem preparar o stack localmente e, depois que o Design Doc PR receber merge, abrir o PR de implementação.
*   **Tamanho**: dê a cada PR uma única finalidade. Busque cerca de 200 linhas alteradas que um revisor precise ler e divida acima de cerca de 400 (veja o guia de [mudanças pequenas](https://google.github.io/eng-practices/review/developer/small-cls.html) do Google). Coloque renomeações, movimentações e exclusões em um PR próprio. Cada PR deve passar nos testes sobre o PR logo abaixo dele.
*   **Links**: uma funcionalidade tem uma única issue. Os PRs inferiores de um stack usam `Refs #<issue>`. O PR do topo usa `Closes #<issue>`. Uma correção pequena usa `Fixes #<issue>` quando existe uma issue. Coloque o trabalho de acompanhamento em uma nova issue.
*   **Limites**: os limites da trilha valem para o stack inteiro. Não divida uma funcionalidade em correções pequenas para evitar o processo de design.

## Issues e comentários de revisão

Pesquise issues e pull requests existentes pela skill, pelo host e pela versão afetados antes de abrir uma issue. Acrescente novos passos de reprodução ou evidências a uma issue existente quando ela cobrir o mesmo comportamento. Vincule trabalhos relacionados quando o escopo for diferente.

Escolha Bug para um comportamento que falha, Feature para um comportamento novo ou uma arquitetura, e Task para manutenção, documentação ou validação com escopo definido. Se você abrir a issue fora do seletor de issues do GitHub, copie o [template de issue](../../.github/ISSUE_TEMPLATE) correspondente e defina o tipo nativo da issue explicitamente. Por exemplo, passe `--type Task` para `gh issue create` ao criar uma Task.

Quando um mantenedor confirmar uma duplicata, use o comentário `Duplicate of #123` do GitHub e preserve, na issue canônica, quaisquer passos de reprodução exclusivos ou links de PR. Faça perguntas de uso no [Discussions Q&A](https://github.com/google/elephant-goldfish-model/discussions/categories/q-a).

Antes de comentar em um PR, leia o diff atual e as threads de revisão existentes. Responda na thread existente quando ela cobrir o achado. Para um achado novo, cite a linha ou o comportamento afetado, explique o impacto e peça uma mudança concreta. Por exemplo, “O exemplo de ajuda usa a flag antiga, então o comando sai com um erro de opção desconhecida. Atualize o exemplo para usar `--dry-run`.” Para feedback sobre o template, faça o link para o [template de PR](.github/PULL_REQUEST_TEMPLATE.md).

## Validação automatizada e testes

*   **Definições de skill**: garanta que todos os arquivos `SKILL.md` contenham frontmatter YAML válido (`name`, `description` e, opcionalmente, `disable-model-invocation`).
*   **Suítes de avaliação**: as skills devem incluir uma suíte de avaliação comportamental colocalizada em `skills/<skill_name>/test_scenarios.yaml` e instruções de verificação em `skills/<skill_name>/TEST.md`. Veja [TESTING.md](TESTING.md) para executar as verificações estáticas (`pytest tests/unit`).
*   **Formatação**: formate os arquivos Markdown com formatadores padrão (por exemplo, Prettier ou markdownlint).

## Acordo de Licença de Contribuidor (CLA)

As contribuições para este projeto devem vir acompanhadas de um [Contributor License Agreement](https://cla.developers.google.com/about) (CLA). Você (ou seu empregador) mantém os direitos autorais da sua contribuição; o acordo apenas nos dá permissão para usar e redistribuir suas contribuições como parte do projeto.

Se você ou seu empregador atual já assinaram o CLA do Google (mesmo que tenha sido para outro projeto), provavelmente não é preciso assinar de novo.

Acesse <https://cla.developers.google.com/> para ver seus acordos atuais ou assinar um novo.

## Diretrizes da comunidade

Veja nossa [declaração de acessibilidade](ACCESSIBILITY.md) para objetivos, limites atuais e como relatar barreiras de acessibilidade.

Este projeto segue as [Diretrizes de Comunidade de Código Aberto do Google](https://opensource.google/conduct/).
