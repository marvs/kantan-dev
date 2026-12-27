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

Every string the user reads is part of the feature: labels, buttons, headings, helper text, tooltips, dialogs, validation, toasts, empty and loading states, `aria-label`, and `alt`. The repo's copy guide wins over these rules. Reuse the terms and tone of the existing screens, but an old screen is not a reason to break a rule here.

- **Help with the task. Do not explain the system.** Text earns its place when it helps the user fill in this field, make this choice, or confirm this action. Cut the rest, even when it is true: where else a value appears, what a list is filtered by, which team maintains the data, how the app counts or stores something, what happens in a rare case, how to use a control they can see. Never cut a loss: data, access, money, or a step they cannot undo.
- **Do not paste from the plan.** The plan is Simplified Technical English for developers. Interface text is not. Write it again for the person on the screen, even if the plan says "the dialog states these results".
- **Keep it short.** Helper text, a hint, or a line above a list gets one sentence. An option description, a dialog, an error, an empty state, or the reason a control is disabled gets two at most. A confirm dialog uses them for what will happen and for the one consequence the user would regret not knowing. Show values as values: "Passing grade: 70% (1 attempt left)". A hint the user needs only sometimes, such as an allowed range, goes in a tooltip beside the field.
- **Sound like a person, not a spec.** Write whole sentences that name the thing: "The course will be shown as completed", not "Ana completes the course now". A natural sentence beats a shorter, clipped one.
- **No filler around headings.** Do not put a small tag line above a heading. Do not put a subtitle under a heading that repeats it. Do not open a page or a list with a sentence that describes it ("Here you can manage your invoices."). Keep extra text only when it tells the user something new.
- **Name things plainly.** A button says what it does: "Send invoice", not "Submit" or "OK". A confirmation dialog and its button use the same verb: "Delete project?" and "Delete project". Every form field has a visible label; placeholder text alone is not enough. One concept keeps one name across the app. Use the user's word, not the code's: "Passing grade", not "Pass mark" because the column is `pass_mark`.
- **Help the user recover.** An error says what failed and how the user can fix it: "Couldn't save. Check your connection and try again.", not "Something went wrong." Do not show raw error codes, stack traces, or backend field names. Do not guess a cause the code cannot know. A validation message names the fix: "Enter a date after the start date."
- **Explain empty and waiting states.** An empty list says why it is empty and offers the next step ("No invoices yet" with a "Create invoice" button). A search or filter with no results offers to clear it. A loading message says what the app is doing ("Importing 240 rows"). Show a progress number only if the code knows it.
- **Drop the AI tells.**
  - No em dashes (`—`) and no semicolons. Use a period, comma, or colon.
  - No hype words: seamless, effortless, powerful, robust, cutting-edge, elevate, empower, unlock, supercharge, streamline, leverage, delve. Say what the feature does.
  - No lines that stage a contrast for drama ("This isn't a dashboard. It's your command center."). No groups of three adjectives ("fast, simple, and secure"). No clipped fragments ("No exam, no certification.").
  - No emoji and no exclamation marks, unless the repo already uses them.
  - No jokes or playful text near errors, money, permissions, or deleted data.
- **Do not invent facts.** Numbers, names, prices, and product claims come from the plan or the user. If text needs a fact you do not have, ask.
- **Build for translation and real data.** Write each message as one string with placeholders, not joined pieces (`"You have " + count + " items"`). Handle plurals, and long names, emails, and amounts, without breaking the layout.

Cut the sentence the user does not need. Keep the words that make the rest read naturally.

### Before and after

These pairs are adapted from a feature that passed review. The first text in each pair is accurate and free of hype. The user still had to rewrite it, because it explains the system.

- **Description field.** Says where else the text appears.
  - Not: "Learners read it on the course overview. The catalog card shows its first lines."
  - Write: "Learners can see this when starting the course."
- **Status field.** Uses two sentences for one rule.
  - Not: "Learners see a course only while it is published. Archived hides it from every learner, also from those who started it."
  - Write: "Only Published courses are visible to learners.", in a tooltip
- **Certification field.** Describes the list, not the choice.
  - Not: "Optional. Lists active certifications. The HR team creates certifications on the Certifications page."
  - Write: "Select a certification that the learner will earn upon completion of the course."
- **Above the lesson list.** Explains a control the user can see.
  - Not: "Learners take the lessons in this order and must complete each one before the next. Drag a row by its handle to move it."
  - Write: "The lessons are shown to learners in the order listed below."
- **Above the exam questions.** Covers a rare case.
  - Not: "Each question is worth one point. A learner passes with 70% or more. Saving a change makes a learner who has the exam open reload it; submitted attempts stay as they were."
  - Write: "Passing grade: 70%. Each question is 1 point."
- **Above the learner list.** Repeats what the list shows.
  - Not: "Everyone who started this course, and anyone marked as passed."
  - Write: nothing
- **Exam course option.** Clipped, with an unclear "it".
  - Not: "Learners read the lessons, then pass an exam. It can earn a certification."
  - Write: "Learners take a graded examination at the end of the course. Certifications may be earned upon passing the exam."
- **Guided course option.** Clipped fragments.
  - Not: "Learners complete it by reading every lesson. No exam, no certification."
  - Write: "A course that serves as a guided lesson, with no exam or certification needed."
- **Mark as passed dialog.** Reads as a spec and covers a rare case.
  - Not: "Ana Cruz completes Food Safety now. They earn the Food Handler certification if they do not hold it yet. To undo it, use Reset progress; a certification stays."
  - Write: "Food Safety will be shown as completed for Ana Cruz. The user also earns the Food Handler certification."
- **Reset progress dialog.** Lists every side effect.
  - Not: "Ana Cruz starts Food Safety again. Their completed lessons and their completion are cleared, and added retakes go back to 0. Their old exam attempts stay as history but no longer count. The certification they earned is removed."
  - Write: "Make Ana Cruz start Food Safety again. The earned certification will be revoked as well."
- **Archive dialog.** Gives directions, not reassurance.
  - Not: "Archiving hides Food Safety from every learner, also from those who started it. Their progress and certifications stay. To show it again, set Status to Published on the Details tab."
  - Write: "Archiving hides Food Safety, but existing learner progress will not be deleted. You may publish it again anytime."

## Before frontend work is done

1. **Format then lint:** run the detected formatter first, then the linter (e.g. Prettier, then ESLint), using the repo's configured commands. Resolve all issues.
2. If a build or type check is the project's verification step, run it when needed.
3. Use the exact commands from the repo's conventions file — do not invent commands.
4. **Leaving an error or warning in place is not your call.** If you do not fix one, prove it pre-dates the branch and carry it into `kantan-review-feature` as an open item. Never record it as decided — the review re-opens it, and only the user closes it.

Do NOT run `git add` or `git commit`. Leave changes for the user to review.

## Implementation done ≠ feature done

A clean formatter and linter complete the *implementation*, not the *feature*. Do not report the feature as done: the feature is only done after `kantan-review-feature` has run with no Critical/Major findings and `kantan-finish-feature` is complete. Keep those as pending todos until they are.

"Formatter and linter are clean" is not a reason to skip review — that is exactly the state review is for. Linters cannot catch design issues, missed plan items, or convention drift.
