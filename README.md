# NEXUS v2

A compact, daily-driver [WezTerm](https://wezfurlong.org/wezterm/) config: one Lua file, two color schemes, no subprocesses in the status bar and no network plugins.

![preview](preview/acats.png)

Old setup is kept as `wezterm.classic.lua` (with `colors/dank-theme.toml`).

## Install

```bash
rm -f ~/.config/wezterm/lua # leftover symlink from the old modular v2
ln -sf "$PWD/wezterm.lua" ~/.config/wezterm/wezterm.lua
ln -sfn "$PWD/colors" ~/.config/wezterm/colors
```

Edit the options at the top of `wezterm.lua` (`shell`, `font`, `theme`, coordinates). Restart or `LDR L` to apply.

## Why WezTerm

- One config language (Lua) for keys, tabs, panes and appearance — no plugin manager needed for the small stuff.
- Live config reload and per-window overrides make theme experiments safe.
- True GPU rendering, ligature control and image/gradient backgrounds while staying quiet on CPU.
- Works across macOS, Linux and Windows with the same muscle memory; the leader maps cleanly onto tmux habits.

That is why it replaces the old setup: it is flexible without needing a stack of external tools.

## Themes

| Key | Scheme | Palette | Feel |
| --- | --- | --- | --- |
| `aura` | Aura Glass | `colors/aura.toml` | navy glass, cyan + lilac |
| `daylight` | Daylight Porcelain | `colors/daylight.toml` | light surface, cobalt + amber |

`theme = 'auto'` (default) follows the OS dark/light appearance. Set `latitude`/`longitude` to follow real sunrise/sunset instead. `LDR t` picks a scheme; `LDR T` flips to the other one.

Typing is intentionally untouched: **kitty keyboard protocol is off**. This fixes `/` and `§` (and other shifted/AltGr characters) on Nordic/German-style layouts. No plain key is bound; everything is behind the leader. Do a full WezTerm restart once after switching so running programs renegotiate their keyboard mode.

## Keys

Leader is **ALT + e**. Press `LDR ?` for an interactive cheat sheet — type to filter, `Enter` to run a highlighted action.

| Key | Action |
| --- | --- |
| `LDR ?` | keybinding help / launcher |
| `LDR [` | copy mode |
| `LDR :` | command palette (also has NEXUS entries) |
| `LDR t` / `LDR T` | theme picker / next theme |
| `LDR L` | reload config |
| `LDR c` | new tab |
| `LDR w` | tab navigator |
| `LDR a` | last tab |
| `LDR p` / `LDR n` | previous / next tab |
| `LDR 1`–`9` | go to tab by index |
| `LDR ,` | rename tab |
| `LDR q` | split vertical |
| `LDR W` | split horizontal |
| `LDR h/j/k/l` | focus pane |
| `LDR z` | zoom pane |
| `LDR x` | close pane (asks first) |
| `LDR r` | resize pane mode (`h/j/k/l`, arrows, `Esc`/`Enter` to exit) |
| `LDR s` | workspace launcher |
| `LDR Ctrl+a` | send `Ctrl+a` |

## What was trimmed

Removed the heavy parts of the earlier v2: six modules, git/battery status widgets, polling timer, zen mode, opacity cycling, goto/snippets/debug modes, mouse bindings and three palettes. What stays is the theme engine, a fast status line, useful tabs and the bindings above.

External plugins are not fetched. If you want one later, add it with `wezterm.plugin.require 'https://github.com/...'` at the top of the file and call its `apply(config)` — the config is deliberately small enough to stay readable.
