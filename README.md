# delulu-prompting

An agent skill that makes a small feature idea or prompt deeper and bolder before
any work starts. It reads your project's limits first, fills one fixed template,
and hands you one prompt to copy.

Small, safe questions get small, safe answers. This skill asks for the seemingly
impossible, then pins it down: limits, evidence, alternatives, an outside "done"
criterion, a reviewer, and a list of new rules.

## What it does

1. Keeps your words as the anchor sentence and asks at most one question (the why).
2. Reads the repo quietly: rules file, `git status`, rejected ideas, non-goals.
3. Gets evidence when facts are needed, names each source, says "not proven"
   instead of guessing.
4. Fills a nine-point template: ambition, limits, evidence, at least three
   alternatives (including "build nothing new"), plan, done criterion, reviewer,
   new rules, and a check that the result still answers your sentence.
5. Returns it as one copyable prompt.

## Install

Copy the skill folder into your agent's skills directory:

```sh
cp -r skills/delulu-prompting ~/.claude/skills/
```

Or, once the repository is public, with the skills CLI:

```sh
npx skills add <your-github-user>/delulu-prompting
```

The skill is a single `SKILL.md` with no dependencies. It follows the open Agent
Skills format, so it also works in other agents that read `SKILL.md` files.

## Use

Say "delulu", "go delusional", "think bigger" or "make this deeper", together with
your task or feature idea. Not for bug fixes, typos or tasks that are already
precisely specified.

## How well does it work?

One comparison, honestly small: one real feature task (a new game mode), four
methods, one run each, a blind reviewer (a model) scoring seven criteria out of 14.

| Method | Score |
|---|---|
| This template | 13 |
| Three-stage chain (intake, "go deeper", loop) | 13 |
| "Go deeper" prompt alone | 7 |
| The bare sentence | 4 |

Single lines in the template did the work (read the repo's limits, alternatives
including "build nothing", an outside done criterion, "not proven"), not the number
of stages. One task and one run per method is a tendency, not proof. Try it on your
own task and compare.

## Credits and related work

- Lauren Tan's post ("your prompts should feel a little delusional", on X as
  @poteto) and a short video by cooper.simson on a five-step "delulu loop" are the
  starting point.
- The "like a professional" questions follow a public "deeper, not bigger" prompt.
  The repository r3dlex/deepen-prompt attributes it to Felix Rieseberg; not
  verified here.
- If you mainly want to push code metrics 10-100x, look at `be-delusional` by
  DannyMac180 (github.com/DannyMac180/skills, MIT). This skill targets features and
  prompts instead.

This is a separate write-up in its own words and does not copy anyone's text.

## License

MIT, see [LICENSE](LICENSE).
