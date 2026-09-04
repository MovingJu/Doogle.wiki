# Doogle Wiki

Doogle is a general-purpose document search engine: an [axum](https://github.com/tokio-rs/axum)-based HTTP API that indexes a list of documents and ranks them by [BM25](https://en.wikipedia.org/wiki/Okapi_BM25) relevance for a given query.

## Pages

- [[Architecture]] — how a query flows from HTTP request to ranked results, module by module
- [[Usage]] — running the server and calling it with curl
- [[Roadmap]] — versioning rules and where the project is headed
- [[Contributing]] — branch strategy, commit/PR conventions, CI

## Status

The core search engine (tokenizer → inverted index → BM25 scoring → HTTP API) is being built incrementally; see [[Roadmap]] for progress. The [README](https://github.com/MovingJu/Doogle/blob/main/README.md) has a quick-start version of this same information.
