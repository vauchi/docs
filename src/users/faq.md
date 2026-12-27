<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: Plain answers to common questions about Vauchi, starting with how your data is encrypted on your device, in transit and in backups, and who can read it. -->

# Frequently Asked Questions

The questions people actually ask, answered without the hand-waving.

---

## Privacy & Security

### Is my data encrypted?

Yes — in every state it can be in:

- **At rest:** everything on your device is encrypted with
  XChaCha20-Poly1305. The key is held in your platform's secure store
  (iOS Keychain / Android KeyStore), not lying around on disk.
- **In transit:** end-to-end encrypted (X25519 key agreement +
  XChaCha20-Poly1305), so the journey is sealed from end to end.
- **In backups:** protected by Argon2id (a deliberately slow,
  memory-hungry key stretch) plus XChaCha20-Poly1305.

The short version: we never see your card in readable form — only your
devices and the contacts you chose to share it with can decrypt it
(though once a contact sees a detail, they can remember, copy, or
screenshot it). Vauchi is currently in active pre-release development.

### Can the relay server read my contacts?

No. The relay handles sealed, encrypted envelopes and cannot decrypt
content, see your contact list, or read card fields. Updates are routed
via mailbox cohorts (not a readable contact graph). Note that some
specific operations (recovery proofs, guardian sets, legacy purge
requests) do carry your cryptographic identity key, and the relay still
sees encrypted traffic timing and padded sizes.

### What does the relay actually store?

Almost the least it possibly could:

- Encrypted envelopes (deleted on delivery, or after 120 days)
- A little connection metadata for rate-limiting (a cryptographic
  identity hash — *not* your IP — discarded after 30 minutes idle)

The application relay does not receive your IP address: an **Oblivious
HTTP** relay sees where you are but only an encrypted request, while the
application relay sees the request from the OHTTP relay. Vauchi currently
operates both hops. Separate servers reduce the impact of one server being
compromised, but Vauchi could still correlate timing and network metadata
across both. Your contact-card data remains end-to-end encrypted.

### Is Vauchi *truly* private?

Here's the honest distinction. Most apps ask you to *trust* that they
won't peek. Vauchi tries to make peeking structurally impossible, so
trust isn't required:

- Your data lives on your device, not our servers
- End-to-end encryption means we couldn't read it if we wanted to —
  and we don't want the liability of being able to
- No analytics, no trackers, no ad identifiers, no accounts
- It's open source, so you don't have to take any of this on faith —
  you can check

The best privacy policy is the one you can't break even under
subpoena. That's the one we aimed for.

---

## Identity & Account

### What happens if I lose my device?

You have several ways back in, in rough order of painlessness:

1. **Another linked device** — if you have one, you've already lost
   nothing. Carry on.
2. **A backup** — restore from your encrypted backup file.
3. **Social recovery (planned, not in alpha yet)** — in a future
   release, guardians you met in person will hand back the pieces of
   your backup.
4. **Start fresh** — mint a new identity and re-exchange. Always
   available if you do not have a linked device or backup.

The lesson hidden in that list: the five minutes you spend making a
backup *today* is what turns a lost phone from a tragedy into an errand.

### How does social recovery work?

It's the last of three ways back in, after linking from another device
and restoring your backup — and like them, it brings back the same
identity.

It borrows the oldest security system humans have: people who know you.
You choose guardians you trust and see often; each quietly keeps a piece
of your encrypted backup. On a new phone you meet a guardian from each of
your groups, each recognizes you and hands their piece back, phone to
phone, and your phone opens the backup. This version is planned, not in
the app yet: today's has your new phone make a new identity, and your
contacts don't move to it automatically.

