
# Grug Review — NostrKV Connect (initial)

Date: 2025-09-01
Reviewer: Goose (Grug Brain)
Scope:
- Read product docs (NIP Draft, architecture, URI schema, comparison)
- Review code at /Users/mini/code/Reddisconnect/nostrkv-connect (TypeScript server, protocol, limits, namespacing, crypto, redis, audit, web-demo)
- Focus on issues, security risks, and improvements.

Summary:
- Overall direction good: mirrors NIP-47, clean method set, namespaces, budgets, idempotency window.
- Some security holes and spec drift need addressing (authZ, logging of sensitive data, namespace usage, crypto fallbacks, budget accounting).
- Operational and DoS resilience can improve (rate/budget window accuracy, relay publish failure behavior, Redis binary handling, key hashing, allowlist model).
- Roadmap proposed at the end.
## Spec Conformance vs Implementation

High‑level check against NIP Draft:
- Transport: Encrypted DMs over relays with kinds 23194/23195 → Implemented (src/server.ts, src/crypto/dm.ts). OK.
- Pairing URI: Draft defines nostr+kvconnect:// with required params → CLI + admin generator implemented (scripts/generate-uri.ts, src/admin/uri.ts). OK, but see security notes.
- AuthN/AuthZ: Draft says server MUST authorize against allowlist; unknown MUST get UNAUTHORIZED → NOT IMPLEMENTED. Current server auto‑provisions any pubkey with full method set. Critical.
- Namespace enforcement: MUST enforce per‑connection namespace → Router constructed with a single global NamespaceManager. Per‑connection namespace in ClientConnection is ignored. Bug.
- Budgets: Sliding window mps/bps; count request+response → RateLimiter OK; BudgetManager checks request size but only consumes response bytes (request bytes not consumed). Partial.
- Methods schema: get_info/get/set/del/exists/mget/expire/ttl → Implemented with zod schemas. OK.
- Error taxonomy: Implemented constants, routed. OK, but UNAUTHORIZED never used.
- Idempotency: Cache by id per client for ≥60s → Implemented with 60s in‑mem cache. OK.
- Security considerations: Prefer NIP‑44, redact logs, allowlists → NIP‑44 pref OK; log redaction NOT enforced; allowlists NOT implemented.
- Response tags: MAY include e tag referencing request → Not included. Optional but recommended.

## Major Issues and Risks (Grug shout “NO”)

1) No Authorization/Allowlist (Critical)
- Evidence: src/server.ts → handleIncomingEvent() creates default connection for any event.pubkey via createDefaultConnection(); no allowlist or revocation; ErrorCodes.UNAUTHORIZED never used.
- Impact: Anyone who knows server’s pubkey and relays can read/write your namespace within configured limits. Full bypass of intended permission model.
- Fix:
  - Add allowlist storage (e.g., Redis hash or JSON file) mapping clientPubkey → {namespace, methods, limits}. Load on start; refresh on change.
  - On request: if client not in allowlist, return UNAUTHORIZED and do not process.
  - Add admin CLI to add/remove clients and rotate credentials.

2) Namespace Enforcement Uses Global Namespace Only (Critical)
- Evidence: ProtocolRouter constructed with new NamespaceManager(namespace from config), then uses this.namespaceManager.ensureNamespace(...). connection.namespace is ignored.
- Impact: If you intend different clients to have different namespaces, they all share the same server‑global namespace; can’t enforce per‑client isolation.
- Fix:
  - Either pass connection.namespace into NamespaceManager per request (construct temp manager), or refactor NamespaceManager to accept namespace parameter on ensureNamespace(key, namespace).

3) Signature Not Verified (High)
- Evidence: server.ts checks only if event.sig exists, does not verify with nostr-tools.
- Impact: Forged or tampered events accepted if they decrypt with server key (accidental) or if relays forward malformed content. Verification is standard practice.
- Fix:
  - Use verifyEvent or validated finalizeEvent semantics: import { verifyEvent } from 'nostr-tools' and verify before decrypt/process.

4) Logs Leak Sensitive Info (High)
- Evidence: src/redis/kv.ts logs { key } on errors and debug; admin/uri.ts prints full Test Connection URI including client nsec; README claims redaction but code doesn’t.
- Impact: Keys (and in demo, full bearer URIs) leak into logs/terminals and possibly telemetry.
- Fix:
  - Create a logger helper that redacts keys (hash) and never logs values; remove key from error logs or replace with short hash.
  - Gate printing of pairing URIs behind DEMO=1 or WEB_URL only; never print secrets by default.

