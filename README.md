# Sovereign Identity Substrate

**Identity-as-Kernel • JSONFlow Protocol • Transport-Agnostic Messaging**

A revolutionary communication architecture where your identity is a cryptographic keypair you control, and phone numbers, email addresses, and social platforms become optional, disposable transports.

---

## The Problem

Current communication systems have fundamental architectural flaws:

- **Your phone number IS your identity** → Lose the number, lose your identity
- **Your email IS your identity** → Locked to provider, can't easily switch
- **Platform accounts ARE your identity** → Deplatformed = erased from existence
- **Carrier lock-in** → Can't leave without losing continuity
- **Mandatory billing** → Must pay carriers/platforms to maintain identity

## The Solution

**Invert the stack:** Identity is the kernel, everything else is just transport.

```
┌─────────────────────────────────────────────┐
│  Layer 3: Transport Adapters (Optional)      │
│  SMS Bridge | Email | Video | WebRTC | IPFS │
├─────────────────────────────────────────────┤
│  Layer 2: JSONFlow Protocol (Universal)      │
│  Structured, signed messages for all intents │
├─────────────────────────────────────────────┤
│  Layer 1: Cryptographic Identity (Kernel)    │
│  Self-custodied keypair = Sovereign Address  │
└─────────────────────────────────────────────┘
```

### Key Innovations

1. **Sovereign Address:** Cryptographic identity you control forever
2. **JSONFlow Protocol:** Universal message format for text, email, video, calls
3. **Transport Adapters:** Phone/email are optional edge services, not your identity
4. **Zero Lock-in:** Swap carriers, providers, platforms instantly
5. **Optional Billing:** Peer-to-peer is free; pay only for legacy gateway access

---

## Quick Start

### Installation

```bash
npm install
npm run dev
```

Open http://localhost:5173

### First Steps

1. **Generate Your Sovereign Address**
   - Click "Generate Sovereign Address"
   - Your cryptographic keypair is created and stored locally
   - Your public key becomes your permanent identity

2. **Send Your First Message**
   - Messages are JSONFlow structures, not tied to any transport
   - They route based on recipient preferences (SMS, email, app, etc.)

3. **Attach Transport Adapters** (Optional)
   - Add an SMS bridge to receive texts at a phone number
   - Add an email bridge to map your address to a mailbox
   - These are disposable—drop them anytime

---

## Architecture Overview

### Layer 1: Identity (Kernel)

Your identity is a **cryptographic keypair**:

- **Private Key:** Stored locally, never transmitted, used to sign all messages
- **Public Key:** Your Sovereign Address (formatted as a DID)
- **Properties:** Permanent, portable, self-custodied, universal

**Example Sovereign Address:**
```
did:sov:8d7f3a9b2c1e4f6a8b3d5e7f9a1b2c3d4e5f6a7b
```

This is YOUR identity. It never changes. It doesn't depend on any carrier or platform.

### Layer 2: JSONFlow (Interface)

All communication uses **JSONFlow messages**—structured, signed JSON:

```json
{
  "version": "1.0",
  "from": "did:sov:sender_address",
  "to": "did:sov:recipient_address",
  "intent": "deliver_message",
  "content": "Hello, sovereign network!",
  "preferences": ["sms", "app", "email"],
  "timestamp": 1704067200000,
  "id": "msg_1704067200_abc123",
  "signature": "3045022100..."
}
```

**Why JSONFlow?**
- One message format works across ALL transports
- No need to think in terms of "SMS vs email vs social post"
- Just create intent, specify preferences, let the network route it

### Layer 3: Transport Adapters (Edge)

Traditional communication channels become **optional adapters**:

#### SMS Bridge
- Attach a phone number temporarily
- Routes JSONFlow messages to legacy phone networks
- Drop the number anytime—your identity is unchanged

#### Email Bridge
- Map your Sovereign Address to SMTP/IMAP mailboxes
- Swap email providers without losing continuity
- Contacts message your DID, not your email

#### Video Feed
- Publish videos to IPFS (content-addressed storage)
- Emit JSONFlow "publish_video" events with CIDs
- Subscribers pull from IPFS—no platform middleman

#### WebRTC Adapter
- Direct peer-to-peer voice/video calls
- No central server required
- Initiated via JSONFlow workflow messages

---

## Core Concepts

### 1. Identity Portability

**Old System:**
```
Phone Number = Identity
Change carrier → Port number (3-7 days, possible failure)
```

**Sovereign System:**
```
Keypair = Identity
Change carrier → Detach old SMS bridge, attach new one (instant)
```

**Result:** Zero downtime, no porting process, true portability.

### 2. No Vendor Lock-in

**Old System:**
- Gmail owns your inbox
- AT&T owns your number
- Instagram owns your followers

**Sovereign System:**
- You own your keypair
- Transports are disposable
- Contacts follow your Sovereign Address, not your email/number/handle

### 3. Optional Billing

