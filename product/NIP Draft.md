
# NIP-XX: NostrKV Connect (Scoped Key-Value Access over Nostr)

Status: Draft  
Created: 2025-08-31  
Authors: Humans Institute (Wingman Goose)  
License: CC0 1.0  
Depends on: NIP-01, NIP-04, NIP-44, NIP-47 (reference pattern)

Summary
- Define a standard request/response protocol for granting scoped, revocable access to a key-value store over Nostr encrypted direct messages (DMs).
- Reuses NIP-47’s model (URI pairing, encrypted DMs, request/response events, correlation by id) but targets key-value operations constrained by a namespace and safety limits.

Motivation
- Many Nostr applications need a small, remote, app-specific data store without exposing full database credentials or network access.
- This allows uses to Being your own DB to any Nostr app.
- This allows us to use Nostr public relays for minimal public data storage and keep app data offline in a db the user controls that is accessible from multiple apps and sessions. 
- A Nostr-native, per-connection, revocable capability enables safer integrations: users can expose only a namespace, only selected methods, and strict quotas.
- This mirrors the success of NIP-47 (wallet connect) while generalizing to non-financial KV operations.

Terminology
- KV Server: The service exposing a Nostr pubkey that accepts KV requests and talks to a backing store (e.g., Redis).
- KV Client: The application that connects via a pairing URI and sends requests.
- Namespace (ns): A server-enforced key prefix that bounds all operations (e.g., "appA:").
- Budget: Sliding-window constraints on requests/minute (mps) and bytes/minute (bps).

Transport and Event Kinds
- Transport: Encrypted Nostr DMs over relays.
- Encryption: SHOULD support NIP-44 (preferred). MUST support NIP-04 for compatibility.
- Event kinds:
  - Request: kind 23194
  - Response: kind 23195
- Tags:
  - p: Recipient pubkey (wallet/KV server for requests; client for responses). REQUIRED.
  - e: MAY include reference to the request event id in the response for traceability.
  - proto: MAY include a string identifier like ["proto","nkv/0"] to indicate version.

Pairing URI
- Scheme: `nostr+kvconnect://`
- Authority: `<SERVER_ID>` (npub bech32 or 64-hex pubkey)
- Query parameters (URLSearchParams; percent-encoded):
  - relay (repeatable): wss relay URL(s). REQUIRED (≥1)
  - secret: client secret key (nsec bech32 or 64-hex). REQUIRED
  - ns: namespace/prefix ending with ":" (e.g., `appA:`). REQUIRED
  - cmds: CSV of allowed/advertised methods. REQUIRED
  - mps: requests per minute (integer). REQUIRED
  - bps: bytes per minute (integer; counts request+response). REQUIRED
  - maxkey: max key length (chars). REQUIRED
  - maxval: max decoded value size (bytes). REQUIRED
  - mget_max: max keys per mget. REQUIRED
  - name: human-friendly label. OPTIONAL

Example
```
nostr+kvconnect://npub1...abcd?
  relay=wss%3A%2F%2Frelay1.example&relay=wss%3A%2F%2Frelay2.example&
  secret=nsec1xyz...123&
  ns=appA%3A&
  cmds=get%2Cset%2Cdel%2Cexists%2Cmget%2Cexpire%2Cttl%2Cget_info&
  mps=60&bps=1048576&maxkey=256&maxval=65536&mget_max=16&
  name=NostrKV%20Connection
```

Authentication and Authorization
- The client identity is the pubkey derived from `secret` (client’s Nostr sk).
- The server MUST authorize requests by this pubkey against an allowlist of provisioned connections (pubkey → {namespace, methods, limits}).
- Unknown or revoked clients MUST receive `UNAUTHORIZED`.

Request and Response Schema
- JSON payloads inside encrypted DMs.
- Request (decrypted content):
```
{ "method": "<name>", "params": { ... }, "id": "<unique-id>" }
```
- Response (decrypted content):
```
{ "result": { ... } | null, "error": { "code": "...", "message": "..." } | null, "id": "<same-id>" }
```
- The `id` field is REQUIRED in requests and MUST be echoed in responses for correlation.
- Servers SHOULD be idempotent by `id` for a bounded window to handle client retries.

Methods
- get_info
  - Request params: `{}`
  - Result:
    - `methods`: string[] of supported methods
    - `ns`: string namespace
    - `limits`: `{ mps, bps, maxkey, maxval, mget_max }`
    - `encryption`: `{ nip44: boolean, nip04: boolean }`
    - OPTIONAL: `remaining`: `{ mps_left, bps_left, resets_in_ms }`
- get
  - Params: `{ key: string }`
  - Result: `{ value: base64|null }`
