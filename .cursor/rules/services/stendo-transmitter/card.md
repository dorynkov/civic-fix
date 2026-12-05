# Service card: `stendo-transmitter`

> Stendo Transmitter — host pack (клиент) + relay. Один репозиторий / один
> продукт. Relay принимает WSS-тенants и маршрутизирует к pack'ам; pack
> держит `transmitter.json`, сессии, опционально filedrop/shell.

| | |
|---|---|
| **ID** | `stendo-transmitter` |
| **Repo** | `stendo-transmitter` |
| **Contract** | `stendo-transmitter/contract.json` (в репо сервиса) |
| **Required** | no |
| **Probe** | `session-presence` — служба transmitter запущена на хосте; forward id зарегистрирован на relay |

## Правила слоя

- `mcp-transmitter-pack.mdc` — несколько pack на одном хосте, один `tcpForward` id на агента, перезапуск без обрыва сессии

## Состояния probe

| Состояние | Что значит | Действие агента |
|---|---|---|
| **0 ok** | Pack запущен, relay доступен, forward активен | Использовать туннель; применять `mcp-transmitter-pack.mdc` при изменениях |
| **3 degraded** | Pack запущен, но forward(ы) отключаются / RDP-сессии рвутся | Использовать с ограничениями; не молчать; диагностика по `mcp-transmitter-pack.mdc` |
| **2 not-configured** | Pack не установлен / служба не зарегистрирована | **Fallback:** локальная работа. Не ставить самому. Сообщить пользователю |
| **4 incompatible** | Развёрнут, но контракт не тот | Не использовать; сообщить требуемый контракт; эскалировать |

## Fallback {#fallback}

Когда transmitter не установлен, работа идёт локально (как в `mcp-https-tunnel`):

- **Локальные ИБ** — файловые ИБ и серверный контур на этой машине; `ibcmd`/Designer напрямую
- **Удалённые ИБ** — недоступны; если задача требует удалённую ИБ — остановиться и сообщить, что нужен `stendo-transmitter` (ставится вручную, см. README репо)
- **Настройка pack** — только вручную по `mcp-transmitter-pack.mdc` и README; агент не редактирует `transmitter.json` на удалённом хосте без подтверждения

Принцип: **pack — это конфигурация, не платформа**. Все проблемы вокруг него решаются конфигурацией, но устанавливает её человек.
