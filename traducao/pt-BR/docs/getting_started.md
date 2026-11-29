# Guia de configuração e fluxo de trabalho do EGM

## Contexto

O **Elephant-Goldfish Model (EGM)** é uma implementação de Spec-Driven Development (SDD),
baseada no artigo fundador de Dave Rensin
[Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874).

Uma recomendação geral: comece pela filosofia central antes de mergulhar nas ferramentas.
Percorrer a sequência conversacional uma ou duas vezes, especialmente se você não estiver
familiarizado com LLMs, vai expor você às peculiaridades dos LLMs e desenvolver sua intuição
para usá-los.

Se você não fizer mais nada com o EGM, faça isso algumas vezes para ver se está obtendo
respostas melhores dos LLMs do que antes. Fora o seu tempo, é gratuito, você não precisa
instalar nada, e as instruções são numeradas de 1 a N.

Se você gostar do que isso está fazendo por você, vai começar a notar algumas coisas. Você
não vai gostar de copiar e colar seus prompts o tempo todo. Vai perceber certa repetição e
desejar que o LLM pudesse simplesmente executar os passos de 1 a X por conta própria. O
framework EGM é resultado disso. Várias pessoas que o praticaram por um tempo notaram alguns
padrões emergentes e tentaram facilitar o início com menos passos.

## Configuração do runtime

As skills e as personas do EGM são empacotadas como plugin para **Antigravity**, **Claude
Code**, **Claude Cowork**, **OpenAI Codex** e **ChatGPT Work** (veja [Harnesses](harnesses.md)
para as instruções de instalação).

