---
name: anti-slop-git
description: The gate for anything that ends up in git or GitHub. Load before writing a commit message, README, repo description, PR body, release notes, branch name, or issue title, and before answering "que卖点 tiene esto" style questions about your own project. Catches the specific ways AI writes git metadata: the three-word summary that hides the reason, the PR body that lists every file, "no breaking changes" nobody asked about, Co-Authored-By trailers, invented claims about your own project, and release notes that retell the version number. Load it even when the diff looks trivial and the message looks like one line, because that is exactly when the default output is worst.
license: MIT
---

# Anti-slop-git

The default commit message names the file and stops. The default README is a
feature tour. The default PR body restates the diff. None of them answer the
question a reader actually has, which is why nobody reads them, and the
generator of that text is a model that never saw the project.

Load this before the channel skill for git output. `stop-ai-slop` is the
upstream gate; this one knows the git surfaces.

## The rule that outranks the rest

Every verifiable claim about your own project has to come from something you
saw: the source, the git log, a command you ran and its output. Not from what
the project plausibly does.

This is the failure that survives every other rule, because it arrives in
fluent, confident prose. In an A/B run of a landing page for a blocker
extension, the no-skill draft claimed the filter lists were verified against
real sites and that the extension showed each blocked request in the tab. It did
neither. A confident invention is worse than a sloppy sentence, because the
reader has no way to tell.

So:

- A metric, a version, a browser name or a vendor you did not see in the source
  does not go in. If the source does not settle it, say what is not known.
- "Tests pass" only if you ran them in this session. Say which command and what
  it printed.
- Limitations belong in the README. Every project has them and they are the
  part readers trust.
- Do not write what you wish were true about your own project.

Invented rationales are the version that survives every round. One run with the
skill loaded wrote "the margin of 2000 rules above Chrome's limit leaves room for
your own rules". Nobody had decided the cap was 28000 instead of 30000, and no
margin had been designed. The number was real and the reason was made up, which
is harder to notice than a made-up number.

If you find yourself writing "so that", "which leaves", "to leave room for",
check whether anything actually decided that. If not, cut the clause.

## The surfaces

| Surface | The rule | Read before writing |
| --- | --- | --- |
| repo description | one line, what it is, no feature list, no adjectives | this file is enough |
| commit subject | imperative, lowercase, under 72 chars, one change | `references/commits.md` |
| commit body | why, not what. No file list. No trailers. | `references/commits.md` |
| README | what it is, how to run it, how to configure it, where to file a bug | `references/docs.md` |
| release notes | one line per user-visible change, grouped by added/changed/fixed | `references/docs.md` |
| PR body | what changed, why, how you verified it. Three sections, then stop. | `references/reviews.md` |
| issue title | the symptom, not the diagnosis | `references/reviews.md` |
| branch name | what the change is, lowercase slash, no invented prefix | `references/reviews.md` |

## Repo description

This is the most slop-prone line in the repo and the least often reviewed. It is
one line of plain words.

```
Blocks analytics, crash reporters, session replay and ad pixels. MV3, no build step.
A CLI that converts CSV to a markdown table.
```

Not: "A powerful, lightweight solution for modern data workflows". If the
description needs a feature list it is a README's job.

## Before committing

1. Run the upstream checker on anything that became a file:

   ```
   node ~/.config/opencode/skills/stop-ai-slop/scripts/slop.mjs README.md
   ```

2. `git status`, `git diff`, `git log --oneline -10`. Match the repo's existing
   subject style instead of importing one from here.
3. Read the subject alone. It should tell a reader what changed without the body.
4. Do not commit secrets, `.env`, keys, tokens, build output, or whatever the
   tooling dropped in the folder. `.gitignore` before the first commit, not
   after.

## Language

Write the commit, the PR, the README or the issue in the language the request
came in. He writes in Spanish and in English, sometimes mid-sentence, and a
Spanish request answered in English is a bug, not a style choice.

An A/B run of this skill produced a perfect commit message in the wrong
language, and in English it also produced "its 150 curated hosts are the ones
that must not be the ones lost", which is the mirrored tautology the upstream
skill warns about. Language drift and awkward repetition both come from the same
place: answering the shape of the artifact instead of the question.

## Conflicts

`~/.config/opencode/AGENTS.md` wins, and `stop-ai-slop` wins over both of us for
vocabulary. This skill does not loosen anything the gate says.

## Files

- `references/commits.md`: subjects, bodies, prefixes, what a body is for.
- `references/docs.md`: README structure and release notes.
- `references/reviews.md`: PR bodies, issue titles, branch names.
- `tests/fixtures/`: bad drafts the checker has to fail, plus the wrong shapes
  described in prose.
- `evals/evals.json`: the prompts used to compare with and without this skill.