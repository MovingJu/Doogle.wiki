# Usage

## Requirements

- Rust (edition 2024 toolchain — install via [rustup](https://rustup.rs/))

## Run the server

```bash
cargo run
```

Listens on `0.0.0.0:3000` by default.

## Try it with curl

Index the sample documents:

```bash
curl -X POST localhost:3000/documents \
  -H 'Content-Type: application/json' \
  -d @fixtures/sample_documents.json
```

Search:

```bash
curl 'localhost:3000/search?q=러스트'
```

`fixtures/sample_documents.json` ships a handful of short Korean documents (Rust intro, Python intro, BM25, inverted index, plus one empty-content document to exercise edge cases) so you have something to query against without indexing your own data first.

## Local development checks

These are the same checks CI runs (see [[Contributing]]):

```bash
cargo build --all-targets
cargo test
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
```
