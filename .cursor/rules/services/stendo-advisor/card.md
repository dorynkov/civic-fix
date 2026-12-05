# Service card: `stendo-advisor`

> Stendo Advisor — консультант по типовым конфигурациям 1С (ERP, ЗУП, ДО).
> `advisor_list_configs` → `advisor_search_typical` → `advisor_get_steps`.

| | |
|---|---|
| **ID** | `stendo-advisor` |
| **Repo** | `stendo-mcp-advisor` |
| **Contract** | unversioned |
| **Required** | no |
| **Probe** | `session-presence` — `advisor_list_configs` / `advisor_health` в сессии (контейнер `stendo_mcp_advisor_home`) |

## Правила слоя

- `demo-ib-auth.mdc` — авторизация на демо-ИБ reference contour (Администратор / MCPUser)

## Состояния probe

| Состояние | Что значит | Действие агента |
|---|---|---|
| **0 ok** | Сервер отвечает, конфигурации загружены | Использовать `advisor_*` по canonical id |
| **3 degraded** | Часть конфигураций не загружена | Использовать загруженные; не молчать о остальных |
| **2 not-configured** | Сервер не запущен / не в сессии | **Fallback:** справка 1С и docs. Не ставить самому. Сообщить пользователю |
| **4 incompatible** | Развёрнут, но контракт не тот | Не использовать; сообщить требуемый контракт; эскалировать |

## Fallback {#fallback}

Когда `stendo-advisor` недоступен, консультации идут по документации:

- **Типовые конфигурации** — официальная справка 1С (ITS, `its.1c.ru`), документация `1c-platform-help` (external) — по ссылке, не через MCP
- **Шаги операций** — из локальной базы знаний DevKit (`devkit-1c/docs`), из `stendo-dev-kb`
- **Метаданные типовых** — из выгрузки reference contour, если она есть; иначе — сообщить, что нужен `stendo-advisor`

Принцип: **не выдумывать шаги**. Если источник недоступен — сказать, что ответ не подтверждён документацией, и что нужен `stendo-advisor` для проверки.
