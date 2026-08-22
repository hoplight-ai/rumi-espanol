# Contributing

## Branch naming

Use `<lane>-<slug>`, e.g. `rumi-new-module`, `audio-voice-swap`.

`<lane>` is whatever session or workstream made the branch — a repo name, a lane label, or a short
project tag. `<slug>` is a few words on what the branch does.

**Why this is the one rule in this file.** By 2026-08-14 this org's repos carried branches named
`claude/`, `worktree-v51-`, `stragglers-`, and bare descriptive names with no prefix at all, mixed
in the same repo. None of those four shapes tell a reader whether the branch is still live or safe
to delete — a `claude/`-prefixed branch and a `stragglers-`-prefixed branch from the same week look
identical in age and status from the name alone. A single convention doesn't fix branches that
already exist, but it stops the pile growing in a fifth shape, and `<lane>-<slug>` is legible to
someone outside this org who has never seen the other three.

## Everything else

**There is no build step and no dependency to install.** This repo is one self-contained
`rumi-espanol-app.html` with the markup, styles, logic and audio bank inline; the `scripts/`
toolchain regenerates strings, audio and cues, using only the node standard library.

The local gates are `npm run check` and `npm run test:rumi`, and they are what CI runs on every
push — see `.github/workflows/ci.yml`. What they catch is the failure this app actually has: a
truncated audio clip renders a perfect page and plays silence, and the user is five years old.
`npm run leak:check` also runs in CI — this is the public mirror of a private family app, and
that gate keeps personal data from ever landing here. Run all three before every commit.
