# Инструкции для AI-агентов (Codex, Claude Code и др.)

Это репозиторий **ресерча и брейнсторма** идеи игры на Roblox. Кода игры здесь нет.

## Главное

- Процесс и правила поиска идеи описаны в [`IDEA-SEARCH-RULES.md`](IDEA-SEARCH-RULES.md). Прочитай его перед любой работой над идеями или ресерчем.
- Структура папок описана в [`README.md`](README.md).
- Шаблоны документов лежат в [`templates/`](templates).
- Документы пишем на русском. Имена файлов: `YYYY-MM-DD-короткое-название.md`.

## Скиллы проекта

Лежат в `.agents/skills/` (Codex) и доступны в Claude Code через `.claude/skills` (это ссылка на ту же папку).

| Скилл | Когда использовать |
|---|---|
| `game-idea-interview` | Подробно расспросить команду, какую игру хотим, и собрать первые идеи |
| `game-research` | Ресерч в интернете: рынок, тренды, аудитория, платформа |
| `competitor-teardown` | Разбор игр-конкурентов по шаблону |

Порядок: интервью → идеи → ресерч → разбор конкурентов → оценка → отбор → прототип → решение.

## Правила

1. Не выдумывай факты и цифры. Каждый факт должен быть со ссылкой и датой, иначе пиши «нет данных».
2. Факты отделяй от выводов.
3. Не предлагай клоны конкретных игр: жанр и механики брать можно, название, персонажей, арт и уровни нельзя.
4. Отброшенные идеи не удаляй: переноси в `ideas/archived/` с причиной.

## MCP-серверы (по желанию)

Для работы с 3D и Roblox Studio используются MCP-серверы: Blender, Meshy, Roblox Studio, Fab.
Настройка для Claude Code лежит в `.mcp.json`, если он есть в репозитории. Для Codex добавляй их у себя:

```bash
codex mcp add blender -- uvx mcp-for-blender
codex mcp add meshy --url https://mcp.meshy.ai/mcp
codex mcp add roblox-studio -- /Applications/RobloxStudio.app/Contents/MacOS/StudioMCP
codex mcp add fab -- npx -y threenative-asset-mcp --mode lean
```

Для Blender нужен аддон (`uvx mcp-for-blender install-addon`) и запущенный в нём сервер. Для Roblox Studio нужно открыть Studio и включить **Assistant → … → Manage MCP Servers → Enable Studio as MCP server**. Для Meshy нужен вход в аккаунт (платный план).
