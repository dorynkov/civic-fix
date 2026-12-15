<!-- cursor-frontmatter
description: "New task folder ids: _{PROJECT_PREFIX}_tsk_{NNNNNN}-{short-slug}. Load when creating a change / task."
alwaysApply: false
globs: tasks/**
-->

# Task naming (kit-002)

## Format

```text
_{prefix}_tsk_{NNNNNN}-{short-slug}
```

| Part | Rule |
|------|------|
| `_` | leading underscore |
| `{prefix}` | `.dev.env` → `PROJECT_PREFIX` (latin lowercase kebab) |
| `tsk` | fixed marker |
| `{NNNNNN}` | 6 digits, zero-padded; next = max existing for this prefix + 1 |
| `{short-slug}` | latin kebab-case, ≤40 chars, no spaces |

Examples: `_gtlab_tsk_000045-erp-update-252793`, `_stendo_tsk_000018-billing-local`.

## Procedure

1. Read `PROJECT_PREFIX` from `.dev.env` (ask if missing).
2. List `tasks/` folders matching `_{prefix}_tsk_*`; take max NNNNNN.
3. Create `tasks/_{prefix}_tsk_{NNNNNN}-{slug}/` from `tasks/_template/`.
4. Use the **same** id for `openspec/changes/{change-id}/`.

## Legacy

Do **not** mass-rename `uh-003-…` / `gt-045-…`. New work uses the kit-002 format.

## Отображаемый код (для доски спринта)

На `sprint/SPRINT.md` и в отчёте дирижёра — короткий код, не полный id:

| id | Код |
|---|---|
| `_adm_tsk_000002-slug` | `ADM-000002` |
| `ops-046-slug` (legacy) | `OPS-046` |
| `gt-074` | `GT-074` |

- `{PREFIX}` — `PROJECT_PREFIX` в верхнем регистре; `{NNNNNN}` — те же 6 цифр.
- Legacy-коды **не переименовываются**: меняется только отображение.
- Код уникален в проекте; при коллизии — ошибка `sprint_board.py check`, а не тихое переименование.
- Следующий свободный: `sprint_board.py next-code --prefix <PREFIX>`.
- Один код — один чат; канон доски: `bootstrap/sprint-canon.md`.

## Related

- `bootstrap/project-layout.md`
- `tasks/_template/README.md`
- `task-defects.mdc` — post-acceptance bugs stay under the same change-id
