# Architecture

Components:
- Client: Holds secret (Nostr sk), connects to relays, sends KV requests as kind 23194 with JSON payload.
- KV Server: Wallet-like daemon; authenticates client pubkey, enforces permissions and quotas, executes Redis ops, replies with kind 23195.
- Redis Backend: Isolated DB or key prefix namespace.
- Relays: Set from pairing URI.

Pairing URI (proposal):
```
nostr+kvconnect://<SERVER_NPUB>?relay=<wss_url>&relay=<wss_url>&secret=<nsec_or_hex>&ns=<prefix>&cmds=get,set,del,expire&mps=60&bps=1048576&maxkey=256&maxval=65536
```
Where:
- ns: required key prefix namespace (e.g., "appA:")
- cmds: allowed methods (comma-separated)
- mps: max requests per minute
- bps: budget bytes per session window
- maxkey/maxval: size guards

Event schema:
- Request content: `{ "method": "set", "params": { "key": "<ns>mykey", "value": "base64", "ttl": 3600 }, "id": "uuid" }`
- Response content: `{ "result": { ... }, "error": null, "id": "same" }`
- Error: `{ "result": null, "error": { "code": "RESTRICTED", "message": "not allowed" }, "id": "same" }`

Security:
- Enforce namespace prefix server-side; reject keys outside ns.
- Deny if key/value size exceeds max.
- Rate limit + byte budget.
- Rotate/revoke by client pubkey.
- Prefer NIP-44; allow NIP-04 fallback.

Compatibility:
- Mirrors NIP-47 patterns for easy adoption.
- Methods: get, set, del, mget, expire, ttl, incrby (optional), exists.
