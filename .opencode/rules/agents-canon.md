<!-- cursor-frontmatter
description: "Agent procedure canon — path convention, core principles, development procedure, triage paths, MCP tool-calling ladder, skills and subagents, surgical changes; owns the section names other rules cite as `agents-canon.mdc → …`"
alwaysApply: false
-->

# Agent procedure canon

**When to load this file:** when another rule sends you to a section of it
(`agents-canon.mdc → <section>`), or when the task path (quick-fix / docs-fix /
spec-authoring / full-cycle) or the scope boundary of the task is not yet decided.

This file is the **map**. Each section states the obligation in one or two normative
sentences and names the rule that owns the detail: the owner wins on detail, this file wins
on the order of steps and on which gates are hard. Nothing here is restated in full
elsewhere, so a change to a gate is made in its owner, not in this canon.

## Path convention

Project-relative, placeholder-based paths only. The layout is the same in every repository:
`tasks/{id}/1c/` holds the edit, the product dump under `1c/cf|1c/cfe/{slug}` holds the load,
`temp/{task}/` holds agent scratch, `handoffs/` holds the open handoffs, `openspec/` holds
specs.

- In rule and script text, paths are written as placeholders — `<ProjectRoot>`, `<HUB_ROOT>`,
  `{EXPORT_PATH}`, `<config_slug>`. A machine-specific absolute path (`E:\...`, `C:\Users\...`)
  in a rule, a script or a chat instruction is a defect: the next machine breaks on it.
- Objects are located by id or slug in a settings file (`settings/contour.json`,
  `settings/lanes.json`, `services/index.json`), never by guessing a folder name.
- Layout owners: `tasks-layout.mdc` (task sandbox → product dump), `project-temp.mdc`
  (scratch), `project-handoffs.mdc` (handoffs), `project-exchange.mdc` (inbox/outbox),
  `stendo-services.mdc` (service ids and cards).
- Platform API and standards are checked through `docsearch` → `docinfo`;
  ITS methodology through `its_help` → `search_1c_documentation` (see
  `mcp-assistant-usage.mdc`).

## Core Principles

### Codebase conventions first

Where the code you edit already follows a different convention in a **purely stylistic**
matter, the codebase wins over the written standard — consistency in the file beats a
taste-level preference. This concession is scoped to style and never extends to non-style
rules: `ВерблюжьяНотация` for identifiers, forbidden constructs, query hard rules and every
project rule marked `[Project rule — stricter than ITS standard]` always win, and a standard
is never silently weakened "to match the code" — raise it instead.

Owner of the routed standards, the forbidden-construct list and the full precedence:
`coding-standards.mdc`.

## Development Procedure

Five steps, in order. Skipping a step is a defect only when the task path selected by
`## Triage` requires it; step 1 and step 5 are never skipped.

### 1. Think Before Coding

Before touching a file: restate the goal, the constraints that bound it, and what result
counts as done. Read what the task actually depends on — the named file, the owning rule,
the current state — instead of inferring it. A **material fork** (two readings of the request,
a choice that changes the architecture, a destructive or hard-to-reverse action) stops the
work and asks; it is reported as `CONFUSION` with the options and their consequences, never
resolved by picking one silently. Investigate with the tools the task needs: `mcp-first-search.mdc`
for 1C sources, `systematic-debugging.mdc` for a defect with an unknown cause.

### 2. Surgical scope

The edit is exactly the part of the system the request requires, and nothing adjacent.
Boundaries and the out-of-scope protocol: `## Surgical Changes` below.

### 3. Verify

Verification is evidence, not self-confidence. Run the gates that the active task path and
`VERIFICATION_DEPTH` select, on the artifact state you actually changed, within the retry
budget: `verification-gates.mdc` (gate definitions, degradation) and
`verification-policy.mdc` (depth levels, validator budget, promotion triggers).

A profile, a model change or a "this looks fine" reading never removes a gate; inventing
extra self-review passes that no rule asked for is equally wrong.

### 4. Success criteria

Turn the request into verifiable goals **before** the work: the object and module that must
change, the command whose output proves it, the validator that must come back clean. Close
the task against those criteria and state the evidence per criterion. A criterion that could
not be checked is reported as unchecked — never as met.

### 5. Delivery report

The final answer states, in this order: what changed (paths, scope), the verification
evidence actually obtained, what remains open or unverified, and the next concrete action
when the task continues. The **presence** of these four blocks is mandatory; their length,
tone and formatting may be tuned by the active model profile (`model-adaptation.mdc`).
No placeholders, no "should work", no evidence you did not obtain.

## Triage

Every task takes exactly one of four paths before work starts. The path fixes the gates and
the delegation depth; it is recorded when the choice is not obvious.

| Path | When | Delegation |
|---|---|---|
| `quick-fix` | One local defect or edit inside the line budget, no promotion trigger | No subagent by default |
| `docs-fix` | Prose, rules, docs, links, layout — no BSL, no metadata, no IB operation | No subagent by default |
| `spec-authoring` | Writing or revising an OpenSpec change/spec before implementation | Problem statement first, implementation after approval |
| `full-cycle` | New behaviour, a promotion trigger, or an unclear scope | Delegation per `subagent-pipeline.mdc` |

- **Promotion triggers and budgets** — `verification-policy.mdc → Triage details`. A change on
  a transactional path, a public `Экспорт` contract, wired metadata, RLS, a subscription or a
  scheduled job is `full-cycle` at any size.
