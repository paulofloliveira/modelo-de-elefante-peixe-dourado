# Comparação de descoberta de skills para #316

Uma sessão nova por caso e por revisão, em 6 de novembro de 2026. A linha de base `6a8001e` e o
candidato `ce3e309` usaram os mesmos prompts, sem os nomes das skills do EGM. O merge posterior
do main não alterou os arquivos de skill de nenhum dos dois lados. Estas são seleções observadas,
com uma execução por caso.

| Tarefa | Linha de base do Codex | Candidato do Codex |
| --- | --- | --- |
| Configurar um workspace de design e revisão | Bootstrap | Bootstrap, Rascunho, Revisão, Revisão personalizada |
| Explorar trade-offs de sincronização offline | Nenhuma | Brainstorm |
| Redigir um design a partir de um brief acordado | Nenhuma | Rascunho |
| Comparar arquitetura e implementação | Relatório de drift | Relatório de drift |
| Fazer a triagem de achados de revisão conflitantes | Nenhuma | Resolver |
| Configurar um painel personalizado de estrutura e estilo | Revisão personalizada | Nenhuma |
| Executar uma revisão padrão de design em etapas | Revisão | Revisão |
| Responder uma aritmética simples | Nenhuma | Nenhuma |
| Revisar apenas a ortografia | Nenhuma | Nenhuma |

O Codex CLI 0.166.0 usou um marketplace temporário do EGM por vez. A seleção exigiu uma leitura
bem-sucedida do arquivo de skill instalado. As skills globais continuavam disponíveis. Cada
prompt pedia trabalho somente de leitura e proibia iniciar revisores. O candidato melhorou três
casos, mas também carregou skills extras para a configuração e deixou de selecionar o painel de
revisão personalizada. Repita esses dois casos antes de decidir se mantém as descrições mais
curtas.

O Claude Code 2.1.319 com o Sonnet 5.5 carregou um pacote EGM gerado por sessão. Ambos os pacotes
listaram as sete skills do EGM, e nenhum deles retornou uma invocação da ferramenta Skill do EGM
em nenhum dos nove prompts. Isso corresponde à política de invocação explícita nas duas versões.
A sonda não exercitou a invocação explícita nem os fluxos de trabalho completos.

A revisão apenas da listagem preserva todos os arquivos de skill byte a byte. Os resultados acima
se aplicam às mudanças de descrição que foram retiradas.
