# Releases versionados

A versão canônica é o campo `version` do `plugin.json`. Todo manifesto de host que declare uma
versão do EGM deve correspondê-la, incluindo adaptadores experimentais como o Cursor, quando
presentes. Catálogos de marketplace sem campo de versão não precisam dele. A sincronização de
versões não adiciona um host ao suporte de release; outros adaptadores de host ainda precisam de
empacotamento e verificação explícitos.

Enquanto o EGM estiver na versão anterior a 1.0, use incrementos de patch para correções
compatíveis e incrementos de minor para funcionalidades ou mudanças incompatíveis de fluxo de
trabalho. Explique as quebras de compatibilidade nas notas de release. A versão 1.0 exige um
contrato estável para nomes de skills, parâmetros, caminhos de saída e formatos de relatório.
Não altere artefatos publicados sob a mesma tag.

## Preparar um candidato

1. Atualize `plugin.json` e todos os manifestos de host (`.claude-plugin/plugin.json`,
   `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json` e `.plugin/plugin.json`) para a
   mesma versão em um pull request (PR) revisado. `scripts/prepare_release.py` rejeita uma tag
   quando qualquer um deles difere.
2. Execute `pytest tests/unit`. Inclua quaisquer notas de migração no PR.
3. Uma mudança de versão em `plugin.json` na `main` inicia **Prepare draft release**. Ele testa
   e empacota esse commit antes de criar uma tag anotada `vMAJOR.MINOR.PATCH`. Uma tag existente
   deve apontar para o mesmo commit.
4. Para preparar um rascunho manualmente, crie e envie uma tag anotada em um commit revisado da
   `main` e, em seguida, dispare **Prepare draft release** a partir da `main` com essa tag.
   Nunca mova uma tag de release existente.
5. Revise os dois ZIPs de runtime do rascunho, o `SHA256SUMS`, o bundle de proveniência
   (`egm-vMAJOR.MINOR.PATCH.intoto.jsonl`) e o commit de origem. Verifique as duas atestações dos
   ZIPs conforme descrito abaixo. Substitua as notas de espaço reservado por mudanças, detalhes de
   compatibilidade/migração e a evidência exata de verificação dos artefatos nos hosts. Hosts não
   verificados continuam não verificados.
6. Publique o rascunho manualmente somente após a revisão. A publicação no diretório é separada.

O workflow cria rascunhos e deixa a publicação a cargo de um mantenedor. Ele não sobrescreve
releases nem executa testes pagos em ambiente real. Uma tentativa duplicada de release falha em
vez de substituir um release existente. Corrija um build com falha antes de criar uma nova versão
candidata.
Para a preparação local, use um diretório de saída novo:

```sh
python scripts/prepare_release.py --tag v0.1.0 --commit "$(git rev-parse HEAD)" --output /tmp/egm-0.1.0-candidate
```

O comando local verifica as versões dos manifestos e gera os artefatos. Ele não verifica o SHA
de origem informado pelo chamador, a ancestralidade da tag Git nem os testes. Essas verificações
pertencem ao workflow. Publique somente candidatos gerados pelo workflow, após verificações
exatas dos artefatos. Builds locais continuam sendo candidatos de diagnóstico. A verificação
exata do bundle instalado continua acompanhada na
[#60](https://github.com/google/elephant-goldfish-model/issues/60).

## Verificar downloads

Baixe os dois ZIPs, o `SHA256SUMS` e o bundle de proveniência para um único diretório. Com a
GitHub CLI instalada, execute estes comandos a partir desse diretório:

```sh
sha256sum -c SHA256SUMS
for archive in egm-claude-*.zip egm-openai-*.zip; do
  gh attestation verify "$archive" --repo google/elephant-goldfish-model \
    --signer-workflow google/elephant-goldfish-model/.github/workflows/release.yml \
    --source-ref refs/heads/main || exit 1
done
```

O workflow assina os dois digests dos ZIPs e armazena a proveniência no GitHub antes de criar o
rascunho. A mesma atestação é anexada ao release como `egm-<tag>.intoto.jsonl`. Ela não aparece
em `SHA256SUMS`. Para verificar um ZIP contra esse bundle baixado, passe-o com `--bundle`:

```sh
gh attestation verify egm-claude-0.1.2.zip --repo google/elephant-goldfish-model \
  --bundle egm-v0.1.2.intoto.jsonl
```

Acrescente as mesmas flags `--signer-workflow` e `--source-ref` mostradas acima.

Uma falha na assinatura bloqueia a criação do rascunho. A preparação local não cria atestações.
O job de build usa `id-token: write` para solicitar um certificado de assinatura e
`attestations: write` para armazenar o resultado. Ele não pode gravar releases.

A proveniência identifica a execução do workflow a partir da `main`. O código de origem marcado,
que foi feito checkout durante essa execução, pode ser um commit diferente. Confira as notas de
release quanto a esse SHA de origem e inspecione a execução do workflow antes da publicação.
Atestações não comprovam suporte de host nem provam que o código é seguro.
