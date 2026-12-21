# g-ametrine

A personal fork of [Ametrine](https://github.com/abhaymettu/obsidian-ametrine) by [Abhay Mettu](https://abhaymettu.com) with polished Markdown and Obsidian Bases table styling.

> **Credit:** All core design, glass architecture, presets, and theme craftsmanship belong to [Abhay Mettu](https://abhaymettu.com) and upstream [abhaymettu/obsidian-ametrine](https://github.com/abhaymettu/obsidian-ametrine). This fork exists to refine Markdown and Bases tables while coexisting side by side with the community theme.

A smoked-glass theme for Obsidian. On macOS your desktop shows through the whole window, scrolling stays smooth, and the glass takes any tint you pick.

![Ametrine on macOS: a note beside a Canvas board, with the desktop showing through](screenshot.png)

## What's different in this fork

- **Coexists with community Ametrine:** Named `g-ametrine` in `manifest.json` so you can keep the upstream community theme installed and switch freely, while keeping the `ametrine` Style Settings ID so your presets and sliders carry over automatically.
- **Unified Markdown tables (Reading View + Live Preview):** Consistent `1px` hairline framing, `--radius-m` corners (corner-cell rounding in Live Preview so selection rings never clip), matched `8px 12px` cell padding, `1.45` line-height, stronger header hierarchy and divider contrast, subtle even-row striping, and no accidental hover flash on non-interactive headers.
- **Desktop Light translucent glass polish:** Specular white edge (`--am-rim`) and lifted frosted surface on macOS Light translucent windows so tables stay crisp over dark system vibrancy without changing iPad/mobile.
- **Obsidian Bases table polish:** Clears Obsidian's opaque `.bases-tbody` slab in translucent mode, keeps sticky `.bases-thead` legible over scrolling rows without using `backdrop-filter`, fixes `--bases-embed-radius`, removes vertical spreadsheet lines (`0px`), raises rows to `34px`, aligns `12px` padding across headers/cells/inputs, highlights active sort chevrons, and refines grouped headings, summary cells, and active/disabled cell states.

## Features

- **macOS Liquid Glass translucency.** Sidebars, tabs, headers and notes share one translucent surface. Turn on **Translucent window** under Settings -> Appearance.
- **Smooth while translucent.** No blur filter runs on the translucent window, so text never ghosts and scrolling never lags.
- **Eight glass atmospheres.** Ametrine Violet (Custom), Crystal Clear, Smoked Obsidian, Midnight Sapphire, Emerald Dusk, Espresso Amber, Rose Quartz, and Glacier Frost, with independent opacity and darkness sliders plus live preview inside Settings.
- **Colour-blind safe.** Okabe-Ito accents on callouts, tags, tasks, graph and Canvas, and every state also carries a shape or an underline.
- **Dark and light.** Smoked violet glass in dark mode, pearl glass in light mode.
- **Alternate checkboxes.** `[/]` `[-]` `[>]` `[<]` `[?]` `[!]` `[*]` `[i]`, each with its own icon.
- **Helper classes.** `wide`, `max`, `table-max`, and `cards`, which turns a Dataview table into tiles. Same names as Minimal, so notes keep working if you switch.
- **Everything styled.** Bases, Canvas, Graph view, Properties, Settings, search, command palette and mobile. Follows reduced motion, reduced transparency and increased contrast.

## Preview

### Dark glass

![Math, a table, callouts and alternate checkboxes in dark glass](docs/preview/01-dark-glass.png)

### Light glass

![Light mode with a note beside a Bases card view](docs/preview/02-light-glass.png)

### Presets and Style Settings

![Style Settings panel alongside Emerald Dusk, Crimson Ember, and Glacier Frost light across four glass transparency levels](docs/preview/03-tints-style-settings.png)

### Graph and cards

![Graph view with colour groups beside a Dataview table shown as cards](docs/preview/04-canvas-graph-cards.png)

### Command palette

![Command palette in Ametrine](docs/06-palette-dark.png)

## Install

1. Clone this fork and run the installer against your vault:
   ```bash
   git clone https://github.com/hanswug/obsidian-ametrine.git
   cd obsidian-ametrine
   ./install.sh --vault "/path/to/your/vault" --activate
   ```
   Or copy `manifest.json` and `theme.css` manually into `<vault>/.obsidian/themes/g-ametrine/`.
2. Select **g-ametrine** under **Settings -> Appearance -> Themes** (you can keep community **Ametrine** installed alongside it).
3. On macOS, turn on **Translucent window** in the same Appearance tab.

## Customize

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to adjust Ametrine inside Obsidian:

| Setting | Options |
|---|---|
| Glass preset | Ametrine Violet (Custom), Crystal Clear, Smoked Obsidian, Midnight Sapphire, Emerald Dusk, Espresso Amber, Rose Quartz, Glacier Frost |
| Glass opacity | 0 (crystal clear) to 0.8 (heavy frost), default 0.35 |
| Glass darkness | 0 (luminous crystal) to 1 (dark smoked glass), default 0.45 |
| Custom tint | Any colour (used with Ametrine Violet, driving surfaces, hovers, tags and selection) |
| Accent | Ice blue (default), Soft lilac, Warm amber, or your Obsidian accent colour |
| Text font | Sans, Serif, Editorial (serif headings) |
| Line width | 560 to 1000 px (default 740 px) |
| Line height | 1.4 to 1.9 |

Add a helper class to a note through the `cssclasses` property:

```yaml
---
cssclasses:
  - cards
---
```

## Credits & License

Originally created by [Abhay Mettu](https://abhaymettu.com) ([abhaymettu/obsidian-ametrine](https://github.com/abhaymettu/obsidian-ametrine)).

MIT.
