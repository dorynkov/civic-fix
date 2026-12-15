<!-- cursor-frontmatter
description: "Agent scratch only under ProjectRoot/temp/{task}/ — optional junction from task; close task → wipe temp"
alwaysApply: true
-->

# Project temp — минимум мусора

Scratch агента — только `{ProjectRoot}/temp/{логичное-имя-задачи}/`.  
Не плодить глубокие `tasks/.../temp/` с копиями файлов.

## Канон

```text
{ProjectRoot}/temp/{задача}/     ← все скрипты, логи, прогоны по этой работе
```

Папки нет → создать. Не спрашивать «куда положить».

### Junction из задачи (опционально)

Если удобно открывать temp «из задачи», допустим **junction** (не копия):

```text
tasks/{change-id}/temp  →  {ProjectRoot}/temp/{change-id}/
```

Писать всё равно в одно физическое место (`ProjectRoot/temp/...`).  
Новый nested `temp` с реальными файлами внутри задачи — **запрещён**.

## Жизненный цикл

1. Старт → `temp/<задача>/` (+ при желании junction в задаче).
2. Финал → `acceptance/` / `_outbox/` / продукт в kit-репо.
3. Задача / handoff закрыты → **удалить** `temp/<задача>/` и снять junction `tasks/.../temp`.

Цель: в дереве проекта не копятся отработанные temp.

## Forbidden

- `tmp/`, nested `tools/…/temp`, `docs/…/temp`
- Scratch в `docs/`, `1c/`, git-tracked KB
- Новый scratch в legacy `contour/temp/` (если есть — только читать; писать в `temp/`)
- Оставлять финал только в `temp/`

## Исключения

| Путь | Зачем |
|---|---|
| `tasks/{id}/build/` | сборка задачи (не произвольный scratch) |
| `_inbox` / `_outbox` | обмен |
| `.1c/export-temp/` | ibcmd |
| `1c/bases/*/temp` | платформа 1С — не трогать |
| `$env:TEMP` | требование ОС |

## Related

`bootstrap/project-layout.md` · OpenSpec `project-layout.md` · `project-handoffs.mdc`
