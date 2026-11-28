---
description: Route to canonical skills/egm-review-loop/SKILL.md without copied skill text.
---

1. Leia `skills/egm-review-loop/SKILL.md` a partir da raiz do pacote EGM.
2. Execute a skill.
3. Resolva `agents/*.md` e `resources/document_standards/*.md` em relação à raiz do pacote.
4. Exija subagentes somente leitura, com contexto novo, antes de executar as etapas de swarm Peixe-dourado. Se o agente host não puder fornecê-los, pare imediatamente, informe que uma revisão no mesmo contexto não é uma revisão Peixe-dourado e não invoque ferramentas de escrita nem de shell.
5. Inicie cada revisor com o perfil de subagente somente leitura do host. Nunca use um perfil com permissão de escrita e nunca retome um revisor. Os revisores devolvem os achados como texto; somente o pai escreve arquivos, depois que o usuário aprovar.
