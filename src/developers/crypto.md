<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: Every cryptographic operation in Vauchi: HKDF key derivation, the per-contact Double Ratchet, encryption, signatures and planned post-quantum work. -->

# Cryptography Reference

Concise reference for all cryptographic operations in Vauchi.

## Algorithms

| Purpose | Algorithm | Library | Notes |
|---------|-----------|---------|-------|
| **Signing** | Ed25519 | `ed25519-dalek` | Identity, registry |
| **Key Exchange** | X25519 | `x25519-dalek` | One or two DH per exchange mode, no prekeys |
| **Sym. Encrypt** | XChaCha20-Poly1305 | `chacha20poly1305` | 192-bit nonce |
| **Forward Secrecy** | Double Ratchet | `hkdf` + `hmac` | Chain limit 2000 |
| **Key Derivation** | HKDF-SHA256 | `hkdf` | RFC 5869 |
| **Password KDF** | Argon2id | `argon2` | m=64MB, t=3, p=4 |
| **CSPRNG** | OsRng | `rand_core` | OS entropy |
| **TLS** | TLS 1.2/1.3 | `rustls` (`aws-lc-rs`) | Relay transport + SPKI pinning |
| **IP Privacy** | OHTTP (RFC 9458) | `ohttp` (`rust-hpke`) | Unlinks client IP from request |

**Post-quantum (planned, ADR-060 / ADR-062).** Key agreement is
classical-only today. A hybrid X25519 + ML-KEM-768 upgrade is planned to
close the
harvest-now-decrypt-later gap on relay-carried ciphertext; signatures
(Ed25519) migrate later since they are not harvest-now-forge-later.

### Libraries and audits

The cryptographic libraries Core depends on, the version requirement
in `vauchi-core/Cargo.toml` on `main`, and every published audit of
them we know of. Both audits below examined versions older than the
ones Core uses. Vauchi's own code is another matter: no external
cryptographic audit has been performed yet.

