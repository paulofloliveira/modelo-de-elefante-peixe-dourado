# Releases versionadas do runtime

Status: Implementado pelo merge do #137; a v0.1.0 está publicada.
Autor: @n3wth. Data: 2026-10-24.

Issue relacionada: #124 (concluída). Implementação: #137, usando o #136, que já passou por merge.

## Problema e escopo

Os usuários precisam de arquivos identificáveis, gerados a partir de um commit revisado. Prepare um
release em rascunho com identidade da origem e checksums e, depois, verifique seus artefatos exatos
antes da publicação.

Reutilize o [design do empacotamento de runtime](runtime_packaging.md). Não crie tags
automaticamente, não publique automaticamente, não execute modelos pagos no CI nem adicione suporte
a hosts.

## Contrato de versão e de artefatos

Use a versão do plugin na raiz como referência canônica. Exija que as versões dos manifestos do
Claude e do Codex coincidam. Aceite tags `vMAJOR.MINOR.PATCH` sem zeros à esquerda. Nunca reutilize
uma versão publicada para artefatos alterados.

O `scripts/prepare_release.py` implementado aceita `--tag`, `--commit` e `--output`. Exija um SHA
completo da origem e um novo diretório de saída. Gere:

- `egm-claude-VERSION.zip`
- `egm-openai-VERSION.zip`
- `SHA256SUMS`
- `RELEASE_NOTES.md`, contendo o SHA da origem, a tag e os limites de verificação

A execução local valida os valores fornecidos e gera os arquivos. Ela não comprova a ancestralidade
no Git nem executa testes; essas verificações ficam a cargo do workflow. O SHA local da origem é
uma declaração de quem chama, não uma identidade de origem verificada. Registre essa limitação nas
notas geradas. A publicação usa candidatos gerados pelo workflow, depois da verificação da origem e
das checagens dos artefatos exatos.

## Workflow e permissões

Dispare o workflow manualmente a partir de `main`, com uma tag de versão existente. Resolva a tag
para um commit e exija que esse commit seja ancestral de `main`. Faça o checkout desse commit, execute
os testes offline e prepare os arquivos dele.

O job de build tem `contents: read`, `id-token: write` e `attestations: write`. Depois do build, use
um `actions/attest` fixado em commit para assinar a proveniência dos dois ZIPs de runtime e armazená-la
no GitHub. Desative os registros de armazenamento em registry; não é necessária nenhuma permissão de
registry ou de metadados de artefatos. Uma falha na atestação interrompe o build. A preparação local
não cria atestações.

A proveniência identifica o workflow disparado a partir de `main`. A identidade da origem dele pode
diferir da tag selecionada que sofreu checkout durante o job. As notas do release registram o SHA da
origem marcada. Revise as duas identidades antes da publicação. As atestações estabelecem a
proveniência dos artefatos, não a compatibilidade com o host nem a segurança do código. A verificação
deve identificar o workflow de assinatura em `refs/heads/main` e o digest do ZIP baixado. Compare o SHA
marcado registrado com a tag resolvida pelo job de build. A identidade do workflow, por si só, não
verifica esse mapeamento de tag.

Um job de rascunho separado recebe os artefatos, verifica seus checksums, confere novamente a identidade
da tag e cria um rascunho com permissão de escrita em contents. A criação de um release duplicado falha
sem substituir os ativos existentes. Nenhum dos dois jobs cria tags ou publica releases.

## Aceitação e procedimento de release

1. O design e a implementação #136/#137 já passaram por merge, e a #124 está concluída.
2. O primeiro release publicado é a [v0.1.0](https://github.com/google/elephant-goldfish-model/releases/tag/v0.1.0).
3. Mantenha aberta, na #60, a verificação de artefatos exatos nos hosts restantes.
4. Selecione a versão e o commit revisados. Regenere o conteúdo empacotado e valide todas as alterações
   de runtime incluídas antes de um mantenedor criar a tag.
5. Dispare o workflow. Inspecione os dois arquivos, os checksums e a identidade da origem. Verifique cada
   ZIP com `gh attestation verify FILE --repo google/elephant-goldfish-model`. Exija o workflow de
   assinatura `.github/workflows/release.yml` a partir de `main`.
6. Conclua [o procedimento de verificação de bundle exato na #60](https://github.com/google/elephant-goldfish-model/issues/60)
   para cada host declarado, usando estes artefatos exatos. Registre a identidade dos arquivos
   instalados, as versões do host e do modelo, a data e os resultados separados de instalação, workflow
   e isolamento. A conclusão exige instalação limpa, identidade do artefato pretendido e resultados de
   workflow e isolamento compatíveis com o suporte. Preserve qualquer resultado parcial de host.
7. Revise as notas finais do release e publique manualmente. A aprovação no diretório continua separada
   da publicação do release.

Teste divergência de versão, tags e IDs de origem malformados, conteúdo dos arquivos, checksums, recusa
de sobrescrita e atualidade do conteúdo gerado. Faça o lint do workflow e valide seu primeiro disparo real
antes de aceitar a preparação do release como concluída.

Reutilize evidências históricas de host apenas com uma explicação explícita de sua aplicabilidade. Não
apresente resultados antigos de candidatos como aprovações novas de artefatos. Mantenha o suporte à nuvem
parcial enquanto #105 e #106 tiverem lacunas de evidência.

## Tratamento de falhas e alternativas

Deixe um candidato com falha ou não verificado sem publicação. Novas tentativas de build usam um diretório
de saída local novo. Não substitua um arquivo publicado nem mova sua tag; prepare uma versão corrigida.

Releases montados à mão podem omitir a validação ou a identidade da origem. A publicação automática
eliminaria a revisão final de evidências. Um rascunho validado preserva essa revisão sem duplicar o
construtor de pacotes.

Este rascunho não estabelece a aprovação dos mantenedores nem alega uma execução de revisão de design
do EGM. A issue permanece aberta até que o workflow de release seja validado.
