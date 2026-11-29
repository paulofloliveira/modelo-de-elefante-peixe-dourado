# Pacotes para diretórios

Gere uma pasta de runtime e um ZIP usando apenas a biblioteca padrão do Python:

```sh
python3 scripts/pack_plugin.py --target claude --output /tmp/egm-release
python3 scripts/pack_plugin.py --target openai --output /tmp/egm-release
```

A saída contém `egm-claude/` e `egm-claude.zip`, ou `egm-openai/` e `egm-openai.zip`.
Saídas já existentes são recusadas. A ordem das entradas do ZIP, os timestamps e as
permissões são fixos; entradas idênticas produzem arquivos idênticos no mesmo runtime
Python/zlib.

A lista de permissões inclui instruções e referências das skills, personas, padrões, guias
de runtime, manifestos e ícones. Ela exclui o site, os testes, os fluxos de trabalho, os
catálogos do marketplace, os hooks e as ferramentas de build. O Claude mantém seus
adaptadores nativos de agente; o OpenAI exclui os componentes do Claude. Os arquivos de
runtime não são executáveis. Caminhos de runtime com symlink e referências de manifesto
que escapam do diretório são rejeitados. As instruções para contribuidores, a política de
IA e o template de PR em Markdown são excluídos. A documentação de runtime aponta para as
cópias no repositório. Nenhuma configuração de fluxo de trabalho é incluída. A lista de
guias de runtime é explícita. Novos guias de host não entram nesses arquivos até que seus
requisitos de pacote sejam revisados.

Não faça commit do runtime gerado nem dos ZIPs na `main`. O catálogo do marketplace do
Claude é instalado a partir da raiz do repositório, então uma segunda cópia adicionaria um
manifesto aninhado do Claude que o Cowork rejeita. Para o diretório da Anthropic, o portal
lê um repositório, um caminho de plugin e uma branch rastreada. Ele não aceita ZIP. Publique
o runtime em uma branch gerada, conforme descrito em
[Distribuição do Claude por branch de release](../../../docs/designs/claude_release_branch_distribution.md),
antes de enviar.
Para o OpenAI, envie `egm-openai.zip`. A saída do build, por si só, não comprova a
instalação, o suporte a fluxos de trabalho nem a aprovação no diretório.
