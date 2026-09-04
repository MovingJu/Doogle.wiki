# Contributing

Full details live in [CONTRIBUTING.md](https://github.com/MovingJu/Doogle/blob/main/CONTRIBUTING.md) — this page is a summary.

## Branch strategy

- Branch off `develop` for new work; open PRs against `develop`.
- `main` is the release branch: protected, PR-only, no force-push, 1 required review, required CI, squash-merge only. `develop → main` PRs are opened by a maintainer at release time.

## PR titles are the commit message

Every PR is squash-merged, and the PR title becomes the commit on `main`/`develop`. Titles must follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>)?: <description>
```

`type` is one of `feat` `fix` `docs` `style` `refactor` `perf` `test` `chore` `build` `ci`. Individual commits inside a PR can look like anything — only the title is checked.

## CI

- Opening a PR checks the title format immediately.
- Every commit on `develop` runs the full suite: `cargo build`, `cargo test`, `cargo fmt --check`, `cargo clippy`.
- PRs into `main` must pass that same full suite before merging.

## Language

The project (code, comments, docs, commit messages) is English-only. The one exception is test/fixture data that specifically exercises Korean-text tokenization (e.g. `tokenizer.rs` test strings, `fixtures/sample_documents.json`) — that's functional data demonstrating the search engine's Korean support, not documentation.
