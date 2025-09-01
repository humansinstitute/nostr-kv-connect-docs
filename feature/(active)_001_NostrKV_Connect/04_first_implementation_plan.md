# Phase 0 — First Implementation Plan (Spike)
# Phase 0 — First Implementation Plan (Spike)

Quick links to context (read these first):
- Vision: [[Nostr/NostrKV-Connect/product/vision]]
- Architecture: [[Nostr/NostrKV-Connect/product/architecture]]
- Goals & Acceptance: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/01_goals_and_acceptance]]
- Phase Plan: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/02_phase_plan]]
- Technical Plan: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]]
- Examples (URI + payloads): [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]]
- References (NIP‑47, context7, Redis): [[Nostr/NostrKV-Connect/integrations/references]]
- Changelog: [[Nostr/NostrKV-Connect/changes/changelog_31_08_25]]
- Vault Index: [[index]]

Goal: Ship a minimal, end-to-end working prototype that mirrors NIP‑47 flow for a scoped Redis KV namespace over Nostr DMs, suitable for local + remote testing. (See Technical context: [[Nostr/NostrKV-Connect/product/architecture]] and [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]]).

Scope (v0.1)
- Transport: Encrypted Nostr DMs. Prefer NIP‑44, fallback NIP‑04 (auto-detect on decrypt). (Background: [[Nostr/NostrKV-Connect/integrations/references]])
- Kinds: 23194 (request), 23195 (response).
- Methods: get, set(+ttl), del, exists, mget(list), expire, ttl. (Parameters: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]]; Examples: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]])
- Namespace: single DB; server auto‑prefixes keys with ns, also accepts fully‑qualified ns:key. (Rules: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/01_goals_and_acceptance]])
- Limits: max key length, max value size, max mget items. Sliding‑window rate limit (req/min) + byte budget (bytes/min). (Limits defined: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/01_goals_and_acceptance]])
- Audit: Append‑only Redis list of redacted entries. (Rationale: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]])

Recommended Prototype Stack
- Language: Node.js (rapid prototyping, strong Nostr + Redis libs)
- Libraries:
  - Nostr: `nostr-tools` (NIP‑04), `@noble/curves` (crypto); NIP‑44 support via community module or local implementation. (See encryption notes: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]])
  - Redis: `ioredis`
  - Utilities: `uuid`, `pino` (structured logs), `rate-limiter-flexible` (or simple token bucket), `zod` (schema validation)

Runtime Configuration (ENV)
- REDIS_URL=redis://localhost:6379
- REDIS_NAMESPACE=appA:
- RELAYS=wss://relay1.example,wss://relay2.example
- SERVER_NSEC=<bech32 or hex>
- ENCRYPTION_PREF=nip44 (nip44|nip04)
- LIMITS_MPS=60
- LIMITS_BPS=1048576
- LIMITS_MAXKEY=256
- LIMITS_MAXVAL=65536
- LIMITS_MGET_MAX=16
(See reference values in: [[Nostr/NostrKV-Connect/product/architecture]])

Core Modules (no code, structure only)
- src/keys/
  - keyring.ts: load/validate SERVER_NSEC; derive npub
- src/relays/
  - relayPool.ts: connect to RELAYS, publish/subscribe helpers, backoff
- src/crypto/
  - dm.ts: encrypt/decrypt; try nip44 then nip04; advertise mode in get_info
- src/protocol/
  - schema.ts: zod schemas for request/response per method
  - router.ts: method dispatch; id correlation; error formatting
  - idempotency.ts: response cache (clientPubkey,id) -> result
- src/limits/
  - rate.ts: token bucket per client
  - budget.ts: bytes/min budget per client (count in+out)
  - validate.ts: key/value size checks, mget item cap
- src/namespacing/
  - ns.ts: ensure key in ns; auto‑prefix bare keys; reject wrong prefixes/escapes
- src/redis/
  - kv.ts: adapters for get, set, del, exists, mget(list), expire, ttl
- src/audit/
  - audit.ts: append‑only log to Redis list `${ns}__audit` (method, keyHash, size, status, ts)
- src/server.ts
  - bootstrap: connect relays, subscribe to kind 23194 for server pubkey; process messages
- src/admin/
  - uri.ts: generate pairing URI for a given client key and limits (CLI command)
(Design references: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]])

Message Shapes (content JSON)
- Request: { method, params, id }
- Response (success): { result, error: null, id }
- Response (error): { result: null, error: { code, message }, id }
(Full schemas + examples: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]] and [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]])

Minimal Methods (details)
- get: { key }
- set: { key, value(base64), ttl? }
- del: { key }
- exists: { key }
- mget: { keys: [key1, key2, ...] } // explicit list only (no patterns)
- expire: { key, ttl }
- ttl: { key }
(Contract notes: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]])

Error Codes (v0.1)
- UNAUTHORIZED, RESTRICTED, RATE_LIMITED, PAYLOAD_TOO_LARGE, INVALID_KEY, INVALID_VALUE, NOT_IMPLEMENTED, INTERNAL
(Alignment: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]])

Pairing URI (example)
See copy/paste example here: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]]

Acceptance for Phase 0
- Can start server with ENV, connect to >=2 relays, and receive a get_info request.
- Can answer get_info exposing methods, limits, ns, and encryption capability.
- Can execute end-to-end set/get/del/exists/mget/expire/ttl with id correlation and responses.
- Enforces ns, key/value size limits, and mget cap.
- Applies rate and budget limits with RATE_LIMITED errors.
- Writes audit entries with redacted info.
(See acceptance baseline: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/01_goals_and_acceptance]])

CLI/Tools (for the spike)
- generate-uri: emits pairing URI for a provided client nsec (or generates one) and chosen limits.
- demo-client: sends get_info, set, get, del against the server using the URI relays.
(Usage examples: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]])

Milestones & Story Points
- M0: Project bootstrap, config, key mgmt (3)
- M1: Relay pool + DM crypto (NIP‑44/04) (5)
- M2: Protocol router + idempotency + error taxonomy (4)
- M3: Namespace + limits + Redis adapters (5)
- M4: Rate + budget + audit (5)
- M5: CLI tools + demo client + docs (4)
Total: 26 points (Phase 0)
(Related plan: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/02_phase_plan]])

Handoff Instructions (dev setup)
1) Install: Node 20+, Redis 7+, Docker optional
2) Redis: docker run -p 6379:6379 redis:7
3) Keys: generate server nsec (nostr-tools CLI or similar); export SERVER_NSEC
4) Relays: choose two reliable relays; set RELAYS env
5) Run server: npm start (after wiring)
6) Generate URI: node scripts/generate-uri.js --ns appA:
7) Demo: node scripts/demo-client.js --uri <URI> set/get/del

Notes
- Keep secrets out of logs. Use masked logging. Store secrets in .env.local for local dev only.
- Prefer private relays for low noise; publish on all relays in URI.
- For NIP‑44, ensure both sides share capability; otherwise fallback to NIP‑04.
(Background reading: [[Nostr/NostrKV-Connect/integrations/references]] and [[Nostr/NostrKV-Connect/product/architecture]])