**Old System:**
- Must pay carrier for phone service
- Must pay email provider (or tolerate ads)
- Must tolerate platform rules to maintain access

**Sovereign System:**
- Peer-to-peer messaging: Free
- SMS gateway: Pay only if you choose to attach a number
- Email bridge: Free (self-host) or optional paid service
- Video distribution: IPFS is free/cheap

---

## Use Cases

### Use Case 1: Leave Your Carrier Without Losing Your Number

**Scenario:** You want to switch from AT&T to T-Mobile.

**Traditional:**
1. Initiate port request
2. Wait 3-7 days
3. Hope nothing breaks
4. Still tied to new carrier

**Sovereign Identity:**
1. Open settings
2. Detach AT&T SMS bridge
3. Attach T-Mobile SMS bridge
4. Done (instant, zero downtime)
5. Your Sovereign Address never changed—contacts can still reach you

### Use Case 2: Escape Gmail

**Scenario:** You've been using Gmail for 10 years but want to switch to ProtonMail.

**Traditional:**
1. Create ProtonMail account
2. Manually notify hundreds of contacts
3. Forward Gmail to ProtonMail
4. Eventually lose access to old emails
5. Break continuity

**Sovereign Identity:**
1. Map your Sovereign Address to ProtonMail
2. Optionally keep Gmail as secondary bridge
3. All contacts message your DID (not your email)
4. Swap email providers anytime without breaking anything

### Use Case 3: Publish Videos Without Platform Dependency

**Scenario:** You want to build an audience without depending on YouTube.

**Traditional:**
1. Upload to YouTube
2. YouTube owns your subscriber relationship
3. Algorithm decides who sees your content
4. Banned = lose everything

**Sovereign Identity:**
1. Upload video to IPFS
2. Get Content ID (CID)
3. Publish JSONFlow message: `{"intent": "publish_video", "cid": "QmX..."}`
4. Subscribers pull from IPFS
5. No middleman, no deplatforming risk

---

## Technical Details

### Message Structure

Every communication is a **JSONFlow message**:

```json
{
  "version": "1.0",
  "from": "did:sov:sender",
  "to": "did:sov:recipient",
  "intent": "deliver_message | publish_video | initiate_call | ...",
  "content": { /* intent-specific payload */ },
  "preferences": ["sms", "app", "email", "webrtc", "ipfs"],
  "timestamp": 1704067200000,
  "id": "msg_unique_id",
  "signature": "cryptographic_signature"
}
```

### Intent Types

| Intent | Description | Example |
|--------|-------------|---------|
| `deliver_message` | Send text message | Basic chat |
| `deliver_email` | Send email-style message | Longer communication |
| `publish_video` | Publish video to feed | Social broadcasting |
| `initiate_call` | Start voice/video call | Real-time communication |
| `share_file` | Share file via CID | Document sharing |
| `update_status` | Broadcast status | Social presence |

### Cryptographic Signing

All messages are cryptographically signed:

```javascript
// Create message
const message = {
  from: sovereignAddress,
  to: recipientAddress,
  intent: 'deliver_message',
  content: 'Hello!',
  timestamp: Date.now()
};

// Sign
const signature = await crypto.subtle.sign(
  { name: "ECDSA", hash: "SHA-256" },
  privateKey,
  new TextEncoder().encode(JSON.stringify(message))
);

// Attach signature
message.signature = arrayBufferToBase64(signature);

// Send
await sendMessage(message);
```

### Verification

Recipients verify signatures before accepting messages:

```javascript
const isValid = await crypto.subtle.verify(
  { name: "ECDSA", hash: "SHA-256" },
  senderPublicKey,
  base64ToArrayBuffer(message.signature),
  new TextEncoder().encode(JSON.stringify(messageWithoutSig))
);

if (isValid) {
  // Accept message
} else {
  // Reject (possible forgery)
}
```

---

## Transport Adapters

### SMS Bridge

**Purpose:** Route JSONFlow messages to traditional phone networks.

**Architecture:**
```
Your App → JSONFlow Message → SMS Gateway (Twilio) → Carrier → Recipient Phone
```

**Configuration:**
```json
{
  "sovereign_address": "did:sov:user123",
  "sms_bridges": [
    {
      "number": "+1-555-0100",
      "provider": "twilio",
      "api_key": "...",
      "active": true
    }
  ]
}
```

**Key Point:** The phone number is a **temporary handle**. Drop it anytime. Your Sovereign Address is permanent.

### Email Bridge

**Purpose:** Map Sovereign Address to SMTP/IMAP mailboxes.

**Inbound:**
```
External Email → SMTP Server → Email Adapter → JSONFlow Message → Your Inbox
```

**Outbound:**
```
Your JSONFlow Message → Email Adapter → SMTP → Recipient's Mailbox
```

**Configuration:**
```json
{
  "sovereign_address": "did:sov:user123",
  "email_bridges": [
    {
      "address": "user@protonmail.com",
      "imap": { "server": "imap.protonmail.com", "port": 993 },
      "smtp": { "server": "smtp.protonmail.com", "port": 587 }
    }
  ]
}
```

