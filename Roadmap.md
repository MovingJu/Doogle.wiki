# Roadmap

The authoritative, always-current roadmap lives in [issue #13](https://github.com/MovingJu/Doogle/issues/13) (pinned) — this page summarizes it.

## Versioning

Semver (MAJOR.MINOR.PATCH). The point where the core search engine is complete becomes v1.0.0; every later feature is an additive change on top of that API, so it bumps MINOR. When every issue in a milestone is merged, `Cargo.toml`'s `version` is bumped and the commit is tagged with `git tag`.

## v1.0.0 — Core search engine (Milestone #1)

Split into four steps so each is approachable without prior context:

| Step | Issue | Status |
|---|---|---|
| 1. Tokenizer | [#9](https://github.com/MovingJu/Doogle/issues/9) | Done |
| 2. Inverted index build | [#10](https://github.com/MovingJu/Doogle/issues/10) | In progress |
| 3. BM25 scoring | [#11](https://github.com/MovingJu/Doogle/issues/11) | Open |
| 4. HTTP API wiring | [#12](https://github.com/MovingJu/Doogle/issues/12) | Open |

## Later milestones (not yet broken into issues)

- **v1.1.0 — Write-API auth**: `X-Doogle-Key` header authentication
- **v1.2.0 — Index persistence**: save/restore the index to disk
- **v1.3.0 — Search quality**: snippet highlighting, typo tolerance

See the repo's Insights → Milestones for live per-milestone progress.
