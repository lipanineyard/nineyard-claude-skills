---
name: pr-review
description: >-
  NineYard team code/PR review: runs the built-in code-review skill, then
  reports only verified real bugs in a short, Yes/No-first format, with a BE/FE
  tag, a New (added by this PR) / Old (pre-existing) tag and "how to see it in
  the page" for each bug. For PRs, also reads the AI bot review comments
  (Macroscope, Copilot, etc.), says whether each one is a real bug, and learns
  from Macroscope what to check (macroscope-lessons.md). Also answers Yes/No
  whether data save or data flow changed, whether other components are
  affected, and whether the change fits the NineYard app: reuses existing code,
  uses the common/shared components (UI/UX consistency for Yiddle), and follows
  the same code structure and conventions as the rest of the app (BackEnd,
  WebApp, Admin, MobileApp). Full flow for a PR: checks the plugin is up to
  date, ClickUp is connected and the user has a test login; reviews the code;
  logs in to the PR's Netlify deploy preview and takes screenshots of the
  changed pages without changing data; then posts the results to the PR's
  ClickUp task (comment + one subtask per bug). Never changes code. Use when the
  user asks to review code, a diff, a branch, or a PR (number/URL), or says
  "review this", "check this PR", "my review", "test this PR".
---

# My Code Review

Full flow: **Preflight → Review → Test on the deploy preview → Report (chat + ClickUp)**.

Never edit, fix or commit code as part of it. Never write into this skill's own folder (it is overwritten on plugin update). Files it may write: the user's test-login folder (step P3), screenshots in a temp/scratchpad folder (step T), and the maintainer's lessons file (step 2b). The only thing it posts is the ClickUp report (step R); never post on GitHub.

Not a PR (local diff, branch, path) → skip steps P2, P3, T and R; run only the review.

## Preflight (stop at the first failure, say what to do, don't review)

P1. **Plugin is up to date.**
   - Installed: `gitCommitSha` of `nineyard@nineyard-skills` in `~/.claude/plugins/installed_plugins.json`.
   - Latest: `git ls-remote https://github.com/lipanineyard/nineyard-claude-skills HEAD`.
   - Different → stop: "Your review plugin is out of date. Run `claude plugin marketplace update nineyard-skills && claude plugin update nineyard@nineyard-skills`, then restart Claude." Can't check (no network/file) → say so in one line and go on.
P2. **ClickUp is connected.** ToolSearch `clickup create task comment`. Need tools ending in `clickup_get_task`, `clickup_create_task`, `clickup_create_task_comment` (prefix may be `mcp__clickup__` or `mcp__claude_ai_ClickUp__`; use whichever exists).
   - Missing → stop: "ClickUp isn't connected. Connect the ClickUp connector in claude.ai → Settings → Connectors (or `/mcp`), then restart."
P3. **Test login exists.** Per person, on the user's own machine only: `~/.claude/nineyard-test-login/email.txt` and `password.txt`.
   - Missing → if a secret-card tool (e.g. `request_secret`) exists, ask for email + password with it and save them to those two files; otherwise stop and tell the user to create the two files themselves.
   - Never print the password, never put it in chat, a commit, ClickUp or a screenshot name. Never ask for it in plain chat.

## Review steps

0. **Link the PR to this chat** (optional). If the target is a PR and a `link_pull_request` tool is available, call it with the full PR URL (bare number → `gh pr view <n> --json url`). If there is no such tool, skip silently.
1. **Run the built-in review.** Invoke the `code-review` skill via the Skill tool, passing the user's target (PR number/URL, branch, path, or nothing for the current diff) and any level they gave.
   - Never pass `--fix`, `--comment` or `--post`.
   - If it reports findings with `ReportFindings`, use them as raw input for step 3; still write the final answer in the format below.
2. **Read the change yourself.** Look at the actual diff/files so you understand the goal and can verify each finding.
2b. **AI review comments** (only for a PR). Fetch comments from AI bots (Macroscope, Copilot, CodeRabbit, any login ending in `[bot]`):
   - Inline: `gh api repos/{owner}/{repo}/pulls/<n>/comments --paginate`
   - Reviews + conversation: `gh pr view <n> --json reviews,comments`
   Ignore human comments and bot noise with no claim (deploy previews, summaries, "LGTM"). Verify each remaining comment at the current head → **Real bug** or **Not a bug**. Outdated comments: check whether the issue still exists.

   **Learn from Macroscope** (`macroscopeapp[bot]`, the reference reviewer):
   - For every Macroscope finding, name the *kind* of check behind it and look for the same pattern in the rest of the diff. Hits are normal findings → verify in step 3.
   - Read `macroscope-lessons.md` in this skill's folder before reviewing and run its checks against the diff, even if Macroscope hasn't reviewed yet.
   - After the review, if a Macroscope comment was a verified **Real bug** with a new pattern, write one lesson line (pattern + how to check + PR number). Never add noise or style remarks.
     - If env var `NINEYARD_SKILLS_REPO` is set (maintainer), append it to `$NINEYARD_SKILLS_REPO/plugins/nineyard/skills/pr-review/macroscope-lessons.md`.
     - Otherwise don't write any file; print it under **Suggested lesson** so the user can send it to the maintainer.