### Video Feed Adapter

**Purpose:** Content-addressed video distribution via IPFS.

**Publishing:**
```bash
# Upload to IPFS
ipfs add my_video.mp4
# Returns: QmX3z7K8p...

# Create JSONFlow message
{
  "intent": "publish_video",
  "content": {
    "cid": "QmX3z7K8p...",
    "title": "My Video",
    "duration": 180
  }
}
```

**Subscription:**
```json
{
  "subscriber": "did:sov:follower",
  "subscribed_to": "did:sov:creator",
  "feed_types": ["video", "image", "text"]
}
```

Subscribers query for new content from followed addresses, then retrieve from IPFS using CIDs.

---

## Security Model

### Threat Model

**Mitigated:**
- ✅ Identity theft (private key never leaves device)
- ✅ Account takeover (no centralized accounts to hack)
- ✅ Message interception (E2E encrypted P2P)
- ✅ Platform lock-in (portable identity)
- ✅ Service denial (peer-to-peer fallback)

**Not Mitigated (v1):**
- ❌ Local malware (device security is user's responsibility)
- ❌ Physical device theft (encrypt local storage)
- ❌ Social engineering (user education)

### Cryptographic Primitives

- **Identity:** ECDSA P-256 or Ed25519
- **Signatures:** SHA-256 + ECDSA/EdDSA
- **P2P Encryption:** ECIES or NaCl box
- **Local Storage:** AES-256-GCM (key derived from user passphrase via PBKDF2)

---

## Comparison to Existing Systems

| Feature | Phone/Email/Social | Sovereign Identity |
|---------|-------------------|-------------------|
| **Identity** | Number/address/account (platform-owned) | Cryptographic keypair (self-owned) |
| **Portability** | Difficult/impossible | Native and instant |
| **Lock-in** | High | None |
| **Billing** | Mandatory | Optional (only for gateways) |
| **Protocol** | Fragmented (SMS/SMTP/proprietary APIs) | Universal (JSONFlow) |
| **Content** | Platform servers | IPFS (self-hosted) |
| **Privacy** | Platform sees everything | E2E encrypted P2P |
| **Control** | Platform sets all rules | User has full control |

---

## Roadmap

### Phase 1: Core Identity ✅
- [x] Generate/store keypairs
- [x] Sign/verify messages
- [x] Basic JSONFlow structure
- [x] In-app messaging

### Phase 2: Gateway Integration (In Progress)
- [ ] SMS bridge (Twilio integration)
- [ ] Email bridge (SMTP/IMAP)
- [ ] Transport management UI

### Phase 3: Content Distribution
- [ ] IPFS integration
- [ ] Video publishing
- [ ] Subscription model

### Phase 4: Real-time Communication
- [ ] WebRTC voice/video calls
- [ ] Screen sharing
- [ ] Group calls

### Phase 5: Advanced Features
- [ ] Cross-device sync
- [ ] Hardware wallet support
- [ ] Encrypted backup/restore
- [ ] Custom transport plugins

---

## FAQ

**Q: Is this just another messaging app?**  
A: No. This is an identity substrate. Messaging, email, video, and calls are all just applications of the same underlying protocol (JSONFlow over sovereign identity).

**Q: Do I need to give up my phone number?**  
A: No. You can attach your existing phone number as an SMS bridge. The difference is that now YOU control it—it's attached to YOUR identity, not owned by the carrier.

**Q: How is this different from Signal/WhatsApp?**  
A: Those are apps with their own identities. This is a protocol layer that sits beneath all apps. Your Sovereign Address works across any app that implements JSONFlow.

**Q: What if I lose my private key?**  
A: For v1, you lose access (like losing a password). Future versions will support social recovery (Shamir secret sharing) and encrypted cloud backups.

**Q: Is this decentralized?**  
A: The identity layer is fully decentralized (cryptographic keypairs). Transport adapters can be centralized (e.g., Twilio for SMS) or decentralized (e.g., IPFS for video). You choose.

**Q: Can this scale to billions of users?**  
A: The protocol is designed to scale. Gateways may need sharding/layer-2 solutions for high throughput, but the core architecture is sound.

---

## Contributing

This is an open architecture. Contributions welcome:

1. **Core Protocol:** Improve JSONFlow spec
2. **Transport Adapters:** Build bridges to new systems
3. **Client Apps:** React, React Native, Electron, CLI
4. **Gateway Services:** Self-hosted SMS/email/IPFS gateways
5. **Documentation:** Tutorials, guides, examples

---

## License

MIT License - see LICENSE file for details.

---

## Contact

**Project:** Sovereign Identity Substrate  
**Protocol:** JSONFlow v1.0  
**Repository:** github.com/sovereign-identity/core  
**Specification:** See ARCHITECTURE.md

---

**This is not a product. This is infrastructure.**

Identity should be a human right, not a service you rent from corporations.

This architecture makes that possible.
