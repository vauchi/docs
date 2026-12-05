<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: Sequence diagram of an in-person contact exchange: two devices swap QR codes, check proximity with an ultrasonic handshake and set up keys for later updates. -->

# Contact Exchange Sequence

**Interaction Type:** 🤝 **IN-PERSON (Proximity Required)**

Two users exchange contact cards by scanning QR
codes while physically present together. Proximity
is checked by an ultrasonic audio handshake where
the device has a microphone and a speaker. A failed
or missing check does not stop the exchange: it
lowers the proximity confidence recorded for the
contact. Only the multi-stage QR flow stops on it.

## Participants

- **Alice** - User initiating exchange (displays QR)
- **Alice's Device** - Mobile/Desktop running
  Vauchi
- **Bob** - User completing exchange (scans QR)
- **Bob's Device** - Mobile/Desktop running Vauchi
- **Relay** - HTTP v2 relay server
  (fallback only)

## Sequence Diagram

```mermaid
    accTitle: Contact Exchange Sequence
    accDescr: Shows how two users exchange contact cards via QR code with proximity verification
sequenceDiagram
    autonumber
    participant A as Alice
    participant AD as Alice's Device
    participant BD as Bob's Device
    participant B as Bob
    participant R as Relay

    Note over A,B: IN-PERSON: Alice and Bob meet physically

    %% QR Generation
    A->>AD: Tap "Share Contact"
    activate AD
    AD->>AD: Generate ephemeral X25519 keypair
    AD->>AD: Create exchange token (expires 5 min)
    AD->>AD: Generate audio challenge seed
    AD->>AD: Encode QR: [public_key, token, audio_challenge]
    AD->>A: Display QR code
    deactivate AD

    %% QR Scanning
    B->>BD: Open camera, scan QR
    activate BD
    BD->>BD: Decode QR data
    BD->>BD: Validate token not expired
    BD->>BD: Extract Alice's public key
    deactivate BD

    Note over AD,BD: PROXIMITY VERIFICATION (Ultrasonic Audio)

    %% Proximity Verification
    activate AD
    activate BD
    AD->>AD: Emit ultrasonic challenge (18-20 kHz)
    BD->>BD: Detect ultrasonic challenge
    BD->>BD: Sign challenge with Bob's key
    BD->>BD: Emit ultrasonic response
    AD->>AD: Detect and verify response
    AD->>AD: Confirm proximity
    BD->>BD: Confirm proximity
    deactivate AD
    deactivate BD

    Note over AD,BD: KEY AGREEMENT (one X25519 DH)

    %% Key Exchange
    activate AD
    activate BD
    BD->>BD: Generate ephemeral X25519 keypair
    BD->>AD: Send: [Bob's identity key, ephemeral key]
    AD->>AD: DH of both ephemeral keys, HKDF bound to both identity keys
    AD->>BD: Send: [Alice's identity key, ephemeral key]
    BD->>BD: DH of both ephemeral keys, HKDF bound to both identity keys
    Note over AD,BD: Both have identical shared secret
    deactivate AD
    deactivate BD

    Note over AD,BD: CONTACT CARD EXCHANGE

    %% Card Exchange
    activate AD
    activate BD
    AD->>AD: Encrypt Alice's card with shared secret
    AD->>BD: Send encrypted contact card
    BD->>BD: Decrypt Alice's card
    BD->>BD: Store Alice as contact

    BD->>BD: Encrypt Bob's card with shared secret
    BD->>AD: Send encrypted contact card
    AD->>AD: Decrypt Bob's card
    AD->>AD: Store Bob as contact
    deactivate AD
    deactivate BD

    %% Success
    AD->>A: "Exchange Successful"
    BD->>B: "Exchange Successful"

    Note over A,B: Alice and Bob now have each other's contact cards
```

## Data Exchanged

### QR Code Contents

Binary format (v3) with `WBEX` magic
bytes:

```
WBEX (4 bytes magic)
version (1 byte) = 0x03
Ed25519 public key (32 bytes)
X25519 exchange key (32 bytes)
exchange token (32 bytes)
audio_challenge seed (16 bytes)
creation timestamp (8 bytes)
name_len (2 bytes, big-endian)
name (N bytes, UTF-8)
flags (1 byte, bitfield)
  [if bit 0] relay_url_len (2 bytes) + relay_url (M bytes)
  [bits 1-7 reserved]
signature (64 bytes, Ed25519 over all preceding fields)
```

Minimum size (empty name, no relay fields):
192 bytes.

#### Format history

| Version | Change |
|---------|--------|
| v1 | Identity signing key only |
| v2 | Added the X25519 exchange key for the key agreement |
| v3 | Added the flags byte and the optional relay URL, both under the signature; a transport public key that earlier drafts carried was removed before launch |

A scanner accepts version 3 only; v1 and v2 payloads are refused
with a version error. The payload rides in the URL fragment of
`https://vauchi.app/x#q=...` (base64url, no padding); the older raw
standard-base64 form is still accepted on scan.

### Contact Card (Encrypted)

```json
{
  "display_name": "Alice Smith",
  "fields": [
    {"type": "phone", "label": "Mobile", "value": "+1-555-1234"},
    {"type": "email", "label": "Personal", "value": "alice@example.com"}
  ],
  "signature": "Ed25519 signature of card"
}
```

## Security Properties

| Property | Mechanism |
|----------|-----------|
| **Proximity** | Ultrasonic audio (18-20 kHz); raises confidence, does not gate |
| **No MITM** | Both identity keys bound into the key derivation |
| **Forward Secrecy** | Ephemeral keys discarded |
| **Replay Prevention** | One-time token, 5-min expiry |
| **Card Authenticity** | Ed25519 signature |

## Failure Scenarios

### Proximity Verification Fails

```mermaid
    accTitle: Contact Exchange Sequence (2)
    accDescr: Shows how two users exchange contact cards via QR code with proximity verification
sequenceDiagram
    participant AD as Alice's Device
    participant BD as Bob's Device

    Note over AD,BD: Bob scanning from screenshot (remote)

    AD->>AD: Emit ultrasonic challenge
    BD--xBD: No ultrasonic detected (too far)
    BD->>BD: Proximity verification FAILED
    BD->>BD: "Proximity verification failed"
    Note over AD,BD: Low proximity confidence recorded; the multi-stage flow stops here
```

### QR Code Expired

```mermaid
    accTitle: Contact Exchange Sequence (3)
    accDescr: Shows how two users exchange contact cards via QR code with proximity verification
sequenceDiagram
    participant AD as Alice's Device
    participant BD as Bob's Device

    Note over AD,BD: QR scanned after 5 minutes
    BD->>BD: Decode QR, check expiry
    BD->>BD: Token expired
    BD->>BD: "QR code expired"
    Note over AD,BD: Alice must generate new QR
```

## Platform Variations

| Platform | Proximity Method | Fallback |
|----------|------------------|----------|
| iOS ↔ iOS | Ultrasonic | Manual confirm |
| Android ↔ Android | Ultrasonic | Manual confirm |
| iOS ↔ Android | Ultrasonic | Manual confirm |
| Desktop ↔ Mobile | N/A (no mic) | Manual confirm |
| Desktop ↔ Desktop | N/A | Manual confirm |

## Related Features

- [Device Linking](device-linking.md) - Similar QR
  flow for linking devices
- [Sync Updates](sync-updates.md) - How card
  updates propagate after exchange
