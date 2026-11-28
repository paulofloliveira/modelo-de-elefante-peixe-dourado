# egm.dev

Site e documentação do Elephant-Goldfish Model, publicado em https://egm.dev a partir do GitHub Pages.

| Claro | Escuro |
| --- | --- |
| ![Hero, esquema claro](../../../site/screenshots/hero-light.png) | ![Hero, esquema escuro](../../../site/screenshots/hero-dark.png) |

<details>
<summary>Página completa e versão móvel</summary>

![Página completa, esquema claro](../../../site/screenshots/full-light.png)

![Página completa, esquema escuro](../../../site/screenshots/full-dark.png)

![Versão móvel, esquema claro, 375 px de largura](../../../site/screenshots/mobile.png)

![Versão móvel, esquema escuro, 375 px de largura](../../../site/screenshots/mobile-dark.png)

</details>

## Stack

- Saída estática do [Astro](https://astro.build) com uma página inicial personalizada e documentação do [Starlight](https://starlight.astro.build). O Starlight oferece busca local com Pagefind, uma barra lateral responsiva e um painel com o sumário da página.
- [gBreeze](https://www.npmjs.com/package/@material/web) (`@material/web` `labs/gb`) na sua forma de elementos nativos: a página emite os nomes de classe do próprio pacote (`btn`, `icon-btn`, `list-item`, `badge`, `divider`) e importa as folhas de estilo do pacote. Os controles do gBreeze usam HTML nativo, sem runtime do Lit.
- Google Sans Flex e Google Sans Code, hospedadas no próprio projeto em `src/assets/fonts/` (OFL).

## Regras

- Defina o tema somente por meio dos tokens do gBreeze (`src/styles/tokens.css`) e das propriedades customizadas documentadas dos componentes. Não redefina o estilo das caixas dos componentes.
- Mantenha os nomes das skills e os comandos idênticos aos do README do repositório.
- **Vídeo explicativo**: `src/components/Explainer.astro` renderiza um pôster hospedado no próprio projeto dentro de um botão e cria o iframe `youtube-nocookie.com` somente depois que o visitante clica em reproduzir.
- **Cookies e analytics (somente `egm.dev`)**: o próprio plugin EGM não coleta nenhuma telemetria. Somente no site canônico `https://egm.dev` (quando o build define `PUBLIC_GA_MEASUREMENT_ID` e `window.location.hostname === 'egm.dev'`), a página carrega a Google Cookie Notification Bar (`cookienotificationbar.min.js`). O Google Analytics 4 (`gtag.js`) só é carregado depois que a barra informa uma escolha afirmativa de aceite com `loaded.detail.required === true`. As inicializações de consentimento pendentes, rejeitadas, ausentes ou com falha nunca carregam o GA. O fallback não obrigatório da CNB não é consentimento afirmativo. O listener `statuschange` da instância documentada atualiza o Consent Mode v2. A revogação define a flag de desativação de medição do GA antes de enfileirar o consentimento negado e bloqueia chamadas posteriores de evento e de config. A CNB usa uma camada de dados separada, para que seus padrões não possam ativar analytics ou publicidade. Google Signals e o armazenamento e a personalização de publicidade permanecem desativados. O script remove URLs e referenciadores antes da configuração. Forks externos, domínios de preview, builds locais e builds sem um ID de medição não fazem nenhuma requisição a hosts do Google.

### Contrato de integração de consentimento

A integração segue o [script público da CNB](https://www.gstatic.com/glue/cookienotificationbar/cookienotificationbar.min.js), inspecionado em 2026-10-30 (SHA-256
`e99eda4f401f141e55dcf8ccc1baa988e5165c99e89372d126841b8e7d26cd26`).
O construtor registra o callback global em `loaded`. Depois de buscar a configuração e o armazenamento, ele emite `detail: { required, status }`. A instância carregada automaticamente fica disponível como `glue.CookieNotificationBar.instance`.
O método dela `listen('statuschange', callback)` recebe `detail: { status }`. A opção suportada `customDataLayerName` escolhe a camada de dados para os próprios comandos de consentimento. As fixtures do navegador modelam esses contratos da origem.

A [documentação de opt-out programático do Analytics](https://developers.google.com/tag-platform/security/guides/privacy#turn_off_google_analytics) do Google afirma que a tag verifica `ga-disable-MEASUREMENT_ID` antes de definir cookies ou enviar dados. Essa verificação fundamenta a revogação depois que a biblioteca é carregada, inclusive para eventos automáticos que não usam o wrapper `gtag` da página. A revogação define a flag antes de enfileirar o consentimento negado.

As verificações no navegador interceptam cada resposta de rede. Elas verificam consentimento pendente e rejeitado, concessão, revogação antes e depois da execução do script, nova concessão e builds desativados. A fixture de GA delas implementa a flag de desativação documentada. São verificações de regressão de integração, e não uma auditoria ao vivo da biblioteca do Google.

## Ícones das skills

`src/components/SkillIcon.astro` importa os arquivos canônicos `../skills/egm-*/assets/icon.svg` com `?url`. O site e os pacotes do plugin usam esses mesmos recursos. Não os copie para `public/` nem os redesenhe nos componentes. Cada glifo decorativo tem 28 px dentro de um círculo de 40 px, usando os tokens de superfície existentes, e o nome ou comando da skill ao lado fornece o rótulo acessível. Os títulos das páginas de documentação usam este componente ao lado de cada nome de skill.

## Desenvolvimento

```sh
npm install
npm run dev      # http://localhost:4321
npm run check    # astro check
npm run build    # writes dist/
npm run check:docs # validates built documentation and Markdown exports
npm run capture  # rebuilds, then regenerates public/og.png and screenshots/*.png
```

`npm run capture` precisa de um Chrome local (defina `CHROME_PATH` quando o Chrome não estiver no `PATH`). A imagem social vem de `scripts/og.html`. Edite esse arquivo, não o PNG. Execute `npm run capture` depois de qualquer mudança visível para que as imagens versionadas continuem sincronizadas.

## Metadados de busca

A página inicial declara o nome do site como JSON-LD e vincula tanto o favicon SVG adaptativo quanto um fallback PNG de 96 px. O PNG usa as cores do tema claro do SVG; regere-o quando `public/favicon.svg` mudar. O build gera o `sitemap-index.xml` para a página inicial e para todas as páginas de documentação.

## Documentação

A coleção de documentação carrega `docs/site/**/*.md` do repositório. O carregador mapeia esses arquivos para `/guide`, `/install`, `/getting-started`, `/workflow`, `/skills` e `/skills/<command>`. Cada página de skill em `docs/site/skills/` descreve uma skill para o leitor e aponta para o `SKILL.md` canônico dela.

Cada página de documentação tem uma URL `.md` correspondente e um link alternativo no seu HTML. O `starlight-llms-txt` gera `/llms.txt`, `/llms-full.txt` e `/llms-small.txt`. São arquivos estáticos, sem serviço de IA nem chave de API.

O botão de copiar página aparece abaixo da lista de conteúdo na versão desktop e perto do título na versão móvel. A página inicial e a documentação usam o cabeçalho, o rodapé, a grade e os controles do gBreeze compartilhados. O build busca a contagem de estrelas do GitHub uma única vez e a omite quando o GitHub não está disponível. O cabeçalho arredonda contagens acima de 1.000 estrelas para o milhar mais próximo.

## Deploy

`.github/workflows/deploy-site.yml` gera e publica `dist/` a cada push para `main` que altere `site/`, `docs/site/` ou um ícone de skill. Um build agendado diário atualiza a contagem de estrelas. O fluxo também aceita disparo manual. `public/CNAME` fixa o domínio personalizado.
