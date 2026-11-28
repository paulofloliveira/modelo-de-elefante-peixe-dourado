# Suporte a harnesses adicionais para agentes de programação

- **Autor:** [@n3wth](https://github.com/n3wth)
- **Status:** Proposta. Aprovação de escopo pelo mantenedor e revisão do design pendentes.
- **Data:** 2026-10-24
- **Acompanhamento:** [Cursor #145](https://github.com/google/elephant-goldfish-model/issues/145), [OpenCode #146](https://github.com/google/elephant-goldfish-model/issues/146), [Copilot CLI #147](https://github.com/google/elephant-goldfish-model/issues/147)

## Problema e objetivos

O EGM precisa de mais do que um host capaz de descobrir arquivos SKILL.md.
Os revisores devem ler personas e padrões compartilhados, executar em contextos
novos e produzir resultados auditáveis. Copiar apenas as skills pode deixar
caminhos relativos de recursos quebrados.

Estenda o fluxo de trabalho compartilhado do EGM para Cursor, OpenCode e GitHub
Copilot CLI. Use pequenos adaptadores para cada host e os casos de teste de
fluxo de trabalho existentes. Verifique o suporte a cada host separadamente. Um
host pode permanecer experimental enquanto outro passa na verificação.

Esta proposta não altera o comportamento em tempo de execução e não estabelece
nenhuma afirmação de suporte. Ela é independente do stack de empacotamento e
lançamento de #135, #136 e #137. Implementações experimentais podem ser
preparadas em PRs em rascunho empilhados sobre este design. A aprovação de
escopo e a aprovação do design pelo mantenedor continuam como pré-requisitos
para o merge. Implementações em rascunho não estabelecem suporte ao host nem
satisfazem a verificação em ambiente real.

## Escopo

Objetivos:

- Instalar skills, personas, padrões e guias obrigatórios como um único pacote.
- Preservar as etapas de brainstorm, draft e review, os pontos de aprovação humana e os artefatos em arquivo.
- Iniciar revisores em contexto novo, com acesso somente leitura de cumprimento garantido quando exigido.
- Registrar separadamente os resultados de instalação, de fluxo de trabalho e de isolamento.
- Reutilizar os cenários e os fixtures de integração existentes. Seguir a extração de testes compartilhados de #112 sem esperar por um novo framework.

Não objetivos:

- Um registro genérico de harnesses, camada de transporte, serviço de compatibilidade ou framework de orquestração.
- Criar uma cópia divergente do texto canônico de skill ou persona para cada host.
- Declarar suporte ao Copilot no VS Code, aos agentes em nuvem do Cursor ou a outras superfícies com base em uma execução bem-sucedida da CLI ou do IDE local.
- Testes pagos no CI comum, contornos de políticas de provedores ou publicação em marketplace.
- Implementar Hermes, OpenClaw ou Delta aqui. Esse trabalho é de responsabilidade de #116 e #119.
- Suporte a Factory Droid ou Pi nesta iteração.

## Componentes existentes e responsabilidades

O comportamento compartilhado permanece em skills/, agents/, resources/ e nos guias de host.
Consulte [harnesses](../harnesses.md) e [testagem](../../TESTING.md).

Cada colaborador de host mantém o adaptador, o guia de instalação, as verificações offline e os registros de testes em ambiente real. Um mantenedor aprova o escopo. O mantenedor também decide se os registros de teste justificam uma afirmação de suporte. O usuário humano aprova os designs e as demais etapas obrigatórias do fluxo de trabalho.

Os adaptadores podem definir como o host encontra o plugin e os seus recursos. Também podem definir instruções de delegação e restrições de ferramentas. Eles devem ler o texto compartilhado da persona, em vez de manter uma segunda cópia de suas regras de revisão.

## Arquitetura e fluxo de dados

1. O host instala um candidato do EGM em uma versão fixa, no local nativo de pacotes.
2. O orquestrador carrega a skill compartilhada e resolve os recursos a partir desse pacote.
3. Cada revisor começa com uma conversa nova. A tarefa dele contém a localização da persona, o artefato-alvo, os padrões exigidos e os caminhos de origem necessários.
4. O revisor lê esses recursos e devolve os achados pelo mecanismo de resultado do host. Ele não recebe a conversa da sessão pai, a justificativa, a memória nem os achados de outros revisores não relacionados. Forneça relatórios anteriores apenas quando a etapa canônica exigir isso explicitamente e eles estiverem listados como entradas. Por exemplo, a Etapa 8 exige o `zoom_out_report.md` da Etapa 5.
5. O orquestrador aguarda a finalização de todas as execuções esperadas, identifica falhas, grava os relatórios e para nos pontos de aprovação humana existentes.

Use despacho direto quando a delegação aninhada não estiver disponível. Um revisor ausente não pode ser apresentado como revisão aprovada. Informe a etapa incompleta e pergunte ao usuário como prosseguir. Adie as novas tentativas seletivas até que um host as exija.

Os revisores têm acesso somente leitura. Os papéis de redação de rascunhos e de relatórios mantêm apenas o acesso ao workspace necessário às suas saídas. Não enfraqueça globalmente as permissões do host para fazer a instalação ou a delegação funcionarem.

Uma conversa nova, por si só, não comprova o isolamento do revisor. As instruções injetadas pelo host, a memória, o acesso a MCP e os arquivos do workspace compartilhado devem ser avaliados separadamente. Isolamento de contexto não é isolamento de sistema de arquivos ou de processos. Avalie se um revisor pode acessar relatórios não relacionados pelo sistema de arquivos compartilhado. Uma instrução para evitá-los não estabelece isolamento imposto. Registre o isolamento nativo desconhecido como não verificado, nunca como resultado aprovado.

### Pontos de aprovação humana

Preserve os pontos de aprovação definidos nas skills canônicas:

- [Brainstorm](../../skills/egm-brainstorm/SKILL.md): confirme a prontidão antes do despacho ao Peixe-dourado e, em seguida, aprove o briefing antes da passagem.
- [Draft](../../skills/egm-draft/SKILL.md): confirme o levantamento inicial e obtenha aprovação para redigir. Aprove cada seção. Confirme o destino quando nenhum tiver sido informado.
- [Review](../../skills/egm-review/SKILL.md): selecione o preset quando nenhum tiver sido informado. Preserve os pontos de verificação obrigatórios por etapa e as opções de pausar e retomar.
- [Resolve](../../skills/egm-resolve/SKILL.md): apresente as correções propostas e os achados contestados antes de aplicar as edições aprovadas pelo usuário.

Use o chat simples quando o host não tiver uma ferramenta de perguntas estruturadas. Aguarde a resposta humana sempre que o fluxo de trabalho selecionado exigir uma. A aprovação antecipada de um fixture não interativo não comprova uma pausa interativa.

## Planos de adaptadores por host

| Host | Mecanismo proposto | Evidência exigida |
| --- | --- | --- |
| Cursor local Agent | Pacote de plugin nativo e subagentes personalizados usando a configuração somente leitura do host. Reutilize os arquivos de persona compartilhados por meio de prompts finos de adaptador. | Verifique os caminhos de recursos instalados, a aplicação das permissões somente leitura, os registros de conclusão do host e qual contexto o filho recebe. |
| OpenCode CLI | Configuração V1 do OpenCode 1.18.29 com comandos nativos, aliases de skills e definições JSON restritivas de agentes. Instale a árvore completa do EGM antes de expor as skills de entrada. | Verifique o despacho de `task`, a aplicação de `permission`, as sessões filhas isoladas e as leituras relativas ao pacote. |
| GitHub Copilot CLI | Instalação nativa de plugin e perfis de agente personalizados com uma lista explícita de ferramentas permitidas. Mantenha desativada a inclusão de instruções do repositório para os revisores. | Verifique a estrutura do pacote instalado, o contexto do filho, as leituras de persona compartilhadas, a negação de ferramentas e a coleta confiável de resultados. |

Confirme os manifests e os caminhos nativos de plugin contra a versão do host selecionada. Não presuma que a sintaxe compatível com o Claude garanta comportamento equivalente.

O candidato do Cursor tem como alvo a CLI `2026.10.01-e373342` para descoberta offline. Seu `.cursor-plugin/plugin.json` seleciona `skills/`, `.cursor-plugin/agents/` e `.cursor-plugin/rules/`. Cada revisor declara `readonly: true` e `permissionMode: readonly`. O carregador fixado da CLI exige este último para registrar permissões somente leitura. A descoberta offline encontrou sete skills, sete revisores e uma regra de roteamento ativa. A aplicação nativa continua não verificada.

A implementação do OpenCode tem como alvo a versão 1.18.29 e a interface V1. Ela gera um `opencode.json` separado com as entradas `agent`, `command` e `skills.paths`. Os revisores usam `mode: subagent` e regras de `permission` que permitem as operações locais `read`, `glob` e `grep`. As leituras de recursos MCP devem ser negadas explicitamente, porque a V1 mapeia essas ferramentas para permissões de `read`. O agente principal usa `task` com um `subagent_type` registrado e omite `task_id` nas revisões em contexto novo. A CLI nativa aceitou essa configuração e descobriu offline as sete skills instaladas. A aplicação em tempo de execução e o isolamento de contexto permanecem não verificados. Não combine este mapeamento com as interfaces V2 `subagent` ou `permissions`.

O candidato do Copilot CLI tem como alvo a versão 1.0.82 e o `plugin.json` na raiz do Agent Plugins 1.0. Os perfis ficam em `com.github.copilot/agents/*.agent.md`. Os IDs nativos são `egm:egm` para o agente de entrada e `egm:<persona-name>` para os revisores. As skills permanecem em `skills/*/SKILL.md`. Os inventários nativos de sessão encontraram todos os oito perfis e as sete skills habilitadas, sem nenhuma requisição ao modelo. Os revisores usam `tools: [read, search]`, `include-custom-instructions: false` e `user-invocable: false`. A aplicação e o isolamento em ambiente real permanecem não verificados.

Mantenha o contrato atual de diretório de artefatos nos guias de host. Informe onde os arquivos foram gravados. Não introduza aqui um novo diretório de saída padrão.

## Critérios de validação e de lançamento

### Compatibilidade com o Grok Bot

Avalie o [Grok Bot](https://cursor.com/docs/grok-bot) separadamente, no #145. Sua memória persistente e o computador em nuvem compartilhado diferem do Cursor local Agent. O [guia do Grok Bot](https://cursor.com/docs/grok-bot/work) descreve skills e passagens para bots. Ele não estabelece compatibilidade com o adaptador do Cursor.

Verifique a importação do pacote, as leituras de recursos obrigatórias, o contexto novo do revisor, a aplicação somente leitura, os registros de conclusão e as pausas de aprovação humana. Verifique se a memória do revisor e os arquivos compartilhados expõem achados anteriores. Mantenha o suporte como não verificado até que essas verificações passem. Uma execução bem-sucedida do Cursor local Agent não pode estabelecer suporte ao Grok Bot. Proponha separadamente qualquer implementação necessária após essa avaliação.

### Verificações compartilhadas

Reutilize os prompts e as asserções das suítes de skills existentes:
[cenários de brainstorm](../../../../skills/egm-brainstorm/test_scenarios.yaml),
[cenários de draft](../../../../skills/egm-draft/test_scenarios.yaml) e
[cenários de review](../../../../skills/egm-review/test_scenarios.yaml).
Use a sonda de marcador e o fixture de fluxo de trabalho de contagem de linhas em
[`tests/integration/test_codex.py`](../../../../tests/integration/test_codex.py),
além da sonda de instrução do projeto e de marcador da sessão pai em
[`tests/integration/test_claude.py`](../../../../tests/integration/test_claude.py),
como referências de comportamento. Os leitores de rastros nativos são específicos de cada host.
Adapte a coleta de evidências a cada novo host; não reutilize analisadores incompatíveis.
O executor comum e o esquema de resultados continuam como trabalho futuro em
[#112](https://github.com/google/elephant-goldfish-model/issues/112).

As verificações offline devem cobrir:

- Análise de manifests e consistência de identidade e versão com o pacote existente.
- Todos os caminhos referenciados de persona, padrão e guia na estrutura instalada.
- Restrições de ferramentas do adaptador e ausência de cópias do comportamento compartilhado.
- Ao introduzir um analisador de evidências nativo, fixtures com inícios ausentes, conclusões ausentes, registros malformados e separadores de linha Unicode. Estabeleça primeiro o esquema a partir de registros reais do host; reutilize analisadores e fixtures aplicáveis.

As verificações em ambiente real só são executadas quando o usuário as solicita explicitamente. Use um perfil de host limpo e um candidato em versão fixa. Execute brainstorm, draft e review, incluindo uma pausa real de aprovação humana. Preserve as evidências brutas em caráter privado quando elas contiverem dados de conta.

Para cada execução, registre o SHA do candidato, o checksum do artefato ou a identidade do arquivo instalado, a versão e a superfície do host, o identificador do modelo e a data.
Registre separadamente os resultados de instalação, de fluxo de trabalho e de isolamento. Registre o início e a conclusão dos revisores a partir dos registros do host, em vez de depender apenas do resumo do pai.

As verificações de isolamento devem incluir um marcador aleatório disponível somente na conversa pai. Verifique as leituras obrigatórias do filho e inspecione o contexto injetado pelo host, quando disponível. A ausência de repetição de um marcador, por si só, não comprova isolamento. Teste a aplicação somente leitura com um fixture descartável e confirme que o revisor não consegue modificá-lo.

Se os registros do host estiverem inacessíveis, mantenha um resultado de isolamento explicitamente não verificado. Uma instalação aprovada nunca pode elevar um resultado desconhecido de fluxo de trabalho ou de isolamento. Limite todas as conclusões à versão, ao modelo e à superfície do host testados.

Adicione um host à tabela de suporte somente após a aprovação das três categorias. A delegação ausente deve interromper a revisão com uma mensagem clara de não suportado. Não é permitida a simulação inline de revisores independentes.

## Alternativas consideradas

| Alternativa | Decisão e justificativa |
| --- | --- |
| Instalação apenas de skills por meio de um instalador universal | Insuficiente por si só: o EGM exige personas e padrões fora do diretório de cada skill. Só pode ser usada se o acesso completo ao pacote for comprovado. |
| Copiar todo o runtime uma vez por host | Rejeitada: o conteúdo duplicado diverge. Mantenha o conteúdo-fonte compartilhado e os adaptadores pequenos. |
| Reutilizar a conversa do pai para os revisores | Rejeitada: anula o isolamento Peixe-dourado. |
| Construir primeiro um framework universal de adaptadores | Rejeitada: três integrações concretas não justificam um novo framework. Extraia a lógica comum somente quando surgir duplicação. |
| Incluir todos os harnesses listados por repositórios populares | Rejeitada: a adoção em outros lugares não comprova os requisitos de instalação ou de isolamento do EGM. |
| Oferecer suporte apenas aos hosts atuais | Menor custo de manutenção, mas deixa sem atendimento a demanda representada por #145–#147. Os mantenedores podem escolher essa opção até que haja capacidade de validação disponível. |

## Riscos e mitigações

- Desvio na API do host: registre as versões exatas nos registros de teste e atualize o adaptador com verificações de regressão.
- Custo excessivo de modelo: execute fixtures pequenos manualmente e registre o uso quando disponível.
- Crescimento da manutenção: mantenha cada adaptador independente e evite capacidades não utilizadas.

## Lançamento e reversão

Prepare cada host em um PR de implementação separado, em rascunho, baseado nesta branch de design. Os adaptadores têm estruturas de pacote e resultados de verificação independentes. Faça o merge do design primeiro e, em seguida, redirecione e valide cada implementação contra a `main`. A aprovação do mantenedor continua obrigatória antes do merge de qualquer implementação. Cada implementação referencia a sua issue. Use uma referência de fechamento somente quando o merge dessa implementação concluir todos os critérios de aceitação.

Inclua documentação de instalação e verificações offline com cada adaptador. Mantenha os resultados de instalação, de fluxo de trabalho e de isolamento em ambiente real explicitamente não verificados até que as execuções exigidas no host passem. Atualize a tabela de suporte com essa evidência. Preserve o comportamento e os testes existentes do host. Uma integração quebrada pode ser revertida de forma independente. Rebaixe sua declaração de suporte e mantenha o registro da falha. Não remova configurações de usuário não relacionadas.

O trabalho de lançamento segue separadamente. A inclusão de um novo adaptador em uma versão exige pacotes regenerados e validação do candidato exato.

## Decisões em aberto e status da revisão

- Os mantenedores devem aprovar ou revisar as três solicitações.
- Confirme se os mantenedores conseguem sustentar a validação e os testes contínuos das versões dos hosts.
- Conclua a revisão do mapeamento V1 selecionado do OpenCode e dos demais mapeamentos de host.
- O pipeline completo de revisão do EGM e os testes em ambiente real nos hosts não foram executados para esta proposta. Este documento não está pronto para implementação até que essas decisões e os achados da revisão sejam resolvidos.

## Referências de pesquisa

Revisado em 2026-10-24. São referências de capacidades, não evidências de teste do EGM.

- [Subagentes do Cursor](https://cursor.com/docs/subagents)
- [Agentes do OpenCode](https://opencode.ai/docs/agents/)
- [Agentes do OpenCode V2](https://dev.opencode.ai/v2/docs/agents/)
- [Agentes personalizados do Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli)
- [Integrações do Superpowers](https://github.com/obra/superpowers)
- [Ecossistema de instalação de skills da Vercel](https://github.com/vercel-labs/skills)
- [Integrações do GBrain](https://github.com/garrytan/gbrain)
