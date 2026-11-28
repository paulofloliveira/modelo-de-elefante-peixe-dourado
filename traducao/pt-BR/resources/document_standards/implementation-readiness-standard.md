# Padrão de prontidão para implementação

Este padrão define o nível de qualidade para planos de implementação e listas de tarefas.

## Princípio central

Um plano é aprovado se um engenheiro competente (ou uma sessão nova de IA) que não conhece a base de código conseguir executar o plano e produzir as mudanças corretas na primeira tentativa, sem adivinhar, sem fazer perguntas de esclarecimento e sem tomar decisões de design por conta própria.

## A regra da decisão zero

O plano deve deixar **zero escolhas de design ou de arquitetura para quem implementa**. Se quem implementa tiver de fazer escolhas de design (incluindo, sem se limitar a, escolher um esquema de banco de dados, desenhar um caminho de API, selecionar uma dependência ou decidir como tratar um novo caso de borda), o plano **reprova** este padrão. Todas essas decisões devem estar predeterminadas e documentadas no plano.

## Fases e checkpoints

O plano deve dividir o trabalho em fases lógicas e incrementais. Cada fase deve deixar a base de código em um estado estável, compilável e testável.

## Requisitos (exemplos não exaustivos)

O plano deve detalhar estas áreas, se forem aplicáveis às mudanças propostas:

*   **Escopo-alvo e limite de arquivos**: lista explícita dos caminhos exatos, relativos ao repositório, dos arquivos a criar, modificar ou excluir, adequada para aplicar uma lista de permissões de escrita da Fase 5, sem refatorações adjacentes não aprovadas nem inclusões oportunistas de dependências. Use um glob de diretório somente para saídas geradas cujos nomes de arquivo não possam ser conhecidos antecipadamente.
*   **Etapas acionáveis**: mudanças de lógica, transformações de dados e atualizações de API precisas para cada arquivo.
*   **Plano de testes**: casos de teste específicos (caminho feliz e casos de borda) que devem ser implementados.