It guards two doors, with limits. You're not locked out as long as a
guardian from every group is reachable and you remember your recovery
passphrase, if you set one (guardians can't bypass it). And a stranger
would have to fool a guardian from every group, in person, to get your
backup — though a phone of yours stolen while unlocked can pose as you
without fooling anyone.

A phone **stolen while unlocked** still holds your keys, whichever way
you got back in; moving your contacts to a new identity the thief
doesn't hold is planned. See
[If a device was stolen unlocked](guides/recovery.md#if-a-device-was-stolen-unlocked).

### Can I change my display name?

Yes — Settings, edit, done. The change rolls out to your other devices
and to your contacts automatically.

### Do I need an account?

No. There is nothing to sign up for, no email to confirm, no password
to forget on our end. Your identity is created on your device and stays
there. Refreshingly little, isn't it.

---

## Contacts & Exchange

### How do I exchange contacts?

The everyday way:

1. Meet the person — actually, in person
2. Open the **Exchange** screen
3. Show them your QR code
4. Scan theirs
5. You're connected, encrypted, and you'll both stay up to date

### Why meet in person?

Because proximity is a security feature you already understand. When
you're standing in front of someone, three things become true at once:
you know they are who they appear to be, no one in the middle can slip
between you, and the trust is anchored in the real world rather than in
a username someone could have faked. It's the same instinct that makes
a handshake mean more than a friend request.

### Can I exchange contacts remotely?

Yes — there's a **Link mode** for when you can't be in the same room.
You share a one-off link and a six-digit code, and the other person opens
the link and types the code. Send them **separately**: the link by message or
email, say, and the code in a call or a different app. You both need to stay
on the exchange for up to five minutes while it completes through the relay.

The code is what stops a stranger who gets hold of the link. They get one
guess, and a wrong one uses the link up, so you'd need to start again. It only
works if the code doesn't travel with the link. It also shows that someone has
the code, not who they are, so compare key fingerprints afterwards to be sure.

The in-person methods are still the default, and for good reason — they
give the strongest guarantee against a man-in-the-middle, because
physical presence is the one thing an attacker on the network can't
forge. Link mode gives that assurance up for reach. Use it knowingly,
the way you'd post a key versus handing it over.

### Can I remove a contact?

Yes:

1. Go to **Contacts**
2. Select the person
3. Tap **Delete / Remove** and confirm

That deletes them from your device and cuts off future updates. What
they already saw, they keep — you can close the tap, but you can't
un-pour the water. Which is simply how sharing works, here as anywhere.

---

## Multi-Device

### Can I use Vauchi on multiple devices?

Yes:

1. Set up Vauchi on your first device
2. Go to **Settings > Devices** and generate a device link
3. Follow the linking steps on the second device
4. Both now share one identity and stay in sync

### How many devices can I link?

Up to **10** per identity — comfortably more than most people own, and
few enough to keep the trust circle small.

### How do I move to a new phone?

Either method works:

**Link it (recommended).** On the old phone, **Settings > Devices >**
generate a link; on the new phone, install Vauchi and join. Once synced,
retire the old phone.

**Restore from backup.** On the old phone, create an encrypted backup;
on the new phone, install and restore. Handy when the old phone is
already gone.

---

## Backup & Restore

### How do backups work?

1. You pick a password
2. Vauchi encrypts a complete copy of your account under it
3. You get a backup file to keep wherever you like
4. To restore: backup file + password = you, again

The password never leaves your head, and the file never leaves your
control. That's the whole trick.

### What's in a backup?

A full backup carries your whole account:

- Your **identity** (the master seed all your keys grow from)
- Your **contacts**
- Your **own card**
- Your **labels and groups**

The one thing it deliberately *omits* is the per-conversation
forward-secrecy state (the Double Ratchet keys) for each contact. Those
are meant to be short-lived — that's what gives you forward secrecy —
so they simply re-establish themselves the next time you and a contact
sync. You get your people back; you don't drag along yesterday's
disposable keys.

### What is an "identity only" backup, and what happens to my contacts?

When you export a backup you can switch it to **Identity only**. That
file holds just your identity: no contacts, no card entries, no labels.
After you restore it you are still you, with an empty contact list.

Your old contacts still have you in theirs, but updates stop in both
directions: the keys you shared with each of them were not in the file.
To connect again, meet the person and exchange with **Hover**. Their
phone notices that it still has you while yours no longer has them, and
asks them whether to start a new connection. When they agree you are
connected again, and they keep their notes and groups for you. If they
decline, or nobody answers within two minutes, nothing changes on either
phone.

A link exchange does not do this. It leaves their side as it was and
only tells them that they already have you.

### I forgot my backup password. Can you recover it?

No — and you should be glad. The backup is encrypted so that *only* the
password unlocks it. If we could recover it for you, so could anyone who
compromised us, and the whole guarantee would be theatre. The price of a
lock no one else can pick is that you have to keep the key. Choose a
passphrase you'll remember; write it somewhere safe if you must.

---

## Visibility & Sharing

### How do I control what each contact sees?

1. Open a contact's detail page
2. Find **What They Can See**
3. Toggle individual fields on or off

### Do contacts know when I hide a field?

No notification fires. The field simply stops appearing on your card,
indistinguishable from your having removed it. Privacy that announces
itself isn't privacy.

### Can I share different details with different people?

Yes — this is the whole point, not a side feature:

- **Work contacts:** work email, no personal mobile
- **Family:** everything
- **People you just met:** the basics, until they earn more

One card, per-contact visibility enforced on your own phone — with no
server storing your profile or who sees what.

---

## Technical

### What's the relay server for?

Think of it as a post office for sealed envelopes — one that rewrites
the address label every night so it can't keep a diary of who writes to
whom. It:

- Routes encrypted messages between your devices and contacts
- Holds messages briefly when a device is offline, then forwards them
- Addresses mailboxes by daily-rotating tokens, so it is never handed
  the social graph — though a patient observer watching the network can
  still infer some connections from timing, which is why timing is
  jittered and message sizes are padded
- Cannot read a word of any of it

### Does Vauchi work offline?

Partly, and sensibly so:

- View all your data offline — yes
- Edit your card offline — yes; changes sync when you reconnect
- Exchange a *new* contact — needs the relevant hardware (camera, etc.)
  and, for remote Link exchanges, a network

### What cryptography does Vauchi use?

- **Signing:** Ed25519
- **Key agreement:** X25519 (Curve25519)
- **Symmetric encryption:** XChaCha20-Poly1305
- **Key derivation:** HKDF-SHA256 internally; Argon2id for passwords
- **Forward secrecy:** the Double Ratchet protocol

All of it is built on widely used open libraries implementing
publicly specified algorithms — nothing home-rolled where
a reviewed standard exists. Independent reviews covered earlier versions of two of
them, the curve library behind signing and key agreement and the
encryption library; the SPAKE2 library behind the Link exchange has had
none. Vauchi's own code is another matter: no external cryptographic
audit has been performed yet. The
[library table](../developers/crypto.md#libraries-and-audits) has the
details. For the full reference, see the
[Cryptography](../developers/crypto.md) page.

### Is Vauchi open source?

Yes — every line:
[gitlab.com/vauchi](https://gitlab.com/vauchi). You can read how your
data is handled, check the security claims yourself, contribute, or run
your own relay. "Trust us" is a weaker promise than "go and look."
For now, your contacts must use the same relay as you
([known issue](known-issues.md#own-relay)).

---

## Troubleshooting

### My contacts don't see my updates

1. Check your internet connection
2. Confirm sync is current (**Settings >** last-sync time)
3. Make sure the field is actually visible to that contact
4. Ask them to refresh manually

### The QR scanner won't read the code

1. Check camera permissions
2. Add light
3. Wipe the lens
4. Adjust your distance to the code
5. Restart the app

### Sync seems stuck

1. Check connectivity
2. Trigger a manual sync (pull to refresh, or **Settings > Sync**)
3. Confirm the relay is reachable
4. Restart the app

---

## Still have questions?

- **GitLab issues:**
  [gitlab.com/vauchi/vauchi/-/issues](https://gitlab.com/vauchi/vauchi/-/issues)
- **Email:** support@vauchi.app
