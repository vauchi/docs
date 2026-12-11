<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: Known-answer test vectors for Vauchi's key derivations and formats, produced by the shipped core code, to check your own implementation or ours against. -->

# Test Vectors

A test vector is a set of inputs with the output the code produced from
them. If you write your own implementation of a Vauchi derivation, or
want to check that ours does what the [cryptography
reference](crypto.md) says, you feed it the same inputs and compare.

Vauchi ships one file of vectors, produced by the functions in
`vauchi-core` that the apps run:

- canonical copy, checked by the Core test suite on every pipeline:
  [`vauchi-core/tests/fixtures/test-vectors/vauchi-protocol-vectors-v1.json`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/tests/fixtures/test-vectors/vauchi-protocol-vectors-v1.json)
- the tests that read it and recompute every value:
  [`vauchi-core/tests/it/protocol_test_vectors_tests.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/tests/it/protocol_test_vectors_tests.rs),
  and for `backup_v7` and `backup_v8`
  [`protocol_test_vectors_backup_v7_tests.rs`](https://gitlab.com/vauchi/core/-/blob/main/vauchi-core/tests/it/protocol_test_vectors_backup_v7_tests.rs)
- a copy of the file at the bottom of this page, and as a download:
  [vauchi-protocol-vectors-v1.json](test-vectors/vauchi-protocol-vectors-v1.json)

The Core copy is the one the tests enforce. If the two ever differ, the
Core copy is right and this page is behind.

## Conventions

- Every byte string is lower-case hex.
- `HKDF` means HKDF-SHA256 as in RFC 5869. Where a vector says
  `salt = none`, the salt is absent, which the RFC defines as 32 zero
  bytes. The `info` strings are listed in the file next to the values
  they produced; they are the domain-separation labels the code uses,
  byte for byte.
- `X25519(a, B)` is the Diffie-Hellman output of secret `a` and public
  key `B`. The secrets in the file are the raw 32-byte scalars the
  code loads with `X25519KeyPair::from_bytes`.
- Encryption is XChaCha20-Poly1305 in the tagged format from the
  [ciphertext format](crypto.md#ciphertext-format) section:
  one algorithm byte, a 24-byte nonce, the ciphertext, a 16-byte tag.
- The whole file, except the `backup`, `backup_v6` and `backup_v7`
  entries kept as an earlier run recorded them, was produced in one run
  and is internally consistent: the shared key of the `x3dh` entry is
  the ratchet's `x3dh_secret`, for example.

## How to run them

The vectors are ordinary tests in the Core integration suite:

```bash
cd core
cargo test -p vauchi-core --features testing --test it protocol_test_vectors
```

`just test core` runs them with everything else. To regenerate the file
after a deliberate change to a derivation, run the same command with
`VAUCHI_WRITE_TEST_VECTORS=1` and without the `test-kdf` feature, then
copy the result here. `test-kdf` weakens Argon2id so the test suite
runs faster; the backup vector must carry the production parameters.

## What each section covers

### `identity`: keys from a master seed

Everything an identity owns comes from one 32-byte master seed.

- The Ed25519 signing key is the seed itself, used directly as the
  Ed25519 private key. `signing_public_key` is its public key and
  `fingerprint` is that key in hex, which is what the apps show as the
  public ID.
- The X25519 exchange key is `HKDF(seed, exchange_seed_info)`, loaded
  as an X25519 secret. `exchange_public_key` is its public key.
- Each device of the identity gets its own id and exchange key:
  `HKDF(seed, device_id_info || index)` and
  `HKDF(seed, device_exchange_info || index)`, with the index as a
  little-endian 32-bit integer. The vector uses device index 0.

### `x3dh`: the two-DH agreement of the relay exchange

The entry keeps its historical name; the agreement is not Signal's
X3DH. Only the relay-mediated exchange uses it: the initiator holds a
static key and makes an ephemeral one; the responder holds a static key
and contributes nothing fresh. It is two Diffie-Hellman operations, with
no signed or one-time prekey on the responder's side. Both sides
compute:

```text
DH1 = X25519(initiator static, responder static)
DH2 = X25519(initiator ephemeral, responder static)
shared_key = HKDF(salt = none, ikm = DH1 || DH2, info)
```

The vector records all three key pairs, both Diffie-Hellman outputs and
the shared key. The test recomputes it through
`TwoDhKeyAgreement::respond`, the responder's function, because the
initiator's function draws its ephemeral key at random and cannot be
replayed. The initiator reaches the same key; the
`key_agreement_vector_matches_the_responder_derivation_and_its_formula`
test also checks the formula by hand.

The symmetric derivation the QR exchange uses, where both sides
contribute an ephemeral key and the `info` carries both identity keys
in sorted order, is a different agreement; its vector is `qr_symmetric`
below and its derivation is described under
[Key Agreement](crypto.md#key-agreement).

### `ratchet`: one Double Ratchet step and one message

After the key agreement, the initiator starts a Double Ratchet with the
responder's ratchet key:

```text
root_key || send_chain_key_0 =
    HKDF(salt = x3dh_secret, ikm = X25519(initiator dh, responder dh),
         root_info, 64 bytes)
message_key_0    = HKDF(send_chain_key_0, message_key_info)
send_chain_key_1 = HKDF(send_chain_key_0, chain_key_info)
```

The vector records the keys and one message the initiator sent with
`message_key_0`. The message header (`dh_public`, `dh_generation`,
`message_index`, `previous_chain_length`) is sent in the clear and
bound to the ciphertext as the 44-byte `associated_data`: the public
key, then the three counters as big-endian 32-bit integers. The
plaintext is padded to the 256-byte bucket before encryption, so the
ciphertext is 1 + 24 + 256 + 16 = 297 bytes.

The nonce and the padding bytes are random, so a fresh encryption of
the same plaintext gives a different ciphertext. What the test proves
is decryption: a responder built from `x3dh_secret` and
`responder_dh_secret` alone opens the recorded message and gets the
plaintext back, performing its first Diffie-Hellman ratchet step on
the way. The test also checks that sending one message through the
shipped code leaves `send_chain_key_1` as the next chain key.

### `mailbox_tokens`: the three daily tokens

The relay routes by 32-byte tokens that change every day
(`day_epoch` = Unix seconds / 86400) and never contain a key:

```text
contact_token        = HKDF(shared_key,
                            contact_info || recipient key || day)
device_contact_token = HKDF(shared_key,
                            device_contact_info || recipient key ||
                            recipient device id || day)
device_sync_token    = HKDF(master_seed,
                            device_sync_info || recipient device id || day)
```

`day` is the day epoch as a big-endian 64-bit integer. The recipient
key is the Ed25519 public key of whoever will fetch the message, so
each direction of a contact channel has its own mailbox. The
device-scoped token gives each of a contact's devices its own mailbox;
the device-sync token is what an identity's own devices use among
themselves.

### `backup`: a v3 backup and its key

A v3 full backup is:

```text
0x03 || salt (16 bytes) || XChaCha20-Poly1305(key, zlib(JSON envelope))
key = HKDF-expand(HKDF-extract(salt = none, Argon2id(password, salt)),
                  hkdf_info, 32 bytes)
```

Argon2id runs with 64 MiB of memory, 3 iterations, 4 lanes and a
32-byte output, as the `argon2id` object in the file states. The vector
records the password, the backup bytes, the Argon2id output and the
final key, and names the display name, master seed, device and
creation time the envelope must contain. The envelope in this vector
holds no contacts.

The app does not import a v3 file: the importer refuses it before the
password hash. The entry is kept as recorded, so another implementation
can check its derivation.

Two tests cover it, both in every build. One starts from the recorded
Argon2id output and opens the file by hand. The other hands the file
and its password to the function the apps import backups through and
checks that it is refused as an unsupported version, that no Argon2id
derivation ran and that nothing was restored.

### `backup_v6`: the backup before v7

The v6 header is in the clear and authenticated:

```text
header = 0x06 || salt (16 bytes)
file   = header || XChaCha20-Poly1305(key, zlib(JSON snapshot); AD = header)
key    = HKDF-expand(HKDF-extract(salt = none, Argon2id(password, salt)),
                     "vauchi-backup-v6-state", 32 bytes)
```

Because the header is the associated data, a file whose version byte
or salt was changed fails the tag instead of decrypting to garbage.
The vector records the password, the salt, the header, the Argon2id
output, the final key and the complete file, and names the display
name, master seed, device and creation time the snapshot must contain;
the snapshot holds no contacts.

The app does not import a v6 file either: the importer refuses it
before the password hash, and the entry is kept as recorded. Two tests
cover it, both in every build, as for v3: one opens the file from the
recorded Argon2id output and checks that a changed header is refused,
the other checks that the apps' own import function refuses the file
before the password hash and restores nothing.

### `backup_v7`: the backup before version 8

A v7 backup holds two payloads of one size behind a clear,
authenticated header:

```text
header  = 0x07 || file_id (16 bytes) || salt_0 (16) || salt_1 (16)
file    = header || P_0 || P_1
P_i     = XChaCha20-Poly1305(K_i, frame_i; AD = header)
K_i     = HKDF-expand(HKDF-extract(salt = none, Argon2id(password_i, salt_i)),
                      "vauchi-backup-v7-payload", 32 bytes)
frame_i = u32_be(len(z_i)) || z_i || zero bytes up to the bucket
z_i     = zlib(JSON snapshot)
```

One payload holds the snapshot; the other holds a decoy, or a zero
frame under a random key, as in this vector. `real_slot` says which
payload the password opens. The vector records the password, the file
id, both salts, the header, the Argon2id output and the final key for
that slot, and the complete file, and names the display name, master
seed, device and creation time the snapshot must contain.

The app does not import a v7 file: a backup made in this format does
not restore. The importer refuses it before the password hash, as it
does v6 and v3, and the entry is kept as recorded. Two tests cover it,
both in every build. One opens the real payload from the recorded
Argon2id output and checks that a changed header is refused and that
the other payload does not open under the same key. The other checks
that the apps' own import function refuses the file before the
password hash and restores nothing.

### `backup_v8`: the backup the app writes today

Version 8 is the v7 container with version byte `0x08`; the payload
key keeps its v7 label:

```text
header  = 0x08 || file_id (16 bytes) || salt_0 (16) || salt_1 (16)
file    = header || P_0 || P_1
P_i     = XChaCha20-Poly1305(K_i, frame_i; AD = header)
K_i     = HKDF-expand(HKDF-extract(salt = none, Argon2id(password_i, salt_i)),
                      "vauchi-backup-v7-payload", 32 bytes)
frame_i = u32_be(len(z_i)) || z_i || zero bytes up to the bucket
z_i     = zlib(JSON snapshot)
```

The snapshot says `version: 8`. Its identity section names the device
by `device_number`, the device number's 16-byte field (its
little-endian bytes, then zeros) as 32 lower-case hex digits, where v7
had the integer `device_index`. Version 8 is the only version the
importer opens. The vector records the same values as `backup_v7`, with
`device_number` in place of the device index, and its file comes from
the exporter. Three tests cover it. One opens the real payload from the
recorded Argon2id output in every build, checks that a changed header
is refused and that the other payload does not open under the same
key, and checks the snapshot's `device_number`. The other two run only
in builds with production Argon2id parameters. One derives the recorded
Argon2id output from the password, checks that a wrong password
restores nothing, and imports the file through the apps' own function;
the other exports a new file and imports it. Both check that the
restored install is a new device of the identity, not the backed-up
one.

### `qr_symmetric`: the mutual QR exchange

Two people scan each other's QR codes. Each side holds a fresh X25519
key; the shared key binds both identity keys and both fresh keys:

```text
dh         = X25519(eph_a, eph_b)
info       = "vauchi-x3dh-symmetric-v2" || min(id_a, id_b) || max(id_a, id_b)
                                        || min(eph_a, eph_b) || max(eph_a, eph_b)
shared_key = HKDF(salt = none, ikm = dh, info)
token_a    = HKDF(dh, "vauchi-reciprocity-confirm-v1" || id_a)   (token_b alike)
gate       = hex(SHA-256(HKDF(dh, "vauchi-confirm-escrow-gate-v1")))
```

The vector records the two master seeds, both identity keys, both
ephemeral key pairs, the DH, the full `info`, the shared key, both
reciprocity tokens and the confirmation escrow gate and slots, and
names which side is the initiator (the smaller identity key). The
test drives two shipped exchange sessions with these keys and checks
every value against the session and against the formula. The QR
bytes are not recorded: the token and audio challenge in a QR are
random and do not enter the key.

### `link_exchange`: one link exchange end to end

A link `https://vauchi.app/x#pk=<ephemeral key>&n=<nonce>` leads to
three nonce-derived relay slots, an escrow gate under a shared secret,
a signed card payload and a shared key:

```text
handshake_gate = hex(SHA-256(nonce || "handshake"))      presence and epk slots alike
dh             = X25519(responder ephemeral, initiator ephemeral)
escrow gate    = hex(SHA-256(HKDF(dh, "vauchi-escrow-gate-v1")))   slots alike
card_key       = HKDF(dh, "vauchi-escrow-card-key-v1")
payload        = 0x04 || signature || JSON { identity key, x3dh key, relay_url, card,
                                             registry } || proof
signature      = Ed25519(identity, "vauchi-link-bootstrap-v4" || nonce
                         || initiator ephemeral || responder ephemeral || JSON)
proof          = Ed25519(device, "vauchi-link-device-proof-v4" || signature
                         || the message the signature covers)
link_shared_key = HKDF(X25519(x3dh_i, x3dh_r), "vauchi-link-shared-key-v1")
```

`x3dh_i` and `x3dh_r` are the two sides' per-exchange keys, which the
payload carries in its `x3dh_pubkey` field; the names are historical,
and the shared key comes from one DH, not from the two-DH agreement of
the `x3dh` entry.

The vector records every input, including a card with a fixed id and
a registry of one device whose key comes from a fixed seed, so the
payload is reproducible byte for byte. The test parses the link,
checks the slot formula against the shipped link generator, derives
the escrow under both roles, opens a card sealed by the shipped
escrow keys with the recorded card key, reproduces the registry, the
payload and its device proof, verifies the signature and refuses the
payload with one flipped bit, and derives the shared key from both
sides.

### `recovery_proof`: the stored recovery proof

When a person recovers after losing every device, the proof that their
contacts vouched for the new key is stored on the relay under
`SHA-256(old_pk)`. The relay sees only a 33-byte header; the rest is
sealed to the old key, so a contact who holds it opens the proof and
the relay learns nothing of who vouched:

```text
header      = 0x03 || new_pk
sealing_key = HKDF(old_pk, "Vauchi_RecoveryProof_v3")
sealed      = header || encrypt_with_ad(sealing_key, postcard(proof), ad = header)
```

The vector records the old, new and helper seeds and keys, a one-voucher
proof as plain postcard, the sealing key and the sealed bytes. The test
opens the sealed bytes under the old key, decrypts them by hand from the
recorded key, checks every field of the proof, and refuses to open them
under the new key.

## What is not in this file

These derivations exist in Core but have no vector yet. They are the
natural next additions:

- the relay-mediated short code and its authentication fingerprint;
- the BLE handshake and advertisement tokens, and the NFC key;
- device-link confirmation codes;
- the social-recovery shares and sealed boxes;
- the signed OHTTP key record.

A vector that would help you and is missing from this list is a good
reason to [open an issue](https://gitlab.com/vauchi/core/-/issues).

## The file

```json
{{#include test-vectors/vauchi-protocol-vectors-v1.json}}
```

## Related Documentation

- [Cryptography](crypto.md): the algorithms and formats the vectors
  exercise
- [Security Claims](security-claims.md): what each mechanism is
  claimed to protect, with its proof
- [Formal Verification](formal-verification.md): the models that cover
  the protocols around these primitives
