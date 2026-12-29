# Changes to grok-cursor-rules

## Unreleased: proactive ideas, Indonesian SEO, and ReUI Pro

Status: draft for Grok 4.8. As of 29 December 2026, 4.8 is in private beta and these rules are not yet tested on it. The tests below still use Grok 4.7.

- `grok-act` no longer strips ideas that `grok-invent` built on an open brief or after "go further". They count as asked.
- `grok-intent` batches every open ask-list item into one message with a recommended answer for each. Work that does not depend on an answer continues while you wait.
- After a named feature, `grok-intent` and `grok-act` propose one or two next ideas, marked not built. "Go further" switches on `grok-invent` and builds them.
- `grok-seo` adds "Target the query": one query and intent per page, study of winning pages and AI citations, Indonesian-first copy, ID/EN `hreflang`, and on-demand revalidation for headless WordPress.
- `grok-write` limits strict sentence counts to chat, docs, and commits. It adds natural Indonesian copy guidance.
- `grok-references` adds ReUI Pro blocks beside Uizze. `grok-design` and `grok-visual` share one three-round loop. `grok-invent` drops its fixed idea quotas.

## December 2026: Grok 4.8, 4.9, and 5

Goal: close the two gaps that show most against other frontier models. Grok drifts from the request, and its UI looks and feels generic.

### Breaking: three rules are gone

Delete `grok-think.mdc`, `grok-eval.mdc`, and `grok-hitl.mdc` from projects that have them. If they stay, they contradict the new rules. The README has the command.

| Old rule | Where its content went |
|---|---|
| `grok-hitl` | `grok-intent`: when to ask, when to decide, and what always needs a yes |
| `grok-think`, coding track | `grok-act`: reuse before you build, two failed fixes, no invented names |
| `grok-think`, design track | `grok-design`: directions, hierarchy, average layouts |
| `grok-eval`, steps 1 to 7 | `grok-act`: Verify and Report |
| `grok-eval`, taste steps | `grok-design`: Score it before done |

### Added

- `grok-intent` (always on). It separates what was asked, what was assumed, and what stays out. It has a list of choices that need a question, a scope limit, and a table that names the rule for each kind of work.
- `grok-feel` (UI files). Motion and interaction craft from Emil Kowalski's `emil-design-eng`: when to animate, easing, duration, press feedback, popover origin, tooltips, and reduced motion.
- `grok-references` (UI component files). The Uizze workflow, and a fallback for sessions without Uizze.
- `grok-seo` (public page files). Next.js App Router and headless WordPress: metadata, status codes, structured data, Core Web Vitals, and content that answers first. RankMySEO tools are optional.

### Changed

- `grok-act` now covers grounding, the smallest change, verification, and the report in one place. It tells Grok to confirm each name in the installed version, and not to skip a test or loosen a type to get a pass.
- `grok-design` loads on demand. This was an open suggestion in the last release.
- `grok-visual` no longer repeats the design numbers. They are in `grok-design`. It now compares the result with the reference, and its effort matches the size of the change.
- `grok-invent` keeps the October A/B result, but only for an open brief. "Make this page better" opens that page, not the whole product.
- `grok-plan`, `grok-image`, and `grok-write` point to the new rule names. `grok-write` also bans openers such as "Great question".

### Contradictions removed

- `grok-hitl` asked for three to five ideas. `grok-invent` asked for five to eight. Now only `grok-invent` gives a number.
- `grok-hitl` told Grok to do the first next step by itself after every task. That widened small requests. It is gone.
- `grok-hitl` said that next steps are never chores. The example in `grok-act` named one. Now a next step only has to be useful.
- The README said that `grok-invent` does not build its idea. The rule said to build two to four. The README now matches the rule.

### Context cost

Always-on text went from 2,411 words in five rules to 1,924 words in three.

### Tuned from test runs

Grok 4.7 ran the same prompts with the old and new rules. The README has the results. Four faults in the drafts changed the rules:

- Grok listed a storage choice as an assumption and built it. `grok-intent` now names the choices that need a question.
- Grok faked a sign-out in an app with no accounts. A first fix made it drop the menu items. `grok-intent` now says to build a control that the user named, disable it, and report the gap.
- Grok put the press transition on `:active`, so the release jumped. `grok-feel` now says where it goes.
- Grok animated a menu with keyframes and no exit. `grok-feel` now has a CSS pattern that enters, exits, and reverses.