| Library | What Core uses it for | Version Core pins | Audit | Link |
|---------|-----------------------|-------------------|-------|------|
| `ed25519-dalek` | Ed25519 signatures | 3.0 | Quarkslab, 2019, commissioned by Tari Labs: 1.0.0-pre.1, brief overview only | [Quarkslab report][quarkslab-dalek] |
| `x25519-dalek` | X25519 key agreement | 3.0 | Quarkslab, 2019, commissioned by Tari Labs: 0.5.2, brief overview only | [Quarkslab report][quarkslab-dalek] |
| `curve25519-dalek` | The curve arithmetic under the two crates above | Not pinned directly; `Cargo.lock` resolves 5.1.0 | Quarkslab, 2019, commissioned by Tari Labs: 1.2.1, in depth | [Quarkslab report][quarkslab-dalek] |
| `subtle` | Constant-time comparisons | 2.6 | Quarkslab, 2019, commissioned by Tari Labs: 2.1.0, in depth | [Quarkslab report][quarkslab-dalek] |
| `chacha20poly1305` | XChaCha20-Poly1305 encryption | 0.10.1 | NCC Group, 2020, commissioned by MobileCoin: the RustCrypto ChaCha20Poly1305 implementation; the version in scope is not stated here | [NCC Group report][ncc-rustcrypto] |
| `argon2` | Argon2id password key derivation | 0.5.3 | None published | — |
| `hkdf` | HKDF-SHA256 key derivation | 0.12 | None published | — |
| `hmac` | HMAC-SHA256, with `hkdf` in the Double Ratchet | 0.12 | None published | — |
| `sha2` | SHA-256 and SHA-512 hashes | 0.10 | None published | — |
| `pake-cpace` (`1Password/cpace`) | The six-digit code check of the [Link Exchange](#link-exchange-asynchronous-via-relay-escrow), balanced CPace over Ristretto255 + SHA-512 | =0.1.0 (rev `7e2e42c7`) | Cure53, 2022, commissioned by 1Password: no significant findings | [Cure53 audit report][cpace-audit] |

[quarkslab-dalek]: https://blog.quarkslab.com/security-audit-of-dalek-libraries.html
[ncc-rustcrypto]: https://www.nccgroup.com/research/public-report-rustcrypto-aesgcm-and-chacha20pluspoly1305-implementation-review/
[cpace-audit]: https://github.com/1Password/cpace/blob/main/assets/2022-Cure53-Audit.pdf

## Key Types

### Identity Keys

| Key | Type | Size | Purpose |
|-----|------|------|---------|
| Master Seed | Symmetric | 256-bit | Root of all keys |
| Signing Key | Ed25519 | 32+64 bytes | Identity, signatures |
| Exchange Key | X25519 | 32 bytes | Key agreement |

### Storage Keys (Shredding Hierarchy)

```mermaid
flowchart TB
    MS["Master Seed (256-bit)"]
    ISK["Identity Signing Key<br/>raw seed (Ed25519 requirement)"]
    XK["Exchange Key<br/>HKDF(seed, &quot;Vauchi_Exchange_Seed_v2&quot;)"]
    SMK["SMK (Shredding Master Key)<br/>HKDF(seed, &quot;Vauchi_Shred_Key_v2&quot;)"]
    SEK["SEK (Storage Encryption Key)<br/>HKDF(SMK, &quot;Vauchi_Storage_Key_v2&quot;)<br/>encrypts all local SQLite data"]
    FKEK["FKEK (File Key Encryption Key)<br/>HKDF(SMK, &quot;Vauchi_FileKey_Key_v2&quot;)<br/>encrypts file key storage"]
    CEK["Per-Contact CEK<br/>random 256-bit per contact<br/>encrypts individual contact's card data"]
    MS --> ISK
    MS --> XK
    MS --> SMK
    SMK --> SEK
    SMK --> FKEK
    SMK --> CEK
```

**HKDF Convention**: Master seed as IKM, no salt,
domain string as info. All derivations use
`HKDF::derive_key(None, &seed, info)`.

**HKDF Context Strings**:

| Context | Usage |
|---------|-------|
| `Vauchi_Exchange_Seed_v2` | Exchange key derivation from master seed |
| `Vauchi_Shred_Key_v2` | SMK derivation from master seed |
| `Vauchi_Storage_Key_v2` | SEK derivation from SMK |
| `Vauchi_FileKey_Key_v2` | FKEK derivation from SMK |
| `vauchi-x3dh-symmetric-v2` | QR exchange key, transcript binding (4-key HKDF info); historical name |
| `vauchi-x3dh-key-v2` | Two-DH key agreement of the relay exchange; historical name |
| `Vauchi_Root_Ratchet` | DH ratchet root key step |
| `Vauchi_Message_Key` | Symmetric ratchet message key |
| `Vauchi_Chain_Key` | Symmetric ratchet chain key advance |
| `Vauchi_AnonymousSender_v2` | Anonymous sender ID derivation |
| `Vauchi_Mailbox_v1` | Contact mailbox token (daily rotation) |

### Ratchet Keys

| Key | Type | Lifecycle |
|-----|------|-----------|
| Root Key | 32 bytes | Updated on DH ratchet |
| Chain Key | 32 bytes | Advances with each message |
| Message Key | 32 bytes | Single-use, deleted after |

**One ratchet per contact, or per device pair.** A contact's updates
run through one Double Ratchet per `(contact, device pair)` once both
sides hold each other's signed device registry and have completed
the registry activation handshake; until then, and for contacts that
never complete it, one ratchet per contact carries the updates and
every device of the contact receives the same copy. On the cohort path,
sync between a person's own devices uses per-pair own-device notice
directions with Rule E (no real items in epoch 0), pinned per-device
Ed25519 signatures on refreshes and openings, and seal-once (`format = 2`)
stream messages; the legacy static-key device-sync carrier was removed.
The [Security Claims](security-claims.md) page documents the exact
scope and stated limits (including S15 for a master-seed holder).

## Ciphertext Format

```
algorithm_tag (1 byte) || nonce || ciphertext || tag
```

| Tag | Algorithm | Nonce | Notes |
|-----|-----------|-------|-------|
| `0x01` | AES-256-GCM | 12 bytes | Removed — no longer supported |
| `0x02` | XChaCha20-Poly1305 | 24 bytes | Default since v0.1.2 |
| `0x03` | XChaCha20-Poly1305 + AD | 24 bytes | Double Ratchet (header-bound) |

Tag `0x03` binds message header as AEAD associated
data to prevent relay manipulation.

## Message Padding

All messages padded to fixed buckets before encryption:

| Bucket | Size | Typical Content |
|--------|------|-----------------|
| Small | 256 B | ACK, presence, revocation |
| Medium-Small | 512 B | Short card deltas, single-field updates |
| Medium | 1 KB | Card deltas, small updates |
| Large | 4 KB | Media references, large payloads |

Messages > 4 KB: rounded to next 256-byte boundary.

Format: `[4-byte BE length prefix] [plaintext] [random padding]`

## Key Agreement

Every exchange agrees its key from X25519 keys the two sides pass to
each other in that exchange; no prekeys are published in advance.
Which Diffie-Hellman operations run depends on the mode:

- QR, NFC and link exchange: one DH of the two sides' fresh exchange
  keys.
- Bluetooth: two DH operations, the identity exchange keys with each
  other and the ephemeral keys with each other.
- Relay-mediated exchange: the two-DH agreement
  (`TwoDhKeyAgreement`) described at the end of this section.

None of them is Signal's X3DH, which adds a signed prekey and an
optional one-time prekey on the responder's side. The name survives in
the HKDF labels `vauchi-x3dh-symmetric-v2` and `vauchi-x3dh-key-v2` and
in the link payload's `x3dh_pubkey` field, which stay so that derived
keys and the wire format do not change.

### QR / Mutual Exchange (Symmetric)

```
Both sides:
  ephemeral ← generate X25519 keypair
  shared_bytes ← DH(our_ephemeral_secret, their_ephemeral_public)

  // Transcript binding: all four public keys sorted lexicographically
  // and appended to info, preventing identity misbinding attacks
  info ← "vauchi-x3dh-symmetric-v2" || sort(id_lo, id_hi) || sort(eph_lo, eph_hi)
  shared ← HKDF(ikm=shared_bytes, salt=None, info=info)
```

### NFC/BLE Exchange

NFC is like mutual QR: fresh keys on both sides, one DH, an
HKDF-derived shared secret (`vauchi-nfc-handshake-v1`). Bluetooth
computes two DH operations, identity exchange key with identity
exchange key and ephemeral with ephemeral, and derives the session key
from both (`vauchi-ble-handshake-v4`).

### Link Exchange (Asynchronous, via Relay Escrow)

A link lets two people exchange cards without being in the same
place. It is weaker than an in-person exchange and the docs say so:
see claim 9 on the [Security Claims](security-claims.md) page.

**The link.** The sender's device makes a fresh X25519 key pair and a
random 32-byte nonce, and puts both in the fragment of an https URL,
so a browser never sends them to any server:

```
https://vauchi.app/x#pk=<base64url ephemeral public key>&n=<base64url nonce>&v=2[&nm=<base64url name>]
```

The optional name is at most 64 bytes and is unchecked: anyone can put
any name in a link, so the app shows it only as a claim. The landing
page hands an installed app the same values as `vauchi://exchange?`. A
link without `v=2` is refused: it has no code behind it.

**The code.** The sender's device also draws a six-digit code and shows
it next to the link. It is never in the link. The person sends it another
way, such as a call or a different app, and whoever opens the link has to
type it before anything reaches the relay.

**Rendezvous.** Both devices meet in the relay's escrow, addressed by
hashes neither the relay nor a reader of the URL can turn back into
keys:

```
handshake gate   ← SHA-256(nonce || "handshake")
sender's slot    ← SHA-256(nonce || "initiator_presence")
```

The sender deposits its ephemeral public key and a CPace message in
that slot. Whoever opens the link and types a code makes their own
ephemeral X25519 key pair, deposits it with their own CPace message as
the second slot of the same gate, and reads the sender's. Both sides
compute the Diffie–Hellman shared secret and finish balanced CPace
(`1Password/cpace` over Ristretto255 + SHA-512, with the code as the
password, `nonce[..16]` as the session id, and `(nonce, pk_i)` bound in
the channel identifier), which gives a key only if both typed the same
code. A small-order public key is rejected on both sides
(non-contributory DH), and so is a side's own CPace message reflected
back to it.

**Escrow keys.** From the shared secret and the PAKE key, each side
derives the same gate and card key, and one slot each, with
domain-separated HKDF:

```
ikm       ← shared || pake_key
gate_hash ← SHA-256(HKDF(ikm, info="vauchi-escrow-pake-gate-v1"))
slot      ← HKDF(ikm, info="vauchi-escrow-pake-slot-init-v1" | "vauchi-escrow-pake-slot-resp-v1")
card_key  ← HKDF(ikm, info="vauchi-escrow-pake-card-key-v1")
```

With a wrong code the two sides derive different values, so they sit in
different gates, no card reaches anyone, and each session ends at its
five-minute deadline. There is no separate check that could be forgotten,
and no answer that would let a guess be tested. The opener's slot in the
handshake gate is written once, so a link gets one guess.

Each side encrypts its card payload with `card_key` and deposits it in
its slot; each retrieves the other's. Deposits expire after seven
days.

**The signed bootstrap.** The card payload is version 4 only:

```
[0x04] || signature[64] || JSON { identity_pubkey, x3dh_pubkey, relay_url, card, registry } [|| proof[64]]
signature ← Ed25519(identity) over "vauchi-link-bootstrap-v4" || nonce || pk_i || pk_r || JSON
proof     ← Ed25519(device) over "vauchi-link-device-proof-v4" || signature || signed message
```

`registry` is the sender's signed list of its own devices, as a JSON
string, or the empty string when the sender carries none. A payload
with a registry ends with the proof, made by the signing key of the
device that signed the registry: it binds the registry to this payload
and this exchange.

The signature covers the whole payload, the card included, and the
exchange it was made for: the link's nonce and both ephemeral keys.
The responder signs once its ephemeral key exists; the initiator signs
after it has read the responder's key. The parser verifies the
signature against the embedded identity key and its own side's nonce
and keys, and rejects anything else, so a relay or a link reader cannot
rewrite the card, substitute a key or a relay address, or replay a
payload into another exchange.

**Completion.** Each side derives the same shared key from one DH of
its own per-exchange key and the peer's, which the payload carries in
the `x3dh_pubkey` field (a historical name):
`HKDF(X25519(own, peer), info="vauchi-link-shared-key-v1")`. Both then
start the Double Ratchet. The contact id is the hex of the
peer's identity key. Completing twice keeps the existing contact and
its ratchet; a link that leads back to our own identity is rejected;
the per-identity contact limit applies.

**What a link does not do.** The code proves someone holds it, not who
they are, and it protects nothing if it travels with the link. An attacker
with only the link gets one guess in a million and cannot test guesses
offline, but can still use the link up, so the intended person is told it
was already used and has to ask for a new one. The sender's name is not
authenticated. `1Password/cpace` was audited by Cure53 with no
significant findings; if CPace were ever broken the exchange would fall
back to whoever opens the link first, with the card still sealed from
the relay. A link contact is `Remote`, below
Standard. The user can raise it to Verified by comparing key fingerprints
over a channel they already trust; that step is recorded as its own level
and never set by hand.

### Relay-Mediated Exchange (Short Code + Fingerprint)

Two people on a call can exchange through the relay with a short
numeric code and confirm it by comparing an authentication fingerprint.
The short code only finds the offer; it authenticates nothing.

1. The initiator starts the exchange and gets a short numeric code.
2. The responder enters the code and claims the exchange. The
   responder acts as the initiator of the two-DH agreement below and
   generates the ephemeral key; the offer's owner acts as the
   agreement's responder.
3. The initiator completes the exchange once the claim arrives.
4. Both sides compare the fingerprint their device shows.

The fingerprint (`derive_sas`, a name kept for its callers) binds the
shared secret to both identities and is the same on both sides whoever
started:

```
tag ← HMAC-SHA256(key=shared_secret,
                  "vauchi-relay-exchange-sas-v1" || sort(identity_a, identity_b))
fingerprint ← all 32 tag bytes, lowercase hex, eight groups of eight
              characters separated by hyphens
```

A mismatch means a party in the relay path substituted keys, and the
exchange must be discarded. The fingerprint is not truncated because
the relay can choose both transcripts adaptively, so a short code would
fall to a collision search. The protocol does not wait for the
comparison: the contact exists whether or not anyone compares.

### Two-DH Agreement (Asymmetric)

Used only by the relay-mediated exchange, where one side moves first
(`TwoDhKeyAgreement` in `exchange/key_agreement.rs`; the claiming side
computes the same two terms inline):

```
DH1 ← our_static × their_static        (identity binding)
DH2 ← ephemeral × their_static         (initiator)  |  our_static × their_ephemeral (responder)
shared ← HKDF(ikm=DH1 || DH2, salt=None, info="vauchi-x3dh-key-v2")
```

Two Diffie-Hellman operations, both with the responder's static key.
It is not Signal's X3DH: there is no signed prekey, no one-time prekey
and no third DH. The claiming side is the initiator and brings its
long-term exchange key and a fresh ephemeral key; the offer's owner is
the responder, and its static key is the key the offer carries,
generated fresh for that offer. The responder contributes no ephemeral
key.

What a later key compromise reveals:

- **The responder's static key** reveals every session it responded
  to: both DH terms use it, and the initiator's static and ephemeral
  public keys are the only other inputs.
- **The initiator's static key alone** does not: it gives DH1, but DH2
  needs the initiator's ephemeral secret, which is consumed when the
  agreement runs, or the responder's static key.
- **Identity binding.** DH1 ties the secret to both static keys, so an
  initiator that does not hold the static key it claims cannot compute
  the secret. This does not prevent key-compromise impersonation of the
  responder: whoever holds the responder's static key computes both
  terms for any initiator it claims to be.

## Double Ratchet

```mermaid
flowchart TB
    subgraph DR["DOUBLE RATCHET"]
        subgraph DH["DH RATCHET"]
            DH1["our_dh_secret × their_dh_public"]
            DH2["HKDF(root_key, shared_secret,<br/>&quot;Vauchi_Root_Ratchet&quot;)"]
            DH3["[new_root_key, new_chain_key]"]
            DH1 --> DH2 --> DH3
        end
        subgraph SR["SYMMETRIC RATCHET"]
            SR1["chain_key"]
            SR2["HKDF(chain_key, &quot;Vauchi_Message_Key&quot;)<br/>→ message_key (single use)"]
            SR3["HKDF(chain_key, &quot;Vauchi_Chain_Key&quot;)<br/>→ next_chain_key"]
            SR1 --> SR2
            SR1 --> SR3
        end
        DH --> SR
    end
```

Limits:

- Max chain generations: 2000
- Max skipped keys stored: 1000
- Message key deleted immediately after use

### Ratchet Message (Authenticated, Not Encrypted Header)

```rust
RatchetMessage {
    dh_public: [u8; 32],      // Current DH public key
    dh_generation: u32,       // DH ratchet step counter
    message_index: u32,       // Message index in current chain
    previous_chain_length: u32, // Messages sent in previous chain
    ciphertext: Vec<u8>,      // Encrypted payload
}
```

Header (44 bytes) bound as AEAD associated data (tag `0x03`).

## Backup Format

### v9 — Full Backup (Current; also imports v8)

```text
header  = [0x09] || file_id(16) || salt_0(16) || salt_1(16)
file    = header || P_0 || P_1        (P_0 and P_1 the same size)
P_i     = XChaCha20-Poly1305(K_i, frame_i; AD = header)
K_i     = HKDF-expand(HKDF-extract(none, Argon2id(password_i, salt_i)),
                      "vauchi-backup-v7-payload", 32)
frame_i = u32_be(len(z_i)) || z_i || zero bytes up to the bucket
z_i     = zlib(JSON snapshot)
```

- Two payloads, each under its own password. One holds the
  real snapshot and takes a random slot. The other is
  either a decoy snapshot under a separate decoy password,
  or a zero frame under a random key
- Both payloads are padded to the same bucket: 4 KiB,
  doubling, up to the largest size that fits twice in the
  32 MiB file. Every export draws a fresh file id, salts
  and nonces, so the file does not show which slot is
  real or whether a decoy exists
- A reader derives both keys before trying either, so a
  restore takes the same time whichever payload opens. Any
  failure, including a payload copied from another file,
  is the same decryption error
- The payload key keeps the v7 label; the header, version
  byte included, is each payload's associated data
- Plaintext: the v6 snapshot with `version: 8`, its
  identity section naming the device by `device_number`:
  the device number's 16-byte field (its little-endian
  bytes, then zeros) as 32 lower-case hex digits, in place
  of v7's `device_index`. Exported
  from the real profile of an install with an app password,
  it also carries the duress section: the decoy profile's
  data re-encrypted under a fresh transfer key, and the
  app password's and duress PIN's hashes, so a restored
  install locks as before
