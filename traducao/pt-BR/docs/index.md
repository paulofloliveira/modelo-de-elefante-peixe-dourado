# Elephant-Goldfish Model (EGM)

## Encontre o documento certo

| Local | Finalidade |
| --- | --- |
| [Primeiros passos](getting_started.md) e [FAQ](faq.md) | Instalação e uso no dia a dia. |
| [Harnesses](harnesses.md), [Claude](claude.md) e [Codex](codex.md) | Instalação e execução específicas de cada host. |
| [Documentos de design](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/README.md) | Arquitetura, justificativa do fluxo de trabalho e planos de implementação. |
| [Recursos de runtime compartilhados](../../../resources/README.md) | Regras de execução e padrões de revisão autoritativos. |
| [Playbook de testes](https://github.com/google/elephant-goldfish-model/blob/main/TESTING.md) | Comandos e requisitos de evidência. |
| [Relatórios de verificação do PR #103](https://github.com/google/elephant-goldfish-model/pull/103) | Resultados detalhados do harness e lacunas de verificação conhecidas. |

`docs/` explica o sistema para contribuidores e usuários. `resources/` contém as regras que o
runtime lê. Ao explicá-las aqui, faça links para essas regras; mantenha os requisitos em seus
arquivos canônicos de recursos.

A IA mudou o desenvolvimento de software. Tudo é diferente agora, e todos sabemos disso.

O **Elephant-Goldfish Model** (EGM) é uma das formas como as equipes estão se adaptando a
essa mudança. É um protocolo para entregar software de alta qualidade com rapidez, envolto em
uma metáfora para facilitar a memorização. O artigo de Dave Rensin,
[Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874),
aprofunda o tema. Se você ainda não o leu, comece por ele!

## Filosofia do Elephant-Goldfish

### O Elefante

O **Elefante** lembra de tudo.

Às vezes queremos que os LLMs saibam tudo sobre nossos sistemas: o histórico, as jornadas dos
usuários, os componentes lógicos e assim por diante. E queremos poder discutir naturalmente
como tudo isso se encaixa.

Isso não é possível olhando apenas o código. Precisamos tornar todas essas informações
disponíveis aos LLMs de um modo que eles consigam navegar a baixo custo. Quando fazemos isso,
podemos fazer perguntas, questionar premissas e nos forçar a justificar decisões
rapidamente, o que torna a mudança no sistema muito mais fácil.

Quando damos aos LLMs acesso a uma descrição rica em contexto de nossos sistemas e pedimos
que explorem nossos problemas, chamamos isso de um **Elefante**.

### O Peixe-dourado

**Peixes-dourados** têm memórias de três segundos [^not-really].

Os LLMs não são determinísticos. Às vezes alucinam, resultando em planos ou códigos
obviamente quebrados. Confiar nos LLMs para construir nossos sistemas sem verificar
alucinações é receita para dor de cabeça.

Ingenuamente, poderíamos fazer com que humanos revisassem cada mudança. Funciona, mas é caro
e rapidamente vira um gargalo. Outra forma é fazer com que um LLM revise o trabalho de outro.
Se pedirmos aos LLMs que revisem planos, código ou outros artefatos *sem* acesso a como essas
coisas foram geradas, reduzimos as alucinações.

Quando pedimos aos LLMs que revisem a saída dessa forma, limitando o contexto a que têm
acesso, chamamos isso de um **Peixe-dourado**.

### Os humanos

Imagine que você tenha de dizer isto ao seu gestor: *"Desculpe! Minha ferramenta de IA acabou
de subir código quebrado para produção..."*. Não foi a ferramenta que fez isso, foi você
quem fez.

Ou talvez outro cenário: *"A IA fez meu projeto! Me promova!"*. Isso é igualmente absurdo.

A IA é uma ferramenta, não uma tomadora de decisões. Desenvolvedores precisam conduzir
ativamente as discussões de design, questionar sugestões e tomar decisões, em vez de deixar
a IA conduzir.

O EGM segue essa linha: **os humanos** respondem pelos resultados.

### Benefícios

O EGM enfatiza aprender a usar os LLMs como ferramenta e explica como lidar com seus pontos
fortes e fracos.

*   **Ganhos de velocidade:** As funcionalidades são entregues mais rápido. Antecipar o
    alinhamento nas especificações de design reduz significativamente o retrabalho posterior
    e os ciclos de comentários de revisão.
*   **Precisão:** Investir em discussões de design feitas antecipadamente cria diretrizes
    profundas e verificadas que reduzem as alucinações dos LLMs. Ser específico e detalhado
    sobre exatamente o que queremos implementar dá à IA uma referência explícita contra a
    qual conferir.
*   **Benefícios para a equipe:** Passagens de projeto, onboarding, triagem de issues e todos
    os outros processos humanos que costumam exigir um quadro branco ficam mais fáceis.
    Quando os LLMs sabem onde estão as funcionalidades, como são construídas e a intenção por
    trás delas, os humanos conseguem aprender sobre os sistemas e contribuir com eles
    rapidamente.

## Documentação e guias

*   [Primeiros passos](getting_started.md): Instalação e fluxo de trabalho central.
*   [Codex](codex.md): Instalação do plugin e verificação nativa do fluxo de trabalho.
*   [Claude Code](claude.md): Recursos do plugin e revisores isolados.
*   [Perguntas frequentes (FAQ)](faq.md): Dúvidas comuns e respostas.
*   [Arquitetura do framework](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/architecture.md): Design
    detalhado dos componentes e ciclo de vida.
*   [Diretrizes de contribuição](https://github.com/google/elephant-goldfish-model/blob/main/CONTRIBUTING.md): Como contribuir
    com novas skills, personas e padrões.

[^not-really]: É um
    [mito](https://www.biology.ox.ac.uk/article/goldfish-show-a-keen-ability-to-estimate-distances)
    que peixes-dourados têm memórias de três segundos. Mas isso estragaria a metáfora!
