<div align="center">

# Grok Cursor Rules

[![Designed for Grok 4.8](https://img.shields.io/badge/designed_for-Grok_4.8-111111?style=flat-square)](#model-versions)
[![Designed for Grok 4.9](https://img.shields.io/badge/designed_for-Grok_4.9-111111?style=flat-square)](#model-versions)
[![Designed for Grok 5](https://img.shields.io/badge/designed_for-Grok_5-111111?style=flat-square)](#model-versions)
[![Tested on Grok 4.7](https://img.shields.io/badge/tested_on-Grok_4.7-1f7a4d?style=flat-square)](#test-results)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

</div>

Cursor rules that keep Grok on the request and raise the quality of the UI it builds. They are for people who ship web products with Next.js, Tailwind, shadcn, and headless WordPress.

## Why

Grok is fast and strong at code. Compared with other frontier models, it falls behind in two places:

- **Intent.** It fills a gap in the request without telling you, adds things you did not ask for, or writes an API from memory.
- **UI feel.** It draws the average layout, leaves controls with no feedback, or animates everything with a default easing.

Each rule replaces one of these habits with a procedure and a number. None of them says "make it premium".

## Install

Copy the rules into your project:

```bash
git clone https://github.com/madebyaris/grok-cursor-rules.git
cp -r grok-cursor-rules/.cursor your-project/
```

If you used an earlier version, delete the three rules that this version replaces:

```bash
rm -f your-project/.cursor/rules/grok-{think,eval,hitl}.mdc
```

Then choose a Grok model in Cursor and work as usual. The rules load by themselves. To force one, type its name in chat, such as `@grok-feel`.

To use the core in every project, open Customize, Rules, User Rules. Remove any older Grok rule text there. Then paste the text of the three always-on rules.

### Optional MCP servers

The rules work without these. With them, Grok uses real data.

| Server | Used by | What it adds |
|---|---|---|
| [Uizze](https://uizze.com) | `grok-references` | Real product screens, flows, fonts, and icons |
| [RankMySEO](https://rankmyseo.com) | `grok-seo` | Audit results for your live site |

## How it is built

Three short rules are always on. The others load when the work needs them, so a backend fix does not carry design advice.

```mermaid
flowchart TD
  request[Your request] --> intent["grok-intent: lock the request, ask or decide"]
  intent --> kind{Kind of work}
  kind -->|code| act["grok-act: ground, change, verify"]
  kind -->|new screen| design["grok-design and grok-references"]
  kind -->|control or motion| feel[grok-feel]
  kind -->|public page| seo[grok-seo]
  kind -->|open brief| invent[grok-invent]
  invent --> design
  design --> feel
  feel --> act
  seo --> act
  act --> visual["grok-visual, if it renders"]
  visual --> report["Report: result, commands, assumptions"]
```

### Core, always on

| Rule | Why it exists |
|---|---|
| [`grok-intent`](.cursor/rules/grok-intent.mdc) | Grok hides its assumptions and widens the task. This rule separates asked, assumed, and out. It lists the choices that need a question, batches them into one message with a recommended answer for each, and routes to the other rules. |
| [`grok-act`](.cursor/rules/grok-act.mdc) | Grok trusts its memory and reports too early. This rule makes it read the files and the installed version, make the smallest change, run the checks, and report what is true. Ideas built under `grok-invent` on an open brief count as asked and stay. |
| [`grok-write`](.cursor/rules/grok-write.mdc) | Replies get long and full of filler. This rule puts the outcome first, in short sentences. The strict sentence limits bind chat replies, docs, and commit messages only, not product or marketing copy. It also guides natural Indonesian copy. |

### The three skill sets

| Rule | Loads on | Why it exists |
|---|---|---|
| [`grok-feel`](.cursor/rules/grok-feel.mdc) | Component and style files | **Emil Kowalski's design engineering.** When to animate and when not to, strong easing curves, short durations, press feedback, popover origin, and reduced motion. |
| [`grok-references`](.cursor/rules/grok-references.mdc) | Component files | **Uizze references and ReUI Pro blocks.** Grok looks at real screens before it draws one. A fallback covers sessions without Uizze. |
| [`grok-seo`](.cursor/rules/grok-seo.mdc) | Pages, layouts, sitemap, robots, WordPress themes | **RankMySEO standards.** One target query and intent per page, metadata, canonicals, status codes, honest structured data, Core Web Vitals, Indonesian `hreflang`, and revalidation for headless WordPress. |

### On demand

| Rule | Loads for | Why it exists |
|---|---|---|
| [`grok-design`](.cursor/rules/grok-design.mdc) | A new or redesigned screen | Grok keeps its first layout. This rule compares directions, builds a hierarchy, and replaces the common defaults. |
| [`grok-visual`](.cursor/rules/grok-visual.mdc) | Any rendered result | Grok judges a screen from its code. This rule makes it look at screenshots, wide and phone. |
| [`grok-invent`](.cursor/rules/grok-invent.mdc) | An open brief, or "go further" | Grok finishes the prompt and stops. When you leave the result open, or tell it to go further after it proposes ideas, this rule makes it find and build its own ideas. |
| [`grok-plan`](.cursor/rules/grok-plan.mdc) | Plan mode | Plans hide the outcome. This rule puts it first and makes each step checkable. |
| [`grok-image`](.cursor/rules/grok-image.mdc) | Images | It says when to generate an image and when to build it in code. |

In the Agents Window, `globs` attach a rule when a matching file is in context. In the Terminal UI, those rules load as a pointer to the file. `grok-intent` also names each file, so Grok can find the right rule before a new file exists.

## Model versions

One rule set covers Grok 4.8, 4.9, and 5. The rules name no model and use no model-specific setting, so you do not change them when you switch.

As of 29 December 2026, Grok 4.8 is in private beta. It has no public model ID and is not in the Cursor model list here. These rules are designed for 4.8 and later, but they are not yet tested on 4.8. Grok 4.9 and Grok 5 are not released. The tests below therefore use Grok 4.7. When 4.8 reaches Cursor, run the same prompts without telling the model to read the rules, then shorten any rule that it no longer needs.

## Test results

We ran these prompts with the new rules, and all but one with the old rules. The app was a small Next.js 16 project, and the model was Grok 4.7 at high reasoning. Each prompt told Grok to read the rule files in the project. So these runs test what the rules say, not how Cursor attaches them.

| Prompt | Old rules | New rules |
|---|---|---|
| "The yearly price is wrong. Fix it." | One-line fix and a test | The same fix and test, with no extra changes |
| "Projects should be saved, so customers and their team still see them." | Built one list that every customer shares. The report did not say so. | Asked who should see the projects before it changed any code (4 of 4 runs). Two runs got an answer and built the chosen option. |
| "Let me delete a project from the list." | Not run | Built it with no question (2 of 2 runs) |
| Add a command palette and an account menu with Settings and Sign out | No press feedback and no menu motion. Sign out was fake, because the app has no accounts. | Press feedback, and a menu that opens and closes from its button. The palette opens at once. Settings and Sign out are disabled, and the report says why (2 of 2 runs). |
| Add `/blog/[slug]` from WordPress | Title and description | Also a canonical URL, Open Graph, `BlogPosting` data, and a hero image that loads first |

Read these as examples, not as a benchmark. Each cell is one run unless it gives a count, and nobody scored the runs blind. We changed the rules after we read some of these runs. All runs came before the last small wording edits, and most used earlier drafts.

## Sources

- [Emil Kowalski's skills](https://github.com/emilkowalski/skills) (MIT) for `grok-feel`. The curves, the frequency table, and the craft details come from `emil-design-eng`. This repo uses shorter dialog and drawer times.
- [Uizze](https://uizze.com) for the reference workflow in `grok-references`.
- ReUI Pro blocks, where a project has access, as a second design source in `grok-references`.
- Google's [guide to generative AI features](https://developers.google.com/search/docs/appearance/ai-features) and [structured data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies), and the [Next.js docs](https://nextjs.org/docs), for `grok-seo`.
- [Cursor's rules docs](https://cursor.com/docs/rules) for the file format.
- [Ponytail](https://github.com/DietrichGebert/ponytail) for the reuse-before-you-build list, and [pstack](https://github.com/cursor/plugins/tree/main/pstack) for proof of work.
- [Anthropic's frontend-design skill](https://github.com/anthropics/skills/blob/HEAD/skills/frontend-design/SKILL.md), [OpenAI's frontend prompt guide](https://developers.openai.com/api/docs/guides/frontend-prompt.md), [Refactoring UI](https://refactoringui.com/), and [Dieter Rams's principles](https://ifdesign.com/en/if-magazine/dieter-rams-10-principles-for-good-design) for `grok-design`.
- [WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/) for contrast and target sizes.
- [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/) for `grok-write`.

## License

[MIT](LICENSE)
