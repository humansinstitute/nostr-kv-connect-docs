# Nostr Wallet Connect (NIP‑47) vs NostrKV Connect — Architecture & Approach Comparison

Status: Draft  
Related: [[Nostr/NostrKV-Connect/product/NIP Draft]] · [[Nostr/NostrKV-Connect/product/URI schema]] · [[Nostr/NostrKV-Connect/product/architecture]] · [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]] · [[Nostr/NostrKV-Connect/integrations/references]]

## Purpose & Scope
This document contrasts Nostr Wallet Connect (NIP‑47) and NostrKV Connect (NKVC) to clarify shared patterns, key differences, and implications for implementers.

## At‑a‑Glance

| Dimension         | Nostr Wallet Connect (NIP‑47)                                                                            | NostrKV Connect (NKVC)                                                                                           |
| ----------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Primary resource  | Lightning wallet/payment agent                                                                           | Key‑Value store (e.g., Redis)                                                                                    |
| Risk model        | Financial value transfer                                                                                 | Data integrity/availability                                                                                      |
| Pairing mechanism | URI with relays + client secret                                                                          | URI with relays + client secret + namespace + limits                                                             |
| Transport         | Encrypted DMs over relays (NIP‑04/44)                                                                    | Same (NIP‑04/44)                                                                                                 |
| Event kinds       | 23194 request / 23195 response                                                                           | Same                                                                                                             |
| AuthZ scope       | Method allowlist, spend limits/budgets                                                                   | Method allowlist, namespace, size & rate/byte budgets                                                            |
| Core methods      | get_info, get_balance, make_invoice, pay_invoice, lookup_invoice                                         | get_info, get, set, del, exists, mget, expire, ttl                                                               |
| Budgets           | Spend limits (msat), optional renewal windows                                                            | Requests/min (mps), bytes/min (bps), size limits                                                                 |
| Values            | Lightning invoices, preimages, hashes                                                                    | Base64‑encoded arbitrary values                                                                                  |
| Namespacing       | N/A                                                                                                      | Server‑enforced key prefix (ns)                                                                                  |
| Error set         | UNAUTHORIZED, RESTRICTED, RATE_LIMITED, INSUFFICIENT_BALANCE, INVALID_INVOICE, NOT_IMPLEMENTED, INTERNAL | UNAUTHORIZED, RESTRICTED, RATE_LIMITED, PAYLOAD_TOO_LARGE, INVALID_KEY, INVALID_VALUE, NOT_IMPLEMENTED, INTERNAL |
| Idempotency       | Correlate by id; payment semantics critical                                                              | Correlate by id; cache responses in a window to avoid replay side‑effects                                        |
| Audit             | Wallet domain specific                                                                                   | Recommended append‑only redacted audit stream                                                                    |

## Shared Patterns
- Nostr‑native connectivity via encrypted DMs; no direct network access to the backend required by clients.
- Pairing URI exchanged out‑of‑band, treated as a bearer secret (client identity).
- Request/response events with correlation id; relays listed in URI; multi‑relay publish/subscribe; retries/backoff recommended.
- Server is authoritative for capabilities; clients should adapt based on `get_info`.

## Key Differences
1) Resource & Safety Model
- NIP‑47: moves money; budgets typically msats, method scope is payment‑oriented.
- NKVC: manipulates data; budgets are mps/bps; strong namespace/size caps to contain blast radius.

2) Pairing URI Parameters
- Common: `relay*`, `secret` (client nsec or hex), server identity in authority (npub or hex).
- NIP‑47 specifics (commonly seen): may include `lud16`, spend caps, wallet labels.
- NKVC specifics: `ns`, `cmds`, `mps`, `bps`, `maxkey`, `maxval`, `mget_max`, optional `name`.

3) Methods
- NIP‑47 focuses on Lightning: `make_invoice`, `pay_invoice`, etc.
- NKVC focuses on KV: `get`, `set(ttl)`, `del`, `exists`, `mget`, `expire`, `ttl`.

4) Namespacing
- NIP‑47: N/A.
- NKVC: Required namespace (prefix). Server SHOULD accept bare keys and auto‑prefix; MUST reject escape attempts.

5) Value Encoding
- NIP‑47: invoices and preimages as text/hex; amounts as integers.
- NKVC: values MUST be base64‑encoded for binary safety.

6) Budgets & Limits
- NIP‑47: msat budgets; possibly daily renewal; fees/amount validation.
- NKVC: sliding window requests/min and bytes/min; max key length/value size; mget batch cap.

7) Error Semantics
- Overlap on UNAUTHORIZED/RESTRICTED/RATE_LIMITED/NOT_IMPLEMENTED/INTERNAL.
- Domain errors differ: NIP‑47 uses e.g., INSUFFICIENT_BALANCE/INVALID_INVOICE; NKVC uses INVALID_KEY/INVALID_VALUE/PAYLOAD_TOO_LARGE.

8) Observability
- NIP‑47: wallet telemetry; not standardized.
- NKVC: recommends append‑only audit log (method, key hash, value size, status, latency).

## Message Schema Comparison
- NIP‑47 Request (example):
```json
{ "method": "pay_invoice", "params": { "invoice": "lnbc1..." }, "id": "..." }
```
- NKVC Request (example):
```json
{ "method": "set", "params": { "key": "user:1", "value": "SGVsbG8=" }, "id": "..." }
```
- Both respond with:
```json
{ "result": { ... } | null, "error": { "code": "...", "message": "..." } | null, "id": "..." }
```

## get_info Differences
- NIP‑47: exposes methods, network, spend caps/budgets; sometimes node alias/pubkey.
- NKVC: exposes methods, namespace, limits (mps/bps/maxkey/maxval/mget_max), and encryption capabilities; MAY include remaining budgets/ETA.

## Security Considerations
- Both:
  - Treat URI as a bearer secret (contains client secret).
  - Prefer NIP‑44; fallback to NIP‑04.
  - Use multiple relays and retries.
- NKVC additionally:
  - Enforce namespace and size caps server‑side.
  - Strongly recommend redacted audit logging.

## UX & Operational Differences
- NIP‑47: users grant spend‑scoped permissions; UIs revolve around invoices and balances.
- NKVC: users grant namespace‑scoped permissions; UIs revolve around keys, values, TTLs, and quotas.

## Interoperability
- Both can coexist: same event kinds with distinct method sets and server identities.
- Client libraries can share the same DM crypto, relay logic, and request/response machinery.

## Deployment Patterns
- NIP‑47 wallet daemons speak to LN backends (lnd/lnbits/etc.).
- NKVC servers speak to Redis (recommended) or other KV stores via adapters.
- Multi‑tenant: NKVC connections isolated by per‑connection namespace and client pubkey allowlist.

## When to Use Which
- Choose NIP‑47 when the task is payment‑related (LN invoices, zaps, balances).
- Choose NKVC when an app needs scoped read/write to a small set of keys without exposing DB credentials or network access.

## Open Questions (Cross‑cutting)
- Capability negotiation: standardized field for encryption preferences and protocol versions.
- Budget semantics: standardized renewal patterns vs. sliding windows.
- Standard error taxonomy extensions for data ops (e.g., key pattern misuse) vs financial ops.

## References
- NIP‑47: Wallet Connect — pairing over DMs  
  See: [[Nostr/NostrKV-Connect/integrations/references]] (external links included)
- NKVC: Draft spec  
  See: [[Nostr/NostrKV-Connect/product/NIP Draft]]
