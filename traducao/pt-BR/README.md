<p align="center">
  <a href="https://egm.dev"><img src="../../docs/assets/readme-header.svg" width="480" height="116" alt="Elephant-Goldfish Model"></a>
</p>

<p align="center">Projete com um elefante. Revise com um peixe-dourado.</p>

<p align="center">
  <a href="#install">Instalação</a> &ensp;·&ensp;
  <a href="#try-your-first-design">Início rápido</a> &ensp;·&ensp;
  <a href="docs/getting_started.md">Documentação</a> &ensp;·&ensp;
  <a href="https://egm.dev">Site</a>
</p>

<br>

Desenvolva ideias com contexto e revise documentos com olhos novos. O EGM é um plugin de código aberto para assistentes de IA.

**Elefante** mantém o contexto do seu projeto e redige a especificação. Os revisores **Peixe-dourado** examinam o rascunho e o material de origem referenciado sem a conversa anterior, ajudando a expor premissas não declaradas e pontos cegos. **Você** toma as decisões de trade-off arquiteturais e aprova a especificação antes da implementação.

O fluxo integrado de rascunho e revisão de design é voltado para especificações de software. Para outros documentos, escolha revisores e padrões com `/egm-review-loop`. Bootstrap e relatório de drift se aplicam a bases de código de software.

https://github.com/user-attachments/assets/93c799a2-10a3-4266-af02-eb79dd33a9a2

## Instalação

Escolha seu agente de código. Instale o plugin completo para que suas skills consigam ler os prompts dos revisores e os padrões de documento.

### ChatGPT e Codex para desktop

Abra o [plugin EGM publicado](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357) no aplicativo de desktop e instale-o. Esta listagem é somente para desktop. Para o Codex CLI, use os comandos abaixo.

### Antigravity CLI

```sh
agy plugin install https://github.com/google/elephant-goldfish-model
```

