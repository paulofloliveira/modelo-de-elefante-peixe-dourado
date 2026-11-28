---
title: Check for drift
description: Compare documents with the current source code.
---

## O que faz

O assistente lê cada documento de design ou README de uma pasta e o compara com o código. Ele informa apenas as diferenças: funcionalidades ausentes, partes incompletas e pontos em que o código usa uma abordagem diferente.

## Quando usar

Use Verificar drift após a implementação.

## O que você recebe

Um arquivo de relatório datado que lista as diferenças de cada documento. Um documento sem diferenças mostra "No drift detected."

## Exemplo

```text
/egm-drift-report docs/designs
```

## Instruções completas

O assistente segue as [instruções da skill Verificar drift](../../../../../skills/egm-drift-report/SKILL.md) no repositório.
