# Reviews, issues and branches

## PR body

Three sections maximum, and only when they have something to say. Do not open by
restating the title as a sentence: the title is the title, and repeating it is
the first line an A/B run of this skill got wrong.

On not opening with a subject line, see the same trap in `commits.md`: the shape
of the artifact is not the content of the answer.

```
what changed, in one paragraph or a few bullets

why, if it is not obvious from the title

how you verified it: the command you ran and what it printed
```

The third one is what separates a reviewable PR from an unreviewable one. A PR
that says tests pass without naming the command is asking the reviewer to trust
it.

Never:

- `## Summary`, `## Changes`, `## Testing` as a bulleted list of every file.
- "This PR addresses #412" when the title already links it.
- A checklist of the things that were not changed.
- "No breaking changes" when the diff makes it obvious.
- Screenshots of the UI for a change with no UI.
- A summary of the repo so the reviewer can orient.

Title: sentence case, imperative, under 72 characters. Same rules as a commit
subject.

## Issue title

The symptom, with enough detail to be searchable.

```
Adding a rule leaves a blank row and the delete button does nothing
```

Not:

```
Bug in popup list rendering
Fix popup
Custom rules broken
```

The diagnosis belongs in the body, where it can change without renaming the
issue. "Custom rules broken" also matches a hundred other closed issues, which
means nobody ever finds yours again.

## Branch names

Lowercase, slash separated, naming the change.

```
quota-journal-kv-lag
popup-settings-panel
fix-custom-rule-ids
```

No `feature/` or `fix/` prefix unless the repo uses them everywhere. No ticket
number in the name unless the user asks for one; the tracker already carries it.

## What not to claim in a PR

Not "this should fix it". Say what you verified and what you did not, in one
line, and let the reviewer decide. The AI default is to write PR bodies that
sound conclusive about code nobody ran.