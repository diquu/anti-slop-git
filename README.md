> **This skill moved.** Everything here is now one skill: diquu/unslopped, with the git
> surfaces in its eferences/git.md. This repo is kept only for the commit history.

# anti-slop-git

The gate for anything that ends up in git or GitHub: commit messages, READMEs,
repo descriptions, PR bodies, release notes, branch names, issue titles.

The default commit message names the file and stops. The default README is a
feature tour. The default PR body restates the diff. None of them answer the
question a reader has, and the generator of that text never saw the project.

```
~/.config/opencode/skills/anti-slop-git/
â”œâ”€â”€ SKILL.md                    the gate, the fabrication rule, the surface table
â”œâ”€â”€ references/commits.md       subjects, bodies, prefixes, mirrored tautology
â”œâ”€â”€ references/docs.md          README structure, release notes
â”œâ”€â”€ references/reviews.md       PR bodies, issue titles, branch names
â”œâ”€â”€ tests/fixtures/             bad drafts the checker has to fail
â””â”€â”€ evals/evals.json            the prompts used to compare with and without
```

## install

Copy the folder to `~/.config/opencode/skills/anti-slop-git` and restart
opencode. It depends on `diquu/unslopped`, which carries the vocabulary list and the
checker. Without that skill the prose rules still apply, but nothing verifies
them.

## use

```
node ~/.config/opencode/skills/diquu/unslopped/scripts/slop.mjs README.md
node ~/.config/opencode/skills/diquu/unslopped/scripts/slop.mjs tests/fixtures/pr-body.md
```

## what it changes

Three A/B rounds on his own projects, every one of them with and without the
skill loaded.

| | without | with |
| --- | --- | --- |
| PR body, 245 words | claimed the service worker output had been reviewed by hand. It never had been | 133 words, named the command and its output, said what was not verified |
| repo description | short, clean, silent about the fact that Chrome's History has visit times and not attention time | same structure, plus the caveat that converting visits to minutes was still undecided |
| commit | fine, in the right language | first run came out in English and said "the ones that must not be the ones lost" |

The fabrication rule improved with each round. It did not get solved: the last
run still invented a reason for the rule cap, using real numbers.

Two defects came out of dogfooding the skill itself and are fixed in the body:
output drifted into English on a Spanish request, and a PR body opened by
repeating its own title as a subject line.

## tests

`tests/fixtures/pr-body.md` and `tests/fixtures/release-notes.md` are the AI
defaults. The checker has to fail both.

`tests/fixtures/wrong-shapes.md` passes the checker on purpose. It is written in
fluent prose and still wrong: invented verification, a bug described as
something other than what it was, and a commit claiming green tests with no
command. Those need judgment, which is what the SKILL.md is for.

## credits

The prose patterns come from Wikipedia's
[Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing),
CC BY-SA 4.0, paraphrased rather than copied. The channel rules come from
`diquu/unslopped` in the same directory. The git conventions come from the existing
`commit-messages` and `readme-and-prs` skills.

## license

MIT. See LICENSE.

If you copy substantial text from Wikipedia into this folder, share-alike applies
to the derivative and the attribution above has to stay.