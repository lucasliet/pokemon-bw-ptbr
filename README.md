# Pokémon Black and White PT-BR

> **Superseded.** For Pokémon Black, use [lucasliet/versao-preta](https://github.com/lucasliet/versao-preta): the
> translation by Elite dos Quatro Traduções, with this mod's translation of eidos's own interface. This repository is kept
> as the source of those interface words and is no longer updated.

**Unofficial.** Pokémon Black and Pokémon White in Brazilian Portuguese, as a mod for
[eidos](https://github.com/Project-Holon/eidos).

*Português: tradução não oficial do Pokémon Black e do White para o português do Brasil. Instale pelo menu **MODS** da tela inicial
do eidos, ou pelo launcher.*

## What the mod changes

- The story and every field dialogue, battle messages, menus, the Pokédex, descriptions, the credits and the Musical's
  titles.
- Move names (see [Official sources](#official-sources)).
- eidos's own menus and settings.

Species, people, places, Abilities and items keep their English names. Pictures that contain text are not changed.

## Official sources

Pokémon Black and White never had an official Brazilian Portuguese version. Where an official Brazilian text exists, the
mod uses it as its base:

- **Pokémon GO** (Niantic, The Pokémon Company): 248 of the 559 move names are the official Brazilian names, unchanged.
  They were read from the game's own Brazilian Portuguese texts, as archived by
  [PokeMiners/pogo_assets](https://github.com/PokeMiners/pogo_assets/tree/master/Texts).
- The other 311 moves have no name there. Their names were written for this mod with the same vocabulary (Punch = Soco,
  Beam = Raio, Fang = Presa).
- 15 of the 17 type names are the ones in Pokémon GO, and so are terms such as PS (HP), Ataque, Defesa, Ginásio,
  Insígnia and Supereficaz.
- Poison and Ground differ on purpose: *Terrestre*, the name in Pokémon GO, does not fit eidos's type tag. Ground is
  *Terra* here, and Poison is *Veneno* instead of *Venenoso* to match it.

Everything else, the story and dialogue included, is this mod's own translation.

*Português: 248 nomes de golpes são os oficiais do Pokémon GO em português do Brasil; os outros 311 foram criados para
este mod seguindo o mesmo vocabulário. Os tipos Terra e Veneno diferem do GO (Terrestre e Venenoso) porque "Terrestre" não cabe na
etiqueta de tipo do eidos; Veneno acompanha por consistência.*

## Needs

- eidos and Pokémon Black or Pokémon White. The translation was made from the English version, and tested only with it.
  The two English games hold the same text files, so one mod serves both.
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

## License

The mod's own work is under the MIT License ([LICENSE](LICENSE)). It does not cover the game or its text. Pokémon is a
trademark of Nintendo, Creatures Inc. and GAME FREAK inc.; this project is not affiliated with or endorsed by them.
No ROM and no original game file is included.
