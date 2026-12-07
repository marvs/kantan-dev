---
name: kantan-frontend
description: Use when implementing React frontend changes — components, hooks, pages, UI, or interface copy. Follows the frontend repo's own stack and conventions, and keeps the formatter and linter clean.
---

# Frontend Implementation

For React frontend work. Detect the frontend by a `package.json` that depends on React. If more than one React frontend exists in the workspace and the target is ambiguous, confirm which one before editing — do not guess.

## Follow the repo first

Before writing code, read the frontend repo's conventions. Start with the entry file — `CLAUDE.md` in Claude Code, `AGENTS.md` in Codex and Cursor; if that file is missing, the other one — and any file it imports. Then read the topic files for the areas you will change: scoped rule files in `.claude/rules/`, `.cursor/rules/`, or a subdirectory's `AGENTS.md`, listed in the entry file's index when it has one. A scoped file loads only after you open a matching file, so read it before you start. Frontends differ a lot (e.g. SWR vs Redux, `sx` vs makeStyles, quote/print-width rules, Node version, data-fetching helpers). Follow *that repo's* stack and conventions exactly. Do not impose conventions from memory.

## Implement

- Build the changes per the approved plan and the repo's component, state, and API patterns.
- Reuse existing components, helpers, and API path constants instead of creating new ones.

## Baseline practices (universal React)

Apply these unless the repo's conventions say otherwise — **repo conventions always win**.

- **Functional components + hooks** only.
- **Centralize HTTP and API paths:** route calls through the repo's HTTP wrapper and its API-path constants; never hardcode URLs or scatter `fetch` in components.
- **Stable list keys** — `key={item.id ?? idx}`, never the bare index for backend-persisted lists.
- **FormData uploads: never set `Content-Type` manually** — let the browser set the multipart boundary.
- **Lazy `useState` initializers** for expensive/derived initial state to avoid stale closures.
- **Defer data fetching** in tabs/drawers until they open; remount via `key` to reset local state when the entity changes.
- **Optimistic updates** should revert on error.
- Don't introduce new state libraries without discussion.

## Interface copy

Every string the user reads is part of the feature: labels, buttons, headings, helper text, validation, toasts, empty and loading states, `aria-label`, and `alt`. The repo's copy guide and its existing screens win over these rules. Reuse the terms they already use.

- **No filler around headings.** Do not put a small tag line above a heading. Do not put a subtitle under a heading that repeats it. Do not open a page with a sentence that describes the page ("Here you can manage your invoices."). Keep extra text only when it tells the user something new.
- **Name things plainly.** A button says what it does: "Send invoice", not "Submit" or "OK". A confirmation dialog and its button use the same verb: "Delete project?" and "Delete project". Every form field has a visible label; placeholder text alone is not enough. One concept keeps one name across the app.
- **Help the user recover.** An error says what failed and how the user can fix it: "Couldn't save. Check your connection and try again.", not "Something went wrong." Do not show raw error codes, stack traces, or backend field names. Do not guess a cause the code cannot know. A validation message names the fix: "Enter a date after the start date."
- **Explain empty and waiting states.** An empty list says why it is empty and offers the next step ("No invoices yet" with a "Create invoice" button). A search or filter with no results offers to clear it. A loading message says what the app is doing ("Importing 240 rows"). Show a progress number only if the code knows it.
- **Drop the AI tells.**
  - No em dashes (`—`). Use a period, comma, or colon.
  - No hype words: seamless, effortless, powerful, robust, cutting-edge, elevate, empower, unlock, supercharge, streamline, leverage, delve. Say what the feature does.
  - No lines that stage a contrast for drama ("This isn't a dashboard. It's your command center."). No groups of three adjectives ("fast, simple, and secure").
  - No emoji and no exclamation marks, unless the repo already uses them.
  - No jokes or playful text near errors, money, permissions, or deleted data.
- **Do not invent facts.** Numbers, names, prices, and product claims come from the plan or the user. If text needs a fact you do not have, ask.
- **Build for translation and real data.** Write each message as one string with placeholders, not joined pieces (`"You have " + count + " items"`). Handle plurals, and long names, emails, and amounts, without breaking the layout.

Cut any word the meaning does not need.

## Before frontend work is done

1. **Format then lint:** run the detected formatter first, then the linter (e.g. Prettier, then ESLint), using the repo's configured commands. Resolve all issues.
2. If a build or type check is the project's verification step, run it when needed.
3. Use the exact commands from the repo's conventions file — do not invent commands.
4. **Leaving an error or warning in place is not your call.** If you do not fix one, prove it pre-dates the branch and carry it into `kantan-review-feature` as an open item. Never record it as decided — the review re-opens it, and only the user closes it.

Do NOT run `git add` or `git commit`. Leave changes for the user to review.

## Implementation done ≠ feature done

A clean formatter and linter complete the *implementation*, not the *feature*. Do not report the feature as done: the feature is only done after `kantan-review-feature` has run with no Critical/Major findings and `kantan-finish-feature` is complete. Keep those as pending todos until they are.

"Formatter and linter are clean" is not a reason to skip review — that is exactly the state review is for. Linters cannot catch design issues, missed plan items, or convention drift.
