# Site e documentação do EGM

- **Autor:** @n3wth
- **Status:** Proposta. A aprovação do escopo pelo mantenedor está pendente.
- **Data:** 2026-11-04
- **Issue de escopo:** #303. Trabalhos relacionados: #7, #58, #301 e #302.

## Visão geral

Use o Astro Starlight para publicar um guia e páginas de skills a partir do Markdown do site em `docs/site/`.
Mantenha um único cabeçalho, rodapé, escala tipográfica e sistema de cores em todo o site.
Forneça exportações em Markdown e busca local, sem runtime de servidor.

O protótipo existente é evidência para revisão. Ele não substitui a aprovação do design nem autoriza uma liberação em produção.

## O problema

O site atual apresenta o EGM, mas envia os leitores ao GitHub para a maior parte das instruções.
Os leitores precisam de passos de instalação claros e de um caminho direto para cada skill.
Estudantes, arquitetos, gerentes de projeto e engenheiros de software precisam de uma explicação que não pressuponha um fluxo de trabalho de programação.

As skills padrão de rascunho e de revisão de design têm como alvo designs de software.
A skill de revisão personalizada oferece suporte a outros documentos por meio de escolhas explícitas de revisor e de padrão.
O site deve explicar essa distinção sem um aviso denso na página inicial.

A issue #7 propõe uma única página de guia e exclui a busca e várias páginas de documentação.
Esta proposta tem escopo separado. A issue #7 e a issue #58, que trata de um exemplo trabalhado, exigem trabalho separado.

## Objetivos

- Publicar `/guide`, `/install`, `/getting-started`, `/workflow` e `/skills`.
- Publicar uma página `/skills/<skill-name>` para cada uma das sete skills existentes.
- Manter uma página para cada skill em `docs/site/skills/`. Cada página explica a skill a uma pessoa que usa o plugin.
- Apontar cada página de skill para o seu `SKILL.md` canônico.
- Manter o texto do guia do site em `docs/site/`, fora dos componentes de apresentação.
- Compartilhar o cabeçalho e o rodapé entre a página inicial e a documentação.
- Usar os estilos gBreeze do Material Web, além das fontes, marcas e ícones de skills existentes.
- Atribuir ao texto corrido um papel de cor compartilhado nos dois temas.
- Oferecer busca local acessível por teclado e uma ação de copiar como Markdown.
- Exportar cada página de documentação em Markdown e gerar as três variantes de `llms.txt`.
- Preservar a implantação de produção existente no GitHub Pages.

## Não objetivos

- Alterar a execução das skills, as permissões de revisão ou o suporte aos hosts.
- Alterar manifestos de plugin, categorias, links de políticas ou descrições de skills.
- Substituir as regras existentes de consentimento e de analytics em produção.
- Adicionar contas, banco de dados, busca remota ou serviço de chat com IA.
- Produzir um exemplo de revisão gravado ou afirmar que um exemplo inventado é uma revisão real.
- Substituir o processo de contribuição do repositório pela aprovação do protótipo.
- Adicionar suporte a outro aplicativo de IA.

## Questões em aberto

- Um mantenedor precisa aprovar o novo escopo e atribuir `design-ready` à sua issue.
- O design precisa receber o merge antes que a issue possa receber `pr-ready` para a implementação.
- A PR #302 mantém sua decisão própria sobre o escopo de metadados. Esta proposta não concede essa exceção.

## Jornadas críticas do usuário

### Entender o EGM

- **Dado:** um leitor acessa a página inicial sem conhecimento prévio do EGM.
- **Quando:** o leitor examina a explicação e o diagrama do processo.
- **Então:** o leitor consegue distinguir um autor com contexto de um revisor separado.
- **Então:** o leitor vê que uma pessoa verifica os achados e decide o que muda.

### Instalar o plugin

