<!-- cursor-frontmatter
description: "Always-on trigger for Stendo MCP Assistant: use syntaxcheck, templatesearch, docsearch/docinfo, ssl_search, its_help, check_1c_code/review_1c_code, kd20 and qa/ui tools for 1C/BSL work; report degraded state and evidence"
alwaysApply: true
-->

# Stendo MCP Assistant — mandatory usage triggers

Server: `stendo-mcp-assistant` (`http://127.0.0.1:8010/mcp`). All shared 1C tools are exposed
through it under their historical names.

When a task touches 1C source (BSL), metadata, forms, queries, integrations or 1C platform
behaviour, the calls below are **mandatory** when the server is exposed in the session. Do not
replace them with model memory, Grep or file reading.

| Task | Call first | Then / notes |
|---|---|---|
| New BSL, algorithm, query, form or integration | `templatesearch` | Query = task text verbatim or a same-goal paraphrase; `get_template` for the hit; adapt the template instead of inventing from scratch |
| Platform API or behaviour question | `docsearch` | `docinfo` for every exact method/type name found; pass the project platform `version` when known |
| BSP / SSL API question | `ssl_search` | `get_ssl_signature` or `list_ssl_methods` for the candidate |
| ITS standard or methodology | `its_help` | `search_1c_documentation` for additional platform documentation |
| BSL written or changed | `syntaxcheck` | Then `document_diagnostics` |
| BSL quality or review | `check_1c_code` / `review_1c_code` | If `code-checker` is `degraded`, report the limit instead of claiming a clean review |
| KD 2.0 ruleset | `*_ruleset` / `validate_ruleset` | Import, export or validate as needed |
| 1C UI check | `qa_*` / `ui_*` | `qa_start` creates a session when status shows none |
| Backend health unknown | `assistant_health` | Check once per session or when a tool errors; `/mcp` is not a health endpoint |

Rules:

1. **Prose-only docs/rules work needs no 1C MCP calls.**
2. **Use only tool names present in the live session's tool list.** XML validation is not exposed
   by this hub: use `xsv`/`xmllint` or the DevKit validator locally. Generation tools are not
   published through the hub.
3. **Use the single server id `stendo-mcp-assistant`.** Do not configure or call legacy per-backend
   or hub ids; do not re-add legacy shared servers to `.cursor/mcp.json`.
4. **Degraded is not absent.** If a backend is `degraded`, name the backend, axis and reason in the
   reply. A transient index build or LOCK is retried, not silently replaced by grep. If the server
   is absent (`not-configured`), say so and use the documented local fallback; never claim a check
   was performed.
5. **Evidence line.** In the final reply of any task that edits or reviews BSL/metadata, include one
   line listing the MCP calls actually used, or stating why none were used. Example:
   `MCP: syntaxcheck ok; templatesearch -> template <name>; check_1c_code degraded (1C:Напарник budget unavailable).`
6. **Subagents and delegated work inherit these triggers.**
