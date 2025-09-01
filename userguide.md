# NostrKV Connect User Guide

## Table of Contents
1. [Quick Start](#quick-start)
2. [Initial Setup](#initial-setup)
3. [Testing Scenarios](#testing-scenarios)
4. [Troubleshooting](#troubleshooting)
5. [Advanced Testing](#advanced-testing)

## Quick Start

### Prerequisites Checklist
- [ ] Node.js 20+ installed
- [ ] Redis 7+ running locally or accessible
- [ ] Docker installed (optional, for Redis)
- [ ] Access to at least one Nostr relay

### 1-Minute Setup
```bash
# Clone and setup
cd /Users/mini/code/Reddisconnect/nostrkv-connect
npm install

# Start Redis (if not running)
docker run -d -p 6379:6379 --name nostrkv-redis redis:7

# Copy and configure environment
cp .env.example .env
# Edit .env with your favorite editor
```

## Initial Setup

### Step 1: Generate Server Keys

First, generate a server keypair:

```bash
# Generate a new server key
npx tsx -e "import {generateSecretKey, nip19} from 'nostr-tools'; const sk = generateSecretKey(); console.log('nsec:', nip19.nsecEncode(sk)); console.log('npub:', nip19.npubEncode(sk));"
```

Save the `nsec` value to your `.env` file as `SERVER_NSEC`.

### Step 2: Configure Environment

Edit `.env` with these recommended test settings:

```bash
# Redis Configuration
REDIS_URL=redis://localhost:6379
REDIS_NAMESPACE=testapp:

# Nostr Configuration (use test relays)
RELAYS=wss://relay.damus.io,wss://nos.lol,wss://relay.nostr.band
SERVER_NSEC=<your-generated-nsec>

# Encryption Preference
ENCRYPTION_PREF=nip44

# Generous limits for testing
LIMITS_MPS=100
LIMITS_BPS=10485760
LIMITS_MAXKEY=512
LIMITS_MAXVAL=131072
LIMITS_MGET_MAX=50

# Logging
LOG_LEVEL=debug
```

### Step 3: Start the Server

```bash
# Build the TypeScript code
npm run build

# Start the server
npm start
```

You should see output like:
```
INFO [nostrkv-server]: Starting NostrKV Connect server
  serverPubkey: "..."
  serverNpub: "npub1..."
  namespace: "testapp:"
  relays: ["wss://relay.damus.io", "wss://nos.lol"]
INFO [relay-pool]: Connecting to relays
INFO [nostrkv-server]: Server started and listening for requests
```

## Testing Scenarios

### Test 1: Basic Connection Test

Generate a pairing URI and test basic connectivity:

```bash
# Generate URI (save the output)
npx tsx scripts/generate-uri.ts \
  --server-npub <your-server-npub> \
  --relays "wss://relay.damus.io,wss://nos.lol" \
  --namespace "testapp:" \
  --methods "get_info,get,set,del,exists,mget,expire,ttl" \
  --mps 100 \
  --bps 10485760 \
  --maxkey 512 \
  --maxval 131072 \
  --mget-max 50 \
  --name "Test Connection"
```

Run the demo client with the generated URI:

```bash
npx tsx scripts/demo-client.ts --uri "<generated-uri>"
```

Expected output:
- ✅ get_info returns server capabilities
- ✅ set/get operations work
- ✅ mget retrieves multiple values
- ✅ ttl/expire manage key lifetimes
- ✅ del removes keys

### Test 2: Namespace Isolation

Test that namespace restrictions work:

```bash
# Try to access keys outside namespace
npx tsx scripts/demo-client.ts \
  --uri "<your-uri>" \
  --method set \
  --key "wrongnamespace:key" \
  --value "should fail"
```

Expected: Error with code `RESTRICTED`

```bash
# Correct namespace usage (auto-prefixed)
npx tsx scripts/demo-client.ts \
  --uri "<your-uri>" \
  --method set \
  --key "mykey" \
  --value "should work"
```

Expected: Success, key stored as `testapp:mykey`

### Test 3: Rate Limiting

Test rate limit enforcement:

```bash
# Create a test script to hammer the server
cat > test-rate-limit.ts << 'EOF'
import 'websocket-polyfill';
import { DemoClient } from './scripts/demo-client.js';

async function testRateLimit(uri: string) {
  const client = new DemoClient(uri);
  
  console.log('Sending 150 requests rapidly...');
  const promises = [];
  
  for (let i = 0; i < 150; i++) {
    promises.push(
      client.sendRequest('get', { key: `test${i}` })
        .then(() => ({ success: true, index: i }))
        .catch(err => ({ success: false, index: i, error: err.message }))
    );
  }
  
  const results = await Promise.all(promises);
  const succeeded = results.filter(r => r.success).length;
  const failed = results.filter(r => !r.success).length;
  
  console.log(`Results: ${succeeded} succeeded, ${failed} failed`);
  console.log('Failed requests:', results.filter(r => !r.success).slice(0, 5));
  
  client.close();
}

testRateLimit(process.argv[2]);
EOF

npx tsx test-rate-limit.ts "<your-uri>"
```

Expected: After ~100 requests (your MPS limit), you should see `RATE_LIMITED` errors

### Test 4: Value Size Limits

Test payload size restrictions:

```bash
# Create large value (over limit)
npx tsx -e "
const largeValue = 'x'.repeat(200000);
const base64 = Buffer.from(largeValue).toString('base64');
console.log('Base64 size:', base64.length);
" > large-value.txt

# Try to set large value
npx tsx scripts/demo-client.ts \
  --uri "<your-uri>" \
  --method set \
  --key "largevalue" \
  --value "$(cat large-value.txt)"
```

Expected: Error with code `INVALID_VALUE` or `PAYLOAD_TOO_LARGE`

### Test 5: TTL and Expiration

Test key expiration:

```bash
# Set key with 5 second TTL
npx tsx scripts/demo-client.ts \
  --uri "<your-uri>" \
  --method set \
  --key "temp" \
  --value "expires soon" \
  --ttl 5

# Check TTL immediately
npx tsx scripts/demo-client.ts \
  --uri "<your-uri>" \
  --method ttl \
  --key "temp"

# Wait 6 seconds and check existence
sleep 6
npx tsx scripts/demo-client.ts \
  --uri "<your-uri>" \
  --method exists \
  --key "temp"
```

Expected: 
- TTL returns ~5 seconds
- After wait, exists returns false

### Test 6: Batch Operations (mget)

Test multiple key retrieval:

```bash
# Set multiple keys
for i in {1..10}; do
  npx tsx scripts/demo-client.ts \
    --uri "<your-uri>" \
    --method set \
    --key "item$i" \
    --value "Value $i"
done

# Retrieve all at once
npx tsx scripts/demo-client.ts --uri "<your-uri>" \
  --method mget \
  --key "item1,item2,item3,item4,item5,item6,item7,item8,item9,item10"
```

### Test 7: Audit Log Verification

Check audit logging is working:

```bash
# Connect to Redis and check audit log
redis-cli LRANGE "testapp:__audit" 0 10
```

Expected: JSON entries with redacted client info, method names, and timestamps

## Troubleshooting

### Common Issues and Solutions

#### Server won't start
```bash
# Check Redis is running
redis-cli ping
# Should return: PONG

# Check port availability
lsof -i :6379

# Verify .env file
cat .env | grep -E "REDIS_URL|SERVER_NSEC"
```

#### Connection timeouts
```bash
# Test relay connectivity
npx tsx -e "
import WebSocket from 'websocket-polyfill';
const ws = new WebSocket('wss://relay.damus.io');
ws.on('open', () => { console.log('Connected!'); ws.close(); });
ws.on('error', (e) => console.log('Error:', e));
"
```

#### Encryption errors
```bash
# Test with NIP-04 fallback
sed -i '' 's/ENCRYPTION_PREF=nip44/ENCRYPTION_PREF=nip04/' .env
npm start
```

#### Rate limit too restrictive
```bash
# Increase limits temporarily
export LIMITS_MPS=1000
export LIMITS_BPS=104857600
npm start
```

## Advanced Testing

### Performance Testing

Create a performance test script:

```bash
cat > perf-test.ts << 'EOF'
import 'websocket-polyfill';
import { DemoClient } from './scripts/demo-client.js';

async function perfTest(uri: string) {
  const client = new DemoClient(uri);
  const iterations = 100;
  const results = [];
  
  console.log(`Running ${iterations} operations...`);
  
  for (let i = 0; i < iterations; i++) {
    const start = Date.now();
    await client.sendRequest('set', {
      key: `perf${i}`,
      value: Buffer.from(`test${i}`).toString('base64')
    });
    const elapsed = Date.now() - start;
    results.push(elapsed);
    
    if (i % 10 === 0) console.log(`Progress: ${i}/${iterations}`);
  }
  
  const avg = results.reduce((a, b) => a + b, 0) / results.length;
  const min = Math.min(...results);
  const max = Math.max(...results);
  
  console.log(`
Performance Results:
  Average: ${avg.toFixed(2)}ms
  Min: ${min}ms
  Max: ${max}ms
  Total: ${results.reduce((a, b) => a + b, 0)}ms
  `);
  
  client.close();
}

perfTest(process.argv[2]);
EOF

npx tsx perf-test.ts "<your-uri>"
```

### Multi-Client Testing

Test concurrent connections:

```bash
cat > multi-client.ts << 'EOF'
import 'websocket-polyfill';
import { DemoClient } from './scripts/demo-client.js';

async function multiClient(uri: string, clientCount: number) {
  const clients = [];
  
  for (let i = 0; i < clientCount; i++) {
    clients.push(new DemoClient(uri));
  }
  
  console.log(`Testing with ${clientCount} concurrent clients...`);
  
  const promises = clients.map((client, index) => 
    client.sendRequest('set', {
      key: `client${index}`,
      value: Buffer.from(`Client ${index} data`).toString('base64')
    })
  );
  
  const results = await Promise.allSettled(promises);
  const succeeded = results.filter(r => r.status === 'fulfilled').length;
  
  console.log(`${succeeded}/${clientCount} clients succeeded`);
  
  clients.forEach(c => c.close());
}

multiClient(process.argv[2], 10);
EOF

npx tsx multi-client.ts "<your-uri>"
```

### Monitoring Server Health

Monitor server metrics in real-time:

```bash
# Watch Redis operations
redis-cli MONITOR

# In another terminal, watch audit log
watch -n 1 'redis-cli LRANGE "testapp:__audit" 0 5 | jq .'

# Check memory usage
redis-cli INFO memory
```

## Testing Checklist

### Basic Operations
- [ ] Server starts successfully
- [ ] get_info returns capabilities
- [ ] set stores values
- [ ] get retrieves values
- [ ] del removes keys
- [ ] exists checks presence
- [ ] mget batch retrieval
- [ ] expire sets TTL
- [ ] ttl checks remaining time

### Security & Limits
- [ ] Namespace isolation works
- [ ] Rate limiting enforces MPS
- [ ] Byte budget tracks usage
- [ ] Key size validation
- [ ] Value size validation
- [ ] mget count limits
- [ ] Escape attempts blocked

### Reliability
- [ ] Reconnects to relays
- [ ] Handles relay failures
- [ ] Idempotency works
- [ ] Audit logging functions
- [ ] Graceful shutdown

### Performance
- [ ] <100ms average latency
- [ ] Handles 60+ req/min
- [ ] Concurrent clients work
- [ ] Memory usage stable

## Next Steps

After successful testing:

1. **Production Setup**
   - Use dedicated Redis instance
   - Configure production relays
   - Set appropriate limits
   - Enable monitoring

2. **Client Integration**
   - Generate production URIs
   - Distribute to client apps
   - Monitor usage patterns

3. **Maintenance**
   - Review audit logs regularly
   - Rotate keys periodically
   - Update relay list as needed
   - Monitor performance metrics

## Support

For issues or questions:
- Check server logs: `npm start 2>&1 | tee server.log`
- Review audit trail: `redis-cli LRANGE "testapp:__audit" 0 100`
- Test relay connectivity independently
- Verify Redis is accessible

---

*Last updated: 2025-08-31*
*Version: 0.1.0 (Phase 0 - Spike)*