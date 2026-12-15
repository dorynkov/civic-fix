<!-- cursor-frontmatter
description: "Project _inbox/_outbox: date-first days _YYYY-MM-DD_mn…su + channel subfolders. Task SSOT + root junctions. Load on inbox/outbox/exchange."
globs: ["**/_inbox/**", "**/_outbox/**"]
alwaysApply: true
-->

# Project exchange — `_inbox` / `_outbox`

## Roots

Only **`_inbox`** and **`_outbox`** (leading underscore).  
Forbidden: `inbox`, `outbox`, `Inbox`, `Outbox`.

## Day folders

```text
_YYYY-MM-DD_<en>
```

| Day | Code |
|---|---|
| Monday | `mn` |
| Tuesday | `tu` |
| Wednesday | `we` |
| Thursday | `th` |
| Friday | `fr` |
| Saturday | `sa` |
| Sunday | `su` |

Lowercase only. Not `mo`, not ru `пн`…`вс`, not `Mon`/`Monday`.  
Example: `_2026-11-24_tu`.

## Channels (inside the day)

```text
{ProjectRoot}/_inbox|_outbox/_YYYY-MM-DD_mn/{channel}/…
```

| Folder | Channel |
|---|---|
| `telegram` | Telegram |
| `max` | MAX |
| `email` | Mail / Exchange |
| `trueconf` | TrueConf |
| `talk` | Nextcloud Talk |
| `whatsapp` | WhatsApp |
| `_project` | Non-messenger packs / reports |

Aliases on disk → rename to canon: `mail`/`eml`→`email`, `tlg`→`telegram`, `ncl`→`talk`.

Forbidden layouts: channel-first (`_inbox/mail/…`), flat day without a channel folder.

File with no obvious channel → `_project/` (do not guess the channel).

## SSOT vs mirror

```text
tasks/{change-id}/_inbox|_outbox/_YYYY-MM-DD_mn/…
{ProjectRoot}/_inbox|_outbox/_YYYY-MM-DD_mn/{change-id}/  → junction
```

Outside a task: real files under `{day}/_project/`.  
`tasks/{id}/intake/` is not mirrored.

`secrets/_inbox` — temporary intake zone; after sorting it must be **empty**
(canon value lives in Vaultwarden; disk `secrets/<domain>/…` is only a cache).

## Agent procedure

1. Create `tasks/{id}/_outbox|_inbox/{_YYYY-MM-DD_mn}/{channel}/` if missing.
2. Write artifacts there.
3. Sync junction: `scripts/Sync-ProjectExchange.ps1` (or `New-Item -ItemType Junction`).
4. Day name must match on task and project root.

## Forbidden

- `Copy-Item` from task outbox into project outbox as the mirror
- Windows `.lnk` as canon
- Leaving outbound only in chat without task `_outbox/`
- Ru weekday suffixes; `mo` for Monday

## Related

- OpenSpec `project-layout` — Requirement «Project exchange»
- `bootstrap/project-exchange-canon.md`
- `scripts/Sync-ProjectExchange.ps1`
