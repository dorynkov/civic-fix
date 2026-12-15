<!-- cursor-frontmatter
description: AI Safety — зоны данных, алиасы, запрет intake-raw в контексте агента
globs:
  - "**/*"
alwaysApply: true
-->

# AI Safety (PMK-UMF)

Канон: [`docs/AI-SAFETY.md`](../../docs/AI-SAFETY.md) · Принцип PMK №8: **обезличенный контур + audit**.

## Зоны — что можно в ИИ

| Зона | Пути | ИИ |
|------|------|-----|
| Safe | `openspec/`, `docs/aliases.yaml`, `kit/pmk/docs/` | ✓ |
| Project-safe | `project_data.py` (без ПДн в комментариях) | ✓ с осторожностью |
| Internal | `deliverables/`, `negotiations/`, `control/` | ✗ без scrub |
| Intake-raw | `**/intake-raw/**`, `data/`, транскрипты | ✗ **запрещено** |
| Secrets | `.env`, credentials, tokens | ✗ **запрещено** |

## Перед Cloud Agent / @ больших папок

1. Нет `intake-raw`, `.env`, `team/roster.yaml` в контексте.
2. В промпте — **алиасы** из `docs/aliases.yaml`, не юр. имя клиента.
3. Не прикреплять `negotiations/_10x` с коммерческими цифрами.
4. Scope менять только через OpenSpec `/opsx:*`, не копипастой ТЗ.
5. Ответ агента с реальными брендами — **не коммитить** без замены на алиасы.

## Порядок работы

- Читать: `openspec/project.md`, safe `intake/`, specs.
- Править клиентские тексты: предпочитать локальный режим или ручную правку.
- Коммерция и BATNA — только человек; generic шаблоны из `kit/pmk/templates/`.

## При сомнении

Считать материал **Z3 Internal** или **Z4 Intake-raw** — исключить из контекста. Эскалация: PM, `control/health.yaml` → `ai_safety`.