1.  **Skills**: As skills em `skills/` podem ser instaladas pelo manifesto de plugin/extensão.
    Este guia mostra seus comandos sem prefixo (por exemplo, `/egm-brainstorm`, `/egm-draft`,
    `/egm-review`); veja [Experimente seu primeiro design](../README.md#experimente-seu-primeiro-design)
    para saber como invocá-las no Antigravity (CLI agy), no Claude Code e no Codex, por
    exemplo com o prefixo `/egm:`.
2.  **Personas**: Os prompts em `agents/` definem instruções de sistema isoladas para
    subagentes.

## Fluxo de trabalho principal

Embora o EGM tenha um "fluxo de trabalho principal", esse processo não é uma prescrição. As
skills foram projetadas para ser flexíveis. Você pode e deve recorrer a elas fora de ordem,
se isso atender às suas necessidades.

O objetivo geral é ter:

*   Código que faz o que você quer
*   Documentação que explica por que o código existe da forma como existe

Você pode se pegar alternando entre skills para resolver o problema em mãos, e isso é
incentivado. Não use à força o processo de design primeiro se achar que consegue resolver
uma correção de bug simples de uma só vez. Use a ferramenta certa para o trabalho.

Use a skill que atender ao seu gargalo imediato.

### Ciclo principal

O fluxo de trabalho "central" tem esta forma:

1.  **`/egm-brainstorm`**: Inicia uma sessão de ideação upstream. Este comando pede ao
    desenvolvedor que esclareça o conceito e, em seguida, cria um enxame de Peixes-dourados
    com múltiplas lentes para submeter o conceito a um teste de estresse e gerar o artefato
    estruturado `concepts_brief.md`.

2.  **`/egm-draft`**: Redige um documento de design. Este comando transforma um brief de
    conceito ou uma ideia inicial em um documento de design formal em Markdown, em
    `docs/designs/`, seção por seção.

3.  **`/egm-review`**: Revisa um design com **Peixe-dourado**. Executa uma revisão em
    múltiplas etapas de um documento de design em uma sessão nova, sem contexto prévio, para
    validar sua completude, clareza, autossuficiência e prontidão.

    Isso vai gerar *muitos* feedbacks por design. Aproveite o que você considerar relevante.
    Ignore o resto.

4.  **Revisão humana**: Envie um pull request (PR) com seu design para outra pessoa. O EGM
    não substitui a supervisão humana, mas a incentiva. Revisões humanas são essenciais para
    garantir a consistência e a priorização do produto no longo prazo.

5.  **Implementar**: Peça à IA para construir conforme o plano. As instruções de
    implementação devem estar no seu documento de design. Se o LLM cometer um erro pequeno,
    sinta-se à vontade para corrigi-lo você mesmo ou pedir ao LLM correções pontuais. Se ele
    estiver muito fora do esperado, atualize o documento de design e tente novamente.

    > NOTA: Cada equipe terá competências diferentes relevantes para a sua fase de
    > implementação. Guias de legibilidade e de estilo, ferramentas de profiling, estratégias
    > de teste etc. O EGM não tem opinião sobre isso. Inclua as suas competências no seu plano
    > de implementação!

## O que executar em seguida

Ao voltar a um projeto, use os artefatos abaixo para encontrar a etapa a continuar. Verifique
o diretório de trabalho, seu [diretório de artefatos](harnesses.md#diretrio-de-artefatos)
configurado e `scratch/`. Os designs ficam em `docs/designs/`.

Um arquivo mostra que uma etapa foi iniciada, não que foi concluída. Associe os relatórios ao
design pretendido; eles podem estar incompletos ou ter sobrado de outra execução. Estes são
pontos de partida, não uma sequência obrigatória.

| Artefato (gerado por) | Próxima etapa |
| :------------------- | :-------- |
| Nenhum artefato ou design ainda | `/egm-brainstorm` para uma nova ideia, ou `/egm-bootstrap` para documentar código existente |
| `concepts_brief.md` (`/egm-brainstorm`) | Revise o brief e depois use `/egm-draft`. Também é possível começar a partir de notas ou de `discussion_summary.md` |
| `design_draft.md` (`/egm-draft`) | Continue o rascunho até que esteja pronto para ser salvo como `docs/designs/<feature>.md` |
| `docs/designs/<feature>.md` | Use `/egm-review docs/designs/<feature>.md` quando o design estiver pronto para revisão |
| `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `intermediate_zoom_out_report.md`, `implementation_readiness_report.md`, ou `consolidated_review_report.md` (`/egm-review`) | Verifique em que ponto a revisão parou. Continue a sua etapa pendente ou use `/egm-resolve` sobre os achados de uma revisão concluída |
| `goldfish_review_report.md` (de `/egm-review` ou `/egm-resolve`) sem `Status: resolved` | Volte à etapa de resolução pendente ou use `/egm-resolve` no relatório |
| `goldfish_review_report.md` com `Status: resolved` | Confirme o alvo e que a revisão completa foi concluída. `/egm-review` pode resolver achados antes que as etapas posteriores sejam executadas. Envie o design para revisão humana e implemente somente após a aprovação |

Antes de implementar, confirme qual design está em escopo, que nenhuma etapa de revisão ou de
resolução está pendente e que um humano aprovou o design. Um design salvo ou um relatório
resolvido, por si só, não comprova a aprovação.

Os comandos acima usam as mesmas [formas específicas de cada host](../README.md#experimente-seu-primeiro-design)
do ciclo principal. Para uma tarefa diferente, escolha entre as
[descrições das skills](../README.md#escolha-uma-skill) em vez de inferir uma etapa a partir dos
arquivos.

## Obter ajuda com a configuração

Comece pelo [guia de harness](harnesses.md) e pelas instruções vinculadas para o seu
aplicativo. Se uma skill estiver faltando, verifique primeiro a instalação e a forma do
comando. Se um revisor não conseguir ler sua persona ou seus padrões, verifique as permissões
de leitura do aplicativo. Uma revisão Peixe-dourado exige subagentes com contexto novo; sem
eles, pare e use um aplicativo compatível.

Para uma dúvida de uso que os guias não respondem, use o
[Q&A em Discussions](https://github.com/google/elephant-goldfish-model/discussions/categories/q-a).
Para uma falha, [abra uma issue](https://github.com/google/elephant-goldfish-model/issues/new?template=bug_report.md)
informando a versão do aplicativo, a versão ou o commit do EGM, o comando e o erro. Remova
segredos e conteúdo privado do projeto de quaisquer logs.

## Detecção de drift

Para garantir que as especificações de design e a base de código ativa permaneçam
sincronizadas ao longo do tempo, o EGM oferece uma skill de detecção de drift:

*   **`/egm-drift-report`**: Verifica o seu diretório de design e o código referenciado em
    busca de drift. Qualquer divergência detectada deve ser conciliada. Atualize o documento
    ou o código. Quem decide qual é o humano.

Recomendamos executar isso uma vez por semana. Se você tem um rodízio regular de manutenção,
incorporar isso como um ritual semanal é útil.

## Bootstrap de bases de código existentes

### Estrutura

Recomendamos que os diretórios de projeto do EGM tenham aproximadamente esta forma:

```text
path/to/project
├── _agents/                   # (optional, but recommended)
│   └── skills
│       └── <project>_elephant # Custom skill to load project context.
│           └── SKILL.md
└── docs/
    └── designs/               # EGM design directory
        ├── SITEMAP.md         # An index of design artifacts
        └── FEATURE.md         # A detailed design specification
```

### Bootstrap

`/egm-bootstrap <path/to/project>` gera, formata e faz uma primeira verificação automática
dos READMEs em toda uma árvore de diretórios para estabelecer o contexto da base de código.
Os humanos ainda devem revisar esse resultado. Ele faz isso por meio de um processo recursivo
de resumo de baixo para cima:

1.  **Diretórios folha**: Para cada diretório folha, gera um `README.md` que explica a
    finalidade do diretório e documenta a função de cada arquivo.

2.  **Diretórios pais**: Sobe na árvore recursivamente, gerando os `README.md` dos pais ao
    resumir os READMEs dos subdiretórios.

3.  **Diretório raiz**: Compila o `README.md` raiz para fornecer um mapa completo e de alto
    nível da arquitetura do sistema.

A hierarquia de contexto estruturada permite que os Elefantes naveguem pelas bases de código
com mais facilidade. O EGM prefere que os humanos controlem essas saídas, e por isso essa skill
existe. Se todos os seus artefatos de design já referenciam todo o código, os READMEs podem
ser desnecessários.

### Skill de contexto do projeto (opcional)

Você pode criar uma skill `<project>-elephant` personalizada, específica para o seu projeto.
Ela não precisa ser complicada. Deve informar ao LLM sobre o seu projeto e fornecer links para
o contexto que você considera mais relevante. Só isso.

Essa skill pode ser uma forma prática de dar rapidamente aos LLMs referências a caminhos de
código, documentos e designs importantes.

À medida que a base de código cresce e mais documentos de design são arquivados, esse
carregador de contexto permite que o Elefante recupere o histórico arquitetural relevante,
possibilitando discussões de design mais bem informadas e implementações de funcionalidades
mais precisas.
