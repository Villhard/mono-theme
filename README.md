# mono-theme

Единый генератор Mono для терминала, редакторов и Ting на macOS. Все цвета задаются в `palette.toml`.

## Поддерживаемые цели

- **Ghostty** (`~/.config/ghostty/themes/mono-{light,dark}`, генерируются только на macOS)
- **bat** (`~/.config/bat/themes/mono-{light,dark}.tmTheme`)
- **Neovim** (`~/.config/nvim/colors/mono.lua`, обновляется на месте, если файл существует)
- **Obsidian** (`~/Documents/notes/.obsidian/snippets/mono.css` и таблицы палитры, обновляются на месте, если файлы существуют)
- **Ting** (только на macOS при наличии `~/.config/ting/config.json`). Генератор задаёт `appearance = "system"` и обе палитры `theme`. Ting подхватывает их без перезапуска.
- **bb** (при наличии `~/.bb`). Генерирует `~/.bb/theme/mono/theme.css` (палитра, ANSI, шрифты JetBrains Mono без лигатур и масштаб типографики) и подсветку кода `pierre-{light,dark}.json`. Активируется через `bb theme set mono`.
- **T3 Code** (при наличии `~/.t3/userdata`). Генерирует `~/.t3/userdata/themes/mono.json` со светлой и тёмной палитрами; активируется полем `defaultTheme = "mono"` в `~/.t3/userdata/settings.json`.

## Использование

Сгенерировать темы для всех доступных целей из `palette.toml`:

```bash
python3 ~/.config/mono-theme/mono.py
```

Проверить контрастность и совпадение сгенерированных файлов с палитрой (ничего не записывает):

```bash
python3 ~/.config/mono-theme/mono.py --check
```

При обновлении окружения через chezmoi используется `--skip-vault`. С этим флагом генератор и проверка пропускают CSS Obsidian и таблицы палитры в заметках. Обычный ручной запуск по-прежнему включает их.

Посмотреть результат без изменения реальных файлов:

```bash
python3 ~/.config/mono-theme/mono.py --out /tmp/mono-preview
```

Для Ting в каталог предпросмотра попадают только `appearance` и `theme`. Этот фрагмент нельзя подставлять вместо всего конфига.

## Файлы

- `palette.toml` — единственный источник правды для светлой и тёмной палитр
- `mono.py` — генератор и проверка контрастности (стандартная библиотека Python 3, без внешних зависимостей)
