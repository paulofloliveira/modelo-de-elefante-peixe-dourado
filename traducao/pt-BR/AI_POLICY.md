# Política de Inteligência Artificial e Contribuição Automatizada

Incentivamos o uso de ferramentas de IA no desenvolvimento de mudanças para nossa base de código. No entanto, contribuições puramente autônomas não são aceitas; contribuidores humanos devem revisar, entender e explicar cada mudança enviada.

## Regras operacionais

1. **Responsabilidade humana**: todo pull request deve ter um autor humano que tenha revisado, testado e verificado pessoalmente cada linha de código alterada.
2. **Revisão de código interativa**: os contribuidores devem defender diretamente suas mudanças na revisão. Copiar comentários de revisão dos mantenedores para um LLM e colar de volta nas threads de revisão respostas de modelo não verificadas é proibido.
3. **Requisito de design do EGM e alinhamento em duas etapas**: contribuidores que planejarem funcionalidades ou mudanças grandes (`> 100` linhas fora de testes ou `>= 3` arquivos centrais em `skills/` ou `agents/`) devem:
   * **a)** entrar em contato com os mantenedores primeiro, por meio de uma [issue de consulta de funcionalidade](https://github.com/google/elephant-goldfish-model/issues/new?template=feature_proposal.md)
     (`.github/ISSUE_TEMPLATE/feature_proposal.md`), para receber `design-ready`.
   * **b)** enviar e fazer merge de um PR completo com o documento de design do EGM (`docs/designs/<name>.md`, redigido com `/egm-brainstorm`, `/egm-draft` e `/egm-review` e referenciando a issue com `Refs #<issue>`), para que os mantenedores possam aplicar `pr-ready` à issue de consulta de funcionalidade.
   * **c)** enviar e fazer merge de um PR de implementação do design aprovado na base de código (`Closes #<issue>`).

   Um contribuidor pode abrir (b) e (c) antes de os labels serem aplicados, como um stack de pull requests. Cada um precisa do seu label para fazer merge. Veja [CONTRIBUTING.md](CONTRIBUTING.md#pull-requests-empilhados-e-tamanho).
4. **Sem divisão artificial de PRs**: não divida artificialmente uma única funcionalidade lógica ou refatoração em vários pull requests menores (por exemplo, dois PRs de 60 linhas) para contornar o limite de escopo de 100 linhas. Um stack de pull requests pequenos sob uma única issue e um único design não é divisão artificial.
