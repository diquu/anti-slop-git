# README and release notes

## README

Four questions, in this order. Stop when they are answered.

1. what it is
2. how to run it
3. how to configure it
4. where to file a bug

Never in a README:

- A centered logo header or a wall of badges. Keep at most the one that says
  whether it works.
- A features section that restates the description.
- A "why?" section that sells instead of explaining.
- A table of contents for anything under 200 lines.
- Emoji in a heading, arrows next to items, a horizontal rule between sections.
- "Coming soon", "contributions welcome!" without a scope.
- A FAQ asking things the docs already answer.

Sentence case headings. Lowercase is fine if the repo does that.

## The part that makes a README trustworthy

Every project has limits, and the limits are what a reader is actually checking
before installing. On a blocker extension that means naming what it does not
block, because those are the hosts that break login or checkout.

```
## what it doesn't block

Google Tag Manager, the Facebook pixel, Intercom and cookie banners. Sites use
them for login, checkout and consent. Blocking those breaks the page.
```

A README with no limits reads like marketing, because it is.

## Numbers

Real, and from something you ran. When a limit forced a design decision, say it
with the number, because that is the interesting part:

```
Chrome allows 30,000 dynamic rules and EasyPrivacy gives 43,000 hosts, so 28,000
load and the rest is dropped. That's why uBlock's list goes first: those 150
hosts are curated, and they're not the ones that get cut.
```

If a number is approximate, say approximately.

## Release notes

One line per change a user would notice. Grouped under `fixed`, `added`,
`changed`. Nothing else.

```
## 0.2.0

added
- popup with a master switch and a field for your own domains
- subscription to the uBlock and EasyPrivacy lists, refreshed every 6h

fixed
- deleting a custom rule left the rules below it registered under the wrong id
```

Never: a version-number story, an "we're excited to announce", a thanks list
that duplicates `git log`, a section of changes nobody can observe, or a
sentence saying the release is out.

Keep it in `git log` where it belongs if the project has no changelog to keep.
The user decides that, not the default.

## Files that are not prose

Code blocks, inline code, commands, paths and link targets are copied through
unchanged. A README rewrite does not reformat the commands inside it.