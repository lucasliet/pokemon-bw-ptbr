# Pokémon Black and White PT-BR

**Não oficial.** Tradução de **Pokémon Black** e **Pokémon White** para o português do Brasil, em formato de mod para o [eidos](https://github.com/Project-Holon/eidos).

Instale pelo menu **MODS** da tela inicial do eidos, pelo launcher, ou baixando o `.zip` de instalação manual na aba [Releases](https://github.com/lucasliet/pokemon-bw-ptbr/releases).

## Objetivo

O objetivo deste projeto é oferecer uma experiência o mais próxima possível de uma **localização oficial da Nintendo / The Pokémon Company para o português do Brasil** — natural, consistente e fiel às convenções adotadas em jogos e produtos oficiais no país.

Como Pokémon Black e White nunca tiveram tradução oficial em português, o mod adota como referência terminológica os textos oficiais do **Pokémon GO em PT-BR** (arquivados em [PokeMiners/pogo_assets](https://github.com/PokeMiners/pogo_assets/tree/master/Texts)):

- **248 dos 559 nomes de golpes**, além de nomes oficiais de frutas, itens, tipos (*Terrestre*, *Venenoso*, etc.) e termos de batalha (*PS*, *Ataque*, *Defesa*, *Ginásio*, *Insígnia*, *Supereficaz*).
- Os demais golpes, habilidades, itens, locais, fitas, expressões do Easy Chat e rótulos de interface seguem o mesmo padrão de estilo oficial em português brasileiro.
- Os tipos usam *Terrestre* e *Venenoso* no texto corrido; apenas nas etiquetas curtas (`a/0/0/2/199.msg` e `ui_text.txt`) ficam *Terra* e *Veneno* por limite de espaço.
- Espécies de Pokémon e a maioria dos nomes de personagens mantêm as formas oficiais em inglês, seguindo o padrão do Pokémon GO no Brasil.
- *Pokémon Black* e *Pokémon White* aparecem como *Pokémon Preto* e *Pokémon Branco*; os títulos clássicos citados em menus (*Diamond*, *Pearl*, *Platinum*, *HeartGold*, *SoulSilver*) e recursos do DS (*Poké Transfer*, *DS Download Play*) ficam no original.
- Datas seguem o formato brasileiro (`DD/MM/AAAA`), com aspas tipográficas (`“...”`) e revisão para funcionar bem na interface do eidos (ex.: *REMÉDIOS* e *FRUTAS* nas abas da mochila e *TO* na ficha do Pokémon).

## O que o mod traduz

- Toda a história, diálogos de campo, mensagens de batalha, menus, Pokédex, descrições, títulos dos Musicais e os créditos originais do jogo (com apenas *Entralink* traduzido para *Conectamundos* em `a/0/0/2/177.msg`).
- Nomes de golpes, habilidades, itens (com artigos e plurais), locais, fitas, classes de treinadores, artigos de espécies e expressões do Easy Chat (`a/0/0/2/100..125`).
- A interface do próprio eidos (`ui_text.txt`, com 1.844 rótulos).
- Imagens com texto traduzido (títulos, botões e menus gráficos), reaproveitadas da tradução da **Elite dos Quatro Traduções**.

## Diferença em relação à tradução da Elite dos Quatro (Versão Preta)

Este projeto **não é uma cópia** da [Pokémon Versão Preta](https://github.com/lucasliet/versao-preta) (conversão da tradução da Elite dos Quatro Traduções para o eidos). São dois mods distintos com propostas diferentes:

- **O que reaproveitamos da E4T:** apenas os **298 arquivos gráficos traduzidos** (295 de Pokémon Black + 3 exclusivos de Pokémon White), sem telas de créditos embutidas da E4T. Todo o texto e a interface deste mod são independentes.
- **O que este mod faz a mais ou diferente:**
  - **Suporte a Pokémon Black *e* Pokémon White** em um único mod (a Versão Preta da E4T é apenas para Pokémon Black).
  - **Direção editorial própria**, voltada ao padrão oficial Nintendo / Pokémon GO em PT-BR, com revisão de gênero, artigos, plurais e consistência entre menus, diálogos e programas de TV (a Versão Preta da E4T foi escrita pensando apenas no protagonista masculino).
  - **21 bancos de texto adicionais em `a/0/0/2`** não alterados pela E4T (como saudações com ícones e listas regionais), além de **26 entradas a mais modificadas nos diálogos de campo (`a/0/0/3`)**: `6.585` entradas diferentes do inglês contra `6.559` na E4T.
  - **Interface adaptada ao eidos**, com rótulos ajustados para caber nas telas modernas sem vazar das bordas (como *REMÉDIOS* em vez de *MEDICAMENTOS*, *FRUTAS* em vez de *BAGAS* e *TO* na ficha do Pokémon).
  - **Preservação dos bancos originais de idioma estrangeiro e medidas** que a E4T substitui (`246–251`, `254–255`, `257–258`, `269`, `274`) e preservação dos créditos originais da Game Freak (`a/0/0/2/177.msg`).
  - **Validação automatizada** de códigos de controle, quebras de linha, glifos da fonte e largura de texto por glifo real da ROM (0 erros de largura nas 34.499 mensagens verificadas).

*Nota de transparência:* nos grandes bancos de texto de Pokémon Black (`a/0/0/2`), a E4T já oferece uma cobertura muito ampla (incluindo história, golpes, habilidades, itens, Pokédex e Easy Chat). No total bruto de entradas diferentes do inglês em `a/0/0/2`, a E4T altera mais entradas (`28.132` contra `23.574` aqui) principalmente porque também modifica os 10 bancos de medidas e nomes em outros idiomas citados acima, além dos créditos e de parte do Easy Chat.

## Requisitos e compatibilidade

- **eidos** com **Pokémon Black** ou **Pokémon White** (versão em inglês).
- Os dois jogos compartilham os caminhos de texto, então um único mod atende ambos.
- Como o eidos ainda não escolhe arquivos de imagem por versão do jogo, nos 3 caminhos gráficos compartilhados em que Black e White diferem foi mantida a variante de Black, além dos 3 arquivos exclusivos de White. Em Pokémon White, alguma tela que use um desses caminhos compartilhados pode exibir a variante de Black.
- Testado com eidos 0.3.0. Pokémon White ainda não teve uma rodada completa em jogo após a última atualização.

## Como instalar

- **Pelo gerenciador de mods / launcher:** instale ou atualize diretamente pelo catálogo.
- **Manualmente:** baixe `pokemon-bw-ptbr-v1.2.0.zip` na página de [Releases](https://github.com/lucasliet/pokemon-bw-ptbr/releases) e extraia a pasta `ptbr` dentro de `profiles/Black/mods/` (ou `profiles/White/mods/`).
- Se você já tinha instalado uma pasta `ptbr` manualmente antes, apague a versão antiga antes de copiar a nova para não carregar a tradução em duplicidade.

## Limitações conhecidas

- A tradução foi produzida com auxílio de ferramentas de IA e validada por scripts (códigos de controle, quebras de linha, glifos e largura), revisões adversariais e testes visuais parciais. Caso encontre frases estranhas ou algum corte na tela, abra uma issue relatando o local e a mensagem.
- Em mensagens com variáveis dinâmicas (como nomes de Pokémon, golpes ou itens muito longos), existem 62 avisos de largura no pior caso; ainda não foi feita uma varredura dinâmica completa de todos os diálogos do jogo em runtime.

## Código-fonte e ferramentas

As tabelas de tradução e os scripts usados para gerar e validar estes arquivos estão em [lucasliet/eidos](https://github.com/lucasliet/eidos/tree/feature/switch-port/tools/ptbr). A pasta `mod/` deste repositório contém o resultado pronto para uso.

## Créditos das imagens

As imagens traduzidas são da **Elite dos Quatro Traduções**, a partir do projeto [Pokémon Versão Preta](https://e4t.com.br/downloads/arquivo/19-pokemon-versao-preta/) e da [página de informações do projeto](https://e4t.com.br/projetos/projeto-preto-branco/informacoes-projeto-pokemon-preto-branco/), reutilizadas sob a licença [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt_BR). Os créditos da equipe E4T ficam registrados aqui, e não nas imagens ou em `mod/a/0/0/2/177.msg` (que preserva os créditos originais do jogo).

## Licença

O trabalho próprio deste mod está sob a licença MIT ([LICENSE](LICENSE)). Essa licença não cobre o jogo, seus textos originais nem as imagens traduzidas da E4T (ver [Créditos das imagens](#créditos-das-imagens)). Pokémon é marca registrada da Nintendo, Creatures Inc. e GAME FREAK inc.; este projeto não é afiliado nem endossado por elas. Nenhuma ROM ou arquivo original do jogo está incluído.