5) Byte Budget Doesn’t Account Request Bytes (Med)
- Evidence: router.handleRequest → checkBudget(requestSize) but never consume request bytes; later consumeBudget(responseSize) only.
- Impact: Effective bps budget counts responses only; request spam undercounts.
- Fix:
  - After passing checkBudget, call budgetManager.consumeBudget(connection, requestSize) before executing handler.

6) Redis Binary Safety / Base64 Handling (Med)
- Evidence: KVAdapter.set stores Buffer; get/mget read strings and try to detect if already base64; ioredis returns strings by default, which may corrupt binary and make isBase64 heuristic unreliable.
- Impact: Data corruption or double‑encoding edge cases.
- Fix:
  - Initialize ioredis with returnBuffers: true for reads; always treat values as Buffer and encode to base64 for responses.
  - Drop isBase64 check; always return base64; always expect base64 input and store decoded bytes.

7) Weak Audit keyHash (Low→Med)
- Evidence: ProtocolRouter.hashKey uses base64 of key truncated to 8 chars.
- Impact: Easy to reverse/guess; collisions; privacy risk.
- Fix: Use SHA‑256(key) and store first 12–16 hex chars.

8) Relay Publish Semantics Likely Wrong (Med)
- Evidence: RelayPool.publish wraps this.pool.publish(this.relays, event) in Promise.allSettled; SimplePool.publish returns a single Promise, not per‑relay results.
- Impact: Logging of successful/failed counts incorrect; error handling assumptions wrong.
- Fix: Use pool.publish(relay, event) per relay and aggregate; or rely on pool.publish to throw on 0 publishes and treat as single result.

9) TTL Validation Not Applied (Low→Med)
- Evidence: Validator.validateTTL exists but handleSet/handleExpire don’t use it; schema allows ttl: number. No max TTL enforced.
- Impact: Unexpected huge TTLs, negative/float TTLs.
- Fix: In handleSet/handleExpire call validateTTL; update schema to require int and enforce max.

10) Missing UNAUTHORIZED Path (Med)
- Evidence: Error code constant exists but never emitted.
- Impact: Spec non‑compliance; clients can’t distinguish auth failure.
- Fix: Emit UNAUTHORIZED when client not in allowlist or method not provisioned.

11) Response Missing e Tag (Low)
- Evidence: Response event tags only include ['p', recipientPubkey].
- Impact: Harder correlation on relay side; optional but useful.
- Fix: Include ['e', requestEventId]. Requires carrying req event id through pipeline.

12) Unbounded connections Map (Low→Med)
- Evidence: server.ts caches every contacting pubkey with default perms.
- Impact: Memory growth; DoS vector.
- Fix: With allowlist this goes away; if keeping auto‑provision for dev, bound size and TTL evict.