### Decisions to know about

- **One rule set for all versions.** On 22 December 2026, Grok 4.8 had no public model ID or model card, so there was nothing to tune against. The rules name no model version.
- **Shorter dialogs than the source.** Emil allows up to 500ms for dialogs and drawers. `grok-feel` stops at 350ms. For tooltips and popovers it uses one range, 150ms to 250ms.
- **`globs` starts with a folder name.** A value that starts with `*` is not valid YAML without quotes. Cursor's docs show `globs` without quotes, so each list starts with a pattern such as `app/**/*.tsx`.
- **No SEO myths.** Google says that it does not use `llms.txt`, and it stopped showing FAQ results in May 2026. `grok-seo` says both.

## October 2026: more work per turn

This entry describes the rules at that time. Some of the names have changed since then.

Goal: make the Cursor agent finish more work per turn without asking, and prove the work with real checks. All original content is kept unless listed here.

### 1. New always-on rule: `grok-act.mdc`
Why: no rule tells the agent how to work the loop. `grok-think` says "Verify with types, tests, or the real behavior" but never says how to find the commands, when to run them, or what to do when they fail. Nothing mentions to-dos or next steps.
What: find test/lint/typecheck/build commands first (package.json, Makefile, CI, AGENTS.md); to-do list for 3+ steps; run the narrowest check after each edit; fix own failures without asking; separate pre-existing failures; full checks before reporting; "Done means" checklist; ban on "want me to proceed?".

### 2. `grok-hitl.mdc`: explicit "do without asking" list and a default to keep going
Why: "Decide alone" only lists "a local variable name, an error shape...". The agent stays unsure about reading, running tests, or editing files, so it asks.
What: listed always-reversible actions (read, search, run tests/lint/build, edit working tree, fix own failures). Added a stop case for missing secrets, paid services, or accounts. Added "Stopping is the exception. If none of these cases applies, do not end the turn with a question." Added: end with up to three next steps and do the first one if it is small and reversible.

### 3. `grok-visual.mdc` and `grok-invent.mdc`: `alwaysApply: true` to `false` (Apply Intelligently)
Why: both are design-only ("Skip it for logic-only changes", "Skip this on coding-track work") yet loaded on every coding turn. That spends context and pulls a bug fix toward design talk. Cursor docs: `alwaysApply: false` + `description` (no globs) = the agent pulls the rule in when the description fits.
What: flipped to false and rewrote the descriptions to say when to read them ("Read this before calling any UI ... done", "Read this on open briefs ..."). `grok-think` design step 13 now tells the agent to read both, so they still load on design work.

### 4. `grok-eval.mdc`: new step 7 "Report"
Why: step 6 says "It compiles is not evidence" but nothing forces the agent to show the evidence.
What: name the commands run and results; name any check not run and why; never write "done" over a failing or unrun check. Taste steps renumbered 8 to 12. Taste section now says to read `grok-visual` first (it is no longer always on).

### 5. `grok-think.mdc`: links to the new loop
What: points to `grok-act` at the top and in coding step 6; design step 13 loads `grok-visual` and `grok-invent`.

### 6. README
- Badges and table updated (5 always on, 4 on demand), `grok-act` added.
- Quick start "use in every project" step replaced. It copied `.mdc` files into `~/.cursor/rules/`, but Cursor's rules docs (cursor.com/docs/context/rules, checked 23 Oct 2026) describe User Rules as plain text in Customize > Rules and do not document a global `~/.cursor/rules` folder. Not proven broken; flagged as unverified.
- Added a test prompt for `grok-act`.

### Not changed, and why
- `grok-write`, `grok-image`, `grok-plan`: frontmatter is already correct (plan and image use description-only, which matches Cursor's "Apply Intelligently").
- No `globs` added: the rules are about task type, not file type, so descriptions fit better.
- No `AGENTS.md` added: repo-specific commands belong in each target project's own `AGENTS.md`, which `grok-act` now reads.

### Open suggestions (not applied)
- Always-on context is still about 2,300 words (act, think, eval, hitl, write). If Grok still drifts, move the design track of `grok-think` into its own description-only rule.
- Run the README test prompts and record results; the README badge still says "untested".
