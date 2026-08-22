# Security

## Reporting a vulnerability

Email **whit@hoplight.ai** directly with what you found and how to reproduce it. Do not open a
public GitHub issue for a security finding — file it privately first so there's time to fix it
before it's visible.

## Where secrets live

Never in this repository, in an issue, or in a commit message. The audio toolchain reads any API
key it needs from the environment, never from a file in this repo. Every commit is gated by
`scripts/leak-check.mjs`, which fails CI on credential-shaped strings and personal data — this is
the public mirror of a private family app, and the scrub that produced it must hold.