13) Insecure Demo Web API (High if left enabled)
- Evidence: src/web-server.ts exposes /api/nostrkv with CORS "*" that directly writes to Redis with no auth.
- Impact: If demo server runs in prod by mistake, arbitrary cross‑origin writes to Redis namespace.
- Fix: Disable /api/* endpoints unless DEMO=1; restrict to localhost; require token; or remove entirely from production build.

14) NIP‑44 Fallback Flags Not Symmetric (Low)
- Evidence: encrypt() sets nip44Available=false after failure; decrypt() doesn’t update flags; nip04Available never updated.
- Impact: Minor inefficiency; repeated attempts.
- Fix: Track failures symmetrically; expose negotiated method in get_info.

15) Key Validation Policy Split (Low)
- Evidence: Validator.validateKey checks only length and null; NamespaceManager rejects wildcards/newlines.
- Impact: Two sources of truth; error code inconsistency.
- Fix: Centralize key policy in one module; have Validator call NamespaceManager checks or share utils.

## Smaller Gaps and Nits
- get_info could return remaining budgets and next reset time per spec suggestion.
- Add 'proto' tag like ["proto","nkv/0"] to request/response for versioning.
- Consider including server npub in get_info for client validation.
- Improve error messages: don’t echo user keys; standardize messages for client UX.
- Event verification: also check that event.tags contains ['p', serverPubkey] even though filtered.
- IdempotencyCache: add max entries cap per client, e.g., 5k per minute.
- Namespacing: consider explicit allow of key charset: ^[A-Za-z0-9:_\-./]+$; document clearly.

## Concrete Fix Suggestions (code‑level)

AuthZ and Namespace
- Add Allowlist store (Redis):
  - Key: nkvc:clients → hash of pubkey → JSON({ ns, methods, limits })
  - On server start, warm cache; on each request, fetch or cached TTL=60s.
  - Replace createDefaultConnection with lookup; unknown → UNAUTHORIZED.
- Use per‑connection namespace in router:
  - Replace this.namespaceManager.ensureNamespace(...) with new NamespaceManager(connection.namespace).ensureNamespace(...)
  - Or refactor NamespaceManager.ensureNamespace(key, ns)

Budgets
- In router.handleRequest, after checkBudget(requestSize) do budgetManager.consumeBudget(connection, requestSize).
- In get_info, include remaining budgets:
  - remaining: { mps_left: rateLimiter.getRemainingRequests(conn), bps_left: budgetManager.getRemainingBudget(conn), resets_in_ms: Math.max(rateLimiter.getResetTime(conn), budgetManager.getResetTime(conn)) }

Redis Adapter
- Construct Redis with { returnBuffers: true } or separate read client for buffers.
- get/mget: always return base64 from Buffer.
- Remove isBase64 heuristic.

Logging and Audit
- Create redactKey(key) → hex(SHA256(key)).slice(0,12)
- Replace all logger calls that include raw key with redactKey(key).
- AuditLogger: store keyHash using SHA‑256; consider separate stream or capped list per spec.

Crypto and Events
- Verify event signature via nostr-tools verifyEvent(event).
- Include ['e', requestEventId] in response tags.
- DMCrypto: improve fallback flags; expose getCapabilities including current preference.

Relay Pool
- Publish per relay or adapt to SimplePool semantics; fix logging counts.
- Reconnect logic: monitor errors and reconnect; today connectToRelay just logs.

Demo Safety
- Gate demo web server and printing of full URIs behind DEMO=1; default off.
- Add big banner and process.exit if DEMO not true and /api is hit.

## Threat Model (short)
- Primary: Unauthorized client writes/reads (fixed by allowlist + per‑connection namespace).
- Secondary: DoS via request/byte flood (fix budget consumption for requests, cap idempotency cache and connections map).
- Tertiary: Data leakage via logs (redaction), demo endpoints left on, or weak audit hashing.
- Crypto: Inability to decrypt → fallback; ensure verification and tag checks; prefer NIP‑44.

## Roadmap (Grug keep simple, ship value)

Phase 0 — Hotfixes (today)
- Implement allowlist check; unknown → UNAUTHORIZED.
- Use connection.namespace in NamespaceManager per request.
- Verify event signatures; add ['e', req-id] tag in responses.
- Consume request bytes into budget.
- Gate demo features and URI printing behind DEMO=1; default OFF.

Phase 1 — Security Hardening (this week)
- Centralize key validation; reject wildcards/newlines consistently; update messages.
- Redis adapter: switch to buffer‑safe I/O; remove isBase64.
- Audit: SHA‑256 key hash; add stats endpoint (audit.getStats) surfaced via admin CLI.
- Logging: redact keys; remove values; downgrade logs to info/ warn prod.

Phase 2 — Protocol Polish (next)
- Add get_info.remaining (mps_left, bps_left, resets_in_ms) and encryption caps.
- Add 'proto' tag for version; document NIP draft alignment in README.
- Return PAYLOAD_TOO_LARGE for over‑maxval and mget overflows consistently.

Phase 3 — Ops & DoS Resilience
- Cap IdempotencyCache size per client and global; LRU with TTL.
- Bound connections map or keep only allowlisted; optional cache TTL for entries.
- Better relay error handling and reconnect; metrics for publish success ratio.

Phase 4 — Nice‑to‑have Features
- Optional methods: setnx, incrby, mset; gated by allowlist.
- Admin API/CLI to manage allowlist in Redis.
- Exportable audit log (ndjson) with redacted fields; optional S3 sink.

## Notes on Spec vs Code Drift
- README claims “All keys/values redacted in logs” — not true; fix or update doc.
- NIP Draft says server SHOULD accept fully‑qualified or bare keys and auto‑prefix — current NamespaceManager supports both. OK.
- NIP Draft recommends append‑only audit — implemented via Redis list with trim. OK.
- Counting bytes: spec says count request+response; implement full consumption as above.

## Quick Test Checklist After Fixes
- Unknown client → UNAUTHORIZED.
- Known client limited to their namespace; attempt other ns → RESTRICTED.
- Budgets enforce both ways: burst until bps exhausted with large set; subsequent get_info shows remaining.
- Logs show only redacted keys; no secrets printed.
- Redis values round‑trip as base64 for binary payloads.

— End of review (v1).