- The decoy payload holds the decoy profile under its own
  identity, locked with the duress PIN, with no duress
  section. It is offered only on the real profile when a
  duress PIN is set
- The export refuses a backup or decoy password that
  unlocks the install, or that repeats the other
- Limits and validation as for v6. Normative text:
  Keys and Cards D4 in the protocol specification.
  Source: `core/vauchi-core/src/backup/snapshot/`

v9 is the current export format, and the importer opens
both v9 and v8. A file of any older version, v7, v6 and v3
among them, is refused before the password hash.

### v7 — Full Backup (refused)

The same container as v8, with version byte `0x07` and the
device's number as the JSON integer `device_index` in the
snapshot's identity section. The app wrote v7 before v8
and does not import it: a v7 backup file does not
restore, and the importer refuses it before the password
hash. The format is kept here, and as the `backup_v7`
[test vector](test-vectors.md), so another implementation
can check its derivations.

### v6 — Full Backup (refused)

```text
header = [0x06] || salt(16)
header || ciphertext
```

- Key derivation: Argon2id (m=64MB, t=3, p=4),
  followed by HKDF-SHA256 with domain separation
  `b"vauchi-backup-v6-state"`
- Cipher: XChaCha20-Poly1305 with the 17-byte
  header as associated data (tag `0x03`), so a
  changed version byte or salt fails the tag
  instead of deriving a wrong key
