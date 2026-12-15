# Service card: `stendo-mcp-ib`

> Stendo MCP IB — MCP-сервер для информационной базы 1С (метаданные, объекты,
> данные, BSL). Расширение платформы + служебный пользователь MCP.

| | |
|---|---|
| **ID** | `stendo-mcp-ib` |
| **Repo** | `stendo-mcp-ib` |
| **Contract** | unversioned (в репо сервиса есть `contract.json`) |
| **Required** | no |
| **Probe** | `session-presence` — MCP-инструменты IB-сервера (метаданные/объекты/данные/BSL) в сессии под server id из `.cursor/mcp.json` проекта |

## Правила слоя

- `corp-closed-modules.mdc` — коммерческая поставка без исходников
- `dual-channel.mdc` — один BSL, две сборки (CFE + EPF), матрица возможностей и паритет
- `releases-home-corp.mdc` — релизный цикл
- `mcp-deploy.mdc` — раскатка MCP в базу и регистрация пользователя MCP

## Состояния probe

| Состояние | Что значит | Действие агента |
|---|---|---|
| **0 ok** | Сервер отвечает, контракт в порядке | Использовать MCP-инструменты `stendo-mcp-ib` по canonical id |
| **3 degraded** | Отвечает с ограничениями (нет прав, ИБ заблокирована) | Использовать с ограничениями; не молчать о них; предложить `mcp-deploy` |
| **2 not-configured** | Не развёрнут / не настроен | **Fallback:** `ibcmd` вместо MCP. Не ставить самому. Сообщить пользователю |
| **4 incompatible** | Развёрнут, но контракт не тот | Не использовать; сообщить требуемый контракт; эскалировать |

## Fallback {#fallback}

Когда `stendo-mcp-ib` недоступен, агент работает с ИБ через CLI 1С напрямую:

- **Метаданные / конфигурация** — `ibcmd infobase config export|import` (см. `devkit-1c/rules/ibcmd-workflow.mdc`)
- **Расширения** — `ibcmd infobase config extension` (см. `devkit-1c/rules/ibcmd-workflow.mdc`)
- **Внешние обработки (EPF)** — через Designer в пакетном режиме или `ibcmd` (см. `devkit-1c/rules/epf-layout.mdc`)
- **Пользователи** — `ibcmd infobase` + BSP-скрипты из DevKit
- **Данные** — через внешние обработки/отчёты, не через MCP

Принцип: **та же работа, другим инструментом**. Результат должен совпадать.
