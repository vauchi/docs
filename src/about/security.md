<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: How Vauchi protects your data: the relay and the network are assumed hostile, cards are end-to-end encrypted, and contacts are verified by meeting in person. -->

# Security

How Vauchi protects your data.

---

## Security Model

Vauchi is designed with the assumption that
everything outside your device is hostile:

- **Relay server:** Assumed compromised
- **Network:** Assumed monitored
- **Other devices:** Verified through in-person exchange

Despite these assumptions, your data stays private
because of end-to-end encryption.

## How We Protect You

### End-to-End Encryption

All communication is encrypted so only you and your contacts can read it:

| Data | Encryption |
|------|------------|
| Contact cards | XChaCha20-Poly1305 |
| Messages | XChaCha20-Poly1305 with Double Ratchet |
| Backups | XChaCha20-Poly1305 with Argon2id KDF |
| Local storage | XChaCha20-Poly1305 |

The relay server holds encrypted envelopes and routing metadata, never plaintext cards. It cannot:

- Read your contacts
- See your card fields
- Decrypt your contact-card updates

It *can* see encrypted traffic timing, padded sizes, and — for recovery proofs, guardian sets, and legacy purge requests — your cryptographic identity key (see [Privacy Policy](../legal/privacy-policy.md)).

### Two-Tier Exchange & Trust Roots

Vauchi supports two distinct exchange tiers, recorded on every contact card so trust never silently downgrades:

- **In-person exchange (strongest bond — QR / Bluetooth / NFC / USB):** Assumes nothing about any network channel. Physical presence anchors identity verification; ultrasonic audio assists where available, with manual confirmation elsewhere.
- **Remote Link exchange (weaker tier — marked `Remote`):** Verifies people you already know remotely through a single-use 6-digit SPAKE2 secret shared over another channel. **Out-of-band exchange inherits the security properties of the channel carrying that secret.** A `Remote` contact cannot be designated as a recovery guardian unless upgraded by comparing fingerprints in person.

### Modern Cryptography

Vauchi uses established cryptographic libraries (note: Vauchi's own code and its forked `spake2` crate have not yet had an independent external audit):

| Purpose | Algorithm | Library |
|---------|-----------|---------|
| Signing | Ed25519 | `ed25519-dalek` |
| Key exchange | X25519 | `x25519-dalek` |
| Symmetric encryption | XChaCha20-Poly1305 | `chacha20poly1305` |
| Password KDF | Argon2id | `argon2` |
| Key derivation | HKDF-SHA256 | `hkdf` |

All libraries are:

- Written in Rust (memory-safe)
- Well-known, widely used in production

### Forward Secrecy

Each message uses a unique key derived via Double Ratchet:

- Keys are used once then deleted
- Even if one key is compromised, other messages stay safe
- Past messages can't be decrypted with current keys

## Threat Model

| Threat | Mitigation |
|--------|------------|
| **Server compromise** | E2E encryption; server can't read data |
| **Network surveillance** | TLS 1.3 + OHTTP (IP privacy) + E2E; three layers. Vauchi runs both OHTTP hops on separate hosts, so IP privacy holds against either host alone, not against Vauchi as operator |
| **Man-in-the-middle** | In-person verification for full trust; remote Link exchange inherits the out-of-band secret's channel and is marked `Remote` |
| **Spam/harvesting** | No public directory or search; exchange requires either physical proximity or a shared link + single-use SPAKE2 code |
| **Device theft** | OS-level key storage, optional biometrics |
| **Lost device** | Encrypted local backups + linked devices (trusted-people social recovery is not yet active in alpha) |
| **Traffic analysis** | Standardized padding buckets + mailbox cohorts (patient timing/online-pattern correlation remains a limit; Vauchi runs both OHTTP hops in alpha) |
| **Replay attacks** | One-time tokens, per-message nonces |

### Metadata Visibility

The relay operator can observe encrypted traffic
timing, padded sizes, and device online windows
(and, during alpha, Vauchi runs both the OHTTP hop
and the application relay on separate hosts — a
known pre-release limitation until an independent
outer-relay operator is onboarded). The relay cannot
read card content. Relay-side delivery jitter is not
currently active in production request paths. Running
your own relay server keeps this metadata away from
us, as long as the people you exchange with use the same
relay: Vauchi cannot yet pass updates between relays
([known issue](../users/known-issues.md#own-relay)).

## Best Practices

### For Users

1. **Create a backup** — Protect against device loss
2. **Use a strong backup password** — A passphrase
   (4+ words) is recommended. Store it somewhere
   safe, separate from your devices
3. **Verify important contacts** — Compare fingerprints in person
4. **Revoke lost devices immediately** — your other devices stop syncing with them; a lost device still holds your identity keys
5. **Keep your device secure** — Enable lock screen, update OS
6. **Only link devices you physically control** —
   Each linked device has full access to your
   identity

### For Privacy

1. **Review visibility settings** — Control what each contact sees
2. **Limit field sharing** — Only share what's needed
3. **Remove old contacts** — They keep seeing updates otherwise

### For Recovery

In the current alpha, protect against device loss with
an **encrypted backup** and/or a **linked second device**.
Trusted-people (social) recovery is not yet active in
this release ([known issue](../users/known-issues.md#no-social-recovery)).
Once enabled in a future release, choose diverse in-person
verified guardians across at least 3 independent social
circles so no single event breaks your quorum.

### For Backups

1. **Use a strong passphrase** — At least 4 random words or equivalent strength
2. **Store backups securely** — On a USB drive,
   external storage, or a secure location separate
   from your devices
3. **Don't store on cloud services** — Backup files
   are encrypted, but keeping them local is more
   private
4. **Create fresh backups** — After adding new contacts or linking devices

## Security Reporting

Found a security issue? Please report it responsibly:

**Email:** security@vauchi.app

We will:

- Acknowledge within 48 hours
- Investigate and fix verified issues
- Credit reporters (unless they prefer anonymity)
- Not pursue legal action against good-faith researchers

## Open Source

All code is open source and available for inspection:

- **GitLab:** [https://gitlab.com/vauchi](https://gitlab.com/vauchi)
- **GitHub Mirror:** [https://github.com/vauchi](https://github.com/vauchi)

We welcome security reviews and contributions.

## Technical Details

For cryptographic implementation details, see:

- [Encryption Feature](../users/features/encryption.md)
  — User-friendly explanation
- [Cryptography Reference](../developers/crypto.md) — Technical specification
- [Security Claims](../developers/security-claims.md) — Each claim
  with its attacker, status and proof