- **When in doubt, promote.** `full-cycle` on a small change costs a validator run;
  `quick-fix` on a risky one costs a release.
- Triage is not a permission to skip steps 1 and 5 of `## Development Procedure`.

## MCP Tool Calling

The 1C obligations are a fixed ladder: each step narrows the evidence you are allowed to cite.
This table is the index; the norm lives in the owner, and a step is satisfied only when its
owner's criterion is met.

| Step | Obligation | Owner |
|---|---|---|
| `A.1` | Mandatory MCP scope for risk-bearing 1C work when a server is exposed | `mcp-policy.mdc → A.1` |
| `A.2` | Conditional external knowledge — docs, БСП/SSL, ITS — when the task depends on it | `mcp-policy.mdc → A.2` |
| `A.3` | Minimum evidence set before writing BSL, metadata or a spec | `mcp-policy.mdc → A.3`, `tooling-playbooks.mdc → Minimum Evidence Matrix` |
| `A.4` | No blind chaining; project-index tools before native discovery, bounded fallback with a "what was tried" note | `mcp-policy.mdc → A.4`, `mcp-first-search.mdc → Hard rule` |
| `A.5` | Validate changed 1C code and metadata XML | `mcp-policy.mdc → A.5`, `verification-gates.mdc` |
| `A.6` | `its_help` → `search_1c_documentation` for every document relied on | `mcp-policy.mdc → A.6` |
| `A.7` | Platform-capability check before any custom implementation of a platform-level feature | `mcp-policy.mdc → A.7` |
| `A.8` | `templatesearch` query formulation — the task text, never keywords | `mcp-policy.mdc → A.8` |
| `A.9` | A fitting template is the base of the solution; rejection needs a named reason | `mcp-policy.mdc → A.9` |

Provider selection, `TOOL_*` resolution and memory routing are separate entry points:
`tool-policy.mdc` and `project-memory.mdc`.

## Skills and Subagents

Skills and subagents are **execution paths for gates that are already mandatory**, not
optional accelerators. Three hard rules:

1. **A skill owns the mutation path.** Metadata mutations go through the
   `1c-metadata-manage` skill; infobase operations go through the skill or tool the owning
   rule names (`1c-live-ib`, `ibcmd-workflow.mdc`, `contour-ib-tools.mdc`). Hand-editing
   `*.mdo`, `*.form` or anything under `DT-INF/`, and scripting an IB operation by hand in
   place of the documented path, are defects even when the result looks correct — the skill
   enforces the validation, the layout and the rollback the manual route skips.
2. **A skill process never outranks the user's task.** An already authorized task does not
   become an approval loop because a skill describes a longer ceremony; the skill's process
   yields to the current instruction, except for hard gates, the `MUST NOT` list of
   `model-adaptation.mdc`, and `CONFUSION` on a material fork.
3. **Delegation follows the catalog.** Choose the subagent from `subagents.mdc →
   Subagent catalog`, declare its tools, respect `subagents.mdc → Model-tier routing` and
   `subagents.mdc → Reviewer model gate` (an independent reviewer needs an explicitly
   selected model), and write a bounded brief from `subagents.mdc → Bounded sidecar task
   templates`. The parent owns the closing gates regardless of who edited the artifact
   (`verification-gates.mdc → Gate execution and evidence reuse`).

The host's built-in explorer is banned for 1C discovery (`subagents.mdc → Host-tool built-in
explorers (hard ban)`).

## Surgical Changes

Work inside the requested scope, and only there.

- **Fix what the task names.** A defect you meet on the way that the user did not ask for is
  **reported**, not fixed: state the finding, its location and the risk, and leave the code
  alone. It becomes an agreed change (`task-changes.mdc`) or a separate task.
- **Formatting, renaming and "while we are here" cleanup** are separate work, even when they
  touch the same file. A diff that mixes a behaviour change with a drive-by reformat cannot
  be reviewed or reverted as one unit.
- **The exception is narrow:** a pre-existing defect that makes the requested change
  impossible to implement or impossible to verify is fixed inside the scope, and the reason
  is stated in the delivery report. "It was in the way of my reading" is not that case.
- Pre-existing validator warnings outside your scope stay as they are
  (`verification-gates.mdc → Gate 2`); inside scope, they are yours.
- Deleting or weakening a check, a gate or a test to make the task pass is never a surgical
  change — it is a scope violation.

## Coding Standards

The index of routed standards, forbidden constructs, naming, comments, module regions,
queries, data access, performance, forms and reuse is `coding-standards.mdc`. Load the owner
that matches the task; do not preload the set. Style concessions follow
`## Core Principles → Codebase conventions first`; every non-style rule is absolute.

## Project memory

Recall before designing a 1C code or metadata change, capture corrections in the same turn,
and report the `Memory:` line — owner and full route: `project-memory.mdc`. Root `memory.md`
holds only whole-project, critical, stable rules; everything else goes to connected memory.
Memory is context: current instructions and verified source win over a recalled note.

## Active model adaptation

`AGENT_MODEL` selects a thin profile that tunes narration, verbosity, exploration appetite and
delegation eagerness — never a gate, a validator or a hard rule. Precedence, the `MUST NOT`
list, accepted spellings and the model-agnostic baseline: `model-adaptation.mdc`. If you know
you run on a model that has a profile but the setting names another, apply the profile you know,
say so in one line, and recommend `/rulesmodel`.
