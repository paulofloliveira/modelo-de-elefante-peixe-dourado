---
name: egm-drift-report
license: Apache-2.0
disable-model-invocation: true
description: >-
  Runs drift detection on all design documents to check for document and
  code consistency. Produces an actionable report with differences. Use when the
  user asks to detect drift or check for consistency across all design documents
  or READMEs in a directory.
---

# Detectar Drift em Documentos de Design e Código

Ao executar no Codex ou no ChatGPT Work, leia primeiro [Integração com o Codex](../../docs/codex.md).
No Claude Code ou no Cowork, leia primeiro `${CLAUDE_PLUGIN_ROOT}/docs/claude.md`.

Quando o usuário pede para detectar drift em todos os designs ou em um conjunto de READMEs, o objetivo é
identificar todas as instâncias em que a base de código divergiu ou deixou de implementar as especificações
descritas por esses designs ou READMEs.

1.  **Verificar a Entrada**: Confirme que um diretório contendo documentos de design ou READMEs foi informado.
    Se não tiver sido, peça ao usuário que especifique o diretório-alvo.
2.  **Listar os Documentos**: Liste todos os arquivos do diretório de design.
3.  **Analisar**: Para CADA documento de design:

    *   **Contextualizar**: Leia o documento de design. Identifique a intenção, as mudanças propostas e os nomes de
        arquivos e símbolos específicos mencionados.
    *   **Localizar a Fonte**: Encontre os arquivos de código-fonte correspondentes na árvore de código. Se os caminhos
        não estiverem explícitos, use busca de código ou `grep` para localizar as classes, funções ou endpoints de API
        mencionados no documento. Peça ao usuário que acrescente os links ausentes ao documento, para tornar a detecção
        futura mais barata.
    *   **Verificar**: Leia o estado atual desses arquivos-fonte.
    *   **Detectar Drift**: Compare o design com a realidade. Procure especificamente por:
        *   Funcionalidades Ausentes: lógica descrita no documento, mas ausente no código.
        *   Modelos Incompletos: Dataclasses, Classes, Structs ou Protos sem os campos especificados no design.
        *   Atalhos de Lógica: valores fixos onde estava planejada lógica dinâmica.
        *   Divergência Arquitetural: implementação que usa padrões ou bibliotecas diferentes dos propostos.
    *   **Filtrar**: Informe APENAS as diferenças. Não descreva o que está funcionando ou o que corresponde. Se o
        código corresponder perfeitamente ao design, emita "No drift detected."

4.  **Relatório**: Produza um único relatório listando todas as discrepâncias encontradas.

    *   Acrescente a análise de cada arquivo a `{YYYY-MM-DD}_DRIFT_REPORT.md` com sua ferramenta de escrita de arquivos.
    *   Formato estrito:

        ```markdown
        ## <DESIGN_DOC_NAME>

        <Bulleted list of specific divergences found>
        <Or "No drift detected">
        ```

5.  **Orientações**

    -   Seja rigoroso. Se um documento de design mencionar um objeto, campo ou nome de arquivo específico e o código não
        o tiver, isso é um drift a ser reportado. Confira a cobertura duas vezes. Se alguma parte da lógica não for
        referenciada em um design ou README, isso também é um drift a ser reportado.
    -   Leia os arquivos com liberdade para garantir que você está olhando o estado atual do código, e não confiando na
        memória.
    -   Processe os arquivos sequencialmente para garantir que o buffer de saída da ferramenta não transborde.
