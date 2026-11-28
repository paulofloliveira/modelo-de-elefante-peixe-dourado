# Plano de teste: skill Goldfish Review Resolve

As verificações de frontmatter e de links são executadas com `pytest tests/unit` (ver [TESTING.md](../../TESTING.md)).

## Checklist de verificação do protocolo

Ao avaliar ou explorar `egm-resolve` interativamente no chat, verifique:

-   **Etapa 1 (Recebimento e contexto):** Ingere `TargetFile`, `LineRange` e `FindingsList`.
-   **Etapa 2 (Avaliar e categorizar):** Defende escolhas de design válidas com
    evidências verificáveis (`CONTEST`), apresenta ao usuário refutações que nenhum
    arquivo revisado sustenta (`ESCALATE`), redige correções concretas
    (`PROPOSE FIX`) e registra nits sem correção (`DECLINE`).
-   **Etapa 3 (Relatar correções):** Gera o artefato `goldfish_review_report.md`.
-   **Etapa 4 (Portão de resolução):** Pede ao usuário escolhas claras de decisão
    (Aceitação automática, Continuar, Detalhamento interativo) sem pop-ups modais e
    executa as modificações de arquivos aprovadas.