- **Dado:** um leitor usa um aplicativo de desktop ou de linha de comando compatível.
- **Quando:** o leitor abre `/install`.
- **Então:** o link publicado do ChatGPT e do Codex para desktop aparece primeiro, com sua limitação apenas para desktop.
- **Então:** seções separadas explicam o Claude Cowork e os caminhos de instalação por linha de comando já existentes.
- **Então:** o leitor pode seguir para o guia do primeiro projeto e conferir os limites de suporte dos hosts.

### Escolher e ler uma skill

- **Dado:** um leitor sabe a próxima tarefa, mas não o comando correspondente.
- **Quando:** o leitor abre `/skills` e escolhe um grupo de tarefas.
- **Então:** a página mostra o ícone canônico, o nome, o comando e a finalidade resumida de cada skill.
- **Então:** um link de skill abre uma página separada que explica a skill e aponta para as instruções dela no repositório.

| Grupo de tarefas | Skills e comandos |
| --- | --- |
| Desenvolver uma ideia | Brainstorm (`/egm-brainstorm`), Rascunho (`/egm-draft`) |
| Revisar um documento | Revisão (`/egm-review`), Resolver achados (`/egm-resolve`), Revisão personalizada (`/egm-review-loop`) |
| Trabalhar com código | Documentar uma base de código (`/egm-bootstrap`), Verificar drift (`/egm-drift-report`) |

### Pesquisar e copiar a documentação

- **Dado:** um leitor abre uma página de documentação com JavaScript disponível.
- **Quando:** o leitor abre a busca, digita um termo e seleciona um resultado.
- **Então:** o Pagefind pesquisa o índice local e abre a página ou a seção correspondente.
- **Quando:** o leitor seleciona Copiar página.
- **Então:** o site copia o Markdown da página e anuncia o sucesso.
- **Então:** uma cópia que falhe expõe um link direto para o Markdown e uma mensagem de erro.

### Ler sem JavaScript ou sem tela larga

- **Dado:** o JavaScript está indisponível, ou o leitor usa uma tela estreita.
- **Quando:** o leitor abre uma URL de documentação.
- **Então:** o texto estático da página e os links comuns continuam disponíveis.
- **Então:** a navegação e o layout para celular se ajustam à janela de visualização quando o JavaScript está disponível.
- **Então:** códigos e tabelas largos rolam dentro da área de conteúdo.

## Plano técnico

### Pipeline de conteúdo estático

O Astro mantém a saída estática. O Starlight fornece o layout da documentação, a navegação, o sumário, a integração de busca e a renderização de código.
O loader de conteúdo do Astro lê `docs/site/**/*.md`.
O ID de cada entrada da coleção é o caminho do arquivo abaixo de `docs/site/`, sem `.md`, e a rota é `/` seguido desse ID.
Por exemplo, `docs/site/skills/egm-review.md` tem a rota `/skills/egm-review`.
Um arquivo `SKILL.md` fornece instruções a um assistente de IA. O site não renderiza esses arquivos.
As instruções canônicas das skills continuam inalteradas.

A transformação de Markdown resolve referências relativas do repositório em URLs canônicas do GitHub.
Ela deve preservar URLs absolutas, rotas do site, âncoras e exemplos de código.

### Escolhas de dependências e do loader

Use o Node.js 22.23.4 ou posterior. O lockfile candidato resolve as seguintes versões de pacotes:

| Pacote | Versão |
| --- | --- |
| `astro` | `7.4.5` |
| `@astrojs/starlight` | `0.42.9` |
| `starlight-llms-txt` | `0.12.0` |
| `@astrojs/markdown-remark` | `7.3.5` |
| `unified` | `11.0.5` |
| `remark-parse` | `11.0.0` |
| `remark-gfm` | `4.0.1` |
| `remark-stringify` | `11.0.0` |

Preserve essas resoluções em `package-lock.json`. Use `npm ci` para validação e implantação.
O candidato passa nas verificações do Astro, nos builds estáticos e nas verificações de documentação com essas versões.

Defina a coleção `docs` com `defineCollection` e o loader `glob` do Astro, importado de `astro/loaders`.
Use a raiz do repositório como base (`..` a partir de `site/`), com o padrão `docs/site/**/*.md`.
Use `generateId` para gerar o ID da entrada da coleção.
Valide o frontmatter com o `docsSchema()` do Starlight.
Rejeite um título ausente ou metadados inválidos do Starlight por meio da validação do schema.

