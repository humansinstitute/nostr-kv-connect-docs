# Technical Plan (High-Level)

Protocols
- Event kinds: 23194 (request), 23195 (response), mirroring NIP-47
- Encryption: try NIP-44, fallback to NIP-04 (capability flag in get_info)
- Correlation: content.id required; echo in response

URI & Provisioning
- Server generates per-connection client secret (nsec/hex)
- Server defines: ns, allowed cmds, limits (mps, bps, maxkey, maxval, mget_max)
- URI includes relays and human-readable name

API Surface (content JSON)
- get_info: returns methods, limits, ns, budgets, encoding, encryption mode
- get: { key }
- set: { key, value, ttl? }
- del: { key }
- exists: { key }
- mget: { keys: [ ... ] } // explicit list, v1
- expire: { key, ttl }
- ttl: { key }
- Optional: incrby: { key, delta }

Responses
- Success: { result: { ... }, error: null, id }
- Error: { result: null, error: { code, message }, id }

Server Enforcement
- Validate sender pubkey against provisioned client key
- Auto-prefix keys or require ns prefix; reject escapes
- Validate sizes and method allowlist
- Rate-limit and budget accounting per connection
- Idempotency cache keyed by (client_pubkey, id)

Reliability
- Publish/subscribe on all relays from URI
- Exponential backoff and jitter
- Response timeout with clear errors client-side

Observability
- Redacted structured logs: method, key hash, size, status, latency
- Metrics: requests, errors by code, budget remaining, relay success

Security
- Secrets never logged; values redacted
- Option to enforce read-only connections (cmds subset)
- Revocation: block client pubkey; rotate URI

Testing
- Golden tests for each method
- Fuzz tests for key escaping and size limits
- Interop tests with at least two Nostr client libs
