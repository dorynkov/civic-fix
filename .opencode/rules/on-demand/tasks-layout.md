<!-- cursor-frontmatter
description: "Tasks layout — edit in tasks/{id}/1c/ first (changed objects only), then overlay into the product dumps (files / files_<ver>); load any IB only from the product dump, never from tasks/"
alwaysApply: true
-->

# Tasks layout — task sandbox → product dumps

Same pattern in every project: the task owns the edit, the product dump owns the load,
the released state owns the truth.

## Hard order

1. **Edit inside the task** — `tasks/{change-id}/1c/…` (mirror of product `1c/`, **only changed objects**).
2. **Then sync/overlay** the task delta onto the current product dump under `1c/cf/{config_slug}/`
   and/or `1c/cfe/{config_slug}/<Name>/` (same relative paths). Protect other tasks' markers —
   `/update-dev-ib` does the compare-and-sync.
3. **Partial load / apply into any IB** — **only** from the product dump
   (`{EXPORT_PATH}`, i.e. `files` of the contour), never from `tasks/` as
   `LoadConfigFromFiles` / `ibcmd --base-dir` SSOT.

**Forbidden**

- First edit in the common `files/` instead of the task.
- `robocopy` of the whole task tree onto `files*`.
- Loading `tst` / `rls` / work from `tasks/{id}/`.
- Creating `cfreport/` under `1c/cf/**`, `1c/cfe/**`, or task mirrors — it is not a canon slot.

## Pipeline across the contour

Roles are canon: `dev` · `tst` · `rls` · `upd` (+ `empty` as the deploy template).
Why the set exists and what goes in each: `bootstrap/contour-base-set.md`,
`bootstrap/contour-bases-lifecycle.md`.

```text
1. edit        tasks/{change-id}/1c/…                        changed objects only
2. sync        tasks delta → {EXPORT_PATH} (files/)            protect other tasks
3. load dev    from {EXPORT_PATH} → smoke
4. on success  export dev → {EXPORT_PATH}                     round-trip, same object list
5. load tst    from {EXPORT_PATH} → UAT with data near work
6. UAT ok      promote task → release pack (G2), load rls
7. release     pack → rls IB → CF → close, contour gate
8. defects     fix task files → again dev → files → tst → rls
```

Release pack and gates: `dorabotki-ib-pipeline.mdc`, `bootstrap/release-integration.md`.

## Product dumps (CF main)

| Folder | Role |
|--------|------|
| `1c/cf/{config_slug}/files` | **working / actual** full dump — SSOT for day-to-day partial load (`{EXPORT_PATH}`); mid-flight state while a release is open |
| `1c/cf/{config_slug}/files_old` | **sticky full dump taken at release start** — untouched while the release is open; re-aligned with `files` at close |
| `1c/cf/{config_slug}/files_<version>` | mirror of a **specific typical version** (archive) |
| `1c/cf/{config_slug}/vendor/` | the vendor binary etalon — never edited |
| `1c/cf/{config_slug}/releases/` | our `.cf` builds (see `cf-release-naming.mdc`) |

`files/` and `files_old/` are **full** dumps. A release **package** instead carries **partial**
dumps named `files_diff_old/` / `files_diff_new/` — never `files_old` / `files_new`.

Lifecycle: `Start` dumps `dev` → `files_old/`; while open `files/` may be refreshed on operator
request and `files_old` stays frozen; `Close` dumps `dev` → `files/` **and** `files_old/`.
If the contour has a `*_rls_old` base, it mirrors `files_old` (Start/Close of `.00` only).

Versioned mirrors exist because a contour may hold two typical versions at once (old etalon and
new release). After an overlay targeting the new release, update **`files` and
`files_<newver>` together**. Touch `files_<oldver>` only when the change must also live on the old
etalon — rare, state the reason.

## Product dumps (CFE)

Same triad per extension: `1c/cfe/{config_slug}/<Ext>/files` · `files_<version>`.
For multi-organization projects the extension path may carry the organization:
`1c/cfe/{config_slug}/<org>/<Ext>/files_<ver>/`.

## Task sandbox shape

