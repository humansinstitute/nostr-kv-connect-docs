# Phase Plan (Story Points)

Phase 1: Foundations (8)
- Pairing URI format finalization
- Relay connectivity (multi-relay publish/subscribe)
- Encrypted DM handling (NIP-04 + NIP-44)
- Request/response scaffolding with id correlation

Phase 2: Core KV (10)
- Namespace enforcement middleware
- Implement get, set(+ttl), del, exists, mget (list), expire, ttl
- Size limits and per-request validation

Phase 3: Safety & Budgets (8)
- Rate limiting (requests/min) and byte budgets
- Idempotency window and deduplication by id
- get_info capability reporting

Phase 4: Reliability & Observability (5)
- Multi-relay retries and backoff
- Structured logging and metrics (redacted)
- Basic admin CLI for revoke/rotate

Phase 5: Optional Commands & Polish (5)
- incrby, setnx
- Error taxonomy and docs polish
- Interop tests and example clients

Total: 36 story points
