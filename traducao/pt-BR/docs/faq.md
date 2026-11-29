# FAQ

#### P: Existem alternativas?

**R**: Sim. Muitas.

O EGM é uma das formas que as equipes estão usando para fazer os LLMs funcionarem melhor.
Não é *a* forma. Existem outras, com diferentes trade-offs. Independentemente da ferramenta
escolhida, lembre-se: *você responde pelos resultados.*

#### P: Quais artefatos concretos o processo EGM produz?

**R**: O EGM produz três entregas principais:

*   **Documento de design**: Uma especificação técnica revisada por pares que captura a
    intenção, os invariantes do sistema e a direção estratégica.
*   **Checklist de implementação**: Identifica os arquivos a criar ou modificar, as
    mudanças planejadas e como verificá-las.
*   **Ciclos de contexto enriquecidos**: Documentação Markdown colocalizada (como
    hierarquias de README) que fornece contexto de alta qualidade para os ciclos de
    desenvolvimento futuros.

#### P: Os engenheiros de software ficarão obsoletos com o EGM?

**R**: Na nossa opinião? Não. No entanto, a geração de código será cada vez mais delegada a
agentes automatizados, deslocando o foco da engenharia humana para governar a intenção e
revisar as decisões arquiteturais capturadas nos documentos de design.

#### P: O aumento no volume de documentação de design vai criar um gargalo de revisão humana?

**R**: Pode criar. Revisar designs adiciona trabalho, e documentação em excesso pode se tornar
um gargalo. O objetivo é capturar problemas importantes antes da implementação; se isso
economiza tempo depende da mudança e da qualidade da revisão.

Recomendamos dar ênfase à priorização, pelo menos por enquanto. Use o EGM para responder
"O que é importante agora?", em vez de tudo, para evitar sobrecarregar seus pipelines de
revisão e de release.

#### P: Este fluxo de trabalho reduz a velocidade de desenvolvimento?

**R**: Depende. Design e revisão levam tempo e podem não compensar em uma mudança pequena e
bem compreendida. Para mudanças incertas ou de grande consequência, eles podem reduzir o
retrabalho ao expor decisões faltantes mais cedo.

Compare o tempo total, os achados úteis e o retrabalho nas suas próprias tarefas. Apenas
concluir o fluxo de trabalho do EGM não comprova ganho de produtividade.

#### P: É realista esperar que a documentação de design seja completa o suficiente para um agente sem contexto prévio?

**R**: Às vezes, mas nem sempre. A abordagem do EGM captura a estratégia e um plano de execução,
com agentes Peixe-dourado melhorando a qualidade, mas os LLMs continuam não determinísticos.

Você precisa usar seu julgamento da mesma forma que usaria ao orientar um novo engenheiro de
software. Se ele estiver cometendo um erro pequeno, ajuste. Se estiver completamente fora
do esperado, talvez seja preciso voltar à prancheta e corrigir seu design. Isso faz parte
do processo e fica mais fácil quanto mais você o utiliza.

#### P: Devo abrir pull requests grandes?

**R**: Não. Em geral, a resposta para esta (e para muitas outras perguntas) é "A resposta é a
mesma de quando você construía coisas sem IA."