2c. **Data save & data flow.** Does the change touch:
   - **Data save** — DB tables/columns, SQL/stored procs, migrations, API payloads, local/session storage, cache, files?
   - **Data flow** — endpoints, which screen/component sends or reads what, props/state/store, FE↔BE mapping, background jobs/sync?
   Answer each **Yes/No**. Only when Yes: one line, before → after.
2d. **Effect on other components.** For every shared thing the diff changes (component, hook, util, service, store, type, endpoint/payload, SQL/proc, CSS class/variable, constant), Grep for its other users outside the diff and check each still works (props/params/defaults, renamed/removed exports, new required fields, return/response shape, styles, side effects). Answer **Yes/No**. When Yes, list only the affected callers. A caller that now breaks → also a bug in **Bugs** (tag **New**).
2e. **Fits the app?** Three Yes/No checks. Report only **verified** mismatches (open the existing code you point to and confirm it covers the case). These are advice, not bugs.
   1. **Reuses existing code?** Does a new function/service/component/endpoint/state/flag duplicate something already in the repo, or is there a clearly smaller change (one condition/config/mapping) with the same result? Grep for it. If No: what to reuse (`file:line`) and roughly how much of the diff it replaces.
   2. **Uses common components?** (UI only — Yiddle, the UI/UX guy, wants shared components, not one-off markup.) For every new/changed UI piece (button, input, select, checkbox/toggle, popup/dialog, loader, badge/status, table/grid, cell renderer, tooltip, search, pagination, empty state, confirmation, toast), check the shared one exists and was used. WebApp shared code lives in:
      - `src/app/modules/shared/` (`confirmation`, `loader`, `c-loader`, `full-page-loader`, `global-message`, `input-number`, `percent-inc-dec`, `common-search-new`, `common-listing-status-badge`, `custom-table`, `popup-*`, `pipes`, `directives`)
      - `src/app/components/` (`actions`, `back-to-list`, `assign-tags`, `analytics-*`)
      - `src/app/ag-grid-components/` (cell renderers, editors, headers, filters, tool panels)
      - `src/scss` variables/mixins/utility classes (hard-coded colors, spacing, fonts count as a mismatch); `WebApp/DESIGN.md`
      If No: hand-rolled piece → shared component (`file:line`), drop-in or needs small extension. No UI change → `n/a`.
   3. **Same structure as the app?** Does the new code follow how NineYard already does the same thing?
      - First read the target repo's convention docs: `CLAUDE.md` and `AGENTS.md` (BackEnd, WebApp, Admin/DatavancedAdmin), plus `WebApp/DESIGN.md` for UI.
      - Then open 2–3 existing files that do the same kind of thing (endpoint, MediatR handler, service, Dal/SQL proc, mapper, grid, popup, form, store) and compare: folder/module placement, layering (e.g. API → `Nineyard.MediatR` → `Datavanced.Service` → `Datavanced.Dal`), DI registration (`DI.Registrations`), mapping (`Mappers`), grid data layer (`AgGridHelper` / WebApp AG Grid data layer), naming, error handling, SQL conventions, styling.
      If No: one line per mismatch — what differs → the existing example to follow (`file:line`) + which doc rule it breaks, if any.
3. **Filter to real bugs only.** Keep a finding only if it actually breaks or misbehaves for a user. Drop style, naming, design, cleanup, refactor, convention items (those go in **Fits the app**, never in **Bugs**), performance nitpicks, and anything uncertain or theoretical. Verify every bug against the code (open the file, trace the path); if you can't confirm it, drop it.
4. **How to see it.** For each user-facing bug: screen → steps → what goes wrong. For non-UI bugs, say where/when it shows up.
5. **BE / FE tag** by where the fix goes: **FE** (client/UI), **BE** (API, services, DB/SQL, jobs), **BE + FE** if both.
6. **New / Old tag.** **New** — lines added/changed by this PR, or the PR makes old code misbehave. **Old** — pre-existing in untouched code (check base branch / `git blame`). Unsure → **New?** / **Old?** + a few words why.
7. **Ready to merge?** **Yes** only when there are no **New** bugs. Otherwise **No** + the bug numbers.
8. **List the pages to test:** from the diff, the screens/routes the PR changes (and screens where a bug shows). Backend-only change → no pages.

## Test on the deploy preview (PR only)

