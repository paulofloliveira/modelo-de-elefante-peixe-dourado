# Protocolo de detecção de drift do EGM (especificações vivas e sincronização de código)

*   **Autor:** Jim Quinn ([@quinnjim](https://github.com/quinnjim))
*   **Status:** Vigente
*   **Data:** 2026-06-07

--------------------------------------------------------------------------------

## Visão geral

A **skill de detecção de drift do EGM** (`/egm-drift-report`) audita os documentos de design versionados em
`docs/designs/` e as hierarquias de `README.md` dos pacotes contra o código-fonte, para identificar e reportar
divergências arquiteturais.

Ela foi pensada para ser incorporada como um ritual pelas equipes que praticam o EGM, a fim de manter seus
documentos de design sincronizados com as implementações das funcionalidades.

## O problema

O drift da documentação, especialmente quando combinado com ferramentas de IA, traz estes problemas:

1.  **Contexto desatualizado**: sem um sistema que as mantenha em dia, correções pontuais rápidas ou refatorações
    não rastreadas deixam os designs desatualizados. Quando uma pessoa ou um agente de IA consulta uma especificação
    desatualizada para projetar uma nova funcionalidade, faz premissas falhas que resultam em implementações
    quebradas.

2.  **Deterioração arquitetural silenciosa**: sem verificação automatizada, as diferenças entre o design pretendido
    e o código real (por exemplo, contornos fixos no lugar de resolvedores dinâmicos) se acumulam sem ser notadas
    até que ocorram incidentes em produção.

3.  **Fadiga humana**: cruzar manualmente documentos de design com várias páginas contra dezenas de arquivos de
    implementação é tedioso e raramente é feito de forma consistente.

## Arquitetura do sistema e fluxo de trabalho

```mermaid
sequenceDiagram
    autonumber
    actor Human as Software Engineer / Gardener
    participant DriftSkill as egm-drift-report Skill
    participant DesignDir as docs/designs/ Directory
    participant Codebase as Live Codebase
    participant Artifact as Artifact: {YYYY-MM-DD}_DRIFT_REPORT.md

    Human->>DriftSkill: /egm-drift-report [path/to/designs]
    DriftSkill->>DesignDir: List all design specifications
    loop For Each Design Document (Sequential)
        DriftSkill->>DesignDir: Read doc & extract symbols, files, APIs
        DriftSkill->>Codebase: Locate source files & inspect current state
        DriftSkill->>DriftSkill: Compare design vs reality (Detect divergence)
        DriftSkill->>Artifact: Append findings under ## <DOC_NAME>
    end
    DriftSkill->>Human: Deliver consolidated drift report artifact
    Human->>Codebase: Reconcile drift (Update code OR update doc)
```

--------------------------------------------------------------------------------

### Heurísticas de detecção de drift

A skill de drift audita o código em quatro categorias centrais de divergência:

| Categoria de divergência | Descrição | Exemplo de drift reportável |
| :------------------ | :---------- | :----------------------- |
| **Funcionalidades ausentes** | Lógica ou componentes descritos no design, mas completamente ausentes no código-fonte. | Uma tarefa agendada de limpeza especificada no documento de design nunca foi implementada no binário do serviço. |
| **Modelos incompletos** | Structs, schemas, dataclasses ou classes sem campos especificados no design. | Um schema de modelo no design define 5 campos, mas a implementação no código tem apenas 3. |
| **Atalhos de lógica** | Valores fixos, fallbacks de mock ou contornos onde se previa lógica dinâmica. | Uma consulta dinâmica de cota foi projetada, mas o código usa a constante fixa `DEFAULT_QUOTA = 100`. |
| **Divergência arquitetural** | Código implementado com padrões de design, frameworks ou dependências diferentes dos planejados. | O design especificava endpoints de serviço gRPC, mas a implementação usa handlers HTTP personalizados. |

--------------------------------------------------------------------------------

### Protocolo de execução

1.  **Recebimento e descoberta**: identifica a pasta de design-alvo (`docs/designs/`) ou a árvore de pacotes
    (`README.md`).
2.  **Processamento sequencial**: audita os documentos um a um para evitar estouro de buffer das ferramentas e
    degradação do contexto.
3.  **Ancoragem no código-fonte**: resolve as classes, os endpoints e os arquivos referenciados por meio de busca
    no código e ferramentas de visualização de arquivos. Se um documento referenciar símbolos sem link, o relatório
    pede ao engenheiro que adicione links explícitos para varreduras futuras mais baratas.
4.  **Filtragem de diferenças**: reporta **APENAS** discrepâncias acionáveis. Se a implementação corresponder
    completamente ao design, emite `"No drift detected."`
5.  **Saída do artefato**: formata todos os resultados em `{YYYY-MM-DD}_DRIFT_REPORT.md` usando cabeçalhos
    Markdown estritos:

    ```markdown
    ## <DESIGN_DOC_NAME>

    * [Divergence item 1 with file:line reference]
    * [Divergence item 2]
    <!-- Or "No drift detected." -->
    ```

--------------------------------------------------------------------------------

### Cadência de manutenção operacional

Para manter a documentação viva e confiável, recomendamos (sem impor) o seguinte:

*   **Rodízio semanal de jardineiro**: as equipes que usam o EGM incorporam `/egm-drift-report` à checklist
    semanal do jardineiro de build ou do plantão (oncall).
*   **Reconciliação em duas vias**: todo drift detectado é acionável:
    *   *Se a mudança no código foi intencional*: atualize o documento de design para refletir a realidade.
    *   *Se o design foi violado*: abra uma issue ou peça a um agente que complete a implementação que falta.

## Arquivos de implementação

A skill de detecção de drift é implementada nos arquivos a seguir:

| Caminho do arquivo | Tipo | Finalidade e motivo de existência |
| :-------- | :--- | :----------------------------- |
| `skills/egm-drift-report/SKILL.md` | Definição da skill | Implementa o varredor sequencial de documentos do `/egm-drift-report`, o analisador de heurísticas de divergência e o gerador de relatórios. |
| `skills/egm-drift-report/TEST.md` | Plano de testes | Aponta para `pytest tests/unit` e `TESTING.md` (verificações de frontmatter e de links); não há testes específicos de drift. |
| `skills/egm-drift-report/test_scenarios.yaml` | Cenário de avaliação | Cenário único `detect_all_drift` com uma asserção ampla de `required_pattern`; `tests/unit/test_scenario_coverage.py` valida a estrutura, mas nenhum executor do repositório executa a asserção. |

## Referências

*   Dave Rensin, [Elefantes, peixes-dourados e a nova era de ouro da engenharia de software](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) (Medium, 2026).


