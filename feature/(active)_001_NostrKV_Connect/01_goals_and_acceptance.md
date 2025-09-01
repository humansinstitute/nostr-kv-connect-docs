# Goals & Acceptance Criteria (Workshop Draft)

## Goals
- Provide a NIP-47-style, per-connection, revocable capability to operate on a restricted Redis namespace over Nostr encrypted DMs.
- Enable third-party apps to read/write specific keys without direct network access to Redis.
- Ensure safety via strict namespacing, size limits, rate/byte budgets, and allowlisted commands.

## Non-Goals (v1)
- No arbitrary Lua scripting or server-side eval
- No cross-namespace ops or multi-DB management (single ns per connection)
- No binary streaming beyond value limits

## Acceptance Criteria
1) Pairing & Auth
- A client can pair using a URI and send a signed, encrypted request to the server’s pubkey via listed relays
- Server authenticates client by derived pubkey from secret and enforces connection permissions

2) Namespace Enforcement
- Any key outside configured ns is rejected with error code RESTRICTED
- Wildcards in mget are trimmed to ns; attempts to escape are rejected

3) Command Set (v1)
- Required: get, set (with optional ttl), del, exists, mget (<= N items), expire, ttl
- Optional: incrby (integer only), setnx
- All values base64-encoded in requests/responses

4) Quotas & Limits
- Enforced max key length, max value size, and max items per mget
- Rate limit (requests/minute) and byte budget (bytes/minute) enforced with proper errors (RATE_LIMITED)

5) Reliability & Idempotency
- Client uses unique id per request; server echoes id
- Retries do not duplicate side-effects beyond once for set/del (idempotency key window)

6) Security
- NIP-44 preferred, NIP-04 fallback
- Secrets never logged; metrics/logs redact keys and truncate values

7) Observability
- get_info method returns capabilities, limits, and remaining budget

## Open Questions
- Support for pattern-based mget (keys, scan) vs explicit key lists in v1?
- Value encoding: base64 vs utf8 strings with explicit content-type?
- Budget units: count-based only vs bytes in + bytes out separate counters?
- Should we add a server “namespace alias” so clients don’t need to prefix keys (server auto-prefix)?
- Do we need write auditing to a separate stream (e.g., append-only log in Redis)?
## Decisions Locked (2025-08-31)

- Namespacing: Single Redis DB with enforced key prefix (namespace). Server auto-prefixes logical keys from clients; optionally accept fully-qualified keys if they already start with ns.
- Commands (v1): get, set(+ttl), del, exists, mget(list), expire, ttl. Optional next: incrby, setnx. No scan/keys in v1.
- Budgets: Sliding-window rate limit (requests/min) and byte budget (bytes/min) per connection.
- Encryption: Prefer NIP-44 with negotiation via get_info; fallback to NIP-04 when necessary.
- Value encoding: Base64 for v1 (binary-safe). Consider UTF-8 with contentType in v2.
- Audit: Append-only audit stream enabled (method, key hash, value size, status, timestamps). Values/logs redacted.
