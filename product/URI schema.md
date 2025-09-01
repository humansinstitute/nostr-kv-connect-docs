
# NostrKV Connect — URI schema

Purpose
- Define the canonical pairing URI used by clients to connect to a NostrKV Connect server, mirroring NIP‑47 patterns while scoping access to a Redis namespace.

High‑level syntax
```
nostr+kvconnect://<SERVER_ID>?relay=<WSS_URL>&relay=<WSS_URL>
  &secret=<CLIENT_SECRET>
  &ns=<NAMESPACE>
  &cmds=<CSV_METHODS>
  &mps=<INT>&bps=<INT>&maxkey=<INT>&maxval=<INT>&mget_max=<INT>
  [&name=<LABEL>]
```
Where
- SERVER_ID: Server identity as npub (preferred) or 64‑hex pubkey
- relay: Repeatable WebSocket relay URL (wss). Multiple allowed
- secret: Client secret key as bech32 nsec (preferred) or 64‑hex
- ns: Redis namespace/prefix for this connection (e.g., `appA:`)
- cmds: Comma‑separated list of allowed/advertised methods
- mps: Requests per minute (sliding window)
- bps: Bytes per minute (sliding window)
- maxkey/maxval: Maximum key length (chars) and decoded value size (bytes)
- mget_max: Maximum keys allowed in one mget
- name: Optional human‑readable label for UIs

Example (npub + nsec)
```
nostr+kvconnect://npub1t9...abcd?
  relay=wss%3A%2F%2Frelay1.example&relay=wss%3A%2F%2Frelay2.example&
  secret=nsec1xyz...123&
  ns=appA%3A&
  cmds=get%2Cset%2Cdel%2Cexists%2Cmget%2Cexpire%2Cttl%2Cget_info&
  mps=60&bps=1048576&maxkey=256&maxval=65536&mget_max=16&
  name=NostrKV%20Connection
```

Parameter reference
- SERVER_ID (host)
  - Type: npub (bech32) or 64‑hex pubkey
  - Purpose: server identity used to address and verify DMs
  - Notes: Client decodes npub → 32‑byte pubkey

- relay (repeatable)
  - Type: wss URL
  - Purpose: transport relays used for encrypted DMs
  - Notes: Provide at least two; percent‑encoded inside URI

- secret (required)
  - Type: nsec (bech32) or 64‑hex private key
  - Purpose: client identity and credential; used to sign and decrypt
  - Security: Treat entire URI as a secret; rotate/revoke when leaked

- ns (required)
  - Type: string ending with colon (e.g., `appA:`)
  - Purpose: Redis namespace/prefix enforced by server
  - Notes: Percent‑encode ‘:’ → `%3A` within URI; server may auto‑prefix bare keys

- cmds (required)
  - Type: CSV of method names
  - Purpose: capability hint for clients; enforcement remains server‑side
  - Typical: `get,set,del,exists,mget,expire,ttl,get_info`

- mps / bps (required)
  - Type: integer
  - Purpose: sliding‑window limits (requests/min; bytes/min)

- maxkey / maxval / mget_max (required)
  - Type: integer
  - Purpose: size and batch safety limits

- name (optional)
  - Type: string (percent‑encoded)
  - Purpose: UI label for this connection in clients

Encoding rules
- All query parameters are URL‑encoded (URLSearchParams). Examples:
  - `wss://relay.example` → `wss%3A%2F%2Frelay.example`
  - `appA:` → `appA%3A`
  - Spaces in `name` → `%20`
- `cmds` uses commas; they need not be encoded, but encoding is tolerated.

Client parsing algorithm (reference)
1) Parse URL; read host as SERVER_ID; decode npub if needed to 32‑byte pubkey
2) Collect all `relay` params into a list
3) Read `secret` and construct client key (nsec or hex)
4) Read `ns`, `cmds`, and limits; store for UI defaults
5) Connect to all relays (read/write)
6) Subscribe for responses: kind 23195 authored by SERVER_ID, with p‑tag = client pubkey
7) Send requests as kind 23194 DMs to SERVER_ID (prefer NIP‑44, fallback NIP‑04)
8) On connect, call `get_info` and adapt behavior to server’s authoritative capabilities

Validation checklist
- SERVER_ID is valid npub or 64‑hex
- ≥1 relay present; each is valid wss URL
- secret present and valid (nsec or 64‑hex)
- ns ends with colon (client tolerates missing colon but server enforces)
- cmds non‑empty; unknown entries are ignored by server
- mps/bps/maxkey/maxval/mget_max are positive integers

