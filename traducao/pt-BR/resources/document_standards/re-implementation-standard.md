# Padrão de reimplementação

Este padrão define o nível de qualidade para documentar o estado de uma base de código.

## Princípio central

Um documento é aprovado se um engenheiro competente (ou uma sessão nova de IA) que não conhece a base de código conseguir escrever código funcionalmente idêntico na primeira tentativa usando *somente* o documento, sem adivinhar nem tomar decisões de design por conta própria.

## A regra da premissa zero

O documento reprova se o leitor precisar adivinhar valores padrão de parâmetros, presumir o tratamento de erros, escolher padrões de design ou inferir esquemas de saída. Todo contrato com efeito relevante no comportamento deve ser explícito.

## Escopo do detalhamento

*   **Incluir**: contratos externos (APIs, formatos, efeitos colaterais), regras de comportamento (lógica, estado, erros) e restrições de desempenho.
*   **Excluir**: sintaxe (laços, nomes de variáveis), organização interna do código (auxiliares privados) e estruturas não observáveis (coleções internas).

## Requisitos (exemplos não exaustivos)

Documente estas áreas, se forem aplicáveis ao escopo da base de código:

*   **APIs**: assinaturas, tipos e comportamento esperado.
*   **Lógica**: fluxo de controle, algoritmos e validação.
*   **Dados**: esquemas, serialização e transições de estado.
*   **Efeitos colaterais**: escritas em banco de dados, chamadas de rede, logs e métricas.
*   **Dependências**: integrações de sistema e bibliotecas.
*   **Configuração**: flags, parâmetros e hooks.
*   **Restrições**: limites fixos no código e premissas.
*   **Erros**: casos de borda, estados vazios e novas tentativas.
*   **Testes**: auxiliares de teste e mocks (se estiver documentando testes).
