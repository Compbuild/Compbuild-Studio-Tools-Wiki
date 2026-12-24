# Languages

Compbuild Studio Tools ships translations for its editor interface. English is
the source language; everything else is a pack that sits on top of it.

## Choosing a language

**Settings → Language** in the top bar.

| Choice | What it does |
| --- | --- |
| **Auto** *(default)* | Follows Minecraft's own language setting. Change your game language and the editor follows. |
| A named language | Pins that language regardless of your game setting. |

The choice is written to `config/compbuildtools-settings.json` the moment you
change it, so it survives a crash as well as a normal quit.

## What ships today

| Language | Code |
| --- | --- |
| English | `en_us` |
| 简体中文 (Simplified Chinese) | `zh_cn` |
| Русский (Russian) | `ru_ru` |
| Español (Spanish) | `es_es` |
| Português do Brasil | `pt_br` |
| Deutsch (German) | `de_de` |
| Français (French) | `fr_fr` |

Each pack covers the tool rail, panel headings, buttons, tool settings and their
hover explanations, the live-edit HUD and the status bar. Keybind names are translated in
Minecraft's own Controls screen as well.

![The editor in German and in Simplified Chinese](https://raw.githubusercontent.com/Compbuild/Compbuild-Studio-Tools-Wiki/main/images/languages.webp)

Anything a pack does not cover simply renders in English, so a partial
translation is still perfectly usable — there are no missing-key placeholders.

## Fonts

The editor uses Minecraft's own font, which covers every language here.

## Adding or fixing a language

Translations are flat JSON files under
`assets/compbuildtools/ui_lang/<code>.json`, mapping the **English string** to
its translation:

```json
{
  "Scatter": "Dispersión",
  "Clipboard is empty.": "El portapapeles está vacío.",
  "{0} blocks. Ctrl+Z to undo.": "{0} bloques. Ctrl+Z deshace."
}
```

There are no separate translation keys to keep in sync — the English text *is*
the key. A few conveniences make the files short:

- **Numbers are placeholders.** `{0}`, `{1}`, … stand in for counts and
  coordinates in the order they appear, so one entry serves every value. You
  may reorder them in the translation.
- **Padding and trailing colons are handled.** An entry for `Height` also
  covers `Height:` and any layout spacing around it.
- **`Label: value` pairs translate in halves.** `Fill: 240 blocks. Ctrl+Z to
  undo.` is served by the `Fill` entry plus the shared
  `{0} blocks. Ctrl+Z to undo.` entry.

To add a language, copy an existing pack, translate the values, name it after
the Minecraft language code, and add that code to the picker list. To fix a
phrase in an existing language, edit its value — nothing else needs changing.
