# Plano de teste: EGM Review e subagentes

As verificações de frontmatter e de links são executadas com `pytest tests/unit` (ver [TESTING.md](../../TESTING.md)).

## Checklist de verificação do protocolo

Ao avaliar ou explorar `egm-review` interativamente no chat, verifique:

-   **Etapa 1 (Recebimento):** Reúne o `TargetFile` e o `GoldfishContext` opcional.
    Antes da primeira etapa que recebe `GoldfishContext`, adiciona os arquivos
    vinculados dentro do diretório de trabalho, pede confirmação antes de adicionar
    links que resolvam para fora dele ou para URLs, e salva cada URL em
    `GoldfishContext` como arquivo.
-   **Etapa 2 (Seleção de preset):** Oferece os quatro presets de revisão (interativo,
    consolidado, somente especificação de funcionalidade, somente plano de
    implementação), ou associa um argumento explícito `Step` ao preset correspondente
    ou ao subfluxo de etapa individual.
-   **Etapa 3 (Divisão semântica):** Descobre a linha de divisão entre a Especificação
    de Funcionalidade e o Plano Detalhado de Implementação.
-   **Etapa 5 (Revisão estratégica inicial):** Inicia `egm-zoom-out` e
    `egm-inventive-catalyst` em paralelo para auditar a altitude e os falsos
    compromissos arquiteturais.
-   **Subfluxos:** Delega corretamente a Revisão Estratégica Inicial, a Compreensão, a
    Revisão Crítica, o Zoom Out Intermediário e o Teste de Prontidão.