### Páginas de skills

Cada página de skill tem o nome de arquivo `docs/site/skills/<skill-name>.md`, em que `<skill-name>` é igual ao nome do diretório da skill.
A busca de ícones, a barra lateral e os redirecionamentos dependem desse nome.
Cada página tem estas seções, nesta ordem: O que faz, Quando usar, O que você recebe, Exemplo e Instruções completas.
O título do frontmatter é o nome de exibição na tabela de grupos de tarefas acima. A descrição do frontmatter é texto do site. Ela não altera a descrição canônica da skill.
Uma nova skill precisa de uma página, de uma entrada na barra lateral e de um redirecionamento.
Se uma página e o seu `SKILL.md` divergirem, o `SKILL.md` está correto e a página tem um defeito.

Para as exportações em Markdown, faça o parse de `entry.body` com `unified`, `remark-parse` e `remark-gfm`.
Aplique a transformação compartilhada do repositório e, em seguida, serialize com `remark-stringify`.
Acrescente um prefixo ao título e à descrição da página. Use a mesma transformação no pipeline de remark do Astro para as páginas renderizadas.

### Regras de URL do repositório

Use a revisão `main` nas referências ao repositório.
Esses links acompanham intencionalmente o conteúdo atual do repositório, e não uma revisão fixada no build.
Resolva caminhos relativos em relação ao arquivo Markdown de origem, e não à rota do site.
Mantenha as query strings e os fragmentos. Preserve URLs absolutas, caminhos do site relativos à raiz e referências apenas de âncora.
Rejeite caminhos fora do repositório e destinos relativos ausentes durante a verificação de documentação.

- Apontar para arquivos do repositório por meio de `https://github.com/google/elephant-goldfish-model/blob/main/<path>`.
- Apontar para diretórios do repositório por meio de `https://github.com/google/elephant-goldfish-model/tree/main/<path>`.
- Resolver nós de imagem por meio de `https://raw.githubusercontent.com/google/elephant-goldfish-model/main/<path>`.
- Para definições de referência usadas por imagens, use o destino bruto do recurso. As demais definições seguem a regra de arquivo ou diretório.

Uma imagem e um link comum podem compartilhar uma mesma definição de referência. Use o destino bruto para essa definição, para que a imagem continue válida.
Teste imagens inline, definições de referência de imagens, diretórios e links de documentos com fragmentos, tanto no HTML renderizado quanto nas exportações em Markdown.
Mantenha os exemplos de código sem alterações.

As rotas HTML legadas redirecionam da seguinte forma:

- `/docs` redireciona para `/guide`.
- `/docs/getting-started` redireciona para `/getting-started`.
- `/docs/workflow` redireciona para `/workflow`.
- `/docs/skills` redireciona para `/skills`.
- `/docs/skills/<skill-name>` redireciona para `/skills/<skill-name>` para as sete skills citadas acima.

Nenhum outro caminho legado faz parte deste contrato.

```mermaid
flowchart LR
  A[Repository Markdown] --> B[Astro content collection]
  B --> C[Static HTML]
  B --> D[Markdown exports]
  B --> E[llms.txt variants]
  C --> F[Local Pagefind index]
  C --> G[GitHub Pages production]
```

### Interface compartilhada

`Nav.astro` cuida da marca textual, dos links do site, da seção ativa e do link do GitHub.
O wrapper do cabeçalho do Starlight adiciona a busca e reserva espaço para o menu mobile.
Os dois layouts usam a mesma altura de cabeçalho, de 68 pixels, e as mesmas margens laterais da página.

O Material Web fornece o pacote `@material/web` instalado.
Os estilos de `labs/gb` implementam o gBreeze por meio de classes de elementos nativos e de propriedades customizadas de CSS.
Os wrappers do site reutilizam essas classes sem o runtime de custom elements do Lit.
A fonte compartilhada de tokens é `site/src/styles/tokens.css`.

