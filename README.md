# Pokémon Black and White PT-BR

**Unofficial.** Pokémon Black and Pokémon White in Brazilian Portuguese, as a mod for
[eidos](https://github.com/Project-Holon/eidos).

*Português: tradução não oficial do Pokémon Black e do White para o português do Brasil. Instale pelo menu **MODS** da tela inicial
do eidos, ou pelo launcher.*

## What the mod changes

- The story and every field dialogue, battle messages, menus, the Pokédex, descriptions, the credits and the Musical's
  titles.
- Move names, species articles, Abilities, items, places, Ribbons, Trainer classes, and Easy Chat words (see
  [Official sources](#official-sources)).
- eidos's own menus and settings.
- Pictures with translated text, from Elite dos Quatro Traduções' fan translation.

Pokémon species names and most human character names keep their official English forms, matching Pokémon GO's Brazilian
Portuguese localization.

## Official sources

Pokémon Black and White never had an official Brazilian Portuguese version. Where an official Brazilian text exists, the
mod uses it as its base:

- **Pokémon GO** (Niantic, The Pokémon Company): 248 of the 559 move names, plus official item, Berry, and type names
  (*Venenoso*, *Terrestre*, etc.), and terms such as PS (HP), Ataque, Defesa, Ginásio, Insígnia and Supereficaz.
  They were read from the game's own Brazilian Portuguese texts, as archived by
  [PokeMiners/pogo_assets](https://github.com/PokeMiners/pogo_assets/tree/master/Texts).
- The remaining moves, Abilities, items, locations, Ribbons, Easy Chat entries, and UI terms were written for this mod
  in a consistent Nintendo-style Brazilian Portuguese localization (using *Terrestre* and *Venenoso* in text, keeping
  *Terra* and *Veneno* only in the compact type tags `2/199` and `ui_text.txt` where *Terrestre* does not fit).

Everything else, the story and dialogue included, is this mod's own translation.

*Português: localização completa em estilo oficial Nintendo para o português do Brasil, usando como base os nomes oficiais
do Pokémon GO em PT-BR (tipos, golpes, frutas, itens e termos de batalha). Tipos usam Terrestre e Venenoso no texto; apenas
as etiquetas curtas de tipo (`2/199` e `ui_text.txt`) mantêm Terra e Veneno por limite de largura.*

## Needs

- eidos and Pokémon Black or Pokémon White. The translation was made from the English version, and tested only with it.
  The two games share the text paths this mod overrides, so one mod serves both.
- eidos cannot choose a different mod file by game version. The translated pictures use Black's files at the three
  paths where the Black and White conversions differ, and include White-only files at paths Black does not use. This
  keeps one mod available for both games; a White screen that uses one of those shared paths may show the Black variant.
- Tested with eidos 0.3.0. White was run only through the opening.

## Known limits

- A few long lines can be cut off at the edge of their box.
- The translation was made with AI tools, then checked by scripts (control codes, line breaks, glyphs, line width) and
  partly by hand. Expect some odd sentences; reports are welcome in the issues.

## Installed by hand before?

Remove the old `ptbr` folder from the profile's `mods` folder, so the translation is not loaded twice.

## Source

The translation tables and the tools that build these files are in
[lucasliet/eidos](https://github.com/lucasliet/eidos/tree/feature/switch-port/tools/ptbr). `mod/` holds their output.

## Asset credits

The translated pictures are by **Elite dos Quatro Traduções**, from
[Pokémon Versão Preta](https://e4t.com.br/downloads/arquivo/19-pokemon-versao-preta/) and the
[project information page](https://e4t.com.br/projetos/projeto-preto-branco/informacoes-projeto-pokemon-preto-branco/).
They are used under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt_BR). The E4T team credits
are kept here rather than in the picture assets or in `mod/a/0/0/2/177.msg` (which preserves the original game staff roll).

## License

The mod's own work is under the MIT License ([LICENSE](LICENSE)). It does not cover the game, its text, or the translated
pictures by E4T (see [Asset credits](#asset-credits)). Pokémon is a trademark of Nintendo, Creatures Inc. and GAME FREAK
inc.; this project is not affiliated with or endorsed by them. No ROM and no original game file is included.
