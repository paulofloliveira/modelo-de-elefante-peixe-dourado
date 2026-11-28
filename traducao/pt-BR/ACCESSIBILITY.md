# Acessibilidade

Queremos que pessoas com deficiência possam usar e contribuir com o Elephant-Goldfish Model (EGM). Relatos e contribuições sobre acessibilidade são bem-vindos.

## Escopo e objetivos

Esta declaração abrange a documentação do repositório, o conteúdo compartilhado das skills e o [site do EGM](https://egm.dev).

Nossa meta para o site são as [Diretrizes de Acessibilidade para Conteúdo Web (WCAG) 2.2, nível AA](https://www.w3.org/TR/WCAG22/). Trata-se de uma meta, e não de uma declaração de conformidade verificada.

As prioridades incluem acesso por teclado, foco visível, texto legível, contraste suficiente, títulos e links claros, alternativas textuais e movimento reduzido. Para a documentação e os relatórios gerados, prefira linguagem simples e textos que não dependam só da cor ou de um diagrama para transmitir o sentido.

## Ambientes e limites atuais

O EGM oferece skills e documentação em Markdown. Sua experiência interativa roda dentro de um agente de código ou de um aplicativo host. Consulte o [guia de harness](docs/harnesses.md) para instalação e limites de verificação. O suporte de um host não comprova suporte à acessibilidade.

O site inclui um link para pular para o conteúdo, estilos de foco por teclado e estilos de movimento reduzido. Esses recursos não comprovam que todas as páginas são acessíveis. Esta declaração não certifica nenhuma combinação de navegador, leitor de tela, terminal ou aplicativo host. Para esta declaração, não foram estabelecidas uma auditoria abrangente de acessibilidade nem uma matriz de testes com tecnologias assistivas.

Os limites conhecidos incluem:

- Os aplicativos host controlam as próprias interfaces de chat, terminal e plugins. O EGM não consegue corrigir todas as barreiras nessas interfaces.
- Documentos gerados por modelos podem conter textos pouco claros, tabelas complexas ou diagramas sem explicações textuais adequadas. A revisão humana continua necessária.
- As verificações automatizadas de testes unitários e de build não comprovam usabilidade por teclado, suporte a leitores de tela nem conformidade com WCAG.

A documentação-fonte pode ser lida como Markdown quando a visualização renderizada for difícil de usar. Você também pode pedir ao seu agente de código um relatório em texto simples ou uma explicação textual de um diagrama. Essas opções podem ajudar, mas não substituem a correção da barreira subjacente.

## Relate uma barreira de acessibilidade

Use o [template de relato de bug](https://github.com/google/elephant-goldfish-model/issues/new?template=bug_report.md) e identifique o relato como uma issue de acessibilidade. Inclua o que for possível:

- A página, o documento, a skill ou a tarefa afetada.
- O que você esperava e o que impediu você de concluir a tarefa.
- Passos para reproduzir, incluindo ações por teclado quando for relevante.
- Versões do navegador ou host, do sistema operacional e da tecnologia assistiva.
- Se existe uma solução alternativa e se a barreira bloqueia uma tarefa central.

Capturas de tela e gravações são opcionais. Não inclua credenciais, conteúdo privado de projetos nem informações médicas. Os relatos não precisam citar um critério da WCAG nem incluir uma correção proposta.

## Contribua com melhorias de acessibilidade

Siga o [guia de contribuição](CONTRIBUTING.md). Descreva a barreira e registre as verificações realizadas. Em mudanças no site, quando possível, verifique a navegação por teclado, a visibilidade do foco, o zoom e o reflow e o comportamento afetado nos leitores de tela. Informe quaisquer verificações que não puderam ser feitas. Use verificações automatizadas junto com testes manuais e forneça alternativas textuais para imagens e diagramas relevantes.
