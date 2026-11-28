# Suporte a múltiplos harnesses: Hermes Agent, OpenClaw e Delta

* **Autores:** Sriram ([@Seburan](https://github.com/Seburan)), Sriram Yatham ([@yathamsriram243-blip](https://github.com/yathamsriram243-blip))
* **Status:** proposta de design da Etapa 1; contratos nativos e execuções reais não verificados
* **Atualizado em:** 2026-10-30
* **Referências:** [#116](https://github.com/google/elephant-goldfish-model/issues/116)

## 1. Problema e objetivos

O EGM compartilha suas skills, personas e padrões de documentos entre os harnesses. Adicionar outro host deve
preservar esse texto compartilhado e o limite de contexto novo entre a redação e a revisão Peixe-dourado.

Esta proposta define requisitos para Hermes Agent, OpenClaw e Delta. Ela não estabelece suporte funcional para
nenhum deles.

Objetivos:

* Reutilizar o conteúdo canônico de `skills/`, `agents/` e `resources/`.
* Selecionar um formato de instalação documentado para cada versão específica do host.
* Verificar a delegação nativa sem herança da conversa pai.
* Impor acesso somente leitura dos revisores por meio de controles do host.
* Exigir evidências de instalação e de fluxo de trabalho antes de declarar suporte.

Não objetivos:

* Criar forks do texto das skills ou adicionar um serviço de tradução em runtime.
* Adicionar pontes de chat, registros ou sincronização de dispositivos.
* Publicar manifestos especulativos ou comandos de instalação não testados na Etapa 1.
* Declarar suporte apenas com base em testes offline de metadados.

## 2. Avaliação de Heilmeier

| Pergunta | Avaliação |
| --- | --- |
| O que estamos tentando fazer? | Executar o EGM em três hosts adicionais, preservando os prompts compartilhados e a revisão independente. |
| Como isso é feito hoje? | O [guia de harnesses](../harnesses.md) documenta as integrações existentes. Estas três integrações não têm uma execução nativa verificada associada a esta proposta. |
| O que há de novo? | Reutilizar um bundle compatível sempre que possível. Adicionar um adaptador leve de host somente quando um host fixado exigir. |
| Quem se beneficia? | Usuários dos hosts-alvo e mantenedores que, de outra forma, teriam de manter cópias separadas dos prompts. |
| Quais são os riscos? | Caminhos de descoberta não suportados, contexto de projeto herdado, revisores com permissão de escrita e declarações prematuras de suporte. |
| Quanto custará? | Tempo de contribuidores e uso de modelos em sondas reais. Os custos de runtime e de tokens não foram medidos. |
| Quanto tempo levará? | Cada host avança de forma independente depois que seus contratos forem verificados. Nenhuma data de entrega foi assumida. |
| Quais são as verificações de sucesso? | A Etapa 1 define os portões de aceitação. A Etapa 2 fornece evidências de schema, instalação, isolamento, permissões e fluxo de trabalho para cada host. |

## 3. Contratos dos hosts e questões em aberto

A seguir estão insumos de pesquisa, e não integrações do EGM testadas. Registre a versão do host e a revisão
correspondente da documentação ou do código-fonte antes de transformar um insumo em contrato de implementação.

| Host | Insumo documentado | Contrato ainda a verificar |
| --- | --- | --- |
| Hermes Agent | A [documentação de delegação](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation) atual expõe `delegate_task(goal, context)`. Os filhos têm conversas novas, mas herdam o acesso às ferramentas e podem receber o contexto de projeto do workspace. | Descoberta do pacote, versão exata instalada, carregamento das personas, supressão do contexto de projeto e permissões somente leitura aplicadas. Não presuma `hermes.spawn` nem um filtro de ferramentas por chamada no estilo do Claude. |
| OpenClaw | A [documentação de manifestos](https://docs.openclaw.ai/plugins/manifest) distingue plugins nativos `openclaw.plugin.json` de bundles compatíveis. | Sonde primeiro o bundle EGM existente. Caso contrário, documente o schema nativo e a raiz do pacote. Verifique `openclaw plugins install`, a identidade do plugin carregado e o schema exato de `sessions_spawn` contra a versão fixada. Um arquivo JSON renomeado não comprova compatibilidade. |
| Delta | A [#116](https://github.com/google/elephant-goldfish-model/issues/116) indica o Delta como alvo. | Confirme o produto, o repositório upstream, a versão, o formato de instalação e a API de delegação. Nenhum `delta.spawn`, flag de isolamento, caminho de manifesto ou versão mínima é especificado aqui. |

Nenhum caminho de manifesto específico de host nem versão mínima de engine é escolhido até que o código-fonte
correspondente e a sonda de instalação nativa os estabeleçam. A descoberta de personas nomeadas e a delegação
aninhada também não foram verificadas.

## 4. Arquitetura e limites da revisão

O `plugin.json` existente na raiz continua sendo a fonte canônica dos metadados. Use um pacote compatível existente
quando ele preservar todos os recursos de runtime. Se um adaptador for necessário, mantenha os campos específicos do
host nesse adaptador. Copie os metadados compartilhados do manifesto canônico e teste a paridade exata dos campos
suportados pelo schema desse host.

Cada revisor recebe sua persona, o documento-alvo e os recursos exigidos. Não encaminhe a conversa pai. Inspecione
tanto o prompt enviado ao filho quanto o contexto injetado pelo host. Uma conversa nova, sozinha, não comprova que as
instruções ou a memória do projeto foram excluídas.

Os revisores não podem modificar arquivos nem executar ferramentas capazes de alterar o estado. Use permissões
impostas pelo host, e não instruções no prompt, como prova. `Read`, `Grep` e `Glob` do Claude são um exemplo
específico de um host. Os demais hosts devem mapear o mesmo requisito de não mutação para seus próprios controles
verificados. Não presuma esses nomes literais de ferramentas nem um argumento universal `tools`.

Se um host não puder atender aos requisitos de isolamento ou de permissão, a integração dele com a revisão
Peixe-dourado continua sem suporte. Interrompa a revisão, em vez de executá-la no contexto pai ou com permissões
mais amplas.

## 5. Alternativas

| Opção | Decisão |
| --- | --- |
| Bundle compatível existente | Preferido quando uma sonda de instalação nativa comprova a descoberta e o acesso aos recursos. Evita metadados duplicados. |
| Adaptador nativo leve | Use somente quando um contrato de host verificado exigir. Mantenha o conteúdo dos prompts canônico. |
| Manifestos especulativos por host | Rejeitar. JSON ou YAML válidos e a paridade de metadados não comprovam a aceitação pelo host. |
| Tradutor em runtime ou forks copiados das skills | Excluir, pois adicionam manutenção e drift de prompts. |

## 6. Plano de entrega

### Etapa 1: design

Este PR contém apenas esta proposta e sua entrada no índice de design. Ele não altera manifestos de runtime,
guia de instalação, registros de suporte nem testes. A aprovação do design pelos mantenedores não certifica o
suporte nativo ao host. Mantenha a #116 aberta para implementação e evidências.

### Etapa 2: implementar e verificar um host

Antes da implementação, obtenha a aprovação da trilha de contribuição exigida pelo [AGENTS.md](../../AGENTS.md).
Envie um acompanhamento sobre este design que já passou por merge.

1. Identifique o produto do host, a versão exata, a origem upstream e o schema.
2. Sonde o pacote EGM existente antes de adicionar um adaptador.
3. Implemente o menor adaptador necessário e o mapeamento nativo de delegação.
4. Adicione verificações offline para os contratos reais de schema, metadados e caminhos de recursos.
5. Execute as sondas nativas de instalação, isolamento, permissão e fluxo de trabalho.
6. Atualize [o guia de harnesses](../harnesses.md) e o [registro de testes](../../TESTING.md) com as evidências e os
   limites explícitos. Promova somente o host testado.

Não publique comandos de instalação presumidos nem marque um host como suportado enquanto faltarem evidências
exigidas. Resultados não verificados devem permanecer explícitos.

## 7. Validação e aceitação

A Etapa 1 executa `pytest tests/unit` e `git diff --check`. O teste de links verifica a existência dos alvos
relativos e as âncoras do mesmo documento fora de diretórios ocultos e de outros caminhos excluídos. Ele não valida
fragmentos entre documentos, URLs externas nem a descoberta de plugins nativos.

A Etapa 2 deve preservar a análise estrita de JSON para manifestos JSON. Use análise de YAML somente para formatos
que exigem YAML. Teste cada schema selecionado, em vez de tratar metadados correspondentes como validação de schema.

Anexe as evidências a seguir para cada host:

* Versão e origem exatas do host, commit do EGM, sistema operacional e configuração do modelo.
* Comandos de instalação limpa e saída que mostre qual pacote do EGM foi carregado.
* Descoberta e leituras bem-sucedidas de skills, personas e padrões de documentos.
* Prompts e rastros nativos dos filhos mostrando que a conversa pai e o contexto de projeto não relacionado foram
  excluídos. Use uma sonda canário que exista somente no pai.
* Permissões efetivas dos filhos e uma sonda negativa mostrando que tentativas de mutação são bloqueadas. Um prompt
  pedindo comportamento somente leitura é insuficiente.
* Saídas de ponta a ponta de `/egm-brainstorm`, `/egm-draft` e `/egm-review`. Verifique a conclusão dos revisores, as
  leituras exigidas e a ordem das etapas nos rastros.
* Limites, falhas e uso medido. Remova credenciais antes da publicação.

Verificações offline não podem substituir as sondas nativas. Se uma sonda exigida falhar, deixe o suporte não
verificado e registre a falha.

## 8. Regressão e rollback

Vincule as evidências à versão testada e ao commit do EGM. Uma versão posterior do host não herda automaticamente um
resultado verificado. Se a descoberta, o isolamento ou as permissões regredirem, registre a versão afetada, retire a
declaração de suporte e corrija ou reverta o adaptador desse host. Preserve as outras integrações que funcionam e o
texto compartilhado dos prompts.
