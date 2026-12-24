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
  WebApp, Admin, MobileApp). Read-only — never changes code. Use when the user
  asks to review code, a diff, a branch, or a PR (number/URL), or says "review
  this", "check this PR", "my review".
---

# My Code Review

Read-only review. Never edit, fix, commit, or post anything as part of it. Never write into this skill's own folder (it is overwritten on plugin update). The only file it may write is the maintainer's lessons file (step 2b).

## Steps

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
8. **Write the answer** in the format below.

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

**Summary:** <one line>
```

## After the review

- Do not fix anything. Only change code after the user explicitly approves (e.g. "fix it", "go ahead").
- Don't run builds — the user builds themselves.
- Bugs = only things that break or misbehave for a user, each verified against the code. Never style/design/cleanup items.
