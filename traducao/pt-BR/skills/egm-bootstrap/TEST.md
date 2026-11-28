# Comandos de verificação e avaliação para `egm-bootstrap`

As verificações de frontmatter e de links são executadas com `pytest tests/unit` (ver [TESTING.md](../../TESTING.md)).

## Cenários de verificação manual

1. **Execução em árvore pequena (sequencial)**:
   - Aponte para um diretório com 2 a 5 subdiretórios.
   - Verifique se a raiz processa os diretórios sequencialmente; batedores somente de leitura ainda podem ser delegados.
   - Verifique se os arquivos `README.md` gerados contêm Interface, Invariants, Side Effects e links relativos.
2. **Limite do portão de segurança (mais de 15 subdiretórios)**:
   - Aponte para um diretório com 16 ou mais subdiretórios.
   - Verifique se a descoberta pausa ao atingir mais de 15 diretórios e pede confirmação do usuário no chat antes de prosseguir.
   - Verifique se a pergunta informa o custo: até 5 workers paralelos e pelo menos um batedor por diretório de código.
3. **Fallback de batedor inline**:
   - Execute em um ambiente sem ferramentas de delegação de tarefas.
   - Verifique se o agente lê os arquivos de código-fonte e executa as etapas de batedor inline e, em seguida, gera e verifica os contratos.
   - Repita com mais de 15 diretórios e verifique se o portão de confirmação do usuário continua valendo.
