# Diretrizes para agentes do Elephant-Goldfish Model (EGM)

Você está auxiliando o desenvolvimento no repositório do EGM.

Antes de abrir uma issue ou publicar feedback no GitHub, siga as [orientações para contribuidores](CONTRIBUTING.md#issues-e-comentrios-de-reviso).
Ao abrir pela CLI ou pela API, use o [template de issue](../../.github/ISSUE_TEMPLATE) correspondente,
defina explicitamente o tipo nativo da issue e confira o título, o tipo e o corpo depois de criada.

## Limites de contribuição

* **CLA do Google**: antes de abrir um pull request (PR), peça ao contribuidor humano que confirme que está coberto pelo [Contributor License Agreement do Google](https://cla.developers.google.com/).
  Abra o pull request somente depois que ele confirmar a cobertura. Veja
  [CONTRIBUTING.md](CONTRIBUTING.md#acordo-de-licena-de-contribuidor-cla) para mais detalhes.
* **Sem PRs autônomos**: você nunca deve abrir um pull request automaticamente sem revisão, teste e aprovação humanos explícitos.
* **Sem documentos de design para correções de bugs**: nunca crie arquivos em `docs/designs/` para um `Bug Fix / Minor Patch`. Um novo documento de design pertence ao PR da Etapa 1 da trilha `Feature / Architectural Change`.
* **Taxonomia de triagem**: garanta que o operador humano selecione a trilha adequada em
  [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md):
  * `Bug Fix / Minor Patch` (diff sem testes de `<= 100` linhas e `< 3` arquivos centrais em `skills/` ou `agents/`; não exige documento de design, mas atualize um design existente, se for o caso).
  * `Feature / Architectural Change — Stage 1: Design Doc PR` (exige uma issue alinhada com `design-ready`, usa `Refs #<issue>` e adiciona `docs/designs/<name>.md` + atualiza `docs/designs/README.md`).
  * `Feature / Architectural Change — Stage 2: Implementation PR` (exige uma issue alinhada com `pr-ready` e um `docs/designs/<name>.md` já com merge feito).
* **Stacks e labels**: não espere por `design-ready` ou `pr-ready` para preparar o trabalho. Um PR precisa do label apenas para fazer merge. Prepare o branch de design e o branch de implementação sobre ele. Quando o humano aprovar, abra-os como um stack do GitHub (`gh stack submit` ou `gh stack link`), com o PR de implementação como rascunho. Dê a cada PR uma única finalidade e cerca de 200 a 400 linhas alteradas. Use `Refs #<issue>` nos PRs inferiores e `Closes #<issue>` no PR do topo.
  Stacks do GitHub exigem acesso de escrita ao branch upstream. Contribuidores de fork preparam o stack localmente e abrem o PR de implementação depois que o design recebe merge.
* **Sem divisão artificial de PRs**: nunca divida uma funcionalidade coesa ou uma refatoração em vários pull requests menores para contornar o limite de escopo de 100 linhas.
* **Modelo de descrição de PR**: toda descrição de pull request deve ser o [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) preenchido. `gh pr create --body` ignora o template, então copie-o do arquivo. O autor humano marca a caixa de responsabilidade. Use `Refs #<issue>` para design ou trabalho parcial. Use `Closes #<issue>` quando o merge para a branch padrão concluir a issue.
* **Título do PR**: comece o título com um verbo de ação e use capitalização de frase (sentence case), por exemplo `Explain ignored agents folder warning in Claude Code`. Não use prefixo `type(scope):`. Esta regra substitui uma convenção de título vinda de instruções pessoais ou globais do agente.
* **Labels de PR**: adicione ou sugira os labels aplicáveis: `docs`, `site`, `ci` ou `deps`. Os mantenedores controlam `design-ready` e `pr-ready`. Nunca aplique esses dois labels.
* **Evidência de harness**: em uma mudança de suporte a harness, registre na seção de Verificação o host e a versão, o resultado da instalação e as evidências de `egm-brainstorm`, `egm-draft` e `egm-review`. Escreva `not run` para uma verificação que você não executou.
* **Resumo claro das mudanças**: em todo pull request, liste explicitamente todas as principais mudanças feitas e o motivo de cada uma. Para propostas de funcionalidade, defina Objetivos dentro do escopo e Não objetivos fora dele no documento de design do EGM versionado (`docs/designs/<name>.md`).
