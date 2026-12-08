# SynthWave '84 — a theme for [Ghostty](https://ghostty.org)

Neon pink and cyan over a purple dusk: a port of Robb Owen's
[SynthWave '84](https://github.com/robb0wen/synthwave-vscode) VS Code theme
for your terminal.

![A shell using the SynthWave '84 palette](screenshots/ghostty.png)

<sub>`git log`, `git diff`, all 16 colors and `ls`, rendered with
[VHS](https://github.com/charmbracelet/vhs) using this theme's palette.</sub>

It pairs with a theme for the [herdr](https://herdr.dev) workspace manager,
so the panes and the chrome around them share one palette:
[herdr-synthwave-84](https://github.com/sntxrr/herdr-synthwave-84).

## Install

### One line

```sh
curl -fsSL https://raw.githubusercontent.com/sntxrr/ghostty-synthwave-84/main/install.sh | bash
```

The installer writes the theme to `~/.config/ghostty/themes/synthwave-84`,
backs up your Ghostty config next to itself, and sets
`theme = synthwave-84`, replacing an existing `theme =` line if there is
one. Then reload Ghostty: **`⌘⇧,`** on macOS, **`Ctrl+Shift+,`**
elsewhere.

Add `--dry-run` to see what it would touch, or `--theme-only` to install the
file and leave your config alone.

### By hand

1. Save [`themes/synthwave-84`](themes/synthwave-84) to
   `~/.config/ghostty/themes/synthwave-84`. This is the only directory
   Ghostty searches for user themes, on macOS too, even if your config lives
   in `~/Library/Application Support/com.mitchellh.ghostty/`.
2. Add `theme = synthwave-84` to your Ghostty config.
3. Reload.

### Light and dark

SynthWave '84 is dark-only, so pair it with a light theme:

```
theme = light:Catppuccin Latte,dark:synthwave-84
```

## Uninstall

Remove the `theme = synthwave-84` line (or restore the backup the installer
wrote), delete `~/.config/ghostty/themes/synthwave-84`, and reload.

## Palette

![SynthWave '84 palette](screenshots/palette.svg)

| slot | normal | bright |
|---|---|---|
| black | `#171520` | `#848bbd` |
| red | `#fe4450` | `#fe4450` |
| green | `#72f1b8` | `#09f7a0` |
| yellow | `#f3e70f` | `#fede5d` |
| blue | `#2ee2fa` | `#2ee2fa` |
| magenta | `#ff7edb` | `#ff7edb` |
| cyan | `#03edf9` | `#36f9f6` |
| white | `#b6b1b1` | `#ffffff` |

| | |
|---|---|
| background | `#262335` |
| foreground | `#ffffff` |
| cursor | `#f97e72` on `#241b2f` |
| selection | `#ffffff` on `#413e4e` |
| split divider | `#495495` |

The red, green, yellow, magenta and cyan slots, the foreground and the
selection are the original's own `terminal.*` colors. Where the original
leaves a slot out or doubles it up, the gap is filled from its editor
palette:

- **black** is the activity bar (`#171520`), and **bright black** is the
  comment purple (`#848bbd`), which most tools use for dim text.
- **blue** is the original's type color (`#2ee2fa`). The original maps blue
  to the same color as cyan.
- **bright green** is the original's `#09f7a0`, and **white** is its
  punctuation gray.
- the **cursor** is the editor's sunset orange.

## Notes

- Tested on Ghostty 1.3. Any 1.x release with the `theme` option should work.
- Unofficial. The SynthWave '84 palette is © Robb Owen, MIT licensed. This
  port is also MIT licensed.
