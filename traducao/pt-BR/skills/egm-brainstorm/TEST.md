# Plano de teste: skill EGM Brainstorm

As verificações de frontmatter e de links são executadas com `pytest tests/unit` (ver [TESTING.md](../../TESTING.md)).

## Checklist de verificação do protocolo

Ao avaliar ou explorar `egm-brainstorm` interativamente no chat, verifique:

-   **Etapa 1 (Esclarecimento aberto e portão):** Aprofunda conceitos ainda imaturos
    por meio de perguntas abertas no chat (sem ferramentas estruturadas de perguntas
    nem listas de múltipla escolha) e aplica um portão de prontidão do usuário antes
    da invocação de subagentes.
-   **Etapa 2 (Ideação upstream com múltiplas lentes):** Avalia conceitos de
    funcionalidade sob as 7 lentes especializadas de perspectiva do Peixe-dourado
    (Contrário/YAGNI, Economia de custo/cota, Ergonomia de UX, Migração e
    compatibilidade, Observabilidade e SRE, Dívida técnica e manutenção,
    Inventive Catalyst).
-   **Etapas 3 e 4 (Entregável do brief de conceitos e transferência):** Compila e
    salva o artefato sintetizado `concepts_brief.md` para revisão do usuário e
    transferência para `/egm-draft`.
