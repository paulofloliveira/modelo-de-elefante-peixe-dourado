# Documento de design: bootstrap do repositório e do pacote EGM (egm-bootstrap)

*   **Autor:** Brian Suchy ([@briansuchy](https://github.com/briansuchy))
*   **Status:** Atual
*   **Data:** 2026-06-29

--------------------------------------------------------------------------------

## 1. Visão geral e declaração do problema

### 1.1 O problema

Em bases de código de grande escala (monólitos), estabelecer e manter um modelo mental arquitetural claro é o principal desafio tanto para desenvolvedores humanos quanto para assistentes de IA.

*   **Perda de contexto**: sem documentação estruturada em nível de diretório, os agentes de IA não têm contexto sobre invariantes locais, interfaces públicas e efeitos colaterais. Isso leva ao inchaço da janela de contexto, a laços repetitivos de leitura de arquivos e ao risco de introduzir regressões.
*   **Escala de monólitos**: o bootstrap manual dos READMEs de diretórios em repositórios grandes é uma tarefa intensiva e cansativa, que os desenvolvedores costumam deixar de lado.

### 1.2 Visão geral e a metáfora "Amendoins e Feno"

Propomos a skill **`egm-bootstrap`** para o plugin EGM. Essa skill automatiza a criação, a correção, a formatação e a verificação de correção de arquivos `README.md` em conformidade com o [Design é o novo código (DNC)](../../README.md) em toda uma árvore de diretórios.

*   **Conformidade com DNC**: o DNC (Design é o novo código) é a filosofia de engenharia do EGM que trata contratos arquiteturais legíveis por humanos (invariantes, interfaces e efeitos colaterais nos READMEs de diretórios) como os principais ativos do sistema. Esses arquivos de documentação funcionam como salvaguardas estruturadas tanto para revisores humanos quanto para agentes de IA.
*   **Mapeamento da metáfora**: neste contexto, tanto "Amendoins" quanto "Feno" se referem aos arquivos `README.md` gerados em nível de diretório:
    *   **Amendoins**: os **READMEs de pacotes de componentes** granulares, de nível folha, que contêm contratos de arquivos específicos.
    *   **Feno**: os **Blueprints do repositório**, de nível pai, que agregam os contratos de interface dos filhos para oferecer índices de alto nível.

Para garantir desempenho, eficiência e robustez, a skill ajusta dinamicamente seu modelo de execução ao tamanho da base de código alvo:

1.  **Delimitação incremental**: o Orquestrador raiz mapeia a árvore nível por nível, usando as APIs nativas do sistema de arquivos (`list_dir`). Se a quantidade de diretórios ultrapassar os limites de escala durante a descoberta, ele pausa imediatamente para avisar o usuário, evitando travamentos em repositórios enormes.
2.  **Execução sequencial (árvores pequenas)**: se o alvo tiver 5 subdiretórios ou menos, o Orquestrador raiz percorre e documenta esses subdiretórios sequencialmente, em pós-ordem, evitando a coordenação entre múltiplos agentes e a sobrecarga de inicialização.
3.  **Enxame paralelo limitado (árvores médias/grandes)**: se o alvo tiver mais de 5 subdiretórios, o Orquestrador raiz particiona a árvore e cria instâncias paralelas do próprio agente orquestrador (usando o tipo de subagente `self` do framework) como sub-orquestradores (um por sub-árvore).
    *   **Particionamento por profundidade adaptativa**: para evitar gargalos de paralelização em repositórios com uma única árvore de código-fonte aninhada (por exemplo, `src/` ou `java/`), o Orquestrador raiz particiona usando profundidade adaptativa, descendo níveis do mapa de descoberta até dividir os diretórios em ramos de sub-árvores equilibrados.
    *   **Criação limitada mediante aprovação**: o Orquestrador raiz cria no máximo 5 sub-orquestradores, e cada um executa no máximo 5 exploradores por vez. Se a quantidade de diretórios for grande (> 5), ele pede aprovação do usuário para criar o número necessário de sub-orquestradores e, então, cria todos em paralelo.
    *   **Escrita e formatação diretas pelo enxame**: os sub-orquestradores processam suas sub-árvores em paralelo, escrevem ou modificam arquivos `README.md` diretamente nas pastas designadas e os formatam com `mdformat`.
4.  **Processamento sequencial de baixo para cima**: dentro de cada sub-árvore, o sub-orquestrador documenta os subdiretórios sequencialmente, em pós-ordem (primeiro as folhas mais profundas), criando agentes `goldfish-explorer` para resumir os arquivos. Isso garante que os diretórios pais só sejam documentados depois que seus subdiretórios estiverem concluídos, evitando condições de corrida.
5.  **Verificação final de correção**: antes de concluir o trabalho, o Orquestrador raiz faz uma passagem final por todos os READMEs criados e modificados para verificar a conformidade com DNC, a formatação correta do Markdown, a validade dos links relativos e a validade dos alvos de verificação.
6.  **Revisão opcional de drift**: o Orquestrador raiz pode perguntar ao usuário se ele quer executar o Relatório de drift do EGM sobre as atualizações geradas nos READMEs, para garantir a consistência com a base de código.

### 1.3 Objetivos

*   **Bootstrap e correção automatizados**: gerar ou corrigir recursivamente READMEs em conformidade com DNC (`Interface`, `Invariants`, `Side Effects`) para qualquer árvore de diretórios de código-fonte alvo. READMEs existentes são corrigidos e atualizados, sem serem sobrescritos por completo.
*   **Upsert idempotente de blocos sentinela**: garantir nenhuma perda da documentação operacional escrita por humanos nos arquivos `README.md` existentes, encapsulando os contratos DNC gerados automaticamente dentro de marcadores sentinela HTML explícitos (`<!-- EGM_BLUEPRINT_START ... -->` / `<!-- EGM_BLUEPRINT_END -->`), preservando byte a byte todo o conteúdo de runbook escrito por humanos acima dos sentinelas em todas as execuções.
*   **Formatação de Markdown**: garantir que todo README modificado ou criado seja formatado corretamente com formatadores de Markdown.
*   **Verificação final de correção**: executar uma passagem final de verificação em todos os READMEs modificados, como checagem de correção antes de concluir o trabalho.
*   **Escala segura**: lidar com árvores de diretórios profundas ou largas por meio de avisos dinâmicos ao usuário, delimitação BFS incremental, particionamento em sub-árvores e execução paralela limitada mediante aprovação do usuário.

### 1.4 Não objetivos

*   **Geração de código**: a skill não escreverá nem refatorará nenhum código-fonte funcional; ela se limita estritamente à documentação.
*   **Diretórios que não são de código-fonte**: não documentará diretórios de sistema ocultos (por exemplo, `.git`, `.jj`, `.gemini`), caminhos de saída de build nem diretórios de dependências (por exemplo, `third_party`).

### 1.5 Jornadas críticas do usuário (CUJs)

#### CUJ 1: Fazer bootstrap, corrigir, formatar e verificar READMEs de uma árvore de diretórios

*   **Dado**: uma árvore de diretórios de código-fonte (por exemplo, `src/` ou `pkg/`) em que os subdiretórios não têm um arquivo `README.md` ou contêm READMEs legados incompletos.
*   **Quando**: o usuário executa a skill `egm-bootstrap` pelo comando de barra `/egm-bootstrap <path>` (ou comando/prompt equivalente ao harness), indicando o diretório raiz alvo.
*   **Então**:
    1.  O Orquestrador raiz mapeia a árvore incrementalmente.
    2.  Se a quantidade de diretórios for <= 5, ele os processa sequencialmente.
    3.  Se a quantidade de diretórios for > 5, ele particiona a árvore de forma adaptativa, pede aprovação do usuário e cria até 5 instâncias de worker paralelas do próprio agente orquestrador (sub-orquestradores `self`).
    4.  Os sub-orquestradores processam suas sub-árvores de baixo para cima, criando um agente `goldfish-explorer` para cada nó de diretório.
    5.  Os arquivos `README.md` em conformidade com DNC são criados ou corrigidos e formatados com `mdformat`.
    6.  O Orquestrador raiz executa uma passagem final de verificação de correção em todos os READMEs modificados.
    7.  O usuário é convidado, opcionalmente, a executar um Relatório de Drift sobre as atualizações.

--------------------------------------------------------------------------------

## 2. Plano técnico

### 2.1 Arquitetura do enxame e papéis

A skill `egm-bootstrap` utiliza exatamente duas configurações de agente:

```mermaid
graph TD
    Root[Root Orchestrator] -->|list_dir BFS| Map[Directory Map]
    Root -->|Spawn Sub-Tree A| Worker1[Sub-Orchestrator A]
    Root -->|Spawn Sub-Tree B| Worker2[Sub-Orchestrator B]
    Worker1 -->|Seq: Leaf A.1| Exp1[Explorer: A.1 Directory]
    Worker1 -->|Seq: Parent A| Exp2[Explorer: A Directory]
    Root -->|Final Pass| Verify[Correctness Check & Format]
```

*   **Orquestrador de nó (`bootstrap-orchestrator`)**:
    *   Implementado como uma única configuração de agente.
    *   A **instância raiz** coordena o pipeline: mapeia a árvore incrementalmente, calcula a quantidade e a profundidade, gerencia os portões de segurança, gerencia a criação paralela limitada de workers mediante aprovação do usuário, documenta os diretórios intermediários restantes, compila o README raiz final e executa a passagem final de verificação de correção.
    *   As **instâncias worker (sub-orquestradores)** são criadas pela instância raiz para processar uma árvore de subdiretório específica de primeiro nível. Elas percorrem sua sub-árvore sequencialmente, de baixo para cima, criando exploradores, escrevendo ou modificando arquivos README diretamente no sistema de arquivos e formatando-os com `mdformat`.
*   **`goldfish-explorer`**:

    *   Um agente explorador somente leitura e dinâmico.
    *   **Prompt de sistema**: > "You are a read-only codebase explorer. Your task is to analyze the source files in the target directory and return a concise, factual summary. Do not write or modify any files. Return a JSON object containing the directory's public symbols (interface), invariants, and side effects."
    *   **Restrições de arquivos do explorador**: o explorador limita o total de dados lidos por diretório a **50.000 bytes** para evitar o inchaço da janela de contexto. Arquivos de implementação e de esquema (por exemplo, `.cc`, `.py`, `.java`, `.go`, `.rs`, `.ts`) são lidos até um máximo de **300 linhas** por arquivo. Se o tamanho de um diretório exceder o limite de 50 KB, os arquivos são selecionados para leitura segundo a seguinte lista de prioridades:
        1.  Arquivos de interface, esquema, IDL e cabeçalho (por exemplo, `.h`, `.hh`, `.hpp`, `.proto`, `.graphql`, `.gql`, `.thrift`, `.prisma`, `.sql` com definições de esquema/DDL, classes de interface) são lidos por completo.
        2.  Pontos de entrada de módulos (por exemplo, `main.*`, `index.*`, `lib.*`, `mod.*`, `__init__.py`, ou arquivos cujo nome corresponde ao do diretório) são lidos até 300 linhas.
        3.  Arquivos de código-fonte de produção e de configuração, em ordem alfabética, são lidos até 300 linhas, até que o limite de bytes seja atingido.
        4.  Arquivos de teste são totalmente ignorados durante o carregamento de contexto.
    *   **Esquema de saída**:

        ```json
        {
          "type": "object",
          "properties": {
            "interface": {
              "type": "array",
              "items": { "type": "string" }
            },
            "invariants": {
              "type": "array",
              "items": { "type": "string" }
            },
            "side_effects": {
              "type": "array",
              "items": { "type": "string" }
            }
          },
          "required": ["interface", "invariants", "side_effects"]
        }
        ```

### 2.2 Contratos de relatório e de contexto dos agentes

As comunicações seguem um padrão hierárquico de relatórios:

1.  **Do explorador ao sub-orquestrador**: o `goldfish-explorer` analisa todos os arquivos de um diretório e devolve um resumo JSON estruturado (interface, invariantes, efeitos colaterais) ao `bootstrap-orchestrator` pai.
2.  **Propagação de contexto ao pai**: quando o sub-orquestrador processa o diretório pai `P`, ele propaga os resumos de interface compilados de seus subdiretórios filhos como contexto de prompt ao invocar o explorador `goldfish-explorer` do pai. Isso permite que o explorador pai resuma com precisão os limites de interface dos filhos.
    *   *Heurísticas de propagação*:
        1.  Se o diretório filho foi documentado durante esta execução, o sub-orquestrador obtém sua interface pública diretamente do cache de execução em memória (ou do payload JSON devolvido pelo worker), consumindo os dados estruturados diretamente.
        2.  Se o README filho foi corrigido ou modificado, o sub-orquestrador obtém os símbolos atualizados diretamente da varredura do explorador e da extração legada.
3.  **Do filho ao orquestrador pai**: os subdiretórios devolvem o resumo compilado de seus READMEs ao `bootstrap-orchestrator` pai, que o usa para documentar a seção de interface "Subdirectories" do pai.
4.  **Do worker ao Orquestrador raiz**: os sub-orquestradores devolvem os metadados compilados dos contratos de sua sub-árvore ao Orquestrador raiz, usando o esquema JSON estruturado definido abaixo.

#### 2.2.1 Esquema da interface de retorno do worker

Os subagentes worker dos sub-orquestradores informam as estruturas de sub-árvore concluídas usando o seguinte esquema:

```json
{
  "type": "object",
  "properties": {
    "subtree_index": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "path": { "type": "string" },
          "summary": { "type": "string" },
          "interface": { "type": "array", "items": { "type": "string" } },
          "invariants": { "type": "array", "items": { "type": "string" } },
          "side_effects": { "type": "array", "items": { "type": "string" } }
        },
        "required": ["path", "summary"]
      }
    }
  },
  "required": ["subtree_index"]
}
```

### 2.3 Regras de filtragem e classificação de diretórios

Para evitar a documentação de diretórios vazios e garantir a seleção do modelo correto, aplicamos as seguintes regras durante a descoberta de diretórios:

*   **Filtragem de diretórios sem código**: para evitar a documentação de diretórios vazios, qualquer diretório que não contenha arquivos de código-fonte E não contenha subdiretórios com código é excluído. Como uma travessia de cima para baixo não consegue saber se os subdiretórios contêm código em níveis mais profundos, a poda é executada como uma **passagem de pós-processamento de baixo para cima**, depois que toda a árvore foi mapeada na Fase A.
    *   *Arquivos de código-fonte*: definidos como arquivos que contêm código executável, esquemas e contratos (por exemplo, `.c`, `.cc`, `.cpp`, `.cxx`, `.h`, `.hh`, `.hpp`, `.rs`, `.go`, `.zig`, `.lean`, `.f`, `.f90`, `.f95`, `.f03`, `.f08`, `.hs`, `.java`, `.kt`, `.scala`, `.cs`, `.fs`, `.vb`, `.py`, `.rb`, `.php`, `.lua`, `.sh`, `.bash`, `.ps1`, `.psm1`, `.psd1`, `.r`, `.R`, `.ex`, `.exs`, `.ts`, `.tsx`, `.js`,
        `.jsx`, `.mjs`, `.cjs`, `.swift`, `.m`, `.dart`, `.sql`, `.proto`,
        `.graphql`, `.gql`, `.thrift`, `.prisma`, `.tf`, `.hcl`, `.cue`).
        Excluem manifestos de build, lockfiles, fixtures de teste, documentação e dumps genéricos de dados.
*   **Exclusão de diretórios de teste**: qualquer diretório que contenha exclusivamente código de teste (por exemplo, pastas chamadas `tests`, `testing`, `testdata`, ou que contenham apenas arquivos que correspondam a `*_test.*` ou `*Test.*`) é excluído da documentação durante a passagem de poda.
*   **Filtragem de arquivos de teste**: em diretórios de pacotes híbridos, que contêm arquivos de produção e de teste, o explorador filtra os arquivos de teste e ignora seus símbolos públicos durante a varredura de contexto, para evitar que fixtures de teste poluam a interface pública documentada.
*   **Exclusões personalizadas**: o laço de descoberta aceita padrões de ignorar personalizados. Por padrão, ignora diretórios ocultos ou de sistema (`.git`, `.jj`, `.gemini`, `node_modules`). Além disso, lê um arquivo local `.egmignore` (se existir), que contém padrões glob para excluir pastas personalizadas (por exemplo, `*testdata*`, `*mocks*`, `third_party`).
*   **Classificação de diretórios**:
    *   **Raiz do repositório (Blueprint / Feno)**: a pasta raiz alvo da execução do bootstrap é *sempre* classificada como raiz do repositório, mesmo que contenha arquivos-fonte diretos. Ela é documentada usando o modelo de README da raiz do repositório, com a seção opcional `Local Interface` para os arquivos da pasta raiz.
    *   **Pacote de componentes (Amendoim)**: qualquer diretório que não seja a raiz e que contenha arquivos de código-fonte diretos. Se também contiver subdiretórios filhos com contratos de código, a seção `Interface` do README incluirá links relativos para os contratos dos subdiretórios.
    *   **Blueprint do repositório (Feno)**: qualquer diretório que não seja a raiz e que *não* contenha arquivos de código-fonte diretos, mas contenha subdiretórios com contratos de código (independentemente de haver um arquivo `BUILD`).

### 2.4 Modelos de documento

#### 📄 Modelo de README do pacote de componentes (Amendoins)

Usado para pastas que contêm arquivos-fonte diretos. Foca nos contratos de módulos locais.

```markdown
# [Component Name]

## Overview
[Prose overview of the component's architectural role and goals]

## Interface
- [Public classes, functions, and symbols]
- [Subdirectories list and links to their contracts]

## Invariants
- [State and call invariants that must be preserved by developers/agents]

## Side Effects
- [State mutations, network calls, disk access, locks, or external side effects]

## Verification
- Build: `build //[package_path]/...`
- Test: `test //[package_path]/...`
```

#### 📄 Modelo de README da raiz do repositório (Blueprint / Feno)

Usado para nós de diretório raiz que coordenam sub-árvores filhas.

```markdown
# [Repository Name] Blueprint

## System Overview
[High-altitude architectural overview of this subsystem]

[Optional section if the root directory contains direct source files]
## Local Interface & Invariants
- [Direct symbols, invariants, and side effects of files in the root folder]

## Subdirectories & System Boundaries
- [Subdirectory Name]: [Link to child README.md] - [Summary of child contract/role]

## Global Invariants
- [System-wide constraints that cross component boundaries]

## Global Side Effects
- [Shared resources, databases, or external integrations affected by this subsystem]

## System Verification
- Run: `test //[system_path]/...`
```

#### 📄 Modelo de README de blueprint intermediário

Usado para diretórios intermediários sem código, que ficam entre a raiz e as folhas de pacotes (aplicável a diretórios classificados como Blueprints do repositório que não são a raiz da execução).

```markdown
# [Directory Name]

## Overview
[Factual overview of the subdirectories and systems grouped under this directory path]

## Subdirectories & Boundaries
- [Subdirectory Name]: [Link to child README.md] - [Summary of child contract/role]
```

*Nota: todos os índices de subdiretórios nos modelos de Feno devem usar caminhos relativos (por exemplo, `./subdir/README.md`) para manter a compatibilidade de renderização local.*

### 2.5 Pipeline de execução

#### Fase A: delimitação incremental de diretórios e definição do plano

1.  **Descoberta BFS incremental**: o Orquestrador raiz mapeia a árvore alvo nível por nível (BFS), usando uma fila de diretórios e chamadas nativas da ferramenta `list_dir`, preservando os nós de pastas intermediárias. **Links simbólicos são ignorados** durante a travessia, para evitar recursão infinita e mapeamento duplicado.
2.  **Portão de segurança**: durante o laço BFS, se a contagem acumulada de diretórios descobertos ultrapassar **15**, o Orquestrador raiz pausa imediatamente a travessia de descoberta e chama a ferramenta `ask_question` para avisar o usuário sobre a grande escala de execução, estimar os workers e exploradores de que precisa e exigir confirmação antes de prosseguir com o mapeamento ou a criação de workers.
3.  **Passagem de pós-poda de baixo para cima**: concluída a travessia de mapeamento (e aprovada), o Orquestrador raiz percorre a árvore mapeada de baixo para cima (das folhas até a raiz). Ele filtra diretórios ocultos, de sistema, de saída de build, somente de teste e sem código, de acordo com as Regras de filtragem.
4.  Depois que a árvore podada é resolvida, o Orquestrador raiz calcula a profundidade máxima.
5.  **Estratégia de execução**:
    *   **Sequencial (tamanho <= 5)**: o Orquestrador raiz executa a documentação de baixo para cima sequencialmente, em uma única thread.
    *   **Paralela (tamanho > 5)**: o Orquestrador raiz particiona o mapa de descoberta em ramos de sub-árvores independentes.
        *   **Algoritmo de particionamento por profundidade adaptativa**:
            1.  Defina `depth = 1`.
            2.  Extraia os nós de diretório do mapa de descoberta que estão na `depth` atual.
            3.  Se a quantidade de nós em `depth` estiver entre 3 e 5: retorne esses nós como raízes de partição de sub-árvores.
            4.  Se a quantidade de nós em `depth` for < 3: incremente `depth` e repita o passo 2.
            5.  Se a quantidade de nós em `depth` for > 5: agrupe os maiores ramos (medidos pelo total de pastas aninhadas) em 3 a 4 partições separadas, combine os ramos pequenos restantes em uma única sub-árvore de partição de fallback e retorne esses limites de raiz de partição.
            6.  Fallback: se o limite de `depth` de 3 for atingido e a quantidade ainda for < 3, retorne os filhos imediatos da raiz (ou recorra à execução sequencial).
        *   Ele cria um worker paralelo (sub-orquestrador) para cada sub-árvore de partição, passando os parâmetros `is_worker: true` e `sub_tree_root: <path>` na invocação do subagente `self`.
    *   **Criação limitada mediante aprovação**: o Orquestrador raiz cria no máximo 5 sub-orquestradores, e cada um executa no máximo 5 exploradores por vez. Se a quantidade de diretórios for grande (> 5), ele pede aprovação do usuário para criar o número necessário de sub-orquestradores e, então, cria todos em paralelo.
6.  **Controle de ramificação condicional**: a configuração da skill `egm-bootstrap` (`SKILL.md`) verifica esses parâmetros no início:
    *   Se `is_worker` for falso ou não definido: executa o papel de Orquestrador raiz (executa o mapeamento BFS, os portões de segurança, cria os workers, compila o README final do blueprint e executa a passagem final de verificação de correção).
    *   Se `is_worker` for verdadeiro: pula a Fase A e executa o papel de sub-orquestrador (processa a sub-árvore `sub_tree_root` atribuída de baixo para cima, criando exploradores, escrevendo/modificando arquivos diretamente e formatando-os com `mdformat`).

#### Fase B: bootstrap de baixo para cima

1.  Pela estratégia paralela, o Orquestrador raiz cria instâncias paralelas de `bootstrap-orchestrator` como sub-orquestradores, passando a cada uma sua sub-árvore alvo.
2.  Cada sub-orquestrador processa sua sub-árvore em pós-ordem (primeiro as folhas mais profundas):
    *   **Política de correção e modificação**: antes de gerar a documentação, o sub-orquestrador verifica se já existe um `README.md` na pasta ativa. Se existir, ele não o sobrescreve por completo. Em vez disso, lê o conteúdo existente, cria o explorador `goldfish-explorer` para compilar os contratos de código verdadeiros e usa `replace_file_content` (ou `write_to_file`) para corrigir e atualizar o README existente, de modo a torná-lo compatível com DNC, preservando as notas e as descrições dos desenvolvedores.
        *   *Exigência de varredura pelo explorador*: exista ou não o README, o sub-orquestrador **sempre cria** o explorador `goldfish-explorer` para varrer o código-fonte do diretório e compilar o limite real dos símbolos do código.
        *   *Prompt de extração de símbolos legados*: para analisar arquivos README manuais preexistentes, o sub-orquestrador chama o LLM de raciocínio com o seguinte prompt de extração: > "Analise o conteúdo não estruturado do README.md a seguir. Extraia todos os nomes de símbolos públicos, classes, interfaces, invariantes e efeitos colaterais. Formate sua resposta estritamente como um objeto JSON que corresponda ao seguinte esquema: {
            \"interface\": string[], \"invariants\": string[], \"side_effects\":
            string[] }."
    *   **Busca do alvo do comando de verificação**: ao gerar a seção `## Verification`, o sub-orquestrador verifica se existe um arquivo `BUILD` na pasta ativa. Se existir:
        *   Ele verifica se há arquivos de teste (que correspondam a `*_test.*` ou `*Test.*`). Se existirem, escreve o comando `Test:`; caso contrário, omite o comando de teste.
        *   Se os nomes dos alvos no arquivo `BUILD` forem ambíguos ou não corresponderem ao nome da pasta, ele recorre ao alvo curinga do pacote inteiro: `build //[package_path]:all`.
        *   Se não existir um arquivo `BUILD` local: ele varre o arquivo `BUILD` ancestral mais próximo para localizar alvos cujo atributo `srcs` referencie arquivos do subdiretório ativo (por exemplo, por lista de caminhos diretos ou por glob). Se encontrar um alvo correspondente, referencia esse alvo (por exemplo, `build //[ancestor_path]:my_target`). Se vários alvos corresponderem ou nenhum corresponder, recorre ao alvo curinga do pacote: `build //[ancestor_path]:all`. Se nenhum pacote ancestral for encontrado, omite o comando de verificação.
        *   *Alternativa para análise de Starlark*: se o arquivo `BUILD` ancestral contiver macros complexas em Starlark ou dependências que não possam ser resolvidas pela leitura do arquivo, o sub-orquestrador recorre a referenciar o alvo curinga `:all` do pacote ancestral, ou omite o alvo.
    *   **Definição e criação do explorador**: o sub-orquestrador declara dinamicamente o tipo de subagente somente leitura `goldfish-explorer`, usando `define_subagent`, caso ele ainda não esteja definido na sessão ativa.
        *   *Argumentos de definição do subagente*:
            *   `TypeName`: `goldfish-explorer`
            *   `Role`: `goldfish-explorer`
            *   `enable_write_tools`: `false`
            *   `enable_subagent_tools`: `false`
            *   `SystemPrompt`: conforme definido na Seção 2.1.
        *   Em seguida, cria o explorador sequencialmente para o diretório ativo.
    *   **Tolerância a falhas nos filhos**: se um subdiretório filho falhar na documentação (por exemplo, timeout do explorador ou erro de ferramenta), o sub-orquestrador registra um aviso, insere um link de espaço reservado (por exemplo, `- [Subdirectory Name]: [Link to child README.md] - (Details pending/documentation failed)`) no índice de diretórios do pai e continua a documentação em vez de abortar.
    *   Gera ou corrige o `README.md` usando o modelo adequado conforme sua classificação (Amendoim de componente ou Feno de blueprint; nós Feno de blueprint usam o modelo de blueprint intermediário se não forem a raiz da execução).
    *   **Formatação de Markdown**: imediatamente após escrever ou corrigir o `README.md`, o sub-orquestrador executa `markdown formatter (e.g. prettier or markdownlint)` via `run_command` para garantir a formatação correta do Markdown.
3.  Quando todas as instâncias paralelas de worker terminarem:
    *   **Tolerância a falhas na raiz**: se um worker paralelo falhar ou exceder o tempo limite, o Orquestrador raiz registra um aviso, insere um link de aviso de espaço reservado (por exemplo, `[Subtree Root] (Documentation failed / Subagent execution timeout)`) dentro do índice de subdiretórios do Blueprint raiz e conclui a compilação restante.
    *   **Documentação de diretórios intermediários**: o Orquestrador raiz identifica os diretórios intermediários situados entre a raiz e as raízes das sub-árvores particionadas. Ele processa esses diretórios sequencialmente, de baixo para cima, gerando READMEs de blueprint intermediário com os resumos compilados devolvidos pelos workers, e os formata com `mdformat`.
    *   O Orquestrador raiz verifica se o próprio diretório raiz contém arquivos-fonte diretos. Se contiver, cria um explorador `goldfish-explorer` para o diretório raiz, a fim de extrair símbolos e invariantes locais, e os acrescenta ao README raiz na seção `## Local Interface & Invariants`.
    *   Ele compila o `README.md` raiz final (Blueprint), escreve-o e o formata com `mdformat`.
    *   **Verificação final de correção**: o Orquestrador raiz executa uma passagem final de verificação em todos os READMEs criados e modificados no `subtree_index`, para verificar a conformidade com EGM (`Interface`, `Invariants`, `Side Effects`), a formatação correta do Markdown, a validade dos links relativos (verificando explicitamente se os READMEs filhos ou arquivos SKILL referenciados existem fisicamente) e a validade dos alvos de verificação, antes de concluir o trabalho.
    *   **Revisão opcional de drift**: o Orquestrador raiz chama `ask_question` para oferecer a execução da skill `egm-drift-report` sobre as atualizações geradas, para verificar a consistência com a base de código.
    *   Encerra com sucesso.

### 2.6 Ferramentas de processamento

*   **Descoberta de diretórios**: use chamadas nativas de `list_dir` em um laço BFS (filtrando `.git`, `.jj`, `.gemini`, `third_party`, `node_modules`). Os arquivos BUILD são preservados durante a descoberta para extrair os alvos de build/teste da seção de modelo Verification.
*   **Formatação de Markdown**: use `run_command` para executar `markdown formatter (e.g. prettier or markdownlint)` em todo README modificado ou criado.

### 2.7 Arquitetura de upsert incremental de blocos sentinela

Para executar o `egm-bootstrap` com segurança sobre diretórios que já contêm documentação operacional escrita por humanos (como runbooks do repositório ou metadados de plantão), a skill aplica o **bootstrap idempotente com blocos sentinela**:

1.  **Marcadores de limite sentinela**: todo bloco DNC gerado por sub-orquestradores ou workers folha é envolvido por marcadores sentinela HTML explícitos:

    *   **Sentinela inicial:** `
        <!-- EGM_BLUEPRINT_START: AUTO-GENERATED BY egm-bootstrap. PUT HUMAN NOTES ABOVE THIS LINE -->`
    *   **Sentinela final:** `<!-- EGM_BLUEPRINT_END -->`

2.  **Máquina de estados do upsert em três estados**: ao escrever ou atualizar `d/README.md`, os workers executam:

```mermaid
flowchart TD
    A[Read d/README.md] --> B{File Exists?}
    B -- No --> C["Create file with sentinel-wrapped block"]
    B -- Yes --> D{"Contains <!-- EGM_BLUEPRINT_START -->?"}
    D -- Yes --> E["Replace substring [START, END] with new block"]
    D -- No --> F{"Contains '## Subdirectories & System Boundaries'?"}
    F -- Yes (Legacy DNC) --> G["Slice [0, HEADER_INDEX] as Human Preamble + Append Sentinel Block"]
    F -- No (Pure Human) --> H["Retain 100% Human Preamble + Append '\n\n' + Sentinel Block"]
    C --> I[Run markdown formatter on README.md]
    E --> I
    G --> I
    H --> I
```

--------------------------------------------------------------------------------

## 3. Alternativas consideradas

### 3.1 Crawler plano de agente único

Em vez de um enxame recursivo, consideramos usar um único agente que percorre a árvore de diretórios sequencialmente, lendo arquivos e atualizando READMEs à medida que avança.

*   **Motivo da rejeição**:
    *   **Limites da janela de contexto**: percorrer sequencialmente uma árvore de diretórios grande acumula histórico de tokens demais, levando ao truncamento de contexto e à perda de precisão.
    *   **Tempo de execução**: a execução sequencial é mais lenta em árvores de diretórios profundas ou largas.
    *   **Paralelismo**: não consegue aproveitar a execução paralela. O modelo de enxame permite que subagentes rodem em paralelo, reduzindo o tempo de execução.

### 3.2 Reutilização direta da skill `growing-peanuts-and-hay`

Investigamos usar diretamente a skill existente `growing-peanuts-and-hay` (precursora interna de protótipo).

*   **Motivo da rejeição**:
    *   A skill é específica da equipe, sequencial e fixada em convenções de linguagens específicas.
    *   O EGM exige uma ferramenta de uso geral, agnóstica de linguagem (com suporte a C++, Python, Java etc.), capaz de escalar para repositórios grandes em paralelo.
    *   Optamos por escrever o `egm-bootstrap` para consolidar os modelos DNC e a lógica de baixo para cima em uma skill genérica, que oferece suporte a escala paralela por meio de workers `self`.

--------------------------------------------------------------------------------

## 4. Implementação detalhada

Todas as alterações ficarão dentro da estrutura do repositório de código aberto:

### 4.1 Arquivos de implementação

1.  **`skills/egm-bootstrap/SKILL.md`**

    *   **Justificativa**: define as etapas do fluxo do EGM para o processo de bootstrap.
    *   **Esquema de entrada do frontmatter YAML**:

        ```yaml
        name: egm-bootstrap
        description: Bootstrap directory README.md files across a repository subtree.
        inputs:
          path:
            type: string
            description: The target root directory path to bootstrap.
            required: true
          is_worker:
            type: boolean
            description: Internal parameter. True if executing as a worker Sub-Orchestrator.
            default: false
          sub_tree_root:
            type: string
            description: Internal parameter. The root path of the assigned subtree partition.
            required: false
        ```

    *   **Fluxo algorítmico do `SKILL.md`**:

        1.  **Verificação de inicialização**: leia o parâmetro `is_worker`. Se for verdadeiro, pule para o passo 6 (fluxo do worker).
        2.  **Delimitação BFS**: execute `list_dir` em um laço de fila para mapear a árvore de diretórios, ignorando links simbólicos e os globs de `.egmignore`.
        3.  **Portão de aviso**: se a contagem da descoberta for > 15, chame `ask_question` e aguarde a aprovação do usuário.
        4.  **Particionamento**: se a contagem for <= 5, documente sequencialmente. Caso contrário, execute o particionamento por profundidade adaptativa para dividir a árvore em sub-árvores equilibradas.
        5.  **Criação**: invoque subagentes `self` em paralelo mediante aprovação do usuário, passando `is_worker: true` e `sub_tree_root`. Pule para o passo 9.
        6.  **Fluxo do worker**: declare dinamicamente o tipo de subagente somente leitura `goldfish-explorer` na inicialização. Percorra a sub-árvore atribuída de baixo para cima (pós-ordem).
        7.  **Varredura pelo explorador e formatação**: para cada pasta, verifique a Política de correção e modificação. Leia o README existente, crie o explorador, corrija/atualize o arquivo para torná-lo compatível com DNC usando `replace_file_content` ou `write_to_file`, e formate-o com um formatador de Markdown.
        8.  **Relatório**: compile o índice da sub-árvore e devolva o JSON (Esquema de interface do worker) ao Orquestrador raiz.
        9.  **Compilação e verificação final**: o Orquestrador raiz compila os metadados dos filhos (recuperando-se de timeouts de workers), executa um explorador sobre os arquivos da pasta raiz, se houver, escreve o README do Blueprint, formata-o com um formatador de Markdown, executa uma passagem final de verificação de correção em todos os READMEs modificados, pode perguntar se deve executar o Relatório de drift e encerra.

2.  **`skills/egm-bootstrap/TEST.md`**

    *   **Justificativa**: lista os cenários de verificação e de teste da skill de bootstrap.

3.  **`skills/egm-bootstrap/test_scenarios.yaml`**

    *   **Justificativa**: testes de integração automatizados que avaliam os cenários de bootstrap (execução sequencial em árvore pequena, particionamento paralelo em sub-árvores e portões de segurança).

4.  **`agents/bootstrap_orchestrator.md`**

    *   **Justificativa**: define o prompt de sistema e as instruções da persona `bootstrap-orchestrator`.

--------------------------------------------------------------------------------

## 5. Requisitos não funcionais

### 5.1 Segurança e privacidade

*   **Centrado no código-fonte**: a delimitação lê apenas arquivos-fonte. Ela deve ignorar diretórios ocultos que contenham dados sensíveis (por exemplo, credenciais locais, histórico de `.git/`).

### 5.2 Desempenho e sobrecarga de tokens

*   **Concorrência do enxame**: os subagentes devem ser invocados com `Workspace=inherit` para rodar em paralelo.
    *   **`Workspace=inherit`**: no framework Antigravity, iniciar um subagente com `Workspace=inherit` instrui o sistema a compartilhar diretamente o diretório de workspace do pai com o subagente, em vez de fazer checkout de um novo branch isolado. Isso é necessário para operações paralelas de leitura, pois evita a sobrecarga de clonagem e garante que todos os subagentes vejam o mesmo estado do sistema de arquivos local.
*   **Isolamento de VCS**: os workers dos sub-orquestradores e os exploradores não devem executar nenhum comando de controle de versão (por exemplo, `git add`, `git commit`). Todas as alterações no sistema de arquivos são gravadas localmente. O rastreamento e o envio dos arquivos `README.md` gerados ficam para o framework de sessão EGM pai ou para o usuário, ao final da skill, evitando bloqueios concorrentes no banco de dados do VCS.
*   **Isolamento de arquivos temporários**: workers paralelos que compartilham o workspace devem fazer todo o acompanhamento de status, os checkpoints e a escrita de logs em diretórios independentes e específicos de cada worker, usando seu `conversationId` exclusivo dentro do diretório de dados da aplicação (por exemplo, `<appDataDir>/brain/<conversation_id>/scratch/`), ou em diretórios privados `mktemp -d` em outros hosts. Eles não devem gravar nenhum arquivo temporário dentro do workspace do repositório de origem, mantendo a árvore de código-fonte sem alterações, e nunca devem usar um caminho fixo e compartilhado. Se nenhum dos dois diretórios estiver disponível, eles ignoram esses arquivos.
*   **Framework Antigravity**: Antigravity é o ecossistema de SDK de agentes e o framework de runtime para assistentes de programação autônomos.
*   **Otimização de tokens**: os exploradores Goldfish são somente leitura, efêmeros e leem apenas diretórios únicos, evitando o esgotamento da janela de contexto do orquestrador.
    *   *Isolamento de subagentes versus leitura direta de arquivos*: delegar a leitura em nível de arquivo a exploradores `goldfish-explorer` especializados mantém compacta a janela de contexto do sub-orquestrador, já que ele recebe apenas resumos JSON estruturados, e não arquivos de código brutos. Isso reduz a sobrecarga de tokens ao custo da latência de inicialização dos subagentes.
*   **Portão de aviso**: se a contagem de diretórios for > 15, o usuário é consultado por `ask_question` para evitar execução sem limites e desperdício de tokens em repositórios grandes.

### 5.3 Riscos e mitigações

*   **Limites de taxa do LLM**: particionar uma árvore de repositório ampla poderia disparar chamadas de API concorrentes demais. Isso é mitigado limitando os workers a 5, limitando os exploradores paralelos de cada worker a 5 e exigindo aprovação explícita do usuário em árvores grandes.
*   **Bloqueios no banco de dados do VCS**: mitigado proibindo workers e exploradores de executar comandos de rastreamento ou commit do VCS (`jj`/`g4`), adiando as operações para a conclusão da sessão EGM.
*   **Colisão de estado no workspace compartilhado**: mitigado armazenando os checkpoints de execução em diretórios de rascunho específicos de cada worker, dentro de `<appDataDir>` (ou em diretórios privados `mktemp -d` em outros hosts), evitando alterações no workspace. Se nenhum dos dois estiver disponível, os workers ignoram esses arquivos.
*   **Falhas de workers deixando arquivos parciais**: tratadas como um recurso de progresso incremental. A Política de correção e modificação preserva o progresso parcial e corrige os arquivos existentes em execuções seguintes, permitindo que os desenvolvedores retomem a execução sem perda de dados.
*   **Drift da documentação**: READMEs gerados por bootstrap podem sofrer drift em relação à base de código com o tempo. Isso está fora do escopo da ferramenta de bootstrap, mas deve ser resolvido em futuros plugins do EGM, executando periodicamente ferramentas de verificação de drift do EGM (por exemplo, `egm-drift-report`).
*   **Risco de alucinação**: a documentação automatizada de invariantes e efeitos colaterais pode sofrer alucinações do LLM. Os arquivos README gerados incluem comandos padrão de verificação (alvos de build/teste), para que os usuários possam fazer o build e executar o código do pacote e verificar o funcionamento.

--------------------------------------------------------------------------------

## 6. Plano de verificação e testes

### 6.1 Análise estática e validação da skill

A verificação garante que a definição da skill, o frontmatter, a hierarquia de títulos e os blocos sentinela estejam em conformidade com os padrões do EGM.

### 6.2 Testes de integração e cenários

As suítes automatizadas de testes de integração em `skills/egm-bootstrap/test_scenarios.yaml` avaliam:

*   `bootstrap_small_tree`: verifica a execução sequencial para uma árvore com <= 5 diretórios, garantindo que gere READMEs Amendoim e Feno em conformidade, formate-os e execute uma passagem final de verificação de correção.
*   `bootstrap_parallel_tree`: verifica a criação paralela limitada de workers mediante aprovação do usuário, a propagação de contexto aos filhos, a escrita e a modificação diretas no sistema de arquivos, a formatação e a verificação final de correção.
*   `bootstrap_safety_gate`: verifica se o portão de aviso é acionado quando a contagem de diretórios mapeados excede 15, pausando a travessia e consultando o usuário.
*   `bootstrap_incremental_sentinel_upsert`: verifica que executar o `egm-bootstrap` sobre um `README.md` existente, que contenha notas operacionais humanas, preserva todo o texto humano acima do bloco sentinela e atualiza o contrato DNC abaixo dele.
