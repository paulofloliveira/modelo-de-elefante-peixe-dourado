# Padrão de zoom out

Este padrão define o nível de qualidade para avaliar designs de alto nível, arquiteturas e planos de implementação a partir de uma perspectiva elevada.

## Princípio central

Um design é aprovado se resolve o problema-raiz da forma mais simples possível, aproveita a infraestrutura existente e as convenções da base de código, evita otimização prematura ou funcionalidades especulativas (YAGNI) e mantém fronteiras de abstração adequadas, sem se atolar em detalhes de implementação de código de baixo nível.

## 0. Suficiência de contexto (verificação de pré-requisito)

*   **Entendimento do objetivo**: o documento deve conter informação suficiente para definir o objetivo geral. Se o revisor não conseguir determinar *o que* estamos tentando alcançar e *por quê*, a revisão deve falhar imediatamente com um pedido de contexto.

## 1. Foco no problema-raiz

*   **Sintoma versus causa-raiz**: o design deve resolver o problema subjacente, e não apenas aplicar um remendo local nos sintomas.
*   **Alinhamento com o projeto**: o design deve estar alinhado com os objetivos de alto nível e com a filosofia arquitetural definidos na documentação principal do projeto (`README.md` ou `context.md`).

## 2. Simplicidade e extensibilidade

*   **YAGNI (You Aren't Gonna Need It)**: rejeite abstrações, caminhos de código ou funcionalidades criados apenas para requisitos futuros especulativos.
*   **Otimização prematura**: evite introduzir complexidade (cache, sharding, filas assíncronas) antes que gargalos de desempenho sejam comprovados.
*   **Fluxo de dados minimalista**: garanta que os dados passem pelo menor número possível de componentes.
*   **Sem becos sem saída arquiteturais**: use interfaces e fronteiras limpas para permitir expansão futura sem bloqueá-la, sem implementar funcionalidades especulativas agora.

## 3. Evitar os detalhes (controle de altitude)

*   **Detalhe prematuro**: as seções de alto nível devem focar em arquitetura, interfaces e fluxos de dados, e não em detalhes de implementação no nível de código (por exemplo, funções auxiliares ou variáveis de laço).
*   **Contornos versus correções estruturais**: evite contornos locais complexos; proponha mudanças no componente-raiz se isso for mais limpo.
*   **Posicionamento correto (adequação arquitetural)**: garanta que a nova lógica esteja na camada ou componente correto, de acordo com a separação de responsabilidades.

## 4. Aproveitar o que já existe

*   **Reuso da base de código**: pesquise a base de código e reutilize utilitários, classes ou módulos existentes em vez de reinventá-los. Garanta que o candidato ao reuso seja estável, mantido e não viole as fronteiras de dependências.
*   **Consistência de padrões**: siga os padrões de design já estabelecidos na base de código.
*   **Padrões da plataforma**: use frameworks consolidados do ecossistema e bibliotecas padrão, em vez de soluções sob medida ou improvisadas.
*   **Identificar antipadrões**: sinalize ativamente antipadrões conhecidos (por exemplo, contornar a autenticação padrão ou fixar configurações de implantação no código).