T1. **Deploy link.** The PR's Netlify deploy preview: `gh pr checks <n> --json name,link` (Netlify check) or the Netlify bot comment (`https://deploy-preview-<n>--<site>.netlify.app`). No link or deploy failed → skip testing, write `Screenshots: no deploy preview` and go to R.
T2. **Browser.** Use whichever browser tool is available (T3 preview, built-in browser, Claude in Chrome). None → skip testing and say so.
T3. **Log in** on the deploy link with the test login from P3 (type it into the login form; never echo it).
T4. **Look, don't touch.** Open only the pages from step 8. Take one screenshot per page/state that shows the change or a bug. Save each as a `.png` in a temp/scratchpad folder.
   - Allowed: navigating, opening tabs, popups, dropdowns, filters, search, sorting, paging, hover.
   - **Never** click Save, Update, Publish, Submit, Send, Sync, Import, Upload, Delete, Remove, Approve, Cancel order, or anything that writes data, sends to a marketplace or emails someone. Never change settings. Close an edit form with Cancel/X.
   - A bug that can only be seen by saving → describe it in words, don't do it.
   - Backend-only change → `Not visible on preview`.
   - Unsure whether a click writes data → don't click.
T5. Close any tab you opened, and log out if it is easy.

## Report

R1. **Post to ClickUp right away** (PR only; comments and subtasks only, never change status, assignees or tags).
   - **Find the task:** a ClickUp link or task ID in the PR body, title or branch name (`app.clickup.com/t/...`, `CU-<id>`, `#<id>`). Not found → ask the user for the task link and wait.
   - **Comment** on the task (`clickup_create_task_comment`): the short review (Goal, Makes sense, Ready to merge, bug titles, Summary) + the PR link. Attach the screenshots to the task (`clickup_attach_task_file` / attachment upload tool) and name them in the comment.
   - **One subtask per New bug** under that task (`clickup_get_task` for `list.id` + existing subtasks; skip a bug that already has a subtask):
     - name: `BE` / `FE` / `BE FE` + short bug title (≤ ~10 words)
     - description:
       ```
       **Bug (from review of** [**<Repo short> #<PR>**](<PR URL>)**)**

       <what's wrong, 1 sentence>

       **Cause:** <code> (`path:line`). <fix in one sentence, if obvious>

       **How to see it:**
       1. <setup>
       2. <screen → action>
       3. <what goes wrong>
       ```
   - ClickUp post fails → say so in the answer; don't retry more than once.
R2. **Write the answer** in chat in the format below.

## Writing rules

- Short and to the point. Lead every check with **Yes** or **No**, then at most one short line of reason.
- One line per item. No paragraphs, no background, no "how I checked", no "verified OK" lists, no restated diff, no caveats.
- **Hide empty sections.** A check whose answer is the "nothing" answer (No change / No effect / No AI comments / no bugs) stays a single line with no explanation. Sections marked *(only if …)* are left out entirely when empty.
- Target: about 15 content lines for a normal PR (blank lines don't count). Must fit on one screen.

## Output format

Markdown joins lines that have no blank line between them, so the whole review would render as one long paragraph. **Put a blank line between every field and every section**, and keep each field on its own line. Use `---` to separate the header block, the Bugs and the AI comments. With several PRs, add a `---` between PRs.

```
**PR:** <repo> #<n> — <title> — <full URL>          (skip if not a PR)

**Goal:** <what it does, plain language>
- <bullet, only if it does several things>

**Makes sense:** Yes/No — <one-line reason>

**Ready to merge:** Yes/No — <if No: blocking bug numbers>

**Data save changed:** Yes/No — <if Yes: what, where, before → after>

**Data flow changed:** Yes/No — <if Yes: before → after>

**Affects other components:** Yes/No — <if Yes: component (file:line) → still OK / Breaks (Bug #N)>

**Fits the app:** Reuse Yes/No · Common components Yes/No/n/a · Same structure Yes/No
- <only for each No: what → use/follow <existing thing> (file:line)>

---

### 🐞 Bugs

1. **[FE|BE|BE + FE] [New|Old] <what's wrong>** (`file:line`)
   - **See it:** <screen → steps → what goes wrong>

2. **...**
   - **See it:** ...

(New first, then Old. If none: `No real bugs found.`)

---

### 🤖 AI comments   (only if the PR has AI review comments)

- **<bot>** — <claim> (`file:line`) → Real (Bug #N) / Not a bug — <why>
- Learned from Macroscope: <pattern> also at <file:line> → Bug #N / OK   (only if found)
- Saved new pattern to macroscope-lessons.md   (only if saved)
- Suggested lesson: `- **<pattern>** — <how to check> — PR #<n>`   (only if not saved)

---

**Screenshots:** <page → file / Not visible on preview / no deploy preview>   (PR only)

**ClickUp:** Comment posted on [<task name>](<task URL>) · Subtasks: [<name>](<url>), ...   (PR only; or the error)

**Summary:** <one line>
```

## After the review

- Do not fix anything. Only change code after the user explicitly approves (e.g. "fix it", "go ahead").
- Never change data on the deploy preview, and never change ClickUp status.
- Don't run builds — the user builds themselves.
- Bugs = only things that break or misbehave for a user, each verified against the code. Never style/design/cleanup items.