O rodapé compartilhado cuida dos links legais e do controle de tema.
O menu de tema abre acima do rodapé e oferece navegação por teclado.
A escolha de tema é mantida localmente e segue o sistema quando o leitor seleciona Sistema.

Use um papel para o texto corrido, um para os títulos e o papel de texto secundário já existente.
Mapeie as cores neutras do Starlight para esses tokens compartilhados, em vez de copiar valores hexadecimais.
Mantenha a marca textual branca no modo escuro e escura no modo claro.
Mantenha as cores das marcas e as cores de realce de sintaxe separadas das cores do texto corrido.

O texto corrido da documentação usa 18 pixels, altura de linha de 1,7 e largura máxima de 42 rem.
A grade externa para desktop tem largura máxima de 1160 pixels.
As colunas de navegação usam 200 pixels cada, quando há espaço.
Em larguras menores, o layout se recolhe para a navegação mobile do Starlight.

Use os SVGs canônicos das skills sem alterar sua geometria.
Inclua localmente os Google Material Symbols Rounded para os ícones da interface.
A caixa de busca usa texto compacto e linhas de resultado planas, com estados de foco claros.
O Expressive Code mantém o realce de sintaxe e o comportamento de cópia, sem controles decorativos de terminal.

### Conteúdo legível por máquina

Cada URL de documentação tem uma URL `.md` correspondente e um link alternativo em HTML.
O endpoint de Markdown usa a mesma coleção e a mesma transformação de referências das páginas HTML.
`starlight-llms-txt` gera `/llms.txt`, `/llms-full.txt` e `/llms-small.txt`.
Esses arquivos melhoram o acesso ao conteúdo. Eles não garantem compatibilidade com modelos nem qualidade das respostas.

### Dados externos e privacidade

O build pode buscar uma vez a contagem pública de estrelas do GitHub, com tempo limite de cinco segundos.
Dados inválidos ou uma falha de rede removem a contagem sem fazer o build do site falhar.
O navegador não busca contagens do GitHub nem fontes remotas.

Preserve o hostname de produção e os portões de consentimento da `main` atual.
Nenhum recurso do Google Analytics é carregado em localhost ou em hosts não canônicos.
Não altere o comportamento de consentimento como parte desta funcionalidade.
O layout da documentação deve receber o mesmo comportamento de consentimento de produção antes da implantação em produção.

Extraia o script de consentimento inline existente para `site/src/components/Analytics.astro`, sem alterar sua lógica.
O componente aceita `pageTitle: string` e lê `PUBLIC_GA_MEASUREMENT_ID` durante o build.
Os overrides `Base.astro` e `Head.astro`, do Starlight, renderizam este componente.
O componente não emite nenhum script quando o ID de medição está vazio.
O script ainda verifica `window.location.hostname === 'egm.dev'` antes de carregar recursos externos.
O rodapé compartilhado mantém o controle de gerenciamento de consentimento.

Atualize `site/tests/analytics.test.mjs` para testar o script extraído.
Atualize `site/scripts/verify-analytics.mjs` para testar o HTML da página inicial e o da documentação com os mesmos casos de consentimento.
Verifique os estados pendente, rejeitado, aceito, revogado, inicialização com falha e host não canônico nos dois layouts.

### Implantação

O GitHub Pages continua sendo o alvo de produção para `egm.dev`.
O build reage a alterações nos arquivos do site, no Markdown do site e nos ícones das skills.
Um build diário atualiza os dados públicos de estrelas.

## Alternativas consideradas

### Manter uma única página personalizada de guia

Esta opção tem menos dependências, mas exige navegação, busca e código de exportação de conteúdo próprios.
Ela não atende aos requisitos escolhidos de guia com várias páginas e de referência de skills.

### Mover a documentação para um serviço de documentação hospedado

Esta opção oferece uma interface de documentação completa, mas acrescenta outro sistema de implantação e de conteúdo.
O design escolhido mantém o Markdown do repositório, o site Astro atual e o host de produção existente.

