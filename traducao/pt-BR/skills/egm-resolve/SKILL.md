---
name: egm-resolve
license: Apache-2.0
disable-model-invocation: true
description: >-
  The Elephant resolution skill. Ingests flat deficiency reports from
  concurrent Goldfish reviewers, applies automated fixes for PROPOSE FIX
  items via UI multiple-choice gates, and presents interactive
  negotiation/re-sync checkpoints.
---

# Revisão Peixe-dourado: Resolver

Ao executar no Codex ou no ChatGPT Work, leia primeiro [Integração com o Codex](../../docs/codex.md).
No Claude Code ou no Cowork, leia primeiro `${CLAUDE_PLUGIN_ROOT}/docs/claude.md`.

## Visão Geral

Esta skill orienta o agente sobre como operar dentro da janela de contexto principal do Elefante para analisar
relatórios planos de deficiências de revisores Peixe-dourado concorrentes. Ela defende as escolhas de design
precisas, aplica correções textuais automatizadas e gerencia os checkpoints interativos de negociação.

## Pré-requisitos e Estratégia de Contexto

*   **Recomendação de Contexto (Memória do Elefante)**: Esta skill deve ser executada na sessão de conversa
    persistente que gerou o documento-alvo (o Elefante), para recuperar o raciocínio anterior e elaborar
    correções de maior qualidade.

## Entradas

O chamador ou o driver de orquestração fornece exatamente estes parâmetros:

*   **`TargetFile`**: Caminho absoluto ou relativo do documento-alvo.
*   **`LineRange`**: Números exatos de linha (ou `full file`).
*   **`FindingsList`**: Lista plana agregada de constatações dos revisores Peixe-dourado.

## Fluxo de Execução

### Etapa 1: Validação de Entrada e Coleta de Contexto

1.  **UX de Execução Híbrida**: Detecte se os argumentos de execução estão presentes:

    *   *Modo Automatizado*: Se todos os parâmetros forem fornecidos, execute silenciosamente como um subprocesso.
    *   *Modo Humano Avulso*: Se os parâmetros forem omitidos, inicie um fluxo de integração amigável. Solicite uma
        entrada por vez, aguardando a resposta do usuário após cada turno. Quando todas as entradas estiverem
        especificadas, exiba a configuração final e verifique se o usuário está pronto para continuar.

2.  Leia `TargetFile` em `LineRange`, lendo-o, e analise a `FindingsList`.

### Etapa 2: Avaliar e Categorizar

Atribua a cada constatação exatamente uma categoria:

*   **CONTEST**: A crítica está imprecisa ou se baseia em um mal-entendido sobre a base de código. Cite evidências que
    o revisor poderia ler: um arquivo e um símbolo, ou uma decisão registrada no documento.
*   **ESCALATE**: A crítica está imprecisa, mas a evidência está fora de todos os arquivos que o revisor poderia ler
    (por exemplo, uma convenção de equipe ou uma decisão verbal). Declare esse fato. Não corrija a constatação.
    Entregue-a ao usuário.
*   **PROPOSE FIX**: A crítica é válida. Defina substituições textuais precisas ou ajustes estruturais de formatação
    para resolver a lacuna.
*   **DECLINE**: A constatação é um Nit. Registre-a. Não a corrija. Você pode usar PROPOSE FIX para um Nit se a
    correção valer a pena.

Aplique estas regras:

*   **Uma contestação deve ser verificável.** "Isso foi intencional" não é evidência. Se você não puder citar evidências
    que o revisor poderia ler, use ESCALATE ou PROPOSE FIX.
*   **Não adicione contexto apenas para satisfazer um revisor.** Adicione contexto quando um leitor humano do documento
    precisar dele. Se apenas um subagente de contexto zero precisar dele, use ESCALATE.
*   **Não conteste uma lacuna de compreensão.** Se um leitor de contexto novo não conseguiu acompanhar o documento, o
    documento está sem o contexto necessário.
*   **Não altere a severidade.** Se você achar que um Blocker é um Nit, classifique-o como CONTEST e declare o motivo.
*   Você escreveu o documento sob revisão. A vontade de contestar não é evidência de que o revisor está errado.

### Etapa 3: Relatar as Correções

Monte o relatório final e salve-o com o nome `goldfish_review_report.md` no diretório de trabalho (ou no diretório de
artefatos do seu harness, se houver) com sua ferramenta de escrita de arquivos. Use este layout:

```markdown
# Goldfish Annotated Review Report

**Target:** `[TargetFile]` (`[LineRange]`)

## Prioritized Findings & AI Suggestions

{{range findings, ordered by Severity}}
### [Issue 1] [`[ReviewerPersona]`] - Severity: [Blocker | Major | Nit]
*   **Affected Scope:** [Lines Start-End]([RelativePath]#L[Start]-L[End]) ([Sub-header])
*   **Discrepancy Description:** [copied from FindingsList]
*   **Rationale:** [copied from FindingsList]
*   ***AI Suggestion:*** [CONTEST | ESCALATE | PROPOSE FIX | DECLINE]
*   ***Justification:*** [Detailed reason]
*   ***Proposed Edit:***
    *   Location: [Line/Header]
    *   Change: [Precise replacement string or deletion note]
{{end}}
```

