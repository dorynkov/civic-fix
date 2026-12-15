<!-- cursor-frontmatter
description: Hermes/OpenCode — маршрутизация ИИ через PMK ai_gate и safe-context
globs:
  - "**/*"
alwaysApply: false
-->

# AI Orchestration (Hermes + OpenCode)

Канон: [`docs/AI-ORCHESTRATION.md`](../../docs/AI-ORCHESTRATION.md) · Safety: [`docs/AI-SAFETY.md`](../../docs/AI-SAFETY.md)

## Перед OpenCode pipeline или Cursor cloud

1. `python kit/pmk/scripts/prepare_ai_context.py --root .`
2. `python kit/pmk/scripts/ai_gate.py --mode code --strict` (или `pm` / `explore`)
3. Hermes: `/desk on` → `/ocode pipeline <bridge-key> "…"`

## Режимы ai_gate

| mode | Когда |
|------|-------|
| `explore` | OpenSpec intake, specs |
| `pm` | WBS, status, deliverables md |
| `presale` | gap, config-scope, analysis |
| `code` | OpenCode plan/build, BSL |

## Не делать

- OpenCode/Cursor без gate на work-repo с клиентскими данными
- Читать `intake-raw/`, `team/private/` в промпте
- Cloud Agent на `negotiations/_10x` без scrub

## Hermes bridge

Repo key = project id из `.hub/project.yaml`. Gate script: `kit/pmk/scripts/hermes-bridge/Invoke-PmkAiGate.ps1`
