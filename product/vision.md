# Vision

Enable users to expose a minimal, secure, revocable, and auditable Redis key-space to third-party apps using Nostr as a transport and NIP-47-style request/response semantics.

Key principles:
- Safety first: per-connection namespaces, method allowlists, and budgets/quotas.
- Interop by design: mirror NIP-47 UX (URI pairing, relays list, secret) and message flow.
- Minimal viable command set for phase 1.
- Offline-tolerant: multiple relays, retries, idempotency.
- Privacy: encrypted DMs only (NIP-44 preferred, NIP-04 fallback).