Security notes
- The entire URI is sensitive (contains `secret`). Handle like an API key:
  - Never log; store in secure keychain if persisted
  - Prefer QR or secure deep link sharing
  - Rotate by issuing a new secret and revoking the old client pubkey server‑side
- Server policy is authoritative; the URI is a hint for client UX

Runtime source‑of‑truth
- `get_info` returns methods, ns, limits, and encryption capabilities.
- Clients should prefer `get_info` over URI hints when they diverge.

Compatibility
- SERVER_ID may be npub or hex; clients should support both
- secret may be nsec or hex; normalize internally
- Unknown query params should be ignored by clients

Examples

Minimal (single relay)
```
nostr+kvconnect://npub1...?
  relay=wss%3A%2F%2Frelay.example&
  secret=nsec1...&
  ns=appA%3A&
  cmds=get%2Cset%2Cget_info&
  mps=30&bps=262144&maxkey=128&maxval=16384&mget_max=8
```

Hex server id
```
nostr+kvconnect://1a2b3c4d...ff00?
  relay=wss%3A%2F%2Frelay1&relay=wss%3A%2F%2Frelay2&
  secret=2f1a0b...64hex&
  ns=tenant123%3A&
  cmds=get%2Cset%2Cdel%2Cexists%2Cmget%2Cexpire%2Cttl%2Cget_info&
  mps=60&bps=1048576&maxkey=256&maxval=65536&mget_max=16&
  name=Tenant%20123%20KV
```

Related docs
- Overview: [[Nostr/NostrKV-Connect/product/vision]]
- Architecture: [[Nostr/NostrKV-Connect/product/architecture]]
- Technical plan: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/03_technical_plan]]
- Examples: [[Nostr/NostrKV-Connect/feature/(active)_001_NostrKV_Connect/05_examples]]

## Sharing via QR Code

You can encode the full pairing URI as a QR code and scan it with a client to import the connection quickly. Treat the QR as highly sensitive (it contains the client secret).

CLI options
- qrcode-terminal (Node):
```bash
npx qrcode-terminal "nostr+kvconnect://npub1...?..."
```
- qrencode (macOS/Homebrew):
```bash
brew install qrencode
qrencode -o kvconnect.png "nostr+kvconnect://npub1...?..."
open kvconnect.png
```
- Python:
```bash
pip install qrcode[pil]
python - << 'PY'
import qrcode
uri = "nostr+kvconnect://npub1...?..."
img = qrcode.make(uri)
img.save('kvconnect.png')
print('Saved kvconnect.png')
PY
```

JavaScript (web) example
```html
<script src="https://cdn.jsdelivr.net/npm/qrcode/build/qrcode.min.js"></script>
<div id="qr"></div>
<script>
  const uri = "nostr+kvconnect://npub1...?...";
  QRCode.toCanvas(document.getElementById('qr'), uri, {
    errorCorrectionLevel: 'M', // M or Q recommended for reliability
    width: 256
  }, (err) => { if (err) console.error(err); });
</script>
```

Tips
- Keep URI length modest: avoid unnecessary params; QR version grows with payload size.
- Error correction: M or Q typically balances robustness and size.
- Screen brightness: increase brightness when scanning from displays.

## How to Share a Connection Safely

This URI is a bearer credential. Anyone with it can act as the client. Follow these practices:

Do
- Share only over secure channels (in‑person QR, encrypted messenger, or password manager share).
- Label the connection with a purpose‑specific name (e.g., “Staging Analytics Bot”).
- Use unique secrets per app/user. One app, one secret.
- Configure tight limits: minimal methods, small mps/bps, conservative maxval, small mget_max.
- Prefer private/paid relays if possible.
- Test with a non‑production namespace first.

Don’t
- Don’t paste URIs into public chats, tickets, or screenshots.
- Don’t log the URI/secret at any time (client or server).
- Don’t reuse the same secret across different applications.

Rotation & Revocation
- If exposure is suspected:
  1) Revoke the client pubkey on the server allowlist (blocklist unknowns by default).
  2) Generate a new URI (new client secret).
  3) Distribute the new URI over a secure channel.
- Periodic rotation policy (e.g., quarterly) reduces blast radius.

Verification on Client Import
- Confirm the server identity (npub or expected hex) matches what you intended to pair with.
- After import, call `get_info` and verify:
  - namespace (ns) is correct
  - methods are restricted as expected
  - limits (mps/bps/maxkey/maxval/mget_max) match your policy
- If anything differs, treat the connection as untrusted and rotate.

Incident Playbook (quick)
- Detected misuse → Revoke client → Audit last 1,000 entries → Rotate and reissue.
- Update allowlist and budget caps if needed to prevent recurrence.
