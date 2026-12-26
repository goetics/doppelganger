# Working on doppelganger

One-way GitHub-to-Forgejo pull mirror reconciler (`goetics/doppelganger`).

Read before changing behavior:

- [README](README.md): what doppelganger does and how to run it
- [Spec](docs/SPEC.md) and [roadmap](docs/ROADMAP.md): design and build order
- [goetics/.github/STANDARDS.md](https://github.com/goetics/.github/blob/main/STANDARDS.md) and [project standards](docs/standards.md)
- [goetics/.github/BRAND.md](https://github.com/goetics/.github/blob/main/BRAND.md) for marks, favicons, and social cards

Never commit secrets, PII, hostnames, tokens, or deployment config.

Run `make check` offline before committing or pushing. Do not weaken, skip, or delete tests or linters to pass. Never run `git push`, tag, or publish without explicit user authorization.