```text
tasks/{change-id}/                 # _{prefix}_tsk_{NNNNNN}-{slug} (tasks-naming.mdc)
  requirements.md | README.md
  objects.txt | import-objects.txt # optional: Type.Name list for partial sync
  1c/                              # mirror product 1c/ — CHANGED OBJECTS ONLY
    cf/{config_slug}/files/...     # relative paths = product paths under files/
    cfe/{config_slug}/<Name>/files/...
    epf/{config_slug}/<Name>/...   # EPF sandbox if the task owns an EPF
  intake/ | acceptance/ | _inbox/ | _outbox/
  video/                           # video-instruction task only: scenario.md, script.md, out/*.mp4 — see below
  PARKED.md                        # task parked (paused), not closed — task-parking.mdc
  defects/                         # post-acceptance fixes — same task, not a new change-id
    INDEX.md
    _NNNN_yyyy-MM-dd_ShortSlug/
  changes/                         # agreed scope additions (not bugs)
    INDEX.md
```

- Do **not** store a full configuration dump in the task — only objects (and modules/forms) this
  change touches.
- **New metadata:** a task-owned `Configuration.xml` / ChildObjects patch stays in the task until
  promote; do not hand-edit the common `files/Configuration.xml` as the first copy (see
  `/update-dev-ib`). On promote the load list is `Configuration` plus the new object (and the
  subsystem XML when membership changes). `Configuration` expands to the root XML and the four
  startup modules; do not load `Ext/ParentConfigurations*`. See `docs/ibcmd-partial-sync.md`
  § New metadata object, `ibcmd-workflow.mdc` § New metadata object.
- Optional `1c/README.md` in the task — maps sandbox paths → product dumps.
- **Video-instruction tasks** get one canonical slot `video/`, not a folder per attempt:
  `scenario.md` (step list agreed with the operator), `script.md` (narration text), `out/` (final
  `.mp4` + `timeline.json` + `report.json`). Intermediate takes do **not** accumulate there — they
  live in `{ProjectRoot}/temp/{task}/` (`project-temp.mdc`). The video itself is produced by the
  product pipeline (`build_video`), never by an ad-hoc recording script: a hand-rolled recorder makes
  the artifact unreproducible and detaches it from the timing rules.

**Post-acceptance defects** stay in this task. Do **not** open a new `tasks/{id}` for a bug in an
already accepted dorabotka: `task-defects.mdc`. Agreed new behaviour goes to `changes/`
(`task-changes.mdc`), and the two are never mixed.

**Cannot finish now, but not done either** → park it: `PARKED.md` in the task plus a status line
in `README.md` (`task-parking.mdc`). Parking is a task state, not a closure and not a defect.

## Release file kit

Binaries and the packaged delivery (not XML dumps) live under acceptance, not in `_outbox`:

```text
tasks/{change-id}/acceptance/{slug}_release_{ConfigVer}/
```

`_outbox/` carries documents and archives, not the release kit as SSOT.

## Promote checklist

1. Task snapshot complete (paths under `tasks/{id}/1c/…`).
2. Overlay **only** those relative paths into the chosen product dump(s), sync-protected.
3. Load **dev** from `{EXPORT_PATH}` → smoke.
4. On success — export the same list from dev → `files` (+ the version mirror).
5. Load **tst** from `{EXPORT_PATH}` → UAT.
6. On UAT OK — G2, promote into the release pack (`files_diff_new/`), load **rls**.
7. **Close** — full dump from `dev` into `files/` **and** `files_old/` (both equal the closed release).

## Contour ↔ dump

| Role | Typical dump | Use |
|---|---|---|
| `dev` | `files` + `files_<current>` | feature dev and smoke |
| `tst` | `files` + `files_<current>` | UAT on data near work |
| `rls` | `files` + `files_<current>` | release assembly, DumpCfg |
| `upd` | per update procedure | typical migration |
| `rls_old` (optional) | `files_old` | live previous base release: compare / rollback source, no MCP |
| old etalon | `files_<oldver>` | read / compare only |

Which base to touch: `settings/contour.json` → `bases[].kind` / `cli_tool`
(`file` → ibcmd, `server` → Designer). Canon: `contour-ib-tools.mdc`, `bootstrap/contour-base-set.md`.

## Related

- `dorabotki-ib-pipeline.mdc` — order, G1/G2, forbidden moves
- `task-defects.mdc`, `task-changes.mdc` — post-acceptance registries
- `task-parking.mdc` — task parked (paused): `PARKED.md` + status line
- `/update-dev-ib` · `/update-test-ib` · `/update-rls-ib` · `docs/ibcmd-partial-sync.md`
- `bootstrap/release-integration.md` — pack, gates, contour close
- `bootstrap/contour-bases-lifecycle.md` — roles, DT templates
