# Padrão de especificação de funcionalidade

Este padrão define o nível de qualidade para especificações de funcionalidades de alto nível antes do início da implementação.

## Princípio central

Uma especificação de funcionalidade é aprovada se um engenheiro competente (ou uma sessão nova de IA) que não conhece a base de código conseguir entender a funcionalidade proposta, a motivação de negócio e os trade-offs de design, e confirmar que todos os riscos principais e alternativas foram tratados.

## A regra das alternativas

A especificação deve incluir uma **avaliação obrigatória de alternativas**. Ela reprova este padrão se propuser um único caminho sem comprovar que outros designs viáveis foram considerados e rejeitados por motivos específicos e documentados (incluindo, sem se limitar a, complexidade, custo, desempenho ou escalabilidade). As justificativas de rejeição devem declarar trade-offs técnicos ou de escopo concretos e não podem atribuir uma rejeição a um mantenedor sem vincular a issue, a discussão ou o PR dele.

## Riscos e limites

A especificação deve apontar explicitamente as próprias restrições. Ela deve identificar possíveis modos de falha, implicações de segurança, limites de escalabilidade e como cada um será mitigado.

## Requisitos (exemplos não exaustivos)

A especificação deve detalhar estas áreas, se forem aplicáveis às mudanças:

*   **Declaração do problema**: o problema de negócio ou do usuário que está sendo resolvido.
*   **Objetivos e não objetivos**: o que a funcionalidade vai e não vai entregar.
*   **Arquitetura proposta**: layout de componentes, fluxos de dados e integração com o ecossistema.
*   **Alternativas consideradas**: opções rejeitadas e a justificativa da rejeição.
*   **Riscos e mitigações**: riscos identificados de segurança, escalabilidade ou complexidade.
