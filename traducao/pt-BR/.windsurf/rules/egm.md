---
trigger: model_decision
description: Route EGM requests to shared skills. Require fresh-context isolation for Goldfish reviews.
---

# Contrato de roteamento e isolamento do EGM (experimental)

1. Exija um checkout na raiz do workspace. Resolva todos os fluxos do EGM a partir de `skills/<skill-name>/SKILL.md`, `agents/*.md` e `resources/document_standards/*.md` na raiz do repositório, sem texto de skill copiado.
2. Preserve todas as pausas de aprovação humana e os limites de saída de arquivos de cada `SKILL.md`.
3. Execute `egm-draft`, `egm-resolve` e `egm-drift-report` na sessão ativa; no `egm-bootstrap`, execute as etapas scout em linha quando não existir ferramenta de subagente.
4. Execute os fluxos de swarm Peixe-dourado (`egm-brainstorm`, `egm-review`, `egm-review-loop`) somente com subagentes somente leitura, com contexto novo, que não recebam nenhum histórico do pai. Se o agente host não puder criar esses subagentes, pare imediatamente, informe que uma revisão no mesmo contexto não é uma revisão Peixe-dourado e não invoque nenhuma ferramenta de escrita de arquivos ou de shell.
5. Inicie cada revisor Peixe-dourado com o perfil de subagente somente leitura do host (`subagent_explore` no Devin CLI). Nunca dê a um revisor um perfil com permissão de escrita e nunca retome um revisor. Os revisores devolvem os achados como texto. Somente o pai escreve arquivos: as saídas que o `SKILL.md` atribui a ele, ou um arquivo que o usuário pedir, depois que o usuário aprovar a escrita.