### Etapa 4: Portão de Resolução Interativa

Se alguma constatação for `ESCALATE`, liste essas constatações primeiro na mensagem do chat. Elas precisam do
conhecimento do usuário, e não apenas de sua aprovação.

Antes de prosseguir, envie ao usuário uma mensagem visível no chat: *"Compilei as constatações da auditoria em
`goldfish_review_report.md`. Revise as constatações nesse arquivo e escolha como deseja prosseguir:

-   **Comentar diretamente no arquivo**: Revise `goldfish_review_report.md` no chat ou no arquivo e deixe comentários
    ou edições para aprovar, rejeitar ou contestar itens específicos.
-   **Aceitação automática**: Responda "aceitar automaticamente" para aplicar em lote todas as correções propostas
    (ignorando os itens contestados).
-   **Continuar para a próxima fase**: Responda "continuar" ou "sem alterações" para prosseguir sem aplicar correções.
-   **Detalhamento interativo**: Responda "detalhamento interativo" para um percurso guiado, item por item, no chat,
    com explicações detalhadas para cada edição proposta ou constatação contestada antes de tomar as decisões.
-   **Instrução personalizada / Pedido livre**: Responda com qualquer instrução personalizada, pergunta ou pedido
    fora do fluxo."*

Você **DEVE** ceder imediatamente a execução ativa, **sem chamar nenhuma ferramenta** neste turno. Interrompa a execução
e fique ocioso, aguardando que o desenvolvedor humano comente ou edite o artefato ou responda no chat.

Interprete a ação ou a resposta do usuário da seguinte forma:

-   **"Aceitação automática" / "Aceitar todas as sugestões" / o usuário clica em "Prosseguir" sem contestar**: Aplique
    em lote, em `TargetFile`, em `LineRange`, todas as correções nas quais a sugestão da IA foi `PROPOSE FIX`, usando sua
    ferramenta de edição de arquivos. Quaisquer itens categorizados como `CONTEST`, `ESCALATE` ou `DECLINE` são
    explicitamente ignorados. Em seguida, prossiga para a Etapa 5.
-   **"Continuar para a próxima fase" / "Sem alterações"**: Não aplique nenhuma correção automatizada. Em seguida,
    prossiga para a Etapa 5.
-   **"Detalhamento interativo"**: Entre em um loop de detalhamento sequencial sobre TODOS os itens de constatação
    (todas as categorias, exceto `DECLINE`):

    1.  Para cada item `i`, envie no chat uma mensagem visível que formate todos os detalhes e a explicação da
        constatação em markdown rico:

        ```markdown
        ### Breakdown Item [i]: [Issue Title] [`[ReviewerPersona]`]
        * **Scope:** [Lines Start-End]([RelativePath]#L[Start]-L[End]) ([Sub-header])
        * **Description:** [Description]
        * **AI Suggestion:** [CONTEST | ESCALATE | PROPOSE FIX]
        * **Explanation & Justification:** [Detailed reason and background explaining why the fix is proposed or why the finding is contested]
        * **Proposed Edit:** [Precise replacement text or deletion note]
        ```

        Em seguida, peça ao usuário, no chat, a decisão sobre este item (sem chamar **nenhuma ferramenta** e
        aguardando):

        *   Se `PROPOSE FIX`: Peça que o usuário responda com **Aceitar a correção proposta**, **Pular / ignorar**
            ou **Discutir**.
        *   Se `CONTEST`: Peça que o usuário responda com **Pular / concordar com a contestação**, **Rejeitar a
            contestação (propor correção)** ou **Discutir**.
        *   Se `ESCALATE`: Peça que o usuário responda com **Confirmar (sem alteração)**, **Adicionar o fato ao
            documento** ou **Discutir**.

    2.  Registre as decisões do usuário em uma lista de verificação interna (por exemplo, *Item 1: Aceito*,
        *Item 2: Ignorado*, *Item 3: Rejeitado*). **NÃO chame nenhuma ferramenta de edição de arquivos durante este
        loop sequencial.**

    3.  Quando todos os itens tiverem sido decididos, resuma as edições aceitas, execute-as com sua ferramenta de
        edição de arquivos e prossiga para a Etapa 5.

-   **Instrução personalizada / Edição fora de banda**: Se o usuário fornecer instruções direcionadas, aplique-as e
    prossiga.

### Etapa 5: Sincronização Pós-Resolução e Saída

1.  **Reverificar as Linhas**: Se alterações foram feitas em `TargetFile`, verifique se o arquivo permanece
    estruturalmente coerente e como markdown válido.
2.  Marque o relatório como resolvido (adicione uma linha `Status: resolved` no topo).
3.  **Transferência**: Saia de forma limpa de volta ao chamador (como `egm-review-loop`), informando a quantidade de
    correções aceitas, de itens contestados, de itens escalonados, de itens recusados e de problemas remanescentes
    não tratados.
