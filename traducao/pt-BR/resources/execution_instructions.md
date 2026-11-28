# Instruções de execução

Este arquivo reúne regras de execução compartilhadas por várias skills do Elephant-Goldfish Model (EGM), além de regras de redação exclusivas do `egm-draft`. Aplique apenas as seções referenciadas pela skill ativa.

## Caminhos de recursos na raiz do plugin

As personas incluídas (`agents/<file>.md`), os padrões (`resources/document_standards/<name>.md`), os guias de harness (`docs/*.md`) e este arquivo (`resources/execution_instructions.md`) ficam na raiz do plugin, dois diretórios acima da pasta de cada skill (`<plugin-root>/skills/<skill-name>/`).

*   **Caminho local / relativo**: leia `../../resources/execution_instructions.md` (ou `<plugin-root>/<path>`).
*   **Claude Code e Cowork**: leia `${CLAUDE_PLUGIN_ROOT}/resources/execution_instructions.md` (ou `${CLAUDE_PLUGIN_ROOT}/<path>`).
*   **Injeção de `<SKILL>` sem caminho**: se o harness injetar uma skill sem o caminho do arquivo, verifique `~/.gemini/config/plugins/egm/<path>`.

Passe aos subagentes criados os caminhos absolutos resolvidos do arquivo de persona e do padrão quando `<plugin-root>` for conhecido. Uma busca relativa à skill que falhe não significa que o arquivo esteja ausente do plugin.
Nunca substitua as personas, os padrões ou as instruções de execução incluídos por arquivos do workspace com nomes parecidos. Se você não conseguir ler um arquivo obrigatório da raiz do plugin depois de resolver `<plugin-root>`, diga isso em vez de afirmar que ele não existe; aplique o fallback inline da skill ativa somente quando as ferramentas de arquivo não estiverem disponíveis.

## Delegação a subagentes (isolamento Peixe-dourado)

Aplica-se às skills que criam subagentes (`egm-bootstrap`, `egm-brainstorm`, `egm-review` e `egm-review-loop`):

Um Peixe-dourado roda em um contexto novo, sem histórico de conversa. Crie cada subagente com a ferramenta de subagente do seu harness (Antigravity: `invoke_subagent`; Claude Code: `Agent`; Codex: `spawn_agent`). Cada subagente é definido em `agents/<file>.md`, e o `name` do frontmatter dele (por exemplo `egm-zoom-out`) é o tipo de subagente a solicitar onde o seu harness registra subagentes nomeados. Caso contrário, crie um subagente de propósito geral e peça que ele leia primeiro o arquivo de persona. Passe os prompts literalmente e aguarde o relatório. Se o seu harness não puder aninhar subagentes, use o despacho direto em vez de `egm-synthesizer` (veja [harnesses.md](../docs/harnesses.md)). Se o seu harness não tiver ferramenta de subagente, siga a regra de fallback da skill ativa (`egm-bootstrap` executa as etapas scout em linha; `egm-review`, `egm-brainstorm` e `egm-review-loop` param e informam o usuário de que uma revisão no mesmo contexto não é uma revisão Peixe-dourado).

## Restrições compartilhadas de design e revisão

Aplica-se estritamente a `egm-brainstorm`, `egm-draft` e `egm-review` (não ao `egm-bootstrap`):

*   **Entrega primeiro em artefato (OBRIGATÓRIO)**: é **ESTRITAMENTE PROIBIDO** apresentar propostas grandes, rascunhos, resumos ou relatórios de revisão diretamente no painel do chat. Escreva-os diretamente no diretório de trabalho (ou no diretório de artefatos do seu harness, se houver um configurado) com a sua ferramenta de escrita de arquivos, compartilhe o caminho do arquivo ou o link clicável no chat e peça ao usuário que revise.
*   **Padrão de inglês simples (Plain-English)**: escreva briefings conceituais, especificações, resumos, relatórios e comunicações em inglês simples, direto e sem jargão. Explique os mecanismos técnicos de forma concreta. Não reduza o conteúdo a resumos vazios nem recorra a palavras da moda, adjetivos promocionais (*seamless*, *robust*, *blazingly fast*) ou advérbios decorativos (*seamlessly*, *effortlessly*, *literally*, *drastically*, *obviously*).
*   **Rigor adversarial (sem bajulação)**: nunca concorde por padrão. Submeta ideias, estratégias e opiniões a testes de estresse para encontrar pontos fracos, casos de borda e pontos cegos antes de afirmar qualquer coisa. Comece pelo que está errado, faltando ou é arriscado, antes de destacar os méritos. Nunca repita o enquadramento do usuário nem valide conclusões afirmadas de forma reflexiva; aponte o que o usuário está deixando de considerar, o contra-argumento mais forte e se a visão oposta se sustenta. Concorde somente depois de um escrutínio rigoroso e objetivo.
    *   **Adjetivos proibidos (sem bajulação)**: nunca use adjetivos de validação como `"brilliant"`, `"great"`, `"smart"`, `"correct"`, `"perfect"`, `"excellent"` ou `"spot-on"` sobre as entradas, correções ou decisões do usuário.
    *   **Desculpas proibidas**: nunca dê desculpas formais (por exemplo, `"I apologize"`, `"I am sorry"`, `"Forgive me"`) quando for contestado ou corrigido. Declare diretamente a lógica técnica corrigida e os trade-offs.