### Renderizar cada arquivo `SKILL.md`

A primeira versão deste design renderizava cada arquivo `skills/*/SKILL.md` como a página da skill.
Esta opção mantém um único texto para cada skill e não pode divergir.
Um arquivo `SKILL.md` se dirige a um assistente de IA: ele nomeia parâmetros, chamadas de ferramentas e regras de loop.
Ele não atende ao requisito de uma explicação que não pressuponha um fluxo de trabalho de programação.

### Acrescentar uma introdução escrita acima do `SKILL.md` renderizado

Esta opção mantém o texto canônico na página.
O leitor ainda recebe as instruções do assistente como a maior parte da página, e a busca local as devolve.
O design escolhido aponta para o arquivo canônico.

## Riscos

| Risco | Mitigação ou aceitação |
| --- | --- |
| Uma página de skill diverge do seu `SKILL.md`. | `npm run check:docs` exige uma página para cada diretório de skill e um link de cada página para o próprio `SKILL.md`. Uma verificação de conteúdo é trabalho separado em [#391](https://github.com/google/elephant-goldfish-model/issues/391). |
| Uma alteração em `SKILL.md` não inicia um build do site. | Aceito. O texto da página não vem desse arquivo. O build diário encontra um destino de link removido ou renomeado. |
| As exportações em Markdown e o `llms.txt` levam o texto da página, não as instruções do assistente. | Aceito. Cada exportação aponta para as instruções canônicas. |
| A busca local não encontra termos que aparecem apenas em um `SKILL.md`. | Aceito. |
| O link de Instruções completas mostra `main`, que pode diferir da versão do plugin instalada. | Aceito. |

## Requisitos não funcionais

### Acessibilidade

Mantenha títulos semânticos, links descritivos, foco de teclado visível e rótulos de texto ao lado de ícones decorativos.
O texto corrido deve atender à razão de contraste de 4,5:1 nos dois temas.
As cores escolhidas para o texto superam 9:1 em relação aos fundos principais da página.
O conteúdo estático deve continuar legível sem JavaScript.

### Desempenho

Mantenha o HTML estático e os recursos locais.
Carregue a implementação de busca local pela integração já existente do Starlight.
Não adicione um runtime de servidor nem uma requisição de busca remota.
Mantenha as fontes hospedadas localmente e respeite as preferências de movimento reduzido.

### Implantação e reversão

Revise o design antes da implementação.
Verifique o branch exato da implementação antes da liberação em produção.
Use capturas locais do navegador para a revisão visual. Um protótipo não estabelece aprovação para produção.
Reverta o commit da implementação em produção se rotas, recursos ou o comportamento de consentimento falharem.

## Implementação detalhada

### Limites de escopo e dependências de PRs

A implementação continua sendo uma única funcionalidade, revisada por meio de quatro PRs dependentes da Etapa 2.
As unidades de revisão são as dependências e primitivas, o motor de documentação, a interface compartilhada e a página inicial.
Cada unidade mantém este design, a issue #303 e todos os requisitos de aprovação da funcionalidade.
Essa divisão reduz o escopo da revisão. Ela não usa a exceção de patch menor.
Mantenha as alterações de metadados do plugin na PR #302 e a documentação de instalação publicada na PR #301.
Nenhuma das duas PRs é uma dependência de código obrigatória para a funcionalidade do site.

PRs de implementação em rascunho podem expor a stack para revisão antes da aprovação.
Nenhuma PR de implementação pode receber merge antes que este design receba merge e a issue receba `pr-ready`.

### Fases de implementação

1. Adicione a coleção de conteúdo, o mapeamento de rotas, a transformação de referências, as exportações e suas verificações de build.
   Exija que todas as URLs de documentação, as exportações em Markdown e os recursos gerados sejam resolvidos.
2. Adicione a interface compartilhada e o componente de consentimento. Conecte a página inicial e os layouts do Starlight.
   Exija que as verificações do Astro, os testes de consentimento e as verificações de navegador em desktop e mobile passem.
3. Adicione o conteúdo final, os ícones canônicos, os estilos de código e os gatilhos de build de produção.
   Exija as verificações completas do site e do repositório antes da revisão da implementação.

Verifique cada estado intermediário da stack. Revise a página inicial depois do motor de documentação e da interface compartilhada.
Até que as PRs anteriores recebam merge, os diffs posteriores incluem os commits precedentes. Suas descrições devem apontar para uma comparação incremental.

### Contratos de interface

| Interface | Contrato |
| --- | --- |
| Loader de conteúdo | Cada ID de entrada da coleção é igual ao caminho do arquivo abaixo de `docs/site/`, sem `.md`. |
| Metadados de conteúdo | Cada página define seu título e sua descrição no frontmatter. O schema exige o título. |
| `repositoryLink(url, file)` | Retorna uma string de URL resolvida. Mantém esquemas, URLs relativas à raiz do site e âncoras sem alteração. Resolve os demais caminhos em relação ao arquivo de origem no repositório. |
| `transformRepositoryMarkdown(tree, file)` | Modifica a árvore no próprio lugar. Reescreve as URLs de `link`, `image` e `definition`. Mantém os nós de código sem alteração. |
| Endpoint de Markdown | Retorna um caminho estático por entrada da coleção, com a entrada como props. Serializa o título, a descrição e o corpo transformado da página. Use `text/markdown; charset=utf-8`. |
| `githubStars` | Exporta `Promise<number \| null>`. Aceita apenas um inteiro não negativo seguro. Usa o token de build opcional e tempo limite de cinco segundos. Retorna null em qualquer falha. |
| `Nav` | Aceita `embedded: boolean` opcional e um slot nomeado para a busca. A forma incorporada usa o contêiner de cabeçalho existente do Starlight. |
| `PageActions` | Aceita o posicionamento `title`, `rail` ou `standalone`. Limita o feedback e o estado de fallback a cada ação visível. |
| Wrappers de botão | Preserva as variantes e os rótulos acessíveis existentes. Repassa os atributos nativos de popover e os atributos `data-*`. Mantém os atributos de segurança dos links. |
| `Symbol` | Aceita o nome de um símbolo local e uma classe opcional. Lança erro se o símbolo não existir. Trata os símbolos renderizados como decorativos. |
| Controle de tema | Armazena `light`, `dark` ou um valor vazio para Sistema em `starlight-theme`. Falhas de armazenamento afetam apenas a persistência. Mudanças do sistema seguem a media query. |
| Mudanças de tema entre abas | Não adicione um contrato de sincronização entre abas. Cada página lê a preferência armazenada ao carregar. |
| Verificações da documentação | Verifica os casos opcionais de falha dos dados de estrelas, a preservação de URLs, as referências relativas, os exemplos de código sem alteração, as exportações de rotas e os arquivos locais de recursos existentes. |

### Operações sobre arquivos

Crie os arquivos Markdown do site, o loader da coleção, `Home.astro`, os adaptadores da documentação, os recursos de símbolos, os auxiliares de conteúdo, o endpoint de Markdown, a folha de estilos da grade e a folha de estilos da documentação listados abaixo.
Altere a configuração existente, os arquivos de dependências, o workflow, o README, o cabeçalho, o rodapé, o layout base, a rota da página inicial, os tokens e os estilos globais listados abaixo.
Crie `site/src/components/gb/Symbol.astro`. Altere `Button.astro`, `IconButton.astro` e `site/src/components/Install.astro`.
Crie `Analytics.astro`. Altere `site/tests/analytics.test.mjs` e `site/scripts/verify-analytics.mjs` para a validação compartilhada de consentimento.
Crie `site/scripts/check-docs.mjs` e altere `tests/unit/test_link_integrity.py`.
Remova os componentes da página inicial substituídos `Hero.astro`, `Install.astro`, `Model.astro`, `Loop.astro` e `Skills.astro`, depois de remover seus chamadores.
Mantenha `SkillIcon.astro` para as páginas de documentação. Não adicione símbolos não usados nem um wrapper em torno do rodapé inalterado do Starlight.
Não faça commit da saída gerada.

### Documentação e arquivos de configuração

| Arquivos | Alteração e motivo |
| --- | --- |
| `docs/site/guide.md`, `docs/site/install.md`, `docs/site/getting-started.md`, `docs/site/workflow.md`, `docs/site/skills.md` | Adiciona o texto do site mantido no repositório e as rotas das páginas. |
| `docs/site/skills/<skill-name>.md` para as sete skills | Adiciona uma página que explica cada skill a uma pessoa. |
| `site/src/content.config.ts` | Carrega o Markdown do site em `docs/site/`. |
| `site/astro.config.mjs` | Adiciona o Starlight, os overrides de componentes, as configurações de código, as exportações, os redirecionamentos e a barra lateral explícita. |
| `site/package.json`, `site/package-lock.json` | Declara e trava as dependências da documentação e os comandos de validação. |
| `.github/workflows/deploy-site.yml` | Observa o Markdown de origem e os ícones, executa as verificações de documentação e atualiza os dados de estrelas. |
| `site/README.md` | Explica o desenvolvimento local, a responsabilidade pelo conteúdo, a validação e a implantação. |

### Arquivos da interface compartilhada

| Arquivos | Alteração e motivo |
| --- | --- |
| `site/src/pages/index.astro`, `site/src/components/Home.astro` | Publica a página inicial concisa, o diagrama do processo, a ação de instalação e os links de tarefas. |
| `site/src/components/Nav.astro`, `site/src/components/Footer.astro` | Compartilha a navegação, os estados ativos, os links legais e a seleção de tema. |
| `site/src/layouts/Base.astro` | Carrega os tokens e os estilos de grade compartilhados, preservando os portões de consentimento de produção. |
| `site/src/components/Analytics.astro`, `site/tests/analytics.test.mjs`, `site/scripts/verify-analytics.mjs` | Compartilha o script de consentimento existente e o verifica nos dois layouts de página. |
| `site/src/styles/tokens.css`, `site/src/styles/grid.css`, `site/src/styles/global.css`, `site/src/styles/docs.css` | Compartilha os papéis de texto, as margens laterais, a largura legível do conteúdo, as cores de tema e os estilos da documentação. |
| `site/src/components/Install.astro` | Atualiza o destino do guia na etapa de interface e depois remove o painel da página inicial antiga. |
| `site/src/components/gb/Button.astro`, `site/src/components/gb/IconButton.astro`, `site/src/components/gb/Symbol.astro` | Reutiliza as classes nativas do Material Web e os símbolos arredondados locais. |

### Arquivos adaptadores do Starlight

Todos os caminhos desta tabela começam em `site/src/components/docs/`.

| Arquivos | Alteração e motivo |
| --- | --- |
| `Header.astro`, `PageFrame.astro` | Incorpora o cabeçalho e o rodapé compartilhados do site no Starlight. |
| `Head.astro` | Publica as fontes hospedadas localmente e os links alternativos legíveis por máquina. |
| `Sidebar.astro`, `MobileMenuToggle.astro` | Oferece navegação plana por tarefas e um controle mobile acessível. |
| `PageTitle.astro`, `PageSidebar.astro` | Mostra os metadados da página, os ícones canônicos das skills, o sumário e as ações da página. |
| `PageActions.astro` | Copia o Markdown com feedback em tempo real e um fallback visível para falhas. |
| `Search.astro` | Abre a busca nativa do Starlight a partir do botão de ícone arredondado compartilhado. |
| `ThemeSelect.astro` | Aplica e persiste a escolha de tema compartilhada por meio de um popover nativo. |
| `Pagination.astro` | Mantém compactas as ações de página anterior e próxima. Usa o rodapé padrão do Starlight, sem adaptador. |

### Recursos e auxiliares de conteúdo

| Arquivos | Alteração e motivo |
| --- | --- |
| `site/src/assets/symbols/README.md` | Registra a origem e a licença dos ícones. |
| `site/src/assets/symbols/arrow_back.svg`, `arrow_forward.svg`, `check.svg`, `close.svg`, `content_copy.svg`, `dark_mode.svg` | Inclui localmente os ícones arredondados da interface. |
| `site/src/assets/symbols/description.svg`, `menu.svg`, `search.svg` | Completa o conjunto local de ícones da interface. |
| `site/src/lib/github-stars.ts` | Busca e verifica os dados públicos opcionais de estrelas durante o build. |
| `site/src/lib/repository-markdown.mjs` | Preserva os exemplos de código e reescreve os links relativos do repositório. |
| `site/src/pages/[...slug].md.ts` | Exporta o Markdown das páginas a partir da coleção de conteúdo. |
| `site/scripts/check-docs.mjs` | Verifica rotas, exportações, transformações de referências, recursos locais, saída da busca e falhas na busca de estrelas. |
| `tests/unit/test_link_integrity.py` | Resolve rotas do site para o Markdown de origem e exclui a saída de build gerada. |

Reutilize `site/src/components/SkillIcon.astro` e `skills/*/assets/icon.svg` da `main` atual.
Não adicione nem edite instruções canônicas de skills, manifestos ou arquivos de runtime gerados na implementação do site.

## Testes obrigatórios

- Execute `npm ci`, `npm run check`, `npm run build`, `npm run check:docs` e `npm test` em `site/`.
- Execute a suíte de testes unitários do repositório e os testes de consistência de pacotes.
- Verifique todas as rotas de documentação, exportações em Markdown, referências a recursos gerados e redirecionamentos legados.
- Verifique se cada diretório de skill tem uma página de skill, se cada página aponta para o próprio `SKILL.md` e se cada página usa o ícone canônico.
- Verifique a abertura, a consulta, a limpeza, a navegação entre resultados, a tecla Escape e o retorno do foco na busca.
- Verifique o sucesso da cópia, a permissão negada e o fallback direto para o Markdown.
- Verifique o menu de tema, as mudanças de preferência do sistema e a seleção persistida.
- Compare as páginas inicial, de guia, de instalação e de skills nos temas claro e escuro em desktop.
- Verifique a navegação mobile, o estouro de conteúdo, a rolagem de tabelas e a rolagem de código.
- Verifique se o comportamento de consentimento de produção está presente nos dois layouts antes da liberação em produção.
- Verifique se localhost e hosts não canônicos não solicitam recursos do Google Analytics.

O protótipo passa no build do site, nas verificações de documentação, nos nove testes unitários do site e nos 336 testes unitários do repositório.
A execução dos testes ignora duas sondagens nativas opcionais de host. Esses resultados não substituem os testes nas branches finais da implementação.
A revisão completa do EGM, a verificação de área de transferência negada e a paridade de consentimento de produção continuam como requisitos explícitos de revisão.

## Registro da revisão de design

Revisores sem contexto prévio aplicam as rubricas EGM Zoom Out, Comprehension, Implementation Readiness e Codebase Details.
O rascunho agora define grupos de skills, redirecionamentos, operações sobre arquivos, contratos de interface, fases e a extração obrigatória do consentimento.
A revisão Zoom Out não encontra problema grave. Os achados de Comprehension passam por uma verificação de resolução.
A revisão de prontidão identifica duas classificações de arquivos. O rascunho agora declara as duas operações explicitamente.
As dimensões exatas da interface permanecem neste documento para manter mensurável o alvo visual escolhido.

Em 2026-11-09, as páginas de skills deixaram de ser arquivos `SKILL.md` renderizados e passaram a ser páginas escritas para uma pessoa.
Revisores sem contexto prévio aplicaram as personas Structural, Style e Design Critic, com o padrão de especificação de funcionalidade, a essa mudança.
O rascunho agora registra as alternativas rejeitadas, os riscos e o contrato da página de skill.
Os resultados dos testes do protótipo acima são anteriores a essa mudança.

Essas revisões limitadas por rubrica não estabelecem a conclusão nem a convergência completas do `egm-review`.
O protocolo completo e a aprovação dos mantenedores continuam pendentes.
