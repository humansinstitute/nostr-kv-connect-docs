# NostrKV Connect (NIP-47-style KV over Nostr)

Purpose: A Nostr Wallet Connect-style protocol and service that grants scoped, revocable, per-connection access to a remote Redis key-value store via encrypted Nostr DMs.

This project adapts the NIP-47 request/response pattern to a constrained command set (e.g., get/set/del/expire/mget) with strict namespacing and quotas so applications can safely write to owner-exposed Redis keys over Nostr.

Docs structure:
- product/
  - vision.md
  - architecture.md
- feature/
  - (active)_001_NostrKV_Connect/
    - 01_goals_and_acceptance.md
    - 02_phase_plan.md
    - 03_technical_plan.md
- integrations/
  - references.md
- changes/
  - changelog_31_08_25.md

---

Documentation structure (clickable):
- product/
  - [[Nostr/NostrKV-Connect/product/vision|vision]]
  - [[Nostr/NostrKV-Connect/product/architecture|architecture]]
  - [[Nostr/NostrKV-Connect/product/URI schema|URI schema]]
  - [[Nostr/NostrKV-Connect/product/NIP Draft|NIP Draft]]
  - [[Nostr/NostrKV-Connect/product/NWC vs NKVC comparison|NWC vs NKVC comparison]]
- feature/
  - (active)_001_NostrKV_Connect/
    - [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/01_goals_and_acceptance|01_goals_and_acceptance]]
    - [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/02_phase_plan|02_phase_plan]]
    - [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan|03_technical_plan]]
    - [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/04_first_implementation_plan|04_first_implementation_plan]]
    - [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples|05_examples]]
    - [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/06_implementation_review|06_implementation_review]]
- integrations/
  - [[Nostr/NostrKV-Connect/integrations/references|references]]
- changes/
  - [[Nostr/NostrKV-Connect/changes/changelog_31_08_25|changelog_31_08_25]]