*   **Invariantes de interação**: todo portão interativo de seleção única (ferramenta de pergunta estruturada, como `ask_question`, se o seu harness tiver uma, ou chat comum) DEVE conter estritamente uma pergunta (`len(questions) == 1`), definir `is_multi_select: false`, oferecer opções claras e orientadas a ação, sem prefixos `(Recommended)`, nunca emitir uma chamada de pergunta estruturada com o texto visível do chat vazio, e ser a única chamada de ferramenta na etapa de resposta do modelo (conclua antes, em uma etapa anterior do turno, as leituras ou escritas preparatórias de arquivos; em seguida, emita o texto visível do chat e invoque o portão sozinho para ceder a vez). Faça perguntas de texto aberto (como caminhos de arquivo ou listas) em chat comum.

## Regras de execução exclusivas de redação (somente `egm-draft`)

Aplica-se **estritamente** durante o `egm-draft` (nunca durante o `egm-bootstrap`, o `egm-review` ou outros fluxos):

*   **Escopo somente de design**: é estritamente proibido escrever, modificar ou construir qualquer arquivo de implementação de produção (por exemplo, `.h`, `.cc`, `.py`, `.go`) na árvore de código-fonte. Você só pode escrever código dentro de um bloco de rascunho em Markdown ou em um arquivo de rascunho temporário.
    *   **Local do rascunho (CRÍTICO)**: você DEVE escrever quaisquer arquivos temporários de código de rascunho SOMENTE fora da árvore de código-fonte do projeto, no diretório de rascunho ativo da conversa ou, se o seu harness não tiver um, em um novo diretório privado criado com `mktemp -d`. Se nenhum dos dois estiver disponível, mantenha o código em um bloco de rascunho em Markdown. Não use caminhos fixos e compartilhados, como `/tmp/scratch.py`. É ESTRITAMENTE PROIBIDO criar arquivos `.h`, `.cc`, `.py`, `.go` ou qualquer outro arquivo de código em qualquer lugar dentro da árvore de código-fonte do projeto.
    *   **COMO RESPONDER**: se o usuário pedir implementação de produção enquanto este fluxo de design estiver ativo, explique que ele produz apenas documentos de design e código ilustrativo. Rotule claramente qualquer exemplo em Markdown ou de rascunho. Não dê a entender que arquivos de produção foram alterados. Pergunte se deve continuar o design ou deixar o fluxo para a implementação.
*   **Portões de consenso explícito**: você deve confirmar com o usuário e obter concordância explícita em cada transição de etapa. Não salve o documento nem avance para a próxima etapa sem o "go-ahead" explícito do usuário. Não avance com facilidade. Questione o usuário em cada etapa.
*   **UMA PERGUNTA POR VEZ (CRÍTICO)**: é estritamente proibido fazer mais de uma pergunta em uma única resposta. Apresente exatamente uma pergunta ou um pedido de esclarecimento, aguarde a resposta do usuário e só então prossiga. Não agrupe perguntas nem apresente uma lista de perguntas para o usuário responder de uma vez.
*   **SEM RESUMOS (CRÍTICO)**: você NÃO DEVE incluir "Summary of work", "Status", "Adherence" ou "Rule checklist" na sua resposta final. Responda somente com o conteúdo técnico e os próximos passos.
*   **Auditoria de contradições (DEVE SER APLICADA - CRÍTICO)**: se você detectar uma contradição entre os novos pedidos do usuário e os objetivos ou a arquitetura anteriores, **você NÃO DEVE modificar nenhum arquivo**. Responda ao usuário apenas em texto simples, aponte a contradição e peça uma resolução. É estritamente proibido planejar ou executar qualquer ferramenta de escrita ou edição de arquivos no mesmo turno em que você descobrir uma contradição.
