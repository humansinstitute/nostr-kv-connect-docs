# References

- NIP-47 (Nostr Wallet Connect): <https://nips.nostr.com/47>
- Context7: NIP-47 explainer: <https://context7.com/nostr-protocol/nips?topic=Nip-47>
- NostrMQ docs: <https://context7.com/humansinstitute/nostrmq>
- Redis commands reference: <https://redis.io/commands/>

Interoperability notes:
- Reuse NIP-47 handshake UX and encrypted DM event kinds (23194/23195).
- Use per-connection secrets and revocation.
- Constrain command set and enforce namespace on server.