- set
  - Params: `{ key: string, value: base64, ttl?: number }`
  - Result: `{ ok: boolean }`
- del
  - Params: `{ key: string }`
  - Result: `{ deleted: number }` (0 or 1)
- exists
  - Params: `{ key: string }`
  - Result: `{ exists: boolean }`
- mget
  - Params: `{ keys: string[] }` (explicit list; no patterns)
  - Result: `{ values: (base64|null)[] }`
- expire
  - Params: `{ key: string, ttl: number }`
  - Result: `{ ok: boolean }`
- ttl
  - Params: `{ key: string }`
  - Result: `{ ttl: number }` (seconds; -1 = no TTL; -2 = missing)

Notes
- Values are base64-encoded for binary safety.
- Methods beyond the above (e.g., `incrby`, `setnx`) MAY be implemented; servers MUST return `NOT_IMPLEMENTED` for unknown methods.

Namespace Enforcement
- The server MUST enforce that all keys operate within the configured namespace.
- RECOMMENDED: Servers accept either fully-qualified keys ("ns:key") or bare keys ("key") and auto-prefix them.
- Servers MUST reject keys with escape attempts (e.g., null byte) or other policy violations.

Limits and Budgets
- The server MUST enforce:
  - mps: requests/minute per client (sliding window)
  - bps: bytes/minute per client (sliding window), counting request and response payload sizes
  - maxkey: maximum key length (characters)
  - maxval: maximum decoded value size (bytes)
  - mget_max: maximum keys per mget
- Violations MUST yield `RATE_LIMITED` or `PAYLOAD_TOO_LARGE` as appropriate.

Relay Behavior
- Clients SHOULD connect to all `relay` URLs in the URI and publish requests (kind 23194) to all.
- Servers SHOULD publish responses (kind 23195) to the same set of relays.
- Both sides SHOULD implement retries and exponential backoff across relays.

Error Codes (normative set)
- UNAUTHORIZED: client is not permitted or was revoked
- RESTRICTED: method not allowed or key outside namespace
- RATE_LIMITED: mps or bps exceeded
- PAYLOAD_TOO_LARGE: key/value size or mget count exceeded
- INVALID_KEY: invalid key format or size
- INVALID_VALUE: invalid base64, TTL, or value size
- NOT_IMPLEMENTED: method not supported
- INTERNAL: unexpected server error

Security Considerations
- Treat the pairing URI as a bearer secret (contains client `secret`).
- NEVER log secrets. Logs SHOULD redact keys and truncate values.
- Enforce strict allowlists and budgets per client.
- Prefer NIP-44; fall back to NIP-04 for compatibility.
- Consider append-only audit logs for accountability (method, key hash, size, status, latency).

Interoperability and Compatibility
- This NIP mirrors NIP-47 semantics (URI pairing, DM transport, id correlation) for familiar UX and tooling.
- Capabilities at runtime are source-of-truth via `get_info`; URI hints MAY differ.
- Servers SHOULD accept server id as npub or 64-hex; clients SHOULD normalize secrets provided as nsec or 64-hex.

Examples
Request (set):
```
{
  "method": "set",
  "params": { "key": "user:1", "value": "SGVsbG8sIE5vc3RyS1Yh", "ttl": 3600 },
  "id": "7a1d3c2e-9e62-4e18-9f0d-6f9e2a3b9fd1"
}
```
Response (success):
```
{ "result": { "ok": true }, "error": null, "id": "7a1d3c2e-9e62-4e18-9f0d-6f9e2a3b9fd1" }
```
Response (error):
```
{ "result": null, "error": { "code": "RESTRICTED", "message": "Key outside namespace" }, "id": "7a1d3c2e-9e62-4e18-9f0d-6f9e2a3b9fd1" }
```

Reference and Prior Art
- NIP-47: Nostr Wallet Connect — pairing, request/response over DMs
- NIP-04: Encrypted Direct Message
- NIP-44: Encrypted Communication (XChaCha20-Poly1305)
- NIP-01: Basic protocol

Appendix A: Recommended Defaults (non-normative)
- maxkey: 256 chars; maxval: 64 KiB; mget_max: 16; mps: 60; bps: 1 MiB/min
- Idempotency window: ≥60s
- Accept both bare and fully-qualified keys; always store fully-qualified

Appendix B: Redis Mapping (non-normative)
- set stores decoded base64 value; get/mget returns base64
- ttl semantics map to Redis TTL (-1, -2) directly
- Audit log list key: reserved (e.g., "_nkv:audit")

Related internal docs (for context)
- Architecture: [[Nostr/NostrKV-Connect/product/architecture]]
- URI schema: [[Nostr/NostrKV-Connect/product/URI schema]]
- Technical plan: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]]
- Examples: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]]
