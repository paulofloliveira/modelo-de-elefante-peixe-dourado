---
title: Lite
description: Fast-track small iterations, spec revisions, refactors, and bug fixes.
---

## O que faz

O assistente executa um protocolo de engenharia rápido e desacoplado, de 5 fases, para pequenas mudanças, sem a sobrecarga de um ciclo completo de especificação de design:

1. **Pausa para crítica**: Investiga os invariantes do código e marca as premissas não testadas antes de tocar no código.
2. **Checklist**: Gera uma lista de tarefas leve em `egm_lite_checklist.md` e, para mudanças não triviais, recomenda uma revisão de especificação (`goldfish` ou `review`) feita por um subagente isolado antes que qualquer arquivo seja editado. O usuário pode pular essa etapa.
3. **Execução**: Implementa as mudanças aprovadas e verifica se os testes locais passam.
4. **Revisão adversarial**: Inicia um subagente Peixe-dourado isolado para auditar o diff em busca de condições de corrida, casos de borda e testes ausentes. Sem nenhuma tarefa em andamento, `review` ou `goldfish` revisa as mudanças que já estão no seu workspace, ou um diff ou pull request que você indicar.
5. **Portão de resolução**: Triagem contextual dos achados da revisão de especificação ou de diff, transformando-os em correções propostas ou em contestações fundamentadas em evidências. Uma revisão de especificação sem achados solicita `exec`; uma revisão de diff sem achados encerra a tarefa.

## Quando usar

Use o Lite para iterações pequenas e rápidas, revisões de especificação, refatorações de código ou correções de bugs em que escrever uma especificação completa com vários documentos é desnecessário.

## O que você recebe

Uma mudança de código testada, acompanhada de um checklist de execução em `egm_lite_checklist.md` e de uma passagem de revisão adversarial.

## Exemplo

```text
/egm-lite Fix lookup latency in RequestHandler by caching validated sessions
```

## Instruções completas

O assistente segue as [instruções da skill Lite](../../../../../skills/egm-lite/SKILL.md) no repositório.
