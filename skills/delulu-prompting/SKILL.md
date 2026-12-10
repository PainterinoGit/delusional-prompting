---
name: delulu-prompting
description: Turns a small, safe feature idea or prompt into a bolder, deeper one before any work starts. Reads the project's limits first (rules, rejected ideas, unsaved changes), then fills one fixed template - ambition, limits, evidence, alternatives, plan, an outside "done" criterion, reviewer, new rules - and returns it as one copyable prompt. Use when the user says "delulu", "go delusional", "think bigger", "make this deeper", "improve this prompt", or when brainstorming features and the idea feels small and safe. Not for bug fixes, typos or tasks that are already precisely specified.
---

# Delulu Prompting

Small, safe questions get small, safe answers. This skill asks for the seemingly
impossible first, then pins the work down so it actually gets finished.

**Not for:** bug fixes, typos, tasks that are already precisely specified.

**Why one template and not a chain.** In a comparison on one real feature task
(four methods, one run each, a blind reviewer scoring seven criteria out of 14),
this template scored 13, a three-stage chain scored 13, a "go deeper" prompt alone
scored 7, and the bare sentence scored 4. What helped were single lines (read the
repo's limits, list alternatives including "build nothing", an outside done
criterion, "not proven" instead of claims), not the number of stages. One task,
one run per method, a model as reviewer: a tendency, not proof.

## Flow

1. **Anchor and why.** Keep the user's own words unchanged as the anchor sentence.
   If the why is missing (who is it for, what should that person do), ask exactly
   one open question. Otherwise ask nothing.
2. **Read the context, quietly, in a few calls.** Status and open items, the one or
   two files the task touches, the project's rules file (AGENTS.md, CLAUDE.md,
   contributing notes), `git status`. Note: limits, rejected ideas, non-goals,
   other people's unsaved changes. Without a repo, take them from the conversation.
3. **Get evidence when the task needs facts** (market, hype, numbers, prior art).
   Search the web yourself first. For gaps use a research tool you have, such as
   one that reads video, forum or social pages. For "what is hot" questions start
   open (charts, videos, streams from the last weeks), not inside one tag list,
   then cross-check single pages. Name every source and say what it does not show.
   If data is missing, say so and name the measurement that would provide it. Do
   not turn trend traces into proof. A ranking by player count is not a wishlist
   ranking.
4. **Fill the template** below and output it as one code block.
5. **After the run:** have the user confirm the new rules and store them (memory
   file, the project's agent instructions, or a test). Planning the build is a
   separate step with your planning tool; do not brainstorm the same thing again.

## The template (output in the user's language, without framework names)

```
Task (user's words): <anchor sentence>. Why: <purpose, who it is for>.

1. Ambition: <the seemingly impossible: 2-3 over-the-top versions>. Core: <what
   works today with what exists, without watering the ambition down>.
2. Limits (read from <files>): <rules, rejected ideas, non-goals, other people's
   changes that must not be touched>. If a proposal breaks a limit, say so and
   present it as a request to the user, not as part of the plan.
3. Evidence: every claim about hype or numbers with a source, otherwise "not
   proven". Invent nothing. For missing data, name the measurement that gives it.
4. Alternatives: at least three real ones, including "build nothing new". For each,
   the cheapest experiment that would disprove it. An idea that cannot be
   disproved is only a vision.
5. Plan: every piece in one place, assumptions marked, open questions put to the
   user before anything is built.
6. Done means: one observable criterion outside the AI and the user (test,
   measurement, real users, a second source), with a threshold. Keep working until
   it holds, or say exactly why it cannot.
7. Reviewer: another agent or a person, and what they check against (the criterion
   in 6, not the AI's own summary).
8. New rules: whatever went wrong, as a list of rules for the user to confirm.
9. Does the result still answer the anchor sentence? If not, say so.
```

Before filling it in, ask the "like a professional" questions, which feed points
3, 4 and 6: What would a top professional do that the user did not ask for? Which
raw material would they start from instead of something pre-digested (logs, real
data, source code, a primary source)? Which concrete methods and tools, starting
with the ones already available here? What, other than the AI and the user, would
show that the result is right?

## Output
At most one screen before the code block: the impossible version, the
professional's view, what "done" means. Below the block, one line on what was left
out on purpose.

## Rules
- The impossible version is a tool, not the plan. The final prompt must be doable.
- Invent nothing. If it is unclear how professionals do it, say so and name where
  to check.
- Limit your own checking honestly: what was not verified is stated next to the claim.

## Credits
- The idea: Lauren Tan's post ("your prompts should feel a little delusional", on X
  as @poteto) and a short video by cooper.simson on a five-step "delulu loop".
- The "like a professional" questions follow a public "deeper, not bigger" prompt.
  The repository r3dlex/deepen-prompt attributes it to Felix Rieseberg; that
  attribution was not verified here.
- Related skills you may prefer for code optimisation: `be-delusional` by
  DannyMac180 (github.com/DannyMac180/skills).

This skill is a separate write-up in its own words and does not reproduce anyone's
guide.
