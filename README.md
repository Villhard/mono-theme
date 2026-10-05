# Mono theme

Цвета темы для всех приложений задаются в одном месте - `palette.toml`.
После правки палитры:

```bash
python3 ~/.config/mono-theme/mono.py
```

Проверка контраста и того, что файлы приложений совпадают с палитрой (ничего не пишет):

```bash
python3 ~/.config/mono-theme/mono.py --check
```

Посмотреть результат без записи в реальные файлы:

```bash
python3 ~/.config/mono-theme/mono.py --out /tmp/mono-preview
```

Спецификация (палитра, семантика кода, что генерируется и где, подвохи по приложениям,
чеклист для нового приложения): Obsidian vault, заметка `~/Documents/notes/mono-theme.md`.

Здесь лежат:

- `palette.toml` - палитра, единственный источник цветов;
- `mono.py` - генератор тем;
- `mono-theme.vsix` - расширение VS Code, собирается генератором;
- `backup/` - конфиги до перехода на тему и промежуточные копии (`*.before-*`).

## Откат

Скопировать файлы из `backup/` на место, затем:

```bash
agtermctl theme set --light "Catppuccin Latte" --dark "Catppuccin Frappe"
```

```bash
code --uninstall-extension local.mono-theme
```
