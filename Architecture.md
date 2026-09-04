# Architecture

Doogle is a single Rust crate (`doogle`) with both a library target (`src/lib.rs`) and a binary target (`src/main.rs`). The binary is a thin axum HTTP server; all actual search logic lives in the library so it can be unit- and doc-tested directly.

```
src/
  main.rs      — axum router: POST /documents, GET /search
  lib.rs       — re-exports the library modules (pub mod index; pub mod tokenizer;)
  tokenizer.rs — text -> tokens
  index.rs     — inverted index + BM25 scoring
fixtures/
  sample_documents.json — sample documents for local curl testing
```

## Pipeline

A document (or a search query) flows through three stages:

```
text  ->  tokenize()          ->  tokens
tokens -> Index::build()      ->  inverted index (postings per token)
query -> Index::score()       ->  documents ranked by BM25
```

### 1. Tokenizer (`src/tokenizer.rs`)

`tokenize(text: &str) -> Vec<String>` splits text on `,` ` ` `!` `.` `?`, then per word:

- ASCII words are lowercased and kept as a single token.
- Non-ASCII words (Korean text) are broken into character bigrams via `bigramize_kor`, e.g. `"러스트"` → `["러스", "스트"]`. Bigram indexing is what lets Korean search work without a full morphological analyzer.

### 2. Inverted index (`src/index.rs`)

Core types:

```rust
pub struct Document { pub id: u32, pub title: String, pub content: String, pub url: String }
pub struct Posting { pub doc_id: u32, pub term_freq: u32 }
pub struct ScoredDoc { pub doc_id: u32, pub score: f64 }
pub struct Index { /* postings: token -> Vec<Posting>, documents: id -> Document */ }
```

`Index::build(docs: Vec<Document>)` tokenizes each document's `title` + `content` and accumulates, per token, how many times it appears in each document (`term_freq`). Original documents are kept around by `id` so a result can later be turned back into a title/url/snippet.

This stage is being built out in [issue #10](https://github.com/MovingJu/Doogle/issues/10) — check there and open PRs for the current implementation state, since this page describes the target design rather than tracking every in-flight change.

### 3. BM25 scoring (`src/index.rs`)

`Index::score(&self, query: &str) -> Vec<ScoredDoc>` tokenizes the query, then for each matching token sums a BM25 score across documents and returns them sorted descending:

```
score(d, t) = IDF(t) * ( tf(t,d) * (k1 + 1) ) / ( tf(t,d) + k1 * (1 - b + b * |d| / avgdl) )
IDF(t) = ln( (N - n(t) + 0.5) / (n(t) + 0.5) + 1 )
```

- `N` — total document count, `n(t)` — documents containing token `t` (`postings[t].len()`)
- `tf(t,d)` — term frequency from the postings built in stage 2
- `|d|` — token count of document `d`, `avgdl` — average token count across all documents
- `k1 = 1.5`, `b = 0.75` (standard defaults)

Tracked in [issue #11](https://github.com/MovingJu/Doogle/issues/11).

### 4. HTTP API (`src/main.rs`)

```
POST /documents   — bulk-index a Vec<Document> (JSON body)
GET  /search?q=... — BM25-rank against the stored index, return top N (title, url, score, snippet)
```

The server holds the built `Index` behind shared, mutable state (e.g. `Arc<Mutex<Index>>`) so both handlers can access it. Snippets are cut with `chars().take(n)`, not byte slicing, to avoid splitting a multi-byte Korean character. Tracked in [issue #12](https://github.com/MovingJu/Doogle/issues/12).

## Why bigrams instead of a Korean morphological analyzer

Korean word boundaries don't map cleanly onto whitespace the way English does, and full morphological analysis (stemming particles, conjugations, etc.) needs a dictionary-backed analyzer. Character bigrams are a cheap, dependency-free approximation: a query substring and a document substring only need to share overlapping 2-character windows to match, which tolerates most inflection without any Korean-specific NLP.
