# Delusional Prompting

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-black.svg)](skills/delusional-prompting/SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/PainterinoGit/delusional-prompting?style=flat)](https://github.com/PainterinoGit/delusional-prompting/stargazers)
[![skills.sh](https://img.shields.io/badge/skills.sh-install-black.svg)](https://skills.sh/painterinogit/delusional-prompting/delusional-prompting)

> Small, safe questions get small, safe answers.

An agent skill that turns a small feature idea or prompt into a deeper, bolder
one before any work starts. It asks for the seemingly impossible, then pins it
down with your project's real limits, evidence, alternatives and an outside
definition of "done". You get one prompt to copy.

Works with Claude Code and any agent that reads `SKILL.md` files.

<p align="center">
  <img src="assets/flow.svg" width="100%" alt="You write one sentence and the skill adds the why, reads the project, checks the facts and returns a nine-point prompt to copy. The next run reads the new rules.">
</p>

## Contents

- [Install](#install)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Example](#example)
- [Does it help?](#does-it-help)
- [When not to use it](#when-not-to-use-it)
- [Related work and credits](#related-work-and-credits)
- [License](#license)

## Install

With the [skills CLI](https://skills.sh):

```sh
npx skills add PainterinoGit/delusional-prompting
```

Or by hand: copy the skill folder into your agent's skills directory.

```sh
git clone https://github.com/PainterinoGit/delusional-prompting
cp -r delusional-prompting/skills/delusional-prompting ~/.claude/skills/
```

No dependencies. The skill is a single Markdown file.

## Usage

Say one of the trigger phrases together with your task:

```
delulu: add an export button to the reports page
```

Triggers: "delulu", "go delusional", "think bigger", "make this deeper",
"improve this prompt", or brainstorming a feature that feels small and safe.

## How it works

1. **Anchor.** Your words stay unchanged as the anchor sentence. If the why is
   missing, the skill asks exactly one question.
2. **Context.** It reads the project's rules file, `git status` and the
   files the task touches, and notes limits, rejected ideas and other people's
   unsaved changes.
3. **Evidence.** When the task needs facts (market, numbers, prior art), it
   searches, names each source and writes "not proven" instead of guessing.
4. **Template.** It fills a fixed nine-point template and returns it as one
   copyable prompt:

| # | Point | What it forces |
|---|---|---|
| 1 | Ambition | 2-3 over-the-top versions, plus the core that works today |
| 2 | Limits | Rules and non-goals read from files; breaking one needs your explicit OK |
| 3 | Evidence | A source for every claim, otherwise "not proven" |
| 4 | Alternatives | At least three, including "build nothing new", each with the cheapest experiment that disproves it |
| 5 | Plan | Every piece in one place, assumptions marked, open questions asked first |
| 6 | Done means | An observable criterion outside the AI and the user, with a threshold |
| 7 | Reviewer | Another agent or person, checking against point 6 |
| 8 | New rules | What went wrong, as rules for you to confirm |
| 9 | Anchor check | Does the result still answer your sentence? |

## Example

Shortened and illustrative, for the input "delulu: add an export button to the
reports page":

```
Task (user's words): add an export button to the reports page. Why: finance
exports every report by hand each month.

1. Ambition: reports reach finance without anyone clicking anything. Core: a
   CSV export that matches the on-screen numbers exactly.
2. Limits (read from AGENTS.md): no new dependencies; reports/ has unsaved
   changes by someone else, do not touch them.
4. Alternatives: (a) CSV button, (b) scheduled email, (c) build nothing new and
   document the existing API. Cheapest disproof: ask finance which one they
   would use this month.
6. Done means: an exported file for last month sums to the same totals as the
   report page, checked by a test.
...
```

## Does it help?

One small comparison: one real feature task, four methods, one run each, a
blind reviewer (a model) scoring seven criteria, 14 points max.

| Method | Score |
|---|---|
| This template | 13 |
| Three-stage chain (intake, "go deeper", loop) | 13 |
| "Go deeper" prompt alone | 7 |
| The bare sentence | 4 |

The points came from single lines: reading the limits, an alternative that
builds nothing, a done criterion checked from outside, and writing "not proven".
The three-stage chain scored the same as the template alone. With one task and
one run per method, this shows a tendency at most. Results on your own tasks
are welcome as issues.

## When not to use it

Bug fixes, typos and tasks that are already precisely specified. The skill
makes the agent think longer before it starts, which only pays off when the
task is still open.

## Related work and credits

- **Idea:** Lauren Tan's post "your prompts should feel a little delusional"
  (@poteto on X) and a short video by cooper.simson on a five-step "delulu loop".
- **"Like a professional" questions:** follow a public "deeper, not bigger"
  prompt. [r3dlex/deepen-prompt](https://github.com/r3dlex/deepen-prompt)
  attributes it to Felix Rieseberg; not verified here.
- **[be-delusional](https://github.com/DannyMac180/skills)** by DannyMac180
  pushes code metrics 10-100x. Prefer it for performance work; this skill
  targets features and prompts.

This is a separate write-up in its own words and copies no one's text.

## Star history

[![Star history chart](https://api.star-history.com/svg?repos=PainterinoGit/delusional-prompting&type=Date)](https://star-history.com/#PainterinoGit/delusional-prompting&Date)

## License

[MIT](LICENSE)

<a href="https://ko-fi.com/painterino"><img src="https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" /></a>
