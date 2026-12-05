# Service card: `stendo-mcp-assistant`

> Stendo MCP Assistant — единая точка входа для общих инструментов 1C
> (синтаксис, справка, шаблоны, XML validate, SSL, code-checker, kd20, QA).
> Один MCP-сервер вместо набора legacy-серверов.

| | |
|---|---|
| **ID** | `stendo-mcp-assistant` |
| **Repo** | `stendo-mcp-cmn-hub` |
| **Contract** | unversioned |
| **Required** | no |
| **Probe** | `session-presence` — MCP-инструменты `stendo_mcp_*` в сессии; healthz `http://127.0.0.1:8010/mcp` (assistant) или `:8192/healthz` (cmn-hub) |

## Правила слоя

- `mcp-shared-endpoint.mdc` — маппинг legacy-серверов на единый `stendo-mcp-assistant`

## Состояния probe

| Состояние | Что значит | Действие агента |
|---|---|---|
| **0 ok** | Сервер отвечает | Вызывать инструменты через `stendo-mcp-assistant`; legacy-имена читать как «через хаб» |
| **3 degraded** | Часть инструментов недоступна | Использовать доступные; не молчать о недоступных |
| **2 not-configured** | Сервер не запущен / не в сессии | **Fallback:** локальные инструменты. Не ставить самому. Сообщить пользователю |
| **4 incompatible** | Развёрнут, но контракт не тот | Не использовать; сообщить требуемый контракт; эскалировать |

## Fallback {#fallback}

Когда `stendo-mcp-assistant` недоступен, используются локальные эквиваленты:

- **Синтаксис / форматирование BSL** — `BSL Language Server` локально (`bsl-language-server`), если установлен; иначе — статический разбор через `1c-metadata-manage` (external)
- **Справка 1С** — локальная справка платформы (ITS portal, `its.1c.ru`); `stendo-mcp-docs` как отдельный сервер, если он есть в сессии
- **Шаблоны** — `stendo-mcp-templates` как отдельный сервер, если он есть в сессии; иначе — шаблоны из `devkit-1c/templates`
- **XML validate** — `xsv`/`xmllint` или валидатор из DevKit
- **SSL / code-checker / kd20 / QA** — локальные скрипты DevKit (`devkit-1c/scripts`)

Принцип: **не подменять результат**. Если инструмент недоступен — сказать об этом явно, а не выдавать предположение за проверку.