Para o **Antigravity App** e o **Antigravity for IDEs** (extensão do Visual Studio Code), execute `/plugin` ou consulte as [instruções de instalação](docs/harnesses.md#antigravity-app-e-antigravity-for-ides).

### Claude Code

```sh
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

### Codex CLI

```sh
codex plugin marketplace add google/elephant-goldfish-model
codex plugin add egm@egm
```

Inicie uma nova sessão após a instalação. Para o **Claude Cowork** e o **ChatGPT Work**, consulte o [guia de configuração](docs/harnesses.md).

## Experimente uma revisão de 60 segundos em código existente

Revise um documento de design, README ou plano de PR existente em relação ao código atual. Você não precisa escrever uma nova especificação. Os comandos abaixo usam o prefixo `/egm:` no Antigravity (agy CLI) e no Claude Code. No Codex, selecione a skill EGM correspondente no seletor de skills.

<img src="../../skills/egm-review/assets/icon.svg" width="20" height="20" align="top" alt=""> **Revisar um documento existente**

```text
/egm:egm-review docs/designs/webhooks.md
```

Use o caminho do seu documento de design ou de um plano de PR salvo em Markdown. Revisores com contexto novo verificam o design, sua clareza, sua adequação ao código e seu plano de implementação.

<img src="../../skills/egm-drift-report/assets/icon.svg" width="20" height="20" align="top" alt=""> **Verificar drift**

```text
/egm:egm-drift-report docs/designs/
```

O agente compara cada documento da pasta com o código-fonte atual e informa onde eles divergem. Você decide se atualiza o documento ou o código.

## Experimente seu primeiro design

Abra seu projeto no agente de código e escolha uma funcionalidade que exija decisões de design. Este exemplo adiciona entrega de webhooks: o que deve acontecer quando uma entrega falha ou quando o mesmo evento chega duas vezes?

Os comandos abaixo são mostrados sem prefixo. No Antigravity (agy CLI) e no Claude Code, acrescente o prefixo `/egm:`, por exemplo `/egm:egm-brainstorm`. No agy CLI 1.4.10, um nome sem prefixo é completado para o comando com prefixo ([#220](https://github.com/google/elephant-goldfish-model/issues/220)), mas a versão 1.4.8 não faz isso ([#196](https://github.com/google/elephant-goldfish-model/issues/196)), por isso mantenha o prefixo. No Codex, selecione a skill EGM correspondente no seletor de skills. O brainstorm e a revisão exigem uma sessão que consiga criar subagentes novos.

<img src="../../skills/egm-brainstorm/assets/icon.svg" width="20" height="20" align="top" alt=""> **Explore a ideia**

```text
/egm-brainstorm Add webhook delivery to this project.
```

Discuta requisitos e trade-offs com o agente. Revisores com contexto novo questionam a proposta, e o agente salva a direção acordada em `concepts_brief.md`.

<img src="../../skills/egm-draft/assets/icon.svg" width="20" height="20" align="top" alt=""> **Redija a especificação**

```text
/egm-draft
```

O agente transforma o briefing em `design_draft.md`, pausando após cada seção para receber seu feedback no chat.

<img src="../../skills/egm-review/assets/icon.svg" width="20" height="20" align="top" alt=""> **Revise o rascunho**

```text
/egm-review design_draft.md
```

Use o caminho do rascunho retornado pelo agente.

Revisores com contexto novo verificam o design, sua clareza, sua adequação ao código e seu plano de implementação. Escolha quais achados tratar. Quando aprovar o design, peça ao seu agente de código para implementá-lo.

Consulte o [guia de fluxo de trabalho](docs/getting_started.md) para o processo completo, incluindo como salvar especificações aprovadas em `docs/designs/`.

## Como funciona

<table>
  <thead><tr><th align="left">Papel</th><th align="left">Contexto</th><th align="left">Responsabilidade</th></tr></thead>
  <tbody>
    <tr valign="top"><td><strong>Elefante</strong></td><td>Seu projeto, requisitos e decisões anteriores</td><td>Explore o problema e redija a especificação.</td></tr>
    <tr valign="top"><td><strong>Peixe-dourado</strong></td><td>O documento e o material de origem referenciado, sem a conversa anterior</td><td>Encontre premissas ausentes, requisitos pouco claros e riscos de implementação.</td></tr>
    <tr valign="top"><td><strong>Você</strong></td><td>Os objetivos e as restrições que importam</td><td>Resolva os trade-offs, aprove o design e decida o que construir.</td></tr>
  </tbody>
</table>

As revisões Peixe-dourado exigem contextos novos de subagentes. Se seu agente não puder criá-los, o EGM interrompe a revisão. Uma revisão não substitui testes nem o julgamento humano. Consulte [ambientes suportados e limites de verificação](docs/harnesses.md#status-de-suporte-e-contribuio-com-outros-harnesses).

## Escolha uma skill

Você pode usar cada skill quando precisar. Não é preciso seguir a sequência completa.

<table>
  <thead><tr><th align="left">Skill</th><th align="left">Use para…</th></tr></thead>
  <tbody>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-brainstorm/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-brainstorm/SKILL.md">Brainstorm</a></td><td>Teste uma ideia e escreva um briefing conceitual.</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-draft/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-draft/SKILL.md">Rascunho</a></td><td>Transforme um briefing ou notas existentes em um documento de design.</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-resolve/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-resolve/SKILL.md">Resolver</a></td><td>Trabalhe os achados da revisão e acorde as mudanças.</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-bootstrap/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-bootstrap/SKILL.md">Bootstrap</a></td><td>Crie ou atualize a documentação de uma base de código existente.</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-lite/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-lite/SKILL.md">Lite</a></td><td>Acelere iterações pequenas, revisões de especificação, refatorações e correções de bugs.</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-review/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-review/SKILL.md">Revisão</a></td><td>Revise um design com agentes novos em cinco etapas.</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-review-loop/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-review-loop/SKILL.md">Ciclo&nbsp;de&nbsp;revisão</a></td><td>Execute um grupo configurado de revisores para uma tarefa de revisão específica.</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="../../skills/egm-drift-report/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-drift-report/SKILL.md">Relatório&nbsp;de&nbsp;drift</a></td><td>Compare documentos versionados com o código-fonte atual.</td></tr>
  </tbody>
</table>

## Saiba mais

- [Primeiros passos](docs/getting_started.md): o fluxo de trabalho e a estrutura do projeto.
- [Configuração](docs/harnesses.md): instalação, recursos dos agentes e limites conhecidos.
- [Arquitetura](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/architecture.md): como skills e revisores se encaixam.
- [Testes](https://github.com/google/elephant-goldfish-model/blob/main/TESTING.md): verificações, registros de execução e limites de verificação.
- [Ensaio original de Dave Rensin](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874): as ideias por trás do EGM.

## Contribua

Novo no EGM? Escolha uma [issue com o label good first issue](https://github.com/google/elephant-goldfish-model/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22).

Consulte a [declaração de acessibilidade](https://github.com/google/elephant-goldfish-model/blob/main/ACCESSIBILITY.md)
para saber os objetivos de acessibilidade, os limites conhecidos e como relatar barreiras.

Leia o guia de [contribuição](https://github.com/google/elephant-goldfish-model/blob/main/CONTRIBUTING.md) para PRs, as [issues](https://github.com/google/elephant-goldfish-model/issues) para bugs e as [discussões](https://github.com/google/elephant-goldfish-model/discussions) para perguntas.

## Licença

[Apache 2.0](../../LICENSE). Este não é um produto oficialmente suportado pelo Google.
