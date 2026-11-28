# Manual de testes do EGM

Este documento oferece um manual passo a passo para executar testes unitários em toda a suíte de skills do EGM.

---

## Configuração

Instale o Node.js 22 ou mais recente para os testes offline do fluxo de consultoria de escopo.
Eles executam o JavaScript do fluxo contra uma API falsa do GitHub.

### A. Configuração do ambiente Python
Crie e ative um ambiente virtual Python 3.10+ isolado:

```bash
# Navigate to the repository root
cd /path/to/elephant-goldfish-model

# Check Python version (3.10 or newer)
python3 --version

# Create virtual environment
python3 -m venv .venv

# Activate environment
source .venv/bin/activate

# Dependency groups require pip 25.1 or newer
python -m pip install --upgrade "pip>=25.1"
python -m pip install --group test
```

Se sua versão do Python for anterior à 3.10, instale uma versão mais recente em [python.org/downloads](https://www.python.org/downloads/) ou pelo gerenciador de pacotes do seu sistema. Abra um novo terminal e confirme a versão atualizada antes de continuar. Se `python3` ainda apontar para a versão antiga, use o interpretador mais novo explicitamente (por exemplo, `python3.12 -m venv .venv`).

Se você já criou o `.venv` com uma versão antiga do Python, apague-o e recrie-o com a versão atualizada.

Com o Python 3.9 ou anterior, o `pytest` para durante a coleta de testes com `TypeError: unsupported operand type(s) for |`.

---

## Testes unitários

Os testes unitários rodam offline, sem acesso à rede, chaves de API ou dependências de modelos. Eles validam os esquemas do frontmatter YAML e a integridade dos links relativos, o manifesto portátil do plugin, a consistência dos metadados compartilhados e os caminhos de marketplace e de componentes.

Os testes do hook de leitura exigem um `sh` POSIX, e os testes do gate de fluxo de trabalho exigem `bash` no `PATH` para executar a etapa de shell real do fluxo. No Windows, use o Git for Windows e execute os testes pelo Git Bash, ou adicione o diretório `bin` dele (que contém `sh.exe`) ao `PATH` na sessão atual do PowerShell. Crie o ambiente com `python -m venv .venv` e ative-o com `.venv\Scripts\Activate.ps1` no PowerShell ou `source .venv/Scripts/activate` no Git Bash. Instale as dependências de teste conforme descrito acima. Os scripts de shell usam finais de linha LF por meio do `.gitattributes`, inclusive quando o `core.autocrlf` do Git está ativado. O CI executa esta suíte offline no Ubuntu e no Windows; isso não comprova suporte nativo a fluxos de trabalho em hosts.

A verificação `CI` aguarda os dois jobs de testes unitários e falha se a validação falhar, for cancelada ou for ignorada. Fluxos que incluem validação do site também devem listá-la como dependência de `CI`. Um novo push cancela as execuções antigas do mesmo pull request. Pushes para `main` mantêm execuções independentes.

```bash
# Run all unit tests
pytest tests/unit

# Run with verbose output
pytest tests/unit -v

# Run a specific unit test module
pytest tests/unit/test_frontmatter.py -v
pytest tests/unit/test_link_integrity.py -v
```

---

## Lint

O CI faz o lint do Python com `ruff` e dos fluxos com `actionlint`. Execute os dois localmente:

```bash
python -m pip install --group lint && ruff check .
actionlint
```

---

## Sonda nativa do revisor Claude (opt-in)

Com uma instalação autenticada do Claude Code 2.1.271 ou superior, execute:

```bash
EGM_CLAUDE_LIVE=1 pytest tests/integration/test_claude.py
```

Isso consome a cota de modelos da conta. O teste monta o runtime do Claude e lhe dá um nome de teste exclusivo. Duas sondas invocam a skill de revisão com permissões de leitura restritas à pasta e sem hook de aprovação. Elas verificam se um revisor nativo lê apenas a sua persona, não vê contexto de `CLAUDE.md` do pai nem do projeto, e para sem veredito quando uma regra explícita de negação bloqueia a sua persona. Trata-se de uma sonda focada, e não do fluxo completo de revisão nem de um teste de instalação via marketplace. Veja [integração com o Claude](docs/claude.md).

---

## Testes de integração nativos do Codex (opt-in)

Os testes de integração opt-in executam a versão candidata real por meio de um marketplace temporário do Codex:

```sh
EGM_CODEX_LIVE=1 pytest tests/integration/test_codex.py -v
```

Os testes verificam a instalação do candidato, o isolamento de revisores com contexto novo e os artefatos do fluxo de trabalho. Cada teste roda com o Codex CLI autenticado em um sandbox isolado. Veja [integração com o Codex](docs/codex.md).

Para testar um arquivo de release da OpenAI com tag em vez do checkout, baixe o arquivo e o `SHA256SUMS` do mesmo release do GitHub, verifique o checksum e depois execute a mesma suíte com o caminho do arquivo:

```sh
shasum -a 256 -c --ignore-missing SHA256SUMS
EGM_CODEX_RELEASE_ZIP=/absolute/path/to/egm-openai-0.1.0.zip \
  EGM_CODEX_LIVE=1 pytest tests/integration/test_codex.py -v
```

O teste cria um marketplace local temporário em torno do arquivo, compara byte a byte cada arquivo instalado e remove depois o plugin e o marketplace temporários. Ele consome o uso autenticado de modelos do Codex. Registre separadamente a tag do release, o commit de origem, o checksum do arquivo, as versões do host e dos modelos, e cada resultado. Um fluxo com falha ou a falta de evidência nativa não é aprovação.

---

## Registro de testes dos harnesses

Um harness é considerado suportado depois que `/egm-brainstorm`, `/egm-draft` e `/egm-review` forem executados de ponta a ponta a partir da instalação do plugin (veja [Harnesses](docs/harnesses.md)). Adicione uma linha para cada execução.

| Harness | Versão | Data | Instalação | Brainstorm | Rascunho | Revisão | Observações |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Antigravity CLI | 1.4.5 | 2026-10-22 | Aprovado; avisos do validador | Aprovado (fixture) | Aprovado (fixture) | Aprovado (fixture) | HOME temporário sem hooks, servidores MCP nem outros plugins. A sonda de isolamento do turno pai passou na transcrição nativa do filho; a exclusão do arquivo de instruções não foi testada. A issue #237 relata injeção de `AGENTS.md` e `GEMINI.md` do projeto na CLI 1.4.0. Executaram-se 16 revisores nativos. As etapas 5 a 9 rodaram em sequência, conforme o timestamp. Todas as leituras exigidas ocorreram. Existem cinco relatórios de etapa. Nenhum código foi escrito. O design final difere do rascunho em uma linha `Status`. Não testados: aprovações interativas, `egm-bootstrap` e aninhamento do sintetizador. A skill de bootstrap é maior que o limite de carregamento. |
| Claude Code | 2.1.308 | 2026-10-22 | Aprovado (`--plugin-dir`) | Aprovado (fixture) | Aprovado (fixture) | Aprovado após correção (fixture) | A sonda de isolamento passou. A falha inicial de ordem de etapas foi mantida; uma nova execução focada com nove revisores verifica etapas sequenciais e leituras exigidas. Os limites de encerramento de processo e de fixture sem shell no pai permanecem no relatório completo. |
| Claude Cowork | Opus 5.5 Medium, tarefa em nuvem conectada | 2026-10-22 | Aprovado (ZIP) | Concluído com recuperação por despacho direto | Concluído | Parcial: etapas 5–7 | Um limite de uso interrompeu a etapa 8. Os artefatos finais, a etapa 9 e a saída real do filho de isolamento continuam não verificados; #105. A execução completa anterior é relatada separadamente. |
| OpenAI Codex | 0.163.0 | 2026-10-22 | Aprovado | Aprovado (fixture) | Aprovado (fixture) | Aprovado (fixture) | Dois testes ao vivo passaram em 573,13 s; isolamento do turno pai, 15 revisores nativos, etapas ordenadas e leituras exigidas verificados. A exclusão do arquivo de instruções não foi testada. A issue #237 relata injeção de `AGENTS.md` do projeto e do usuário na CLI 0.166.0. |
| OpenAI Codex CLI (v0.1.0 OpenAI ZIP) | 0.164.0-alpha.11.1 | 2026-10-29 | Aprovado; arquivos instalados correspondem ao ZIP | Aprovado (fixture) | Aprovado (fixture) | Aprovado (fixture) | `gpt-6.1-sol`, medium. A suíte ao vivo completa opt-in passou em 482,30 s no commit de PR `8bd11c5`; origem `b3a35956759bf7f024af2ff061b2e0b44b438e4c`; SHA-256 do ZIP `5f17b3942eaccc657621dfa550ef9fcaf626ad7d170085a9ef98a0e9e8afcefb`. O fluxo sem caminho informado leu os três arquivos `SKILL.md` instalados e retornou o conteúdo de `docs/codex.md`; produziu todos os artefatos pedidos e concluiu 15 revisores nativos. Sete casos de regressão offline cobrem leituras bem-sucedidas e com falha, `cat` composto literal e rejeição conservadora de comandos com `&&` e com pipe. Veja o [relatório completo da execução no PR #217](https://github.com/google/elephant-goldfish-model/pull/217). |
| ChatGPT Work | GPT-6.1 Sol, Light | 2026-10-22 | Aprovado; hashes instalados verificados | Concluído | Concluído | Nove revisores nativos concluíram | A sonda nova retornou UNKNOWN. O download dos artefatos, a auditoria final e os rastros completos das ferramentas do filho continuam pendentes; #106. |
| omp | v18.12.6 | 2026-10-27 | Aprovado (instalação da comunidade) | Não executado | Não executado | Não executado | Verificação da comunidade, não uma execução com fixture: todas as sete skills são descobertas e resolvidas via `skill://` em sessões headless novas; todas as nove personas de revisor são registradas como agentes `task` nativos. Autocompletar `/skill:` da TUI para skills ocultas não verificado; fixtures de ponta a ponta não executadas. Correções obrigatórias de manifesto: nomes de diretório de skill com hífen (diretórios com sublinhado são rejeitados pelo validador do omp) e ausência da chave `$schema` em `plugin.json` (a validação estrita de agent-plugins do omp rejeita `disable-model-invocation`); veja #186. |
| Muse | 1.4.14 | 2026-10-30 | Aprovado (instalação por caminho local + aprovação) | Aprovado (fixture) | Aprovado (fixture) | Aprovado (fixture) | Instalação local a partir de uma cópia do worktree sem symlinks: plugin válido pelo manifesto compatível com Claude; 7/7 skills válidas, sem diagnósticos, com ativação apenas por invocação do usuário; 9/9 agentes `trusted_enabled` após a aprovação; 9 projeções de ferramenta não suportadas (revisores sem restrição de ferramentas); 29 avisos de validação, 0 erros. A adição ao marketplace encontra 0 plugins (sombreamento pelo catálogo do Codex). Fixture de ponta a ponta (design de contagem de linhas, `muse-wonder-1.0`, medium, `muse exec` headless em um workspace temporário, apenas o cache instalado; o prompt citou `docs/muse.md` porque nenhuma skill direciona para lá ainda, [#252](https://github.com/google/elephant-goldfish-model/issues/252); aprovações simuladas antecipadamente, portões de aprovação interativos não testados): brainstorm, rascunho e revisão sem interrupções concluídos; 15 revisores com contexto novo concluídos (6 do brainstorm e 9 revisores de etapa nas etapas 5 a 9), relatórios de etapa sequenciais pelo timestamp, design final idêntico ao rascunho revisado, nenhum código de implementação escrito. A sonda de isolamento passou: o filho novo retornou `UNKNOWN` para um marcador exclusivo do pai. Agentes revisores nomeados não podem ser criados neste runtime (a criação foi rejeitada com `agent_definition_unavailable`), então todos os revisores usaram o fallback de propósito geral documentado, lendo antes a persona instalada. Os achados da revisão sobre o design da fixture são achados de design, não falhas de execução do fluxo. Testado no commit `91407cf` (skills, agentes e manifestos idênticos à origem da fixture; redação do guia e do registro ampliada após a execução). |

### Como interpretar os resultados de testes nativos

Mantenha os relatórios completos de execução na [descrição do PR](https://github.com/google/elephant-goldfish-model/pull/103).
Esta tabela é um resumo. Registre em cada relatório o commit testado, a versão do cliente, os comandos, as evidências nativas e as limitações.
Faça o parse de JSONL considerando apenas LF literal; o `splitlines()` do Python também divide caracteres Unicode válidos dentro de strings JSON.

Acompanhe as lacunas de verificação em nuvem abertas em [#105 (Cowork)](https://github.com/google/elephant-goldfish-model/issues/105) e [#106 (ChatGPT Work)](https://github.com/google/elephant-goldfish-model/issues/106).

- Inspecione os rastros nativos de ferramentas para ver o início e a conclusão dos revisores e as leituras de recursos pretendidas.
- Verifique a execução sequencial das etapas e as lentes das personas, além da existência dos artefatos.
- Distinga achados de design da fixture de falhas de execução do fluxo de revisão.
- Registre separadamente os resultados de instalação, de execução e de isolamento da transcrição.

### Verificações offline de evidências

Execute `pytest tests/unit/test_claude_traces.py` para exercitar o validador do filho nativo da sonda do Claude com registros sintéticos. Um pedido de leitura de persona, sozinho, não é uma leitura bem-sucedida: é preciso um resultado de ferramenta nativo correspondente, sem erro, não vazio e com texto que não seja apenas espaço em branco, seja como string, seja em blocos de texto nativos. Resultados ausentes ou não relacionados falham, mesmo quando o filho diz `UNKNOWN`. Estes testes não invocam modelos nem comprovam suporte em nuvem. Um resultado de ferramenta bem-sucedido também não prova, por si só, que o recurso inteiro foi lido.

Para o Cowork e o ChatGPT Work, guarde evidências separadas para cada revisor: argumentos nativos de início, caminhos canônicos da persona, do alvo e do padrão, resultados e cobertura reais das leituras, conclusão e timestamps das etapas. Recibos escritos pelo filho e resumos do pai não podem substituir registros de ferramentas que não estão disponíveis. Inspecione a resposta do filho de isolamento real; teste separadamente o contexto acrescentado pelo host em relação ao isolamento do turno pai. Mantenha privados os registros brutos que contenham dados de conta. Publique apenas achados sanitizados e identificadores candidatos. Se a superfície não puder expor a evidência exigida, registre essa fronteira e deixe as verificações afetadas abertas.
