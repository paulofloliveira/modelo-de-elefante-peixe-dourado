---
name: egm-bootstrap
license: Apache-2.0
disable-model-invocation: true
description: Bootstrap directory README.md files across a repository subtree.
---

# Bootstrap de Amendoins e Feno do EGM (`egm-bootstrap`)

Ao executar no Codex ou no ChatGPT Work, leia primeiro [Integração com o Codex](../../docs/codex.md).
No Claude Code ou no Cowork, leia primeiro `${CLAUDE_PLUGIN_ROOT}/docs/claude.md`.

Automatiza a criação, a atualização e a verificação dos contratos `README.md` do Elephant-and-Goldfish Model (EGM) (`Interface`, `Invariants`, `Side Effects`) em uma árvore de diretórios: **Amendoins** (contratos de pacotes folha) e **Feno** (índices de blueprint pai).

## Entradas

*   **`path`**: Diretório raiz de destino a ser preparado (obrigatório).
*   **`is_worker`**: Interno; `true` quando executado como Sub-Orquestrador (padrão: `false`).
*   **`sub_tree_root`**: Interno; caminho da raiz da partição da subárvore.
*   **`target_filename`**: Nome do arquivo de contrato a gerar ou atualizar (padrão: `"README.md"`, ou, por exemplo, `"EGM.md"` ao preservar READMEs escritos por humanos).

## Restrições de Execução (CRÍTICAS)

1.  **Delegação e Caminhos da Raiz do Plugin**: Leia as seções *Caminhos de recursos da raiz do plugin* e *Delegação a Subagentes (Isolamento do Peixe-dourado)* das [instruções de execução](../../resources/execution_instructions.md) (Claude Code: `${CLAUDE_PLUGIN_ROOT}/resources/execution_instructions.md`; `<SKILL>` sem caminho: `~/.gemini/config/plugins/egm/resources/execution_instructions.md`). Não aplique aqui as seções de `egm-brainstorm`/`egm-draft`/`egm-review` nem as seções exclusivas de redação. Se as ferramentas de arquivo não conseguirem ler o arquivo, aplique a delegação embutida: crie subagentes de contexto novo (`invoke_subagent` / `Agent` / `spawn_agent`), use o despacho direto se o aninhamento não for suportado (veja [harnesses.md](../../docs/harnesses.md)) ou execute as etapas de exploração inline se não houver nenhuma ferramenta de subagente.
2.  **Sem Geração de Código e Isolamento de VCS**: Restrito estritamente à documentação (`README.md` / `target_filename`). Não escreva nem refatore código-fonte funcional e não faça commits de controle de versão (`git add`, `git commit`). Grave todas as alterações localmente com as ferramentas padrão de escrita de arquivos; o rastreamento e a submissão ficam a cargo do usuário humano.
3.  **Isolamento de Arquivos Temporários**: Cada worker mantém seus arquivos de status, checkpoint e log em um diretório próprio, fora do espaço de trabalho (scratch do host ou `mktemp -d`), nunca em um caminho fixo e compartilhado. Se nenhum dos dois existir, pule esses arquivos.
4.  **Uso de Ferramentas e Formatação**: Use ferramentas de shell e de arquivo para descoberta e geração de contratos, seguindo os [templates de README](references/templates.md) com Markdown limpo (cabeçalhos, tabelas, blocos delimitados; opcionalmente, invoque um formatador configurado no repositório, como `npx prettier --write`).
5.  **Delegação a Subagentes**: Crie workers sub-orquestradores em paralelo (limite de 5).
6.  **Portão de Segurança Obrigatório (> 15 Subdiretórios)**: Se a descoberta em largura (BFS) encontrar mais de 15 subdiretórios, pause imediatamente e solicite aprovação do usuário (por meio de uma ferramenta de pergunta estruturada de seleção única, se disponível, ou por texto simples no chat) antes de prosseguir com a execução em toda a árvore ou de criar workers.

---

## Fluxo de Trabalho

### Etapa 0: Descoberta do Ecossistema e da Verificação

