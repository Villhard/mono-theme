# mono-theme

Единый генератор монохромной темы для терминала и редакторов на macOS. Все цвета задаются в одном файле — `palette.toml`.

## Поддерживаемые цели

- **Ghostty** (`~/.config/ghostty/themes/mono-{light,dark}`, генерируются только на macOS)
- **bat** (`~/.config/bat/themes/mono-{light,dark}.tmTheme`)
- **Neovim** (`~/.config/nvim/colors/mono.lua`, обновляется на месте, если файл существует)
- **Obsidian** (`~/Documents/notes/.obsidian/snippets/mono.css` и таблицы палитры, обновляются на месте, если файлы существуют)

## Использование

Сгенерировать темы для всех доступных целей из `palette.toml`:

```bash
python3 ~/.config/mono-theme/mono.py
```

Проверить контрастность и совпадение сгенерированных файлов с палитрой (ничего не записывает):

```bash
python3 ~/.config/mono-theme/mono.py --check
```

Посмотреть результат без изменения реальных файлов:

```bash
python3 ~/.config/mono-theme/mono.py --out /tmp/mono-preview
```

## Файлы

- `palette.toml` — единственный источник правды для светлой и тёмной палитр
- `mono.py` — генератор и проверка контрастности (стандартная библиотека Python 3, без внешних зависимостей)