- Plaintext: zlib-compressed JSON snapshot:
  `{ version: 6, created_at, identity, own_card,
  contacts, groups, overrides }` — the v3 sections
  plus each contact's hidden, blocked, favourite,
  archived and ignored state, its relationship
  state (transport, proximity, trust metrics,
  reciprocity), the groups, and per-contact field
  overrides
- Limits: 32 MiB file, 64 MiB decompressed; the
  whole snapshot is validated before any write and
  the restore is one transaction on a fresh
  installation.

The app does not import a v6 file: the importer refuses
it before the password hash.

### v3 — Full Backup (Legacy, refused)

```
[0x03] || salt(16) || ciphertext
```

- Key derivation: Argon2id (m=64MB, t=3, p=4),
  followed by HKDF-SHA256 with domain separation
  `b"vauchi-backup-v3"`
- Cipher: XChaCha20-Poly1305
- Plaintext: JSON `FullBackupEnvelope`

```text
FullBackupEnvelope {
  version, created_at,
  sections: {
    identity:  { display_name, master_seed_b64, device_index, device_name },
    contacts:  [ ... ],
    own_card:  ContactCard?,     // optional
    labels:    [ LabelSection ]  // optional
  }
}
```

The v3 envelope carries the full account: identity
master seed, contacts, your own card, and labels.
Per-contact Double Ratchet state is **not** included
— it is ephemeral by design and re-established on
the next sync after restore. The app does not import
a v3 file: the importer refuses it before the password
hash. The guardian backup keeps this envelope, with
`version: 9` and v8's `device_number` in its identity
section. Source:
`core/vauchi-core/src/backup/full_backup.rs`.

