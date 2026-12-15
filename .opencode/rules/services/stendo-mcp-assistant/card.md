# Service card: `stendo-mcp-assistant`

> Stendo MCP Assistant — единая точка входа для общих инструментов 1C
> (синтаксис, справка, шаблоны, SSL, code-checker, kd20, QA).
> Один MCP-сервер вместо набора legacy-серверов.

| | |
|---|---|
| **ID** | `stendo-mcp-assistant` |
| **Contour** | `stendo-platform/distribution/assistant-contour`, docker project `stendo-mcp-assistant-home` |
| **Endpoint** | `http://127.0.0.1:8010/mcp` (публикует только `hub`) |
| **Backends** | `bsl` · `docs` · `templates` · `ssl` · `code-checker` · `kd20` · `qa` — внутренняя сеть, наружу не публикуются |
| **Contract** | unversioned |
| **Required** | no |
| **Probe** | `session-presence` — вызов `assistant_health` через хаб: `7/7 ответили`, по каждому `ok` / `degraded`. Ось данных у конкретного бэкенда — его `*_stats` / `health_check` |

`/mcp` — это MCP-транспорт, **не** healthz: GET без сессии возвращает ошибку протокола,
а не статус. Готовность контура читается только `assistant_health`.

## Правила слоя

- `mcp-shared-endpoint.mdc` — маппинг legacy-серверов на единый `stendo-mcp-assistant`

## Что реально публикуется через хаб

Хаб пересобирает каталог бэкендов под историческими именами (comol-совместимая
поверхность). Индексаторы и служебные методы наружу **не** публикуются.

| Семейство | Инструменты на хабе |
|---|---|
| syntax (`bsl`) | `syntaxcheck`, `document_diagnostics`, `format_bsl` |
| docs | `docsearch`, `docinfo` |
| templates | `templatesearch`, `get_template`, `list_templates` |
| ssl | `ssl_search`, `get_ssl_signature`, `list_ssl_methods` |
| code-checker | `check_1c_code`, `review_1c_code`, `search_1c_documentation`, `its_help` |
| kd20 | `*_ruleset`, `add_*`, `set_rule_property`, `import_metadata`, `list_metadata`, `validate_*`, `diff_with_template`, `pack_rules_zip`, `export_rules_xml`, `preview_rules_xml`, `get_rule`, `remove_rule` |
| qa | `qa_*`, `ui_*` |
| служебное | `assistant_health` |

**Не опубликованы намеренно** (`HUB_INCLUDE_COMOL_ONLY=true`): `index_docs_tool`,
`index_templates`, `index_ssl`, `check_bsl`, `rewrite_1c_code`, `modify_1c_code`,
`ask_1c_ai`, а также `health_check` / `diagnostics` бэкендов. Индексация — только
прямым вызовом бэкенда; генерация Напарника через хаб недоступна.

**XML validate в этом контуре не развёрнут.** Инструментов `verify_xml` /
`get_xsd_schema` / `list_xml_schema_types` нет; для XML-проверки — локальный
`xsv`/`xmllint` или валидатор DevKit, не вызов хаба.

## Ось данных каждого бэкенда

Процесс может быть `Up`, а данные — нет. Проверять по этой таблице.

| Бэкенд | Что должно быть готово | Признак неготовности |
|---|---|---|
| `docs` | корпус `UXT_DOCS_CORPUS` + индекс нужной версии | `health_check.indexes.<ver>.ok=false`; `Can't lock read-write collection` = идёт сборка |
| `templates` | корпус `UXT_TEMPLATES_CORPUS` (2518 файлов) + индекс 4089 док | `filesystem_templates: 0` = смонтирован стаб `.empty-data`, переиндексация невозможна |
| `ssl` | корпус `UXT_SSL_CORPUS` + индекс 20143 док | `filesystem_methods: 0` при живом индексе |
| `code-checker` | `mode` | `local` (нет `ONEC_AI_TOKEN`) — из 7 инструментов работают 4 |
| `kd20` | `rulesets` | `metadata: 0` = нет авто-маппинга по метаданным |
| `qa` | демон + лицензия | `session: null` — норма, сессия создаётся `qa_start` под конкретную базу |

