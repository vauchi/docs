<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: Every security property Vauchi claims, with the attacker it holds against and the test, formal model or certification that backs it. For those who break things. -->

# Security Claims

This page is written for people who break things. Each entry says
what Vauchi claims, who the attacker is, what they are assumed to
have, and where the claim is proven: a test, a formal model, or a
release certification lane. If you find a claim that does not hold,
write to **security@vauchi.app**. The maintainer replies and credits
reporters; the terms are in the specification's
[disclosure policy](https://gitlab.com/vauchi/spec/-/blob/main/src/disclosure.md).

The [Cryptography Reference](crypto.md) describes the mechanisms. The
[Threat Model](threat-model.md) describes the adversaries. This page
connects the two: it is the list of things we believe an attacker
cannot do, in plain words, with the evidence next to each one.

The numbered claims here are the claims S1 to S20 of the
[protocol specification](https://gitlab.com/vauchi/spec), whose
[claims chapter](https://gitlab.com/vauchi/spec/-/blob/main/src/claims.md)
is the normative list: it names the attacker, the exact statement,
the test or lemma, and where the code is weaker than the sentence.
When this page and that chapter differ, the chapter is right and this
page is behind.

## How to read this page

Every claim carries one of three statuses.

- **Shipped**: the code is on `main` and the proof runs in CI.
- **Partial**: the mechanism exists, but the proof or part of the
  behaviour is missing. The entry says what is missing.
- **Planned**: a known gap with a tracked design. Not a claim yet.

Proof pointers name a test function, a lemma in a formal model, or a
certification lane. Tests live in the
[core repository](https://gitlab.com/vauchi/core); the models are in
[`vauchi-core/verification/`](https://gitlab.com/vauchi/core/-/tree/main/vauchi-core/verification)
and
[`vauchi-app/verification/`](https://gitlab.com/vauchi/core/-/tree/main/vauchi-app/verification);
the lanes run in the
[end-to-end repository](https://gitlab.com/vauchi/e2e) on every
change to `main`.

Lemma names ending in a behaviour, such as `qr_leak_exposes_seed`, are
`exists-trace` lemmas. They prove that the attack exists in the model.
We publish them on purpose: a reviewer should see the limits as
clearly as the guarantees.

## What the relay cannot do

The relay is the server that stores and forwards encrypted updates.
The attacker here runs that server, with its database and logs.

### 1. The relay cannot read a contact card or an update

Every card and update is encrypted on the sender's device for one
recipient. The relay stores and forwards bytes it cannot open.

- Status: **Shipped**
- Proof: lane `test:release-rg6-observability`, case
  `integration_ohttp_relay_observations_exclude_update_content`;
  Tamarin `card_update.spthy`, lemma `changes_stay_secret`

### 2. An update is from the contact it claims, applied once, never rolled back

A relay that replays an old update, swaps the sender, or serves a
stale version cannot change what the recipient ends up with.

- Status: **Partial**. "Never rolled back" rests on code, not on a
  proof. The ordering trusts signed source clocks, cannot reconstruct
  deletion history from before the upgrade, and does not yet survive a
  backup restore. A relay that withholds an update can still hide the
  newer state.
- Proof: Tamarin `card_update.spthy`, lemmas
  `update_comes_from_the_sender_for_this_recipient`, falsified by its
  control `-DNO_RECIPIENT_BINDING`, and `each_update_is_applied_once`.
  The second has no control that removes its nonce check, because the
  prover reaches no verdict without it; the witness
  `a_leaked_sender_key_applies_one_update_twice` under
  `-DSENDER_KEY_LEAKS` shows that two applications of one update are
  reachable in the model. Ratchet tests
  `test_crypto_hardening_ratchet_same_chain_auth_failure_rolls_back_state`
  and `test_crypto_hardening_ratchet_new_dh_auth_failure_rolls_back_state`
  in `crypto_ratchet_tests.rs`. The version floor is tested by
  `stale_version_delta_rejected_by_device_receiver` in
  `sync_card_update_tests.rs`,
  `delta_version_floor_is_tracked_per_peer_device` in
  `sync_card_update_device_floor_tests.rs` and
  `genesis_card_per_device_floor_accepts_each_device_and_rejects_its_own_stale_version`
  in `genesis_card_per_device_floor_tests.rs`; per-field ordering by
  `peer_card_ordering_blocks_held_add_on_both_receive_paths` and
  `peer_card_ordering_blocks_held_removal_and_name_on_both_receive_paths`
  in `peer_card_ordering_tests.rs`. The model's `no_rollback` lemma is
  falsified without the floor and reaches no verdict with it, so it is
  stated, not proved.

### 3. The relay does not learn the user's network address

Clients reach the relay through Oblivious HTTP. The gateway sees the
address but not the content; the relay sees the content but not the
address. Nothing in Core talks to the relay without that hop.

- Status: **Partial**. The split holds against an outside observer and
  against each operator alone. Until the first release one operator
  runs both hops, so the two halves are not yet independently
  controlled. The release gate for that is open and tracked.
- Proof: lane `test:release-rg7`, case
  `application_relay_observes_the_ohttp_relay_never_the_end_user`;
  lane `test:release-rg8`, cases
  `device_link_chain_makes_zero_requests_to_either_hop` and
  `hostile_bootstrap_responses_fail_closed`; test
  `content_is_never_fetched_without_ohttp` in
  `content_over_ohttp_tests.rs`

### 4. Public keys never route traffic

Mailboxes are addressed by tokens that rotate daily. A relay log holds
tokens, not identities, and a token from one day does not name the
same mailbox the next day.

- Status: **Partial**. The token rules are tested, and the symbolic
  model shows the relay cannot tell one mailbox's tokens on two days
  from two mailboxes' tokens; there is no experiment against a relay.
  On the code as released, the fetcher was linkable across days: each
  sync fetched today's and yesterday's token of every contact in one
  request set, so consecutive days' sets overlapped and the relay
  could chain one anonymous fetcher and count its contacts. Since the
  2026-10-28 fix no request carries two days' tokens; what remains is
  the timing of a day's requests on the immediate path, which the
  delayed path spreads. Token unlinkability is not forward secure:
  whoever later obtains a contact's shared key can recompute every
  past token of that channel. Guardian sets, recovery proofs and purge
  requests are addressed by the identity key or its hash, by design.
- Proof: tests `unsolicited_tokens_are_rejected_for_immediate_fetches`,
  `unsolicited_tokens_are_rejected_for_delayed_fetches` and
  `unattributed_blobs_are_not_delivered_or_acknowledged` in
  `delayed_mailbox_routing_tests.rs`; test
  `test_contact_mailbox_token_rotates_daily` in
  `mailbox_token_tests.rs`; Tamarin `mailbox_token.spthy`, the diff
  model on the [Formal Verification](formal-verification.md) page,
  verified and falsified under `-DSTABLE_TOKEN`; the per-day request
  grouping in `registration_batches_hold_the_tokens_of_one_day_each`
  and `a_fetch_request_never_spans_two_registration_batches`; design
  in [Mailbox Routing](crypto.md#mailbox-routing-daily-rotating-tokens)

### 5. Message sizes are padded

Ciphertexts are padded to fixed buckets before encryption, so the
relay sees bucket sizes rather than exact lengths.

- Status: **Partial**. The padding is implemented and unit-tested. The
  claim that bucket sizes defeat a traffic-analysis attacker has not
  been measured against one.
- Proof: tests `test_pad_unpad_roundtrip_small`,
  `test_pad_overflow_alignment` and `test_pad_very_large_message` in
  `crypto/padding.rs`; the Kani proof
  `unpad_never_panics_and_only_accepts_a_prefixed_plaintext` in
  `crypto/padding_proofs.rs`; test
  `an_empty_message_unpads_from_a_bare_length_prefix` in
  `crypto_tests.rs`; design in
  [Message Padding](crypto.md#message-padding)

## What someone watching an exchange cannot do

The attacker stands next to two people exchanging cards, sees the
screen, records the radio, or sits in the relay path between them.

### 6. Watching the QR exchange does not give the session key

The two devices run a key agreement bound to both identity keys. A
transcript of the QR codes alone yields no key, and a key agreed with
the wrong identity fails.

- Status: **Shipped**
- Proof: Tamarin `qr_exchange.spthy`, lemmas `session_key_secrecy`
  and `no_misbinding`; tests
  `test_transcript_binding_includes_identity_keys` and
  `test_transcript_binding_includes_ephemeral_keys` in
  `exchange_ceremony_tests.rs`, which exercise the symmetric
  derivation the QR exchange uses. The `exchange_key_agreement_tests.rs` tests
  cover the two-DH agreement of the relay-mediated exchange, not this
  one.

### 7. A confirmation means the other side really confirmed

Reciprocity tokens prove the peer completed the exchange. A leaked
shared key is not enough to forge one; the identity key is also
needed.

- Status: **Partial**. The identity signature exists on the
  relay-sync confirmation only. The Bluetooth confirmation is
  authenticated by the session key alone, and the escrow confirmation
  by a token derived from the exchange's DH output; on those two paths
  the confirmation is as strong as the exchange's own secrecy (claim
  6), not stronger.
- Proof: Tamarin `reciprocity.spthy`, lemmas
  `confirmed_means_the_peer_confirmed` and
  `a_leaked_shared_key_also_needs_the_identity_key`, for the
  relay-sync path

### 8. Over Bluetooth, the scanner connects to the device it scanned

The advertisement binds the radio session to the QR the user scanned
and the handshake pins the displayer's identity, so a nearby device
cannot step into the exchange in the displayer's place.

- Status: **Partial**. The scanner pins the displayer; the displayer
  does not pin the scanner. It accepts whoever echoes its nonce, under
  any identity, and shows that connector's card for the person to
  confirm. The card's identity is checked against the wire identity,
  but an unpinned peer is not proven to own it; closing that is open
  work. A contact made over this handshake stays at Standard trust on
  both sides, so no High level rests on it.
- Proof: Tamarin `ble_advertisement.spthy`, lemma
  `scanner_connects_to_the_displayer_it_scanned`, which says which
  displayer an honest advertiser is; Tamarin `ble_handshake.spthy`,
  lemma `scanner_binds_the_displayer`, verified and falsified under
  `-DRADIO_ONLY`, and lemma `displayer_binds_the_scanner`, which CI
  asserts falsified, as written and under `-DQR_PRIVATE`

### 9. A remote exchange over a link is weaker, and says so

A card can be exchanged by sending a link and a six-digit code. The
result is a live contact with a shared key, marked `Remote`.

- Status: **Partial**. Whoever holds the link and not the code gets one
  guess per link, one in a million, and cannot test guesses offline. That
  holds only if the code travels another way than the link, which the app
  can only ask for, and the SPAKE2 library has not been independently
  audited. So send the code over a different channel from the link, and
  compare key fingerprints afterwards, which
  raises the contact to the Verified level. The protocol itself is
  in [Link Exchange](crypto.md#link-exchange-asynchronous-via-relay-escrow).
- Proof: tests `a_wrong_code_leaves_the_two_sides_in_different_gates`
  in `link_mode_tests.rs`,
  `a_wrong_code_makes_no_contact_on_either_side_and_uses_up_the_link`
  in `link_exchange_api_tests.rs`,
  `a_link_of_no_supported_version_is_refused` and
  `the_link_holds_nothing_but_its_key_nonce_version_and_name` in
  `link_mode_tests.rs`;
  `v2_two_party_completes_to_a_live_exchanged_link_contact_with_symmetric_key`
  in `complete_link_exchange_tests.rs`; the bootstrap signature covers
  the card and the exchange (`link_bootstrap_signature_covers_the_card`
  and `link_bootstrap_signature_is_bound_to_its_exchange`, also in
  `complete_link_exchange_tests.rs`); a second opener is told the link
  was used (`a_second_person_opening_a_used_link_is_told_it_was_used`
  in `link_exchange_api_tests.rs`); Tamarin `link_exchange.spthy`,
  lemma `contact_only_after_approval`, verified on the protocol as
  shipped with the one winning guess excepted, assuming SPAKE2's
  messages offer no offline test, and falsified with `-DFIRST_OPENER`,
  `-DPIN_CONFIRMED` and `-DCODE_IN_LINK`

### 10. Trust level follows how you exchanged, and cannot be edited

The trust shown for a contact is derived from the exchange facts:
the transport, the proximity evidence, and whether the user compared
key fingerprints out of band. There is no control to set a level by
hand; the fingerprint comparison is the only user action, and it is
recorded as its own level.

- Status: **Shipped**. The test proves there is no control to set a
  level, and covers only the fingerprint flag (Standard against
  Verified), not transport or proximity. That flag records that the
  user said the fingerprints matched, which the app cannot check.
  Software that can write the database can change the stored exchange
  facts the level is derived from.
- Proof: test
  `the_trust_shown_follows_the_exchange_and_cannot_be_tapped` in
  `contact_trust_tests.rs` (vauchi-app)

## What a stolen or compromised device gives away

The attacker has a device, or a copy of its storage, taken at some
point in time.

### 11. Old messages stay secret after a compromise

Each update between contacts uses a key that is deleted after use.
Someone who recorded the traffic and later takes the current ratchet
state does not open earlier updates, and the channel heals once the
device has made a new ratchet key after the theft and the contact has
used it.

- Status: **Partial**. Two paths have no forward secrecy and the
  claim does not cover them: the first message of a session opened
  without a prior exchange (it resumes at the first reply), and all
  sync between a person's own devices, which is encrypted under a
  static agreement between the devices' exchange keys and carries
  contacts, cards and shared contact keys. Live pairwise ratchet
  states are not copied. Healing has a window: the stolen state still
  opens the contact's next message after the device's first reply, and
  nothing the contact sends after the device's second reply. Healing
  takes messages in both directions; no test covers a channel where one
  side stays silent.
- Proof: tests `test_dr_forward_secrecy`,
  `test_forward_secrecy_compromised_state`,
  `test_dr_skipped_message_limit` and
  `a_stolen_state_stops_opening_messages_after_the_device_uses_a_key_made_later`
  in `crypto_ratchet_tests.rs`

### 12. Destroying the storage key makes the data unrecoverable

Everything at rest is encrypted under keys in the platform's secure
storage: one storage master key for all of it but the receive state,
and a random background receive key for the state a locked phone
advances (ratchet states and the updates it receives while locked).
Every shred wipes both. Wiping them wipes the data, and one identity's
keys never open another's.

- Status: **Shipped**
- Proof: tests `test_smk_destruction_makes_data_irrecoverable`,
  `test_shredding_isolation_across_identities` and
  `test_fkek_protects_file_keys` in
  `crypto_shredding_integration_tests.rs`; lane `test:release-rg8`,
  case `hard_shred_after_grace_fanout_over_outer_hop_only`; tests
  `every_shred_destroys_the_brk_with_the_smk` in
  `background_receive_key_tests.rs`,
  `a_ratchet_saved_under_the_receive_key_needs_that_key_to_load` in
  `receive_key_sealing_tests.rs` and
  `no_inbox_update_is_readable_on_disk` in `receive_inbox_tests.rs`; on
  Android
  and iOS, the shells' `ShredDestroysTheStorageKeyTest` and
  `ShredDestroysTheStorageKeyTests`: a copy of the data taken before a
  shred no longer opens afterwards

### 13. A backup without its password reveals nothing

Backups are encrypted with a key derived from the password. The file
never contains key material in the clear, and a wrong password fails
rather than yielding garbage.

- Status: **Shipped**. The claim is about the file. Its strength
  against guessing is the password through Argon2id. The full backup,
  which is the default and holds every contact's shared key, and the
  identity-only export both reject weak passwords; that does not make
  an accepted password immune to guessing.
- Proof: test
  `full_backup_export_refuses_the_weak_password_the_identity_export_refuses`
  in `full_backup_api_tests.rs`; tests
  `v2_backup_encrypts_the_seed_and_leaks_no_key_material`,
  `test_v2_wrong_password` and
  `backup_debug_output_carries_no_secrets_or_contact_data` in
  `backup_format_versioning_tests.rs` and `backup_boundary_tests.rs`;
  for the version 8 file the app writes today,
  `backup_v8_vector_opens_its_real_payload_under_its_header_only`
  and
  `backup_v8_vector_imports_with_production_argon2id_and_refuses_a_wrong_password`
  in `protocol_test_vectors_backup_v7_tests.rs`; vectors entry
  `backup_v8`

### 14. A duress unlock shows a decoy and sends nothing that reveals it

Unlocking with the duress PIN opens a decoy. On a device with
biometric unlock the lock screen is the same with or without duress: a
PIN typed before the biometric pass is refused as a wrong one. Anything
the app sends afterwards has the shape of normal traffic: cover items carry the
length and timestamp of the real item they stand for, and applying
one changes nothing on a linked device.

- Status: **Partial**. Lengths and timing are outside the symbolic
  model, and no model covers what a linked device does with a cover
  item. A coercer who also extracts the ratchet keys can tell the
  difference; that is the design's limit. The PIN has its own limit,
  listed under [What we do not claim](#what-we-do-not-claim).
- Proof: tests
  `under_the_biometric_branch_a_pin_before_the_pass_is_refused_as_a_wrong_one`
  and `after_a_duress_session_the_lock_still_waits_for_the_pass` in
  `duress_lock_screen_tests.rs`, and
  `a_pin_before_the_biometric_pass_leaves_the_screen_a_wrong_pin_leaves`
  in `lock_screen_biometric_first_tests.rs`; tests
  `applying_a_cover_item_changes_nothing`,
  `a_cover_item_has_the_length_and_timestamp_of_the_item_it_stands_for`
  and `a_duress_session_never_journals_a_non_cover_item` in
  `duress_cover_device_sync_tests.rs`; Tamarin `duress_cover.spthy`, a
  diff model that CI asserts verified, and falsified under
  `-DCOERCER_HOLDS_RATCHET`

### 15. A linked device is a full copy of the identity

Linking a device transfers the identity seed. Against an honest relay,
a photograph of the link QR alone does not give it away. With access to
the relay, a photographed or leaked link QR does, and lets the attacker
choose which device identity joins. The QR expires after five minutes.

- Status: **Partial**. Every linked device receives the identity seed;
  per-device subkeys that would contain a leak are planned, see the
  [Roadmap](../roadmap.md) for
  authority isolation. The remedy after a leak is the proposed move to
  a pre-committed next key (claim 16). Until a contact has the move, a
  copy of the seed acts as the owner, can announce a device of its own,
  and can freeze the card updates of the device it copied; this is an
  accepted residual. A device the contact saw removed cannot sign the
  next registry, and a removed device's genesis-sealed cards are
  refused.
- Proof: Tamarin `device_link.spthy`, lemmas `seed_secrecy`,
  `initiator_agreement`, `joiner_agreement`,
  `photographed_qr_alone_keeps_the_seed` (only under `-DHONEST_RELAY`),
  and the attack lemmas `qr_leak_exposes_seed` and
  `qr_leak_lets_attacker_choose_joiner_identity`; Quint
  `device_link_machines.qnt`, invariants
  `joiner_seed_implies_registered`,
  `no_device_registered_for_a_failed_joiner`,
  `adopted_joiner_never_revoked_by_own_refusal` and
  `crash_converges_to_same_list`, both under a reliable relay and under
  a lossy relay with cancellations and crashes on either side. A device
  whose joiner gave up can stay pending on the device that showed the
  link QR, and contacts do not receive a pending device, but it never
  becomes active; a control without the expiry check and the signed
  acknowledgement must make such a device active

## What a recovery cannot be used for

The attacker holds your old device, a copy of it or a backup, tells
your contacts you lost your phone, or impersonates a guardian or you.

### 16. A contact moves only to the identity its commitment names

A contact accepts a move away from an identity only when the revealed
next key matches the commitment it received at the in-person exchange,
and the move is signed by that key. It keeps the first such move, and
then refuses the old key.

- Status: **Planned**. The specification calls this claim proposed: its
  design (Social Recovery D, ADR-083) is written down and nothing of it
  is in Core yet. Until it is, no contact accepts a recovery
  automatically: vouchers, guardian tokens and old-key signatures move
  no contact. Limits of the design: a contact accepts the old key until
  it has the move, and guardians acting together can move the
  identity.
- Proof: none yet. Planned: Core tests for a revealed key that misses
  the commitment, a move signed by the current key, a replayed move and
  a second move for the same next key; a Tamarin model whose lemma,
  that no party without enough shares or the paper sheet produces an
  accepted move, is falsified by a control that lets the current key
  change the commitment. That no contact moves today is tested in
  `recovery_stolen_device_tests`.

### 17. Social recovery needs the guardians, and only the real ones

Restoring from guardians needs the threshold of guardians' shares. A
member of the same recovery group can stand in for an absent guardian.
Each side rekeys only with the real counterpart.

- Status: **Partial (disabled in alpha)**. The Shamir split, sealing,
  response and restore primitives are implemented and tested in Core,
  but `guardian_backups_are_delivered()` is hardcoded `false` in the
  current alpha, guardian designation is hidden in the UI, and Core's
  inbound rekey authorization accepts nothing yet (see
  [Known Issues](../users/known-issues.md#no-social-recovery)). Under
  the proposed design of claim 16 the shares also rebuild the
  pre-committed next key, and a recovery ends in a move, not in the
  same identity. A contact restored and waiting takes the key of an
  in-person exchange; through the multi-stage modes only once the
  peer's identity signature verified and the peer said it saved
  (claim 18).
- Proof: Tamarin `social_recovery.spthy`, lemmas
  `backup_needs_both_guardians` and `a_group_mate_can_stand_in`, with
  the Shamir split, sealing, response and restore as Core API under
  test; the rekey lemmas `john_rekeys_only_with_the_real_alice` and
  `alice_rekeys_only_with_the_real_john`, for a single recovery

## What someone who controls the cameras cannot do

The attacker controls what the phones' cameras read, films both
screens, and knows the public keys of the user's contacts. These
claims cover the Hover and Tap-Hover-Shake exchanges.

### 18. A multi-stage exchange saves only the identity that signed it, after the peer accepted

Through Hover or Tap-Hover-Shake, a phone saves a contact only under
an identity whose holder signed that session's payload, and only after
the peer, in that session, accepted it. A phone believes the peer saved
the contact only when the peer did.

- Status: **Shipped**. The untagged final frame `FAI3` and a lost last
  frame are outside the claim.
- Proof: Tamarin `multistage_exchange.spthy`, lemmas `card_authentic`,
  `peer_accepted_before_save` and `peer_saved_is_true`, each falsified
  by its control (`-DNO_PAYLOAD_SIG`, `-DLEGACY_TAG`,
  `-DCONFIRM_BEFORE_VERIFY`, `-DNO_LABEL`) and kept under `-DREBIND`
  and `-DACCEPT_IN3D`; tests in `multistage_identity_binding_tests.rs`,
  `multistage_payload_tests.rs`, `multistage_final_frame_tests.rs` and
  `multistage_restored_rekey_tests.rs`

### 19. Meeting again changes a contact's key only after its person said yes

Through Hover, a phone that already holds a contact and meets that
identity again gives the contact a new key only after its own person
agreed, and only the key of a session that contact's identity opened.
It asks only when the peer itself stated that it no longer holds this
phone. The phone that lost the contact saves it again only after that
yes.

- Status: **Shipped**. The model assumes that a person says yes only
  for the contact who is with them; it does not prove that about
  people. Whether a phone's own statement is true is outside the claim,
  as are Glance and Link, where a repeat exchange changes no key.
- Proof: Tamarin `multistage_exchange.spthy`, lemmas
  `a_key_changes_only_after_a_yes`,
  `a_rekey_is_with_the_contacts_own_session`,
  `the_question_follows_the_peers_own_statement` and
  `a_waiting_phone_saves_only_after_the_holders_yes`, each falsified by
  its control (`-DREKEY_WITHOUT_ASKING`, `-DNO_PAYLOAD_SIG`,
  `-DSTATEMENT_IN_CLEAR`, `-DDONE_LABELS_SHARED`) and kept under
  `-DREBIND`, with `a_reconnect_is_possible` showing the path exists;
  tests in `multistage_holding_statement_tests.rs` and
  `repeat_exchange_reconnect_tests.rs` (vauchi-core) and
  `multi_stage_reconnect_tests.rs` (vauchi-app)

### 20. A linked device holds no identity seed and cannot act as the identity

A device linked under the planned version 3 link protocol holds no
identity seed, no identity signing key, and nothing from which one can
be computed; it refuses every root-only act (linking, revoking, backups,
identity deletion, moves) and contacts accept from it only what its
device key may sign under a registry signed by the identity key.

- Status: **Planned** (not built yet; today's version 2 device link
  copies the full seed as stated in claim 15). See the
  [protocol specification](https://gitlab.com/vauchi/spec/-/blob/main/src/claims.md#s20-a-linked-device-holds-no-identity-seed-and-cannot-act-as-the-identity)
  for full requirements.

## What we do not claim

These are the limits we know about. The
[Known Limitations](threat-model.md#known-limitations) table in the
threat model keeps the full list.

- The relay sees metadata: which mailbox tokens receive how much, and
  when. Sealed sender and padding reduce it; they do not remove it.
  Single-cohort mailbox cohorts are active in alpha (`vauchi-app` and
  `vauchi-platform`); multi-cohort routing, timing measurement, and
  external cryptographic review remain on the
  [Roadmap](../roadmap.md#mailbox-cohorts-design-under-review).
- A duress PIN is six digits. Someone who images the device and also
  holds the storage master key learns whether a duress PIN exists and
  can guess it offline in about a million tries. That attacker already
  holds the data. Duress protects against a coercer who watches the
  unlock, not one who extracts the storage and the keychain.
- The decoy is what you put in it. Claim 14 shows the decoy holds no
  real secret and sends nothing that reveals it; no test shows that a
  coercer believes it. A decoy of a few contacts may not convince a
  close look.
- A compromised device exposes the whole identity seed. See the
  [Roadmap](../roadmap.md) for authority isolation.
- There is no key transparency log yet. A relay that hands out a wrong
  key for a first contact is not auditable today.
- Today's key agreement is not post-quantum. Recorded ciphertext could
  be read by a future quantum computer. See the [Roadmap](../roadmap.md)
  for hybrid key agreement.
- No external cryptographic audit has been performed yet.

## How the proofs run

- **Tests**: `just test core` runs the Core suites, including every
  test named above. The property-based tests use `proptest`; a
  counterexample that is ever found becomes a permanent regression
  test. The [test vectors](test-vectors.md) are part of the suite: an
  independent implementation can check its key derivations, key
  agreements, ratchet, mailbox tokens and backup format against them.
- **Formal models**: see [Formal Verification](formal-verification.md).
  `core/ci/formal-verification.sh` runs the Kani
  parser proofs in the `test:formal-code` job on every change to the
  code they prove, and the Tamarin and Quint models in the
  `test:formal-models` job on every change to the models; both run
  nightly. Each model also runs a control that must
  fail, so a weakened lemma cannot pass unnoticed.
- **Release certification**: seven blocking end-to-end lanes run the
  six-device topology against real relays and collect one
  machine-readable report per pipeline. The release gate refuses a
  report that is missing, stale, partial or has skipped cases.

## Previous analysis

What has been reviewed before, what changed because of it, and what
runs on every change is on the
[Previous Analysis](../security/previous-analysis.md) page. If you
have reviewed Vauchi and want your analysis listed, write to
security@vauchi.app.
