# Ícones compartilhados das skills

Status: Implementado. A arte canônica é compartilhada por plugins, README e site.
Autor: @n3wth. Data: 2026-10-25.

## Finalidade e escopo

Use as mesmas oito marcas de skill nos seletores de plugins, no README e em egm.dev.
A arte aprovada usa silhuetas familiares com duas faces de cor. Esta mudança substitui
a arte existente das skills; ela não altera o comportamento das skills, as permissões
dos revisores, a instalação nem o logo do Elephant-Goldfish.

## Origem e geometria

Cada `skills/egm-*/assets/icon.svg` é o ativo canônico. Mantenha os SVGs autocontidos,
com um título e um viewBox de 24 por 24. A tinta visível permanece dentro da linha-guia
(keyline) de 20 px. Correções de tamanho óptico e de posicionamento fazem parte da arte;
não normalize caixas delimitadoras nem larguras de traço individuais.

| Skill | Marca | Base / faceta |
| --- | --- | --- |
| Bootstrap | Cruz arredondada: inicializa a documentação do projeto | `#1b6ef3` / `#7cacf8` |
| Brainstorm | Lâmpada: explora ideias | `#1b6ef3` / `#7cacf8` |
| Draft | Lápis: escreve o design | `#1b6ef3` / `#7cacf8` |
| Lite | Faísca: iterações rápidas de engenharia | `#1b6ef3` / `#e86e00` |
| Resolve | Marca de verificação: trata os achados da revisão | `#1b6ef3` / `#7cacf8` |
| Drift report | Metades encostadas e deslocadas: documentação e código divergem | `#e86e00` / `#ff8d41` |
| Review | Lupa: inspeciona o documento | `#e86e00` / `#ff8d41` |
| Review loop | Seta circular: repete a revisão | `#e86e00` / `#ff8d41` |

## Consumidores

- Os metadados do Codex continuam apontando os dois campos de ícone para `./assets/icon.svg`.
  Seu `brand_color` corresponde à cor base do ícone. A renderização é controlada pelo host;
  a validação dos metadados não verifica a interface de seleção.
- Os dois pacotes de runtime incluem os arquivos canônicos pelo
  [construtor de pacotes](../../../../scripts/pack_plugin.py) existente. Não edite as cópias
  geradas de forma independente. As palavras-chave de cor dos revisores do Claude e o logo
  em nível de plugin permanecem inalterados.
- O README da raiz referencia diretamente os caminhos canônicos. Esses caminhos relativos
  também são resolvidos dentro dos pacotes de runtime gerados.
- O `site/src/components/SkillIcon.astro` do site importa esses SVGs em tempo de build e os
  marca como decorativos ao lado dos rótulos adjacentes.

## Verificação e lançamento

Verifique as cores dos metadados, a estrutura dos SVGs, a igualdade byte a byte do runtime e a
inclusão das imagens no README. A integração com o site recebe suas próprias verificações de
build e visuais. As oito marcas devem permanecer legíveis ao lado dos rótulos.

A arte compartilhada e o PR #136 de empacotamento de runtime já passaram por merge. As verificações
de arte e de metadados não estabelecem suporte a fluxos de trabalho nativos em hosts.
