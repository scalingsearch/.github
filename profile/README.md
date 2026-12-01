<!--
SPDX-License-Identifier: Apache-2.0
Copyright (C) 2026 scalingsearch
-->

# Scaling Search and Retrieval for Contextual AI

**Companion code for the O'Reilly book by Nicholas Knize:
*Scaling Search and Retrieval for Contextual AI: From Data Structures to Distributed Systems*.**

AI models are only as good as the context they can retrieve. Behind every
retrieval-augmented application is a search system deciding what the model
gets to see, and how fast. This book explains how those systems work from the
inside: indexing and query execution, storage and compression, sharding and
distributed coordination, vector and hybrid retrieval, and integration with
AI systems.

The book takes a systems-first, vendor-neutral approach. Rather than
explaining how to operate one product, it teaches how the tools themselves are
built. The code here follows the same idea: small, readable implementations of
the core mechanisms, each with tests and an honest benchmark, so you can see
what every design choice costs.

## Start here

**[scalingsearch/examples](https://github.com/scalingsearch/examples)**: all of the book's code, one directory per chapter.

```sh
git clone https://github.com/scalingsearch/examples.git
cd examples/ch01-grep-vs-index
./bench.sh            # build a search engine and race it against grep and ripgrep
```

## Chapter guide

| Part | Chapter | Example |
|---|---|---|
| **I. Search Fundamentals** | 1. What Is a Search Engine, Really? | [`ch01-grep-vs-index`](https://github.com/scalingsearch/examples/tree/main/ch01-grep-vs-index): an inverted index with BM25 scoring, benchmarked against grep and ripgrep |
| | 2. Data Structures for Search | [`ch02-hnsw`](https://github.com/scalingsearch/examples/tree/main/ch02-hnsw): an HNSW vector index from scratch, with the recall-vs-speed trade-off measured against exact search |
| | 3. Document Ingestion and Indexing Pipelines | Coming soon |
| | 4. Segment Files and Storage Models | Coming soon |
| | 5. Query Execution and Scoring | Coming soon |
| | 6. The Write Stuff: Buffering and Flushing | Coming soon |
| **II. Scaling Outward** | 7. Sharding and Index Partitioning | Coming soon |
| | 8. Coordinated Distributed Search | Coming soon |
| | 9. Snapshots and Storage Strategy | Coming soon |
| **III. Modern Retrieval and AI Integration** | 10. Hybrid Search: Fields, Vectors, and Filters | Coming soon |
| | 11. Retrieval as Context for AI Systems | Coming soon |
| | 12. Multimodal Retrieval and Context Construction | Coming soon |
| **IV. Deploying and Operating a Search Platform** | 13. Trustworthy Retrieval Systems | Coming soon |

Watch or star [the examples repository](https://github.com/scalingsearch/examples)
to hear when new chapters land.

## Contributing

Corrections, clearer code, and benchmark results from other hardware are all
welcome. Every commit needs a [Developer Certificate of Origin](https://developercertificate.org/)
sign-off (`git commit -s`); see
[CONTRIBUTING.md](https://github.com/scalingsearch/examples/blob/main/CONTRIBUTING.md).

Found a problem in an example? [Open an issue](https://github.com/scalingsearch/examples/issues).
For questions about the book itself, contact O'Reilly at support@oreilly.com.

## License

The code is licensed under [Apache 2.0](https://github.com/scalingsearch/examples/blob/main/LICENSE).
The book, its cover image, and related trade dress are trademarks of O'Reilly Media, Inc.
