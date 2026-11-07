---
name: model-stats
description: >-
  Chart AI model usage, estimated cost, and effort from local coding-CLI logs
  as HTML. Separate model vendors, recorded access providers, and backend-route
  hints by model, harness, and project over a period.
disable-model-invocation: true
argument-hint: "[--period day|week|month|year|all] [--theme anthropic|fastly]"
metadata:
  model-tier: trivial
---

Chart token use, estimated cost, and effort from local Claude Code, Codex, pi,
OpenCode, Gemini CLI, and Copilot CLI logs. The source formats are documented
in `scripts/report.py`.

**Dimensions.** Model vendors are makers inferred from model names, not the
services you used. Access providers are per-response recorded client IDs
(Pi, plus OpenCode providerID passthrough when present); other missing metadata
stays Unknown. Custom IDs are configured labels, not host or billing identities.
Backend routes use a closed Pi adapter-name map (amazon-bedrock / google-vertex)
first, then generic bedrock/, amazon-bedrock/, or gemini/ prefix heuristics.
Evidence labels distinguish adapter names from selector-heuristic hints. These
are not gateway-specific conventions or verified serving hosts. Regional IDs
and ARNs alone stay Unknown. Raw requested model IDs, optional responseModel, and API
protocol remain separate details; an OpenAI-compatible API does not imply
OpenAI hosting, access, or billing.

**Limits and privacy.** This is not an invoice or quality benchmark. Pricing
logic is unchanged; missing prices contribute zero. Pi cache_warm usage entries
remain excluded, so this may undercount Pi session totals; historical assistant
branches remain counted. Do not backfill current
configuration onto past logs. Reports contain project/session identifiers and
raw model/provider IDs, which may include private deployment/account identifiers.
Keep reports private unless inspected for sharing. The page retains its existing
SRI-pinned Chart.js CDN dependency; that script executes alongside report data.

1. **Choose a time range.** Use `--period` (or an unambiguous range if passed),
   defaulting to `month`. Accept only `day` (today), `week` (the last 7 days,
   `month` (to date; this calendar month through today), `year` (this
   calendar month and the 11 before it), or `all` (full history). For any
   other value, stop and list the five valid choices.
2. **Generate the chart.** From this skill's base directory, run:

   ```bash
   python3 <skill-base-dir>/scripts/report.py <period>
   ```

   It writes a randomly named `/tmp/model-stats-XXXXXX.html`, prints its
   path, and opens it. Anthropic-inspired is the default; add `--theme fastly`
   only when requested. Every page includes a System / Light / Dark control.
   Stderr lines beginning `model-stats:` are warnings,
   including an unsuccessful price-list fetch, unreadable log, or no usage in
   the time range.
3. **Reply with the result.** Put the path on line 1 and list each warning as
   a bullet.

**Maintenance.** When a harness changes its log format, update its `load_*`
function in `scripts/report.py` and its test in `scripts/test_report.py`. For
chart changes, first load [design](../design/SKILL.md) and its selected
theme and HTML guidance. The generator embeds shared design assets; keep
only chart layout and behaviour in `scripts/template.html` and update
`scripts/test_browser.py`.
Run `make -C <skill-base-dir> test` in an approved isolated test environment;
browser tests default to Google Chrome. With pytest/Playwright already installed
and bundled Chromium available, set `MODEL_STATS_BROWSER_CHANNEL=chromium` and
run `make -C <skill-base-dir> test-installed`. This target installs nothing.
Use synthetic fixtures and preserve all unit/browser tests and both themes.
