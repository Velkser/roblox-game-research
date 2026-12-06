# 🎮 Roblox Game — Research & Brainstorm

Репозиторий для ресерча и брейнсторминга идей игры на Roblox.
Здесь нет кода игры — только исследования, идеи, оценки и решения.

> 📌 **Правила поиска идеи:** [`IDEA-SEARCH-RULES.md`](IDEA-SEARCH-RULES.md) — этапы, критерии, стоп-критерии, правила ресерча.
>
> 🤖 **Для AI-агентов (Codex / Claude Code):** [`AGENTS.md`](AGENTS.md) и скиллы в [`.agents/skills/`](.agents/skills).

## Структура

| Папка | Что внутри |
|---|---|
| [`research/market`](research/market) | Тренды платформы, жанры в топе, монетизация, метрики |
| [`research/competitors`](research/competitors) | Разборы похожих игр: core loop, удержание, монетизация |
| [`research/players`](research/players) | Аудитория: возраст, мотивации, интервью, наблюдения |
| [`research/platform`](research/platform) | Возможности и ограничения Roblox / Studio / Luau |
| [`ideas/_inbox`](ideas/_inbox) | Сырые идеи — кидаем сюда всё, без фильтра |
| [`ideas/shortlist`](ideas/shortlist) | Идеи, прошедшие первичную оценку |
| [`ideas/archived`](ideas/archived) | Отброшенные идеи (с причиной — пригодится) |
| [`brainstorm`](brainstorm) | Заметки с сессий брейнсторма |
| [`decisions`](decisions) | Принятые решения и почему (decision log) |
| [`templates`](templates) | Шаблоны для идей, разборов и сессий |

## Процесс

1. **Собрать** — любая идея → новый файл в `ideas/_inbox/` по [шаблону](templates/idea.md) (или Issue с меткой `idea`).
2. **Исследовать** — разборы конкурентов и рынка в `research/`.
3. **Оценить** — заполнить блок оценки в идее (см. [критерии](#критерии-оценки)).
4. **Отобрать** — сильные идеи переезжают в `ideas/shortlist/`, слабые — в `ideas/archived/` с причиной.
5. **Решить** — финальный выбор фиксируется в `decisions/`.

## Критерии оценки

Каждый пункт 1–5:

- **Hook** — понятно ли за 10 секунд, в чём фан?
- **Core loop** — хочется ли повторять основное действие?
- **Retention** — есть ли причина вернуться завтра?
- **Social** — становится ли игра лучше с друзьями?
- **Monetization** — есть ли честные точки монетизации?
- **Feasibility** — реально ли сделать MVP небольшой командой?
- **Differentiation** — чем отличается от того, что уже в топе?

## Именование файлов

`YYYY-MM-DD-короткое-название.md`, например `2026-12-06-tower-defense-with-pets.md`.