Корпус задаётся в `.env` контура. **Закомментированная** переменная монтирует
`.empty-data`: поиск продолжает отвечать из старого индекса, но `index_*` и
восстановление потерянного тома невозможны. После правки `.env` бэкенд нужно
пересоздать (`--force-recreate`) — `docker compose ps` покажет `running` в обоих случаях.

## Справка платформы: версия

`docsearch`/`docinfo` отвечают из **одной** версии за вызов; каждая версия — своя
коллекция. Версия берётся из `ONEC_DOCS_DEFAULT_VERSION` (`UXT_DOCS_VERSION` в `.env`).
Не задана → сервер отвечает из **самой новой обнаруженной** версии, которая может не
совпадать с платформой проекта. Явно запрошенная `version=` не подменяется никогда —
неизвестная версия возвращает `UnknownVersionError` со списком доступных.

Пока идёт индексация, `docs` отвечает `degraded` и честно говорит «collection locked,
retry after the index build finishes» — это **временное** состояние, fallback не нужен.

## code-checker: 1С:Напарник

Ключ задаётся в `ONEC_AI_TOKEN`, в образ не зашивается: <https://code.1c.ai> →
«Ключи доступа», условия API — <https://code.1c.ai/public-api/>.

| Условие | Состояние | Действие агента |
|---|---|---|
| Ключ задан, доступ активен | `ok` | `check_1c_code`, `review_1c_code`, `search_1c_documentation`, `its_help` (генераторы через хаб всё равно не публикуются) |
| Ключ задан, `402 no_active_tariff` | `degraded` | Сказать, что у ключа нет активного доступа к API, дать ссылку; не выдавать ответ модели за ИТС |
| Ключ пуст → `health_check.mode=local` | `degraded` | `check_1c_code`/`review_1c_code` (bsl-analyzer + локальные правила) и справка — работают; `rewrite_1c_code`/`modify_1c_code`/`ask_1c_ai` — отказ |
| Токен невалиден (`401`) | `degraded` | Попросить проверить ключ; не ретраить |

## Состояния probe

| Состояние | Что значит | Действие агента |
|---|---|---|
| **0 ok** | Все бэкенды `ok`, ось данных готова | Вызывать инструменты через `stendo-mcp-assistant`; legacy-имена читать как «через хаб» |
| **3 degraded** | Часть бэкендов/инструментов недоступна | Использовать доступные; назвать бэкенд, ось и причину; при временной причине — повторить, не фолбэчить |
| **2 not-configured** | Сервер не запущен / не в сессии | **Fallback:** локальные инструменты. Не ставить самому. Сообщить пользователю |
| **4 incompatible** | Развёрнут, но контракт не тот | Не использовать; сообщить требуемый контракт; эскалировать |

## Fallback {#fallback}

Когда `stendo-mcp-assistant` недоступен, используются локальные эквиваленты:

- **Синтаксис / форматирование BSL** — `BSL Language Server` локально (`bsl-language-server`), если установлен; иначе — статический разбор через `1c-metadata-manage` (external)
- **Справка 1С** — локальная справка платформы (ITS portal, `its.1c.ru`); `stendo-mcp-docs` как отдельный сервер, если он есть в сессии
- **Шаблоны** — `stendo-mcp-templates` как отдельный сервер, если он есть в сессии; иначе — шаблоны из `devkit-1c/templates`
- **XML validate** — `xsv`/`xmllint` или валидатор из DevKit (бэкенда в контуре нет)
- **SSL / code-checker / kd20 / QA** — локальные скрипты DevKit (`devkit-1c/scripts`)

Принцип: **не подменять результат**. Если инструмент недоступен — сказать об этом явно, а не выдавать предположение за проверку. При временном `degraded` (идёт индексация) fallback запрещён: правильный ход — дождаться и повторить.
