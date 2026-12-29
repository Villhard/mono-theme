# mono-theme

Single-source monochrome theme generator for macOS terminal and editor tools. All colors live in `palette.toml`.

## Targets

- **Ghostty** (`~/.config/ghostty/themes/mono-{light,dark}`)
- **bat** (`~/.config/bat/themes/mono-{light,dark}.tmTheme`)
- **Neovim** (`~/.config/nvim/colors/mono.lua`, updated in place if present)
- **Obsidian** (`~/Documents/notes/.obsidian/snippets/mono.css` and palette tables, updated in place if present)

## Usage

Generate all present targets from `palette.toml`:

```bash
python3 ~/.config/mono-theme/mono.py
```

Check contrast rules and verify that generated files match `palette.toml` (read-only):

```bash
python3 ~/.config/mono-theme/mono.py --check
```

Preview generated output without modifying real files:

```bash
python3 ~/.config/mono-theme/mono.py --out /tmp/mono-preview
```

## Files

- `palette.toml` — single source of truth for light and dark palettes
- `mono.py` — generator and contrast checker (standard library Python 3, no external dependencies)
