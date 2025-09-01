# Implementation Review — Reddisconnect/nostrkv-connect (2025-08-31)

Context
- Source: ~/code/Reddisconnect/nostrkv-connect
- Protocol basis: [[Nostr/NostrKV-Connect/product/architecture]] and [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]]
- Planning docs: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/04_first_implementation_plan]]
- Examples: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]]

Summary
- Overall: Strong alignment with the planned architecture. Clear module separation, working demo client and URI generator, and end‑to‑end Nostr DM flow implemented. This is a very good Phase‑0 spike.
- Key strengths:
  - NIP‑44 preferred with NIP‑04 fallback implemented (src/crypto/dm.ts)
  - Clean relay abstraction and event publishing/subscribing (src/relays/relayPool.ts)
  - Proper method routing, zod schemas, idempotency cache (src/protocol/*)
  - Namespace manager and Redis adapters with base64 handling (src/namespacing/ns.ts, src/redis/kv.ts)
  - Audit logging to Redis list with trimming and stats (src/audit/audit.ts)
  - Developer tooling: scripts/generate-uri.ts and scripts/demo-client.ts

Top Priority Findings (Must fix before broader testing)
1) Missing authorization/allowlist (UNAUTHORIZED)
- Issue: Server accepts any pubkey and auto-creates a default connection with full method set and shared namespace (src/server.ts:createDefaultConnection, handleIncomingEvent).
- Risk: Any Nostr user could interact with the namespace if they can reach the relays.
- Action:
  - Require explicit allowlist for client pubkeys; unknown pubkeys should receive UNAUTHORIZED and no default connection should be created.
  - Persist allowed connections (pubkey → namespace, methods, limits) in Redis or a config file; expose admin CLI commands to add/remove.
  - Where: src/server.ts (creation path), plus a persistence layer (e.g., src/admin/store.ts) and admin loader on startup.

2) NamespaceManager rejects keys containing ‘:’ unless already prefixed
- Issue: ensureNamespace() treats any colon in a bare key as a different namespace and rejects (src/namespacing/ns.ts: hasWrongNamespace()) — so key "user:1" becomes invalid instead of auto-prefixing to "ns:user:1".
- Action:
  - Simplify: If key startsWith(namespace) → accept; else always prefix with namespace (after escape checks). Remove or relax hasWrongNamespace().
  - Keep escape checks for null byte etc., but don’t reject colons inside bare keys.

3) Byte budget accounting undercounts requests
- Issue: BudgetManager.checkBudget checks request size but request bytes are never consumed/recorded. Only response bytes are consumed (src/protocol/router.ts after building response).
- Risk: Repeated large requests won’t accrue against the byte budget; only responses do.
- Action:
  - After passing checkBudget, immediately call consumeBudget(connection, requestSize) before method execution.
  - Optionally also include the response size in consumption (keep existing line).

4) TTL validation missing for set/expire paths
- Issue: TTL is not validated against policy (e.g., max 30 days). Validator.validateTTL exists but is not applied (src/limits/validate.ts).
- Action:
  - In handleSet and handleExpire, when ttl is provided, validate with validateTTL() and return INVALID_VALUE on failure.

5) Logging of sensitive fields
- Issue: Several catch blocks log the full request object or raw key names (e.g., src/protocol/router.ts catch logs { error, request }; src/redis/kv.ts logs { key } on errors).
- Risk: Keys and possibly values (base64) end up in logs.
- Action:
  - Redact request on logging (log only method, id, and key hash). Replace raw key with a hash function consistently; never log values.
  - Centralize redaction helper (e.g., src/util/redact.ts) and apply across modules.

Important (Next to fix)
6) Verify incoming event signatures
- Issue: server.ts checks for presence of sig but does not verify. Use nostr-tools verifyEvent or similar.
- Action: Reject requests that fail signature verification with UNAUTHORIZED.

7) Budget/Rate introspection in get_info
- Enhancement: get_info could include remaining mps/bps and reset ETA to help clients behave well.
- Action: Add remaining/eta fields using RateLimiter and BudgetManager helpers.

8) NIP capabilities reporting
- Issue: dmCrypto.getCapabilities() always reports nip04: true (nip04Available never updated on failure).
- Action: Set nip04Available = false if nip04 encrypt/decrypt fails; update capabilities accordingly.

9) Idempotency window configurable
- Enhancement: IdempotencyCache window is hardcoded to 60s.
- Action: Read from env/config and pass to IdempotencyCache.

10) Response error on malformed JSON / decrypt failures
- Issue: On decrypt/parse errors, server returns early without replying; client times out.
- Action: Send an error response (INTERNAL or INVALID_VALUE) echoing the id if parseable; otherwise log and ignore.

Nice-to-have / Observability
11) Audit key naming and isolation
- Suggest storing audit at a reserved system key (e.g., _nkv:audit) or a separate DB to avoid clashes and accidental exposure via the same ns. Current `${ns}__audit` is acceptable but may collide if users rely on that suffix.

12) Relay subscription since
- Server uses since: now; this may miss requests published just before startup time skew. Consider since: now-5 or store last seen timestamp.

13) E-tag backreference
- Optionally add an 'e' tag referencing the request event id in responses to assist tracing across relays.

Code Pointers
- Authorization gap: src/server.ts (handleIncomingEvent, createDefaultConnection, add/removeConnection)
- NamespaceManager behavior: src/namespacing/ns.ts (hasWrongNamespace, ensureNamespace)
- Budget accounting: src/protocol/router.ts (add consumeBudget for request size); src/limits/budget.ts
- TTL validation: src/protocol/router.ts (handleSet, handleExpire); src/limits/validate.ts
- Logging redaction: src/protocol/router.ts (catch blocks), src/redis/kv.ts (error logs), src/audit/audit.ts (already redacts pubkey)
- Signature verification: src/server.ts (before decrypt)
- get_info enhancements: src/protocol/router.ts (handleGetInfo)
- dm capabilities: src/crypto/dm.ts (nip04Available flag handling)
- Idempotency window config: src/protocol/idempotency.ts (constructor param)

Acceptance Tests to Add (Phase‑0)
- Unauthorized client (not in allowlist) receives UNAUTHORIZED for all methods, including get_info.
- Namespace auto-prefix: sending keys with/without colons correctly maps into ns:key payloads.
- Budget: repeated large requests trip RATE_LIMITED; request+response sizes both contribute.
- TTL: set/expire reject ttl > max and non‑integer values.
- Encryption: force NIP‑44 failure path to NIP‑04; verify get_info reflects actual capabilities.
- Signature verification: tampered signature is rejected.
- Audit: recent entries reflect method counts, success/error, and trimmed size.

Priority Fix List (Story points)
1) Auth allowlist with UNAUTHORIZED default, runtime admin (6)
2) NamespaceManager colon handling + escape checks retained (3)
3) Budget consume request size + tests (3)
4) TTL validation on set/expire + tests (2)
5) Logging redaction pass (2)
6) Signature verification + tests (2)
7) get_info remaining budgets/ETA (1)
8) dm capabilities correctness (1)
9) Idempotency window configurable (1)
Total: 21 points

Ready-to-Implement Checklist
- [ ] Add persistent allowlist (Redis/hash or JSON) and require membership
- [ ] Modify ensureNamespace() to always prefix non‑ns keys regardless of internal colons
- [ ] Consume request bytes in BudgetManager and add tests
- [ ] Validate TTL in set/expire paths using Validator.validateTTL
- [ ] Redact logs; implement redact helper
- [ ] Verify event signatures; reject invalid
- [ ] Enhance get_info with remaining budgets/ETA and encryption caps
- [ ] Track nip04Available flag on failures
- [ ] Make idempotency window configurable via env

Links
- Plan: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/04_first_implementation_plan]]
- Goals/Acceptance: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/01_goals_and_acceptance]]
- Technical Plan: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]]
- Examples: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]]
- References: [[Nostr/NostrKV-Connect/integrations/references]]
