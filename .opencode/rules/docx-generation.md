<!-- cursor-frontmatter
description: >-
  DOCX generation canon. Use when the task is to produce a Word document (.docx):
  export Markdown to Word, build a document from a template or fields (contracts,
  acts, resumes, letters), generate a docx from code, or someone proposes Word COM,
  pandoc or a hand-written python-docx converter. Orders three methods — skill
  md-to-docx, skill template, python-docx script — and forbids Word COM and ad-hoc
  converters.
alwaysApply: false
-->

# DOCX generation — без Word COM

Один канон для любых `.docx` в проектах: отчёты, письма, материалы, договоры,
резюме. Правило закрывает выбор инструмента; оформление конкретного документа
(шапка, реквизиты, подписи) остаётся в его собственном правиле или скилле.

## Порядок выбора

| Ситуация | Метод | Где лежит |
|---|---|---|
| На входе **Markdown** — конвертировать в Word | **скилл `md-to-docx`** | `.cursor/skills/md-to-docx/` (Node, пакет `docx`) |
| Документ по **типовой форме** (отчёт руководству, письмо, договор, акт) | **скилл-шаблон**, если он есть | `.cursor/skills/<name>/` |
| Форма **только для этого проекта**, скилла нет | **python-docx скрипт** в репозитории проекта | `scripts/`, `templates/` |
| Ничего из перечисленного не подходит | остановиться и спросить, а не изобретать | — |

Скилл-шаблоны на том же пакете `docx`: `mgmt-daily-report`, `customer-status-letters`,
`colleague-brief-letters`. Скрипты python-docx по проектам: `realty-crm/templates/documents/build_docx.py`,
`1c-career/scripts/render_*.py`.

## Правила

1. **Сначала искать существующее.** Перед любым `.docx`: есть ли скилл в
   `.cursor/skills/`, есть ли генератор в соседних проектах (`Grep` по
   `from docx import`, `md-to-docx`, `\.docx`). Найденное — переиспользовать,
   не переписывать.
2. **Скилл доехал не во все проекты.** Канон скилла — `stendo-platform-rules/universal/skills/md-to-docx/`
   (раньше лежал только в `devkit-1c`, поэтому в universal-проекты не попадал).
   Если в проекте его нет — пересобрать профиль (`build.ps1 -Profile universal`) и
   применить `Sync-ProjectRules.ps1`. Вручную копировать из соседнего проекта —
   только когда kit недоступен; тогда взять целиком `SKILL.md`, `package.json`,
   `package-lock.json`, `scripts/md_to_docx.js`. Затем `npm ci --prefix .cursor/skills/md-to-docx`.
3. **Один конвертер на проект.** Второй Markdown → DOCX конвертер не писать.
   Нужен пакетный запуск — обёртка (`scripts/export-docx.ps1`), которая
   вызывает скилл в цикле.
4. **Производные `.docx` в git не коммитить.** Если документ пересобирается
   из исходника (`.md`, полей) — он в `.gitignore`. В git живёт скрипт и
   исходник. Исключение — документ-артефакт поставки (`acceptance/`,
   `_outbox/`), его коммитит правило обмена.
5. **Проверять глазами один раз.** После первого применения нового метода в
   проекте — открыть результат (сконвертировать в PDF, отрендерить первую
   страницу) и убедиться, что таблицы, списки, заголовки не рассыпались.
   Это проверка, не способ генерации — в репозиторий она не попадает.
6. **COM — только чтение/проверка, не генерация.** `Word.Application` для
   производства документов запрещён: требует установленного Word, не работает
   на сервере и в CI, висит на открытых документах. Экспорт в PDF через COM
   (`ExportAsFixedFormat`, `SaveAs2`) на части машин **зависает навсегда** на
   первом документе (оставляет скрытый `WINWORD.EXE`) — для PDF использовать
   headless-браузер (`edge --print-to-pdf`), не COM.

## Запрещено

- `Word.Application` / `New-Object -ComObject Word.Application` для **создания**
  документов.
- `pandoc` — второй конвертер рядом с canonical; не предлагать и не ставить.
- Свой Markdown-парсер → docx, когда есть `md-to-docx`.
- `python-docx` для конвертации Markdown (для шаблонов — можно).
- Коммитить пересобираемые `.docx` и `node_modules` скилла.

## Запуск md-to-docx

```powershell
npm ci --prefix .cursor/skills/md-to-docx
node .cursor/skills/md-to-docx/scripts/md_to_docx.js <input.md> <output.docx> --author "Name"
```

Флаги — в `SKILL.md` скилла: `--author`, `--title`, `--no-shading`, `--justify`.
Других флагов у скрипта нет — перед тем как ссылаться на флаг в правиле,
сверить с `scripts/md_to_docx.js` (`--landscape` там не реализован).

## Related

- `.cursor/skills/md-to-docx/SKILL.md` — конвертер Markdown → DOCX
- `devkit-1c/rules/mgmt-daily-report.mdc`, `customer-status-letters.mdc`, `colleague-brief-letters.mdc` —
  документы на шаблонах (профиль `devkit-1c`, в universal не входят)
- `powershell-cyrillic-encoding.mdc` — если обёртка на `.ps1` с кириллицей: BOM, `-File`
