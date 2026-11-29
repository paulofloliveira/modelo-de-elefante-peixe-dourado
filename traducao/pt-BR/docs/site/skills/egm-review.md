---
title: Review
description: Review a software design with independent reviewers.
---

## O que faz

Revisores com contexto novo leem seu documento de design em cinco etapas. As etapas verificam estes itens, nesta ordem:

1. A abordagem geral.
2. Quão claro o documento é para um novo leitor.
3. As decisões de design.
4. A abordagem geral novamente, após suas mudanças.
5. Se alguém consegue construir a partir do documento.

Você escolhe como a revisão é executada:

- Pare após cada etapa para tomar suas decisões.
- Execute todas as etapas e escreva um único relatório.
- Revise somente o design.
- Revise somente o plano de implementação.

## Quando usar

Use a Revisão para um documento de design de software. Para outro tipo de documento, use a [Revisão personalizada](egm-review-loop.md).

## O que você recebe

Um relatório para cada etapa, ou um relatório combinado. Uma revisão usa vários agentes de IA, então consome mais da sua cota de modelo do que uma conversa normal.

## Exemplo

```text
/egm-review design_draft.md
```

## Instruções completas

O assistente segue as [instruções da skill Revisão](../../../../../skills/egm-review/SKILL.md) no repositório.
