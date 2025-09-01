# Examples: Pairing URI and Payloads

This file provides copy/paste-ready examples for local testing.

## Example Pairing URI
```
nostr+kvconnect://SERVER_NPUB_EXAMPLE?relay=wss%3A%2F%2Frelay1.example&relay=wss%3A%2F%2Frelay2.example&secret=nsec1example...&ns=appA%3A&cmds=get%2Cset%2Cdel%2Cexists%2Cmget%2Cexpire%2Cttl&mps=60&bps=1048576&maxkey=256&maxval=65536
```
Replace:
- SERVER_NPUB_EXAMPLE with the server’s npub
- relays with your chosen relays
- secret with the client’s nsec or 32-byte hex

## get_info (request/response)
Request content:
```json
{ "method": "get_info", "params": {}, "id": "11111111-1111-1111-1111-111111111111" }
```
Response content:
```json
{
  "result": {
    "methods": ["get","set","del","exists","mget","expire","ttl","get_info"],
    "ns": "appA:",
    "limits": {"mps":60,"bps":1048576,"maxkey":256,"maxval":65536,"mget_max":16},
    "encryption": {"nip44": true, "nip04": true}
  },
  "error": null,
  "id": "11111111-1111-1111-1111-111111111111"
}
```

## set
Request:
```json
{ "method": "set", "params": { "key": "user:1", "value": "SGVsbG8sIE5vc3RyS1Yh", "ttl": 3600 }, "id": "22222222-2222-2222-2222-222222222222" }
```
Response:
```json
{ "result": { "ok": true }, "error": null, "id": "22222222-2222-2222-2222-222222222222" }
```

## get
Request:
```json
{ "method": "get", "params": { "key": "user:1" }, "id": "33333333-3333-3333-3333-333333333333" }
```
Response:
```json
{ "result": { "value": "SGVsbG8sIE5vc3RyS1Yh" }, "error": null, "id": "33333333-3333-3333-3333-333333333333" }
```

## mget
Request:
```json
{ "method": "mget", "params": { "keys": ["user:1", "user:2"] }, "id": "44444444-4444-4444-4444-444444444444" }
```
Response:
```json
{ "result": { "values": ["SGVsbG8sIE5vc3RyS1Yh", null] }, "error": null, "id": "44444444-4444-4444-4444-444444444444" }
```

## del
Request:
```json
{ "method": "del", "params": { "key": "user:1" }, "id": "55555555-5555-5555-5555-555555555555" }
```
Response:
```json
{ "result": { "deleted": 1 }, "error": null, "id": "55555555-5555-5555-5555-555555555555" }
```

## exists
Request:
```json
{ "method": "exists", "params": { "key": "user:1" }, "id": "66666666-6666-6666-6666-666666666666" }
```
Response:
```json
{ "result": { "exists": false }, "error": null, "id": "66666666-6666-6666-6666-666666666666" }
```

## expire / ttl
expire request:
```json
{ "method": "expire", "params": { "key": "user:1", "ttl": 300 }, "id": "77777777-7777-7777-7777-777777777777" }
```
expire response:
```json
{ "result": { "ok": true }, "error": null, "id": "77777777-7777-7777-7777-777777777777" }
```

ttl request:
```json
{ "method": "ttl", "params": { "key": "user:1" }, "id": "88888888-8888-8888-8888-888888888888" }
```

ttl response:
```json
{ "result": { "ttl": 295 }, "error": null, "id": "88888888-8888-8888-8888-888888888888" }
```