Inspecione o manifesto da raiz do repositório para registrar o `VerificationCommand`:
*   Node/TS (`package.json`): `npm test` (ou `pnpm test` / `yarn test`)
*   Rust (`Cargo.toml`): `cargo test` | Go (`go.mod`): `go test ./...` | Python (`pyproject.toml`/`pytest.ini`/`setup.py`): `pytest`
*   .NET / C# (`*.sln`/`*.slnx`/`*.csproj`): `dotnet test`
*   Make (`Makefile`): `make test` | Bazel (`BUILD`/`BUILD.bazel`): `bazel test //...` | Nenhum: `<test-command>`

### Etapa 1: Ramificação na Inicialização

Se `is_worker` for `true`, vá para a **Etapa 4** para `sub_tree_root`. Caso contrário, execute a **Etapa 2**.

### Etapa 2: Escopo Incremental e Portão de Segurança (Orquestrador Raiz)

1.  **Descoberta em Largura (BFS)**: Mapeie `path` nível por nível usando uma fila (nunca `find` recursivo nem `ls -R`). Mantenha as pastas intermediárias e os manifestos de build (`package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, `*.sln`, `*.csproj`, `Makefile`, `BUILD`). Ignore links simbólicos, diretórios ocultos ou de sistema (por exemplo, `.git`, `.antigravity`, `node_modules`, `venv`, `dist`, `build`, `third_party`) e os padrões listados em `.gitignore` / `.egmignore`.
2.  **Portão de Segurança e Aprovação de Criação de Workers (> 15)**: Quando a contagem de diretórios em execução ultrapassar **15**, pause e pergunte por meio de um portão de seleção única (`is_multi_select: false`):
    *   `question`: `"The target directory tree contains more than 15 subdirectories. This is a large execution scope: up to 5 parallel workers, and at least one scout per code directory (one per ~1,500 lines of source). Do you want to proceed with full-tree bootstrapping?"`
    *   `options`: `["Yes, proceed with full tree bootstrapping", "No, abort execution"]`
    Aguarde o usuário; aborte imediatamente se ele recusar.
3.  **Poda de Baixo para Cima**:
    *   *Extensões Reconhecidas de Código-Fonte / Esquemas*: Sistemas (`.c`, `.cc`, `.cpp`, `.cxx`, `.h`, `.hh`, `.hpp`, `.rs`, `.go`, `.zig`, `.lean`, `.f`, `.f90`, `.f95`, `.f03`, `.f08`, `.hs`), Gerenciadas (`.java`, `.kt`, `.scala`, `.cs`, `.razor`, `.cshtml`, `.fs`, `.vb`), Scripts (`.py`, `.rb`, `.php`, `.lua`, `.sh`, `.bash`, `.ps1`, `.psm1`, `.psd1`, `.r`, `.R`, `.ex`, `.exs`), Web/Mobile (`.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.swift`, `.m`, `.dart`), Esquemas/IDLs (`.sql`, `.proto`, `.graphql`, `.gql`, `.thrift`, `.prisma`), Infraestrutura (`.tf`, `.hcl`, `.cue`). Exclua manifestos, lockfiles, fixtures, documentação e `.csv`/`.tsv`/`.parquet`.
    *   *Excluir Diretórios de Teste*: Ignore `tests`, `testing`, `testdata` ou diretórios que contenham apenas `*_test.*`, `*Test.*`, `test_*.*` ou `*.spec.*`.
    *   *Filtragem de Não Código*: Descarte diretórios sem código direto nem subdiretórios com código; mantenha pastas intermediárias vazias somente quando seus descendentes tiverem código.
4.  Calcule a contagem de diretórios após a poda e a profundidade máxima, e então execute a **Etapa 3**.

### Etapa 3: Seleção da Estratégia de Execução (Orquestrador Raiz)

1.  **Direta (`<= 5` diretórios após a poda)**: Execute a **Etapa 4** inline em `path` e depois a **Etapa 5**.
2.  **Estratégia de Enxame Paralelo de Subagentes (`> 5` diretórios após a poda)**: Verifique antes a aprovação de `> 15`, se aplicável. Particione por meio do **Particionamento Adaptativo por Profundidade**:
    *   Comece em `depth = 1`. Colete os nós nessa profundidade. Se houver de 3 a 5 nós, use-os como raízes de partição.
    *   Se houver menos de 3, incremente `depth` (máximo 3) e verifique novamente. Se houver mais de 5, trate separadamente as 3 a 4 maiores ramificações e combine as menores em uma subárvore de fallback.
    *   Se `depth == 3` e ainda houver menos de 3, escolha os filhos imediatos da raiz (ou execute sequencialmente).
    *   **Limite de Workers**: Para cada raiz de subárvore de partição, crie os Sub-Orquestradores em paralelo, nunca mais que 5. Use `egm-bootstrap-orchestrator` (`agents/bootstrap_orchestrator.md`, passando seu caminho absoluto se resolvido a partir de `<plugin-root>`, ou um subagente de uso geral):
        `Prompt`: `"Run egm-bootstrap with path=[path], is_worker=true, sub_tree_root=[partition_root], target_filename=[target_filename]."`
    *   Aguarde todos os payloads JSON `subtree_index` dos workers e então prossiga para a **Etapa 5**.

### Etapa 4: Fluxo do Worker Sub-Orquestrador

1.  **Configuração do Explorador (`goldfish-explorer`)**: Registre o explorador (onde houver suporte a definição de subagente em tempo de execução) ou solicite um explorador somente leitura (`enable_write_tools: false`, `enable_subagent_tools: false`) com:
    > Você é um explorador de código somente leitura. Analise os arquivos-fonte no diretório de destino e retorne um objeto JSON correspondente a `{"interface": string[], "invariants": string[], "side_effects": string[]}`. Não escreva arquivos. Nunca infira métodos RPC, rotas, enums de status ou invariantes apenas a partir de nomes de arquivos ou diretórios; cite o `[file:symbol_or_flag]` exato para cada entrada e retorne `["None"]` se não houver invariantes ou efeitos colaterais explícitos no código.
2.  **Travessia Pós-Ordem (Folhas Mais Profundas Primeiro)** em `D`:
    *   **Política de Correção**: Se `target_filename` já existir em `D`, leia-o (nunca sobrescreva às cegas), analise o código por meio do `goldfish-explorer`, extraia os símbolos públicos legados, as invariantes e os efeitos colaterais como JSON (`{"interface": string[], "invariants": string[], "side_effects": string[]}`), mescle com a saída do explorador verificada no código e edite `target_filename` preservando as notas válidas do desenvolvedor.
    *   **Leitura e Fragmentação pelo Explorador**: Sem limite de bytes por diretório ou arquivo. Liste primeiro as definições de nível superior com sua ferramenta de busca e depois leia por completo cada arquivo não-teste, em fragmentos de cerca de **1.500 linhas**, cortados em definições de nível superior (nunca no meio de um corpo; arquivos pequenos compartilham um fragmento). Crie um `goldfish-explorer` por fragmento, em paralelo, no máximo 5 por vez (enfileire os demais), dê a cada fragmento os imports e as definições de nível superior do arquivo para julgar a visibilidade e mescle os JSONs resultantes. Verifique as dependências dos manifestos de build e os `import` / `#include` antes de atribuir localmente RPCs, schemas ou tipos de mensagem. Ordem de leitura: (1) contratos, schemas, manifestos de build (`.h`, `.hh`, `.hpp`, `.proto`, `.graphql`, `.gql`, `.thrift`, `.prisma`, DDL `.sql`, interfaces; extraia as tabelas DDL exatas e os alvos exportados); (2) pontos de entrada (`main.*`, `index.*`, `lib.*`, `mod.*`, `__init__.py`, arquivos com o nome do diretório) e depois os arquivos de código-fonte e de consulta, em ordem alfabética; (3) templates e configurações com até 200 linhas cada (800 em diretórios apenas de configuração), excluindo `.css`/`.scss`; (4) ignore arquivos de teste (`*_test.*`, `*Test.*`, `test_*.*`, `*.spec.*`) em todos os lugares. Em caso de timeout ou falha do explorador, registre um aviso e use `["(Details pending/documentation failed)"]`.
    *   **Propagação para o Pai**: Passe os resumos `interface` mesclados dos filhos para o prompt do explorador do pai `P`.
    *   **Comandos de Verificação**: Use `VerificationCommand` ou o manifesto em `D` ou no ancestral mais próximo (.NET: `dotnet test` no `*.csproj` mais próximo). Para Bazel, emita sempre `bazel test` ou `bazel build` com alvos válidos (`//[package_path]/...` ou `//[package_path]:all`; NUNCA `//[package_path]...`, `//[package_path]:...` ou `...` puro); use `bazel run` para executores.
    *   **Política de Templates e Links**: Leia os [templates de README](references/templates.md) antes de escrever. Use o **Pacote de Componente (Amendoins)** quando `D` tiver código direto (com links para contratos filhos, se houver) e o **Blueprint Intermediário** quando `D` tiver apenas contratos filhos. Use links relativos (`./child/${target_filename}`, `../sibling/${target_filename}`) **somente** para diretórios existentes no `subtree_index` podado que contenham arquivos reais (use `./child/SKILL.md` para diretórios de skill ou omita links ainda não criados) e links de repositório ou URL para referências cruzadas externas. Formate de forma limpa.
3.  **Relatar ou Continuar**: Compile o `subtree_index` (`path`, `summary`, `interface`, `invariants`, `side_effects`). Se `is_worker` for `true`, leia o [Esquema de interface de retorno do worker](../../../../skills/egm-bootstrap/references/worker-return.schema.json), retorne o payload JSON correspondente e encerre. Caso contrário, prossiga para a **Etapa 5**.

### Etapa 5: Compilação da Raiz e Encerramento (Orquestrador Raiz)

1.  **Coletar os Payloads dos Workers**: Mescle os resultados JSON de `subtree_index`. Em caso de timeout ou falha de um worker, insira `[Subtree Root] (Documentation failed / Subagent execution timeout)` no índice raiz e continue.
2.  **Diretórios Intermediários**: Leia os [templates de README](references/templates.md) se ainda não estiverem carregados e documente as pastas intermediárias entre `path` e as raízes de partição, de baixo para cima, usando o template **Blueprint Intermediário** e links relativos válidos.
3.  **Contrato Raiz (`path`)**: Classifique sempre `path` como **Raiz do Repositório (Blueprint / Feno)** usando o **template de Blueprint da Raiz do Repositório**, consolidando todos os limites dos subdiretórios de nível superior. Preserve o título, os metadados e a visão geral existentes no topo, por meio da Política de Correção, se `target_filename` existir. Se `path` tiver arquivos-fonte diretos, explore-os via `goldfish-explorer` em `## Local Interface & Invariants`. Garanta que os diagramas da raiz reflitam apenas as fronteiras síncronas e assíncronas, as operações e os armazenamentos verificados em `subtree_index` e, então, escreva `target_filename`.
4.  **Verificação Final de Correção (CRÍTICA)**: Releia **cada** arquivo de contrato criado ou modificado em `subtree_index` (incluindo todos os pacotes filhos) e verifique:
    *   As seções `Interface`, `Invariants` e `Side Effects` citam entradas verificadas `[file:symbol_or_flag]` (ou `None`), sem afirmações não verificadas.
    *   Cabeçalhos, tabelas, blocos delimitados e alvos de Bazel/teste em Markdown válido (`/...` ou `:all`, nunca `:...`).
    *   Todo link relativo (`./subdir/${target_filename}`, `./subdir/SKILL.md`) aponta para um arquivo existente no disco (remova ou corrija os links quebrados).
5.  **Revisão de Drift Opcional**: Apresente um portão de seleção única (`is_multi_select: false`):
    *   `question`: `"Do you want to run the EGM Drift Report on the generated contract updates to check for consistency with the codebase?"`
    *   `options`: `["(Recommended) Yes, run drift report on modified contracts", "No, skip drift review"]`
    Se selecionado, execute o [egm-drift-report](../egm-drift-report/SKILL.md) sobre os contratos modificados para verificar tanto a cobertura de código ausente quanto alucinações de documentação em relação ao código (conferindo cada método, rota, enum, tabela de banco de dados e invariante documentados contra os arquivos-fonte locais e registrando as discrepâncias no relatório de drift para triagem humana).
6.  Encerre de forma limpa.
