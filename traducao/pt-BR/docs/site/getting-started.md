---
title: Getting started
description: Try the method, choose an application, and start your first project.
---

## Comece pelo método

Leia o [guia de configuração do repositório](https://github.com/google/elephant-goldfish-model/blob/main/docs/getting_started.md). Ele apresenta a abordagem conversacional e faz links para o artigo fundador. Você pode experimentar o método antes de instalar o plugin.

## Escolha um aplicativo

O plugin roda dentro de um aplicativo de IA compatível. [Instale o EGM](install.md) no seu aplicativo antes do seu primeiro projeto.

Instalar o EGM não exige que você escreva software. Os fluxos de revisão exigem um aplicativo capaz de executar subagentes isolados. O suporte em nuvem ainda é parcial. Consulte o guia de instalação para ver os limites atuais.

## Comece com uma ideia de software

Descreva o problema, quem ele afeta e o que você já sabe. Por exemplo:

```text
/egm-brainstorm
Help students book a shared study space.
Help me explore who needs access, how bookings work,
and what happens when two requests overlap.
```

O assistente faz perguntas e escreve um brief curto. Leia o brief antes de continuar para [redação e revisão](workflow.md).

## Voltar a um projeto

Use [O que executar em seguida](https://github.com/google/elephant-goldfish-model/blob/main/docs/getting_started.md#what-to-run-next) para associar seu brief, rascunho ou relatórios de revisão à etapa a continuar. Os arquivos podem estar incompletos ou pertencer a outra execução. Confirme o alvo, qualquer revisão pendente e qualquer aprovação humana necessária antes de prosseguir.

Para escolher uma skill, use o [guia de skills](skills.md). Para uma falha de configuração, use [Obter ajuda com a configuração](https://github.com/google/elephant-goldfish-model/blob/main/docs/getting_started.md#get-help-with-setup).

## Revisar outro tipo de documento

Salve o documento como um arquivo. Use a [Revisão personalizada](skills/egm-review-loop.md) para escolher os revisores e os padrões para a sua tarefa.

```text
/egm-review-loop
Review study-space-plan.md.
Help me choose reviewers and standards
for the opening schedule and responsibilities.
```

Confira as configurações de revisão. Verifique os achados antes de alterar o plano.
