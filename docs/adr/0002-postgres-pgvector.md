# 0002: Use PostgreSQL with pgvector before a dedicated vector database

**Status:** Accepted
**Date:** 2026-12-12
**Applies to:** [Insurance underwriting desk](../reference-architectures/insurance-underwriting.md)

## Context

The system stores submission records, workflow checkpoints, an outbox for the write API, and embeddings of underwriting guidelines. Guideline volumes are thousands of documents, not millions.

## Options considered

1. PostgreSQL with the pgvector extension for everything.
2. PostgreSQL for records plus a dedicated search engine (OpenSearch or AI Search) for retrieval.
3. A specialist vector database alongside PostgreSQL.

## Decision

Option 1. One managed database to secure, back up, monitor and govern, with joins between a submission and its retrieved passages.

## Consequences

- Easier: security review, backups, one set of access controls.
- Harder: fewer search tuning options than a dedicated engine.
- Given up: built in hybrid ranking features of search engines.

## When we would revisit this

When retrieval evaluation shows hybrid search quality falling short, or volume grows by an order of magnitude, move retrieval to option 2.