### v4 — Identity-Only (Current)

```
[0x04] || salt(16) || ciphertext
```

- Key derivation: Argon2id (m=64MB, t=3, p=4)
- Cipher: XChaCha20-Poly1305
- Plaintext:
  `display_name_len(4) || display_name || master_seed(32) || device_number(16) || device_name_len(4) || device_name`,
  the device number's field holding its little-endian
  bytes, then 12 zero bytes
- The importer opens v4 only; any other version, v2
  among them, is refused before the password hash.
  Source: `core/vauchi-core/src/identity/mod.rs`

### v2 — Identity-Only (Legacy, refused)

```
[0x02] || salt(16) || ciphertext
```

- Key derivation and cipher as for v4
- Plaintext:
  `display_name_len(4) || display_name || master_seed(32) || device_index(4) || device_name_len(4) || device_name`
- **Status:** Refused. The app does not import a v2
  file: an identity-only backup in this format does
  not restore.

### v1 (Removed)

```
salt(16) || nonce(12) || ciphertext || tag(16)
```

- Key derivation: PBKDF2-HMAC-SHA256
- Cipher: AES-256-GCM
- **Status:** Removed from codebase. Documented for format reference only.

## Transport Encryption

The shipping client (`vauchi-core`) talks to the
relay over the **HTTP v2 protocol**: a synchronous
request/response API (suited to contact-card sync,
not real-time chat), carried over **TLS 1.3** with
SPKI certificate pinning. The WebSocket + Noise
modules were removed from the client in favour of
HTTP v2 (`core/vauchi-core/src/network/mod.rs`:
"websocket and noise modules removed — relay uses
HTTP v2 transport").

### Oblivious HTTP (OHTTP, RFC 9458)

To unlink the client's IP address from its requests,
HTTP v2 requests are encapsulated with **OHTTP** and
sent through an **OHTTP relay** to a separate **OHTTP gateway**:

- Gateway key config is fetched from
  `GET /v2/ohttp-key` (`application/ohttp-keys`).
- Each request is encapsulated single-use
  (`OhttpClient::encapsulate`), HPKE-sealed to the
  gateway.
- **ADR-037 requires the gateway operator and the
  relay operator to be distinct entities** — the
  gateway sees the client IP but not the (sealed)
  request; the relay sees the request but only the
  gateway's IP. Neither sees both.

The protocol supports this separation, but the
current Vauchi deployment operates both hops. Since
October 2026 they run on separate hosts, linked by a
private tunnel: compromising one host no longer
exposes both sides. One operator still runs both, so
this does not provide the distinct-operator guarantee.
This limitation concerns IP and timing metadata, not
the end-to-end encryption of contact-card contents.

Source: `core/vauchi-core/src/network/http_transport.rs`,
`core/vauchi-core/src/network/ohttp_client.rs`,
`relay/src/ohttp_gateway.rs`.

### Mailbox Routing (Daily-Rotating Tokens)

The relay routes messages by tokens, not identities; guardian sets, recovery proofs and purge requests use the identity key or its hash. Messages are
addressed to **daily-rotating mailbox tokens**,
`HKDF(shared_key, day_epoch, "Vauchi_Mailbox_v1")`,
which both parties derive independently for a given
UTC day (`day_epoch = unix_time / 86400`). Clients
register today's and yesterday's tokens to absorb
clock skew. Source:
`core/vauchi-core/src/network/mailbox_token.rs`.

### Noise NK (Removed — Historical)

The original relay transport was a Noise NK inner layer
(`Noise_NK_25519_ChaChaPoly_BLAKE2s`) over WebSocket, as
defense-in-depth inside TLS. It is fully retired: the
shipping client migrated to HTTP v2 + OHTTP (ADR-004,
superseded), and the relay's Noise NK implementation —
the `snow` dependency and the Noise transport — was
deleted. The relay keeps only its X25519 identity
keypair, from which its Ed25519 federation signing key
is derived; no client or relay performs a Noise
handshake. (A residual relay identity public key field
still rides in the discovery payload, unused by clients.)

## Security Properties

| Property | Mechanism |
|----------|-----------|
| **Confidentiality** | XChaCha20-Poly1305 encryption |
| **Integrity** | AEAD authentication tag |
| **Authenticity** | Ed25519 signatures |
| **Forward Secrecy** | Double Ratchet, message keys deleted |
| **Break-in Recovery** | DH ratchet with ephemeral keys |
| **No Nonce Reuse** | Random 24-byte nonces |
| **Memory Safety** | `zeroize` on drop for all keys |
| **Traffic Analysis Reduction** | Bucket-size message padding (reduces, does not remove, size and timing metadata) |
| **Replay Prevention** | Double Ratchet counters |
| **Transport Encryption** | TLS 1.3 + SPKI certificate pinning (HTTP v2) |
| **Network-Location Privacy** | Oblivious HTTP (RFC 9458); gateway on a separate host, same operator today |
| **Unlinkable Routing** | Daily-rotating mailbox tokens |

## Source Files

Paths are in the [core repository](https://gitlab.com/vauchi/core).

| Module | Path |
|--------|------|
| Key Derivation | [`vauchi-core/src/crypto/hkdf.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/hkdf.rs) |
| Signing | [`vauchi-core/src/crypto/signing.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/signing.rs) |
| Encryption | [`vauchi-core/src/crypto/encryption.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/encryption.rs) |
| Double Ratchet | [`vauchi-core/src/crypto/ratchet.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/ratchet.rs) |
| Chain Key | [`vauchi-core/src/crypto/chain.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/chain.rs) |
| CEK | [`vauchi-core/src/crypto/cek.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/cek.rs) |
| Shredding | [`vauchi-core/src/crypto/shredding.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/shredding.rs) |
| Password KDF | [`vauchi-core/src/crypto/password_kdf.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/password_kdf.rs) |
| Two-DH Key Agreement | [`vauchi-core/src/exchange/key_agreement.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/exchange/key_agreement.rs) |
| Exchange Session (Symmetric) | [`vauchi-core/src/exchange/session.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/exchange/session.rs) |
| Link Exchange | [`vauchi-core/src/exchange/link_mode.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/exchange/link_mode.rs) |
| Relay Escrow Keys | [`vauchi-core/src/exchange/escrow.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/exchange/escrow.rs) |
| Relay exchange fingerprint | [`vauchi-core/src/exchange/relay_exchange.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/exchange/relay_exchange.rs) |
| Padding | [`vauchi-core/src/crypto/padding.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/src/crypto/padding.rs) |
| HKDF Test Vectors (RFC 5869) | [`vauchi-core/tests/it/crypto_kdf_tests.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/tests/it/crypto_kdf_tests.rs) |
| Vauchi Test Vectors | [`vauchi-core/tests/it/protocol_test_vectors_tests.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/tests/it/protocol_test_vectors_tests.rs) |

## Related Documentation

- [Glossary](glossary.md) — Terms and acronyms used here
- [Architecture Overview](architecture.md) — System design
- [Threat Model](threat-model.md) — STRIDE analysis and mitigations
- [Security Claims](security-claims.md) — Each claim with its proof
- [Formal Verification](formal-verification.md) — Models and lemmas
- [Test Vectors](test-vectors.md) — Known-answer values for the
  derivations on this page
- [Encryption Feature](../users/features/encryption.md)
  — User-friendly explanation
- [Security](../about/security.md) — Security model overview
