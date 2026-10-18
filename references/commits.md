# Commits

## Subject

Imperative mood, lowercase, under 72 characters, no period, one logical change.

```
webhook retries stop after 5xx and keep going on 4xx
```

Not:

```
Update Webhook Handler
Fixed a bug where the webhook would retry on 4xx errors instead of 5xx
feat: add robust retry logic with exponential backoff for resilience
```

The last one is the AI default: a prefix, an adjective, and a noun that could
belong to twenty other repos. If the repo already uses conventional commits,
match it. If it does not, do not import one.

## Body

The subject says what changed. The body is for what the reader cannot get from
the diff: the cause, the constraint, the thing that was measured, the thing that
turned out to be wrong.

```
stop retrying on 4xx instead of 5xx

the api answered 422 for a malformed token and the loop kept going for
40s before giving up. not worth a retry
```

Everything below is filler:

- A bullet list of the files that changed. The diff already lists them.
- "This also fixes #412" when the subject links the issue.
- "No breaking changes" when nothing about the change is breaking.
- "All tests pass" with no command and no output.
- A paragraph explaining what the author was thinking in general terms.
- `Co-Authored-By:` trailers. They did not co-author it. Never add them unless
  the user asks for that specific trailer.

## Mirrored tautology

Two halves that say the same thing with different words. It reads as emphasis
and carries nothing:

```
its 150 curated hosts are the ones that must not be the ones lost when the
list gets cut
```

The curated hosts are not the ones that get lost. Stop there.

A refactor and a bug fix are two commits even when they touch the same file. A
commit that needs the word "and" in the subject is two commits.

## The reason a body exists

Most commits do not need one. Three lines is usually the whole story. The model
default is the opposite: it always writes a body, because a body looks
thorough, and the body ends up restating the subject in longer words.

## What not to claim

Do not claim a fix for something you did not verify, and do not claim a test
passed that you did not run. If verification was impossible, say so in the
commit or leave it out. On one A/B run of this skill, a no-skill draft wrote
that duplicate and malformed rule ids "were not applied and were overwritten by
others". The real fix was that deleting one custom rule shifted the ids of every
rule below it. Same genre, wrong specifics, and the wrong version would have
shipped a bug nobody could find.