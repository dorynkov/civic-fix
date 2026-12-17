<!-- cursor-frontmatter
description: "Changes registry: agreed LT additions that alter behaviour (not bugs). tasks/{id}/changes/ (INDEX + _NNNN_date_slug), delivered object + version before/after, OpenSpec id. Load before delivering any agreed change."
globs: ["tasks/**/changes/**"]
alwaysApply: false
-->

# Изменения по ЛТ — реестр

**Изменение** — согласованное новое поведение по ЛТ. Отличается от дефекта тем, что
в подписанном ЛТ такого требования нет (см. `task-triage.mdc`).

Реестр живёт рядом с дефектами, но не смешивается с ними:

```text
tasks/{change-id}/
  changes/   # изменение по ЛТ (новое поведение)
  defects/   # отклонение от согласованного ЛТ
  acceptance/
```

## Перед созданием — триаж

`.cursor/rules/task-triage.mdc`: тип `change`, состояние согласования
(`agreed` / `verbal` / `not_agreed` / `conflicts`), причина, доказательство
(«в ЛТ отсутствует» + ссылка на переписку).

**Код по `not_agreed` / `conflicts` не начинается.**

## Раскладка

```text
tasks/{change-id}/changes/
  INDEX.md
  _0001_2026-08-13_group-by-job/
    README.md
```

Имя папки: `_NNNN_yyyy-MM-dd_ShortSlug` — те же правила, что у дефектов.

### `INDEX.md`

```markdown
# Изменения — _{prefix}_tsk_000037-загрузка-актов

| № | Дата | ЛТ | Статус | Согласование | Кратко | Объект | Версия | OpenSpec | Папка |
|---|------|-----|--------|--------------|--------|--------|--------|----------|-------|
| 0001 | 2026-08-13 | ЛТ-037-03 | accepted | agreed | Группировка актов по листу и № группы | <ИмяОбработки> | в13→в14 | app-037b | `_0001_2026-08-13_group-by-job` |
```

Статусы: `draft` · `on_approval` · `approved` · `in_progress` · `delivered` · `accepted` · `wontfix`.

### `README.md` изменения

Шаблон: `docs/templates/task-change/README.md`. Обязательные блоки:

1. **Требование** — цитата ЛТ + пункт, либо «в ЛТ отсутствует» + источник пожелания.
2. **Что меняется** — поведение до/после, затронутые объекты.
3. **Объекты и версии** — `EPF: <name>`, `Версия: вN → вN+1` (из `docs/epf-registry.yaml`).
4. **OpenSpec** — change-id или `н/д`.
5. **Триаж** — согласование, причина, доказательство.
6. **Сдача / приёмка** — дата, кто принимал, протокол.
7. **Связанные дефекты** — `_0003_...` (обратная ссылка обязательна со стороны дефекта).

## Связь с версиями обработок

Версия берётся **не из задачи**, а из `docs/epf-registry.yaml`:

```powershell
python scripts/registry_lib.py next-version --name <ИмяОбработки>
```

Поэтому «новая задача на изменение» не сбрасывает нумерацию: изменение в
`tasks/{другая-задача}/changes/…` для объекта, которым владеет прежняя задача,
продолжит нумерацию, а не начнёт с `в1`.

В `README.md` изменения фиксируем `вN → вN+1` и ссылку на объект.

## Запрещено

- Смешивать изменения и дефекты в одной папке.
- Регистрировать изменение как дефект (бесплатная работа) или дефект как изменение
  (счёт за свою ошибку).
- Начинать код без `agreed` (или явного ОК в переписке).
- Указывать версию «на глаз» — только из реестра объектов.

## Связанные

- `.cursor/rules/task-triage.mdc`, `.cursor/rules/task-defects.mdc`
- `docs/epf-registry.yaml`, `scripts/requirements-registry.ps1`
- `docs/templates/task-change/`
- `bootstrap/triage-registry.md` — как устроены реестры
