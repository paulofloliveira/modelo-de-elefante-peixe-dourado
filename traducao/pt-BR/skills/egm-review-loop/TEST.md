# Plano de teste: skill Goldfish Review Loop

As verificações de frontmatter e de links são executadas com `pytest tests/unit` (ver [TESTING.md](../../TESTING.md)).

## Checklist de verificação do protocolo

Ao avaliar ou explorar `egm-review-loop` interativamente no chat, verifique:

-   **Etapa 1 (Recebimento e configuração):** Valida as entradas obrigatórias, resolve
    os caminhos dos padrões e salva cada URL em `GoldfishContext` como arquivo antes
    da primeira rodada, pedindo uma cópia local de qualquer página que não possa ser
    salva.
-   **Etapa 2.1 (Resolução do alvo):** Reexamina incondicionalmente os números de
    linha antes da auditoria.
-   **Etapa 2.2 (Enxame de revisão):** Inicia subagentes (ou itera sequencialmente
    pelas personas em modo degradado) ao longo dos padrões solicitados.
-   **Etapas 2.3 e 2.4 (Transferência para resolução e limite de turno):** Transfere as
    constatações para `egm-resolve` e respeita os portões de decisão humana.
-   **Etapa 2.4 (Controle de rodadas):** Mantém as constatações contestadas e aceitas
    como resolvidas, reabre constatações já corrigidas que os revisores voltam a
    levantar, avalia rodadas limpas antes de aplicar correções, registra como não
    executados os revisores que falharam (e os revisores sem status no resumo do
    synthesizer), interrompe após duas rodadas limpas consecutivas e pergunta ao
    usuário ao atingir o limite de 5 rodadas ou em caso de churn (oscilação entre
    rodadas).
