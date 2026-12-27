<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: Known issues and limitations in Vauchi, listed in plain sight: what may not work yet, such as Bluetooth exchange on older Android phones, and the workarounds. -->

# Known Issues

Every honest product has a page like this; most hide it. Here is ours,
in plain sight. If something you're hitting is listed below, it's a known
limitation we're already working on — not something you broke. Check back
after updating to see if it's gone.

---

## Exchange

- **Bluetooth exchange may fail on older Android phones** — Exchanging
  contacts over Bluetooth needs Android 12 or newer and a phone that
  supports Bluetooth 5.0. On older phones, use QR exchange instead.
- **Audio proximity verification needs a quiet place** — The check that
  uses a very high-pitched sound, which most people cannot hear, to
  confirm your phones are close together can fail in a noisy place. If
  it does, try somewhere quieter. This does not affect the security of
  the exchange, only the automatic confirmation that the phones are
  close.
- <a id="audio-proximity-relay"></a>**The audio proximity check does not
  prove distance** — The ultrasonic check makes it harder to relay an
  exchange through a third device, but it is not proof that the other
  phone is next to yours: someone relaying the sound live could pass it.
  Exchange face to face and check the name shown before you keep the
  contact. The [threat model](../developers/threat-model.md) explains
  why.
- <a id="bluetooth-scanner-not-pinned"></a>**The phone that shows the
  code does not check who connects over Bluetooth** — In the exchange
  where one phone shows a code, the other scans it and the cards then
  travel over Bluetooth, only the scanning phone checks the other side:
  it connects only to the phone whose code it scanned. The phone showing
  the code accepts the first phone that has read its code, and does not
  check that this phone holds the identity it presents. A device that
  saw your code, over the other person's shoulder for example, could
  reach your phone first and be saved in your contacts under someone
  else's identity, with whatever name it sends. Contacts made this way
  stay at the standard trust level. Check that the new contact is the
  person in front of you; if it is not, delete it and exchange again. If
  this matters to you, be the one who scans.
- <a id="confirmation-without-identity-signature"></a>**The confirmation
  that the other phone saved your card is weaker on some exchanges** —
  After an exchange, Vauchi waits for the other phone to confirm that it
  saved your card, and shows you whether it has. Some confirmations are
  protected only by the secret key of that one exchange: those sent over
  Bluetooth, and those that come back through the relay right after a QR
  exchange. They are not also signed with the other person's own key. A
  confirmation that arrives later, with normal syncing, is. Someone who
  broke the encryption of that one exchange could make your phone show it
  as confirmed when the other phone never saved your card. A forged
  confirmation changes only that status. If it matters, ask the person to
  check that you are in their contacts.

## Sync

- **Background sync can stop until you open the app** — Open and unlock
  Vauchi periodically to receive contact updates. On Android, once the
  system has closed the app, background sync fails until you open it
  again, and nothing tells you. On iOS, we have seen background sync run
  while the app stays in memory on a test phone, but we have not tested
  it after the app has been closed.
- <a id="own-relay"></a>**Your contacts must use the same relay as
  you** — A relay is the server that passes your encrypted updates
  between phones. Vauchi cannot yet pass updates from one relay to
  another. If you move to your own relay, contacts who stay on ours stop
  receiving your changes, and you stop receiving theirs.

## Desktop

- **Linux desktop app, Qt version: some screens are not available yet**
  — A few secondary screens (backup scheduling, some settings panels)
  are still being added to the Qt version of the Linux desktop app.
- **Windows: the device link confirmation screen is not available yet**
  — Linking a device on Windows works with a QR code, but the screen
  that asks you to confirm the link is missing.

## Privacy and Security

- <a id="linked-device-full-copy"></a>**A linked device is a full copy of
  your identity** — Every phone you link holds everything needed to act as
  you. If one is compromised, removing it from your device list does not
  fully shut it out, so someone holding it could add a new device of their
  own. Until you remove it, a copy can also make your contacts stop
  receiving the changes that device sends; changes from your other devices
  still arrive. If you think a device or a backup was copied, remove it
  and follow
  [If a Device Was Stolen Unlocked](guides/recovery.md#if-a-device-was-stolen-unlocked).
  Only link devices you control. A design that limits what ordinary
  devices hold is planned.
- <a id="decoy-believability"></a>**The duress decoy is what you put in
  it** — Unlocking with the duress PIN opens a decoy profile that holds
  none of your real contacts and sends nothing that reveals it. Whether
  someone believes it is up to you: a decoy of a few contacts may not
  convince a close look. Add enough to it that it reads like your own
  lightly used app.
- <a id="emergency-broadcast"></a>**There is no emergency broadcast in
  this version** — Vauchi cannot yet deliver an alert to your contacts,
  so the app does not offer one. Nothing in Vauchi tells anyone that you
  need help, and unlocking with the duress PIN alerts no one either. If
  you are in danger, reach people another way. An emergency broadcast
  that alerts contacts you choose is planned.
- <a id="guardian-recovery"></a>**There is no recovery through contacts in
  this version** — Vauchi cannot yet split a recovery backup across contacts
  you trust. If you lose your phone without an encrypted backup file and its
  password, you cannot get your contacts back. You have to start over and
  exchange again in person. Save an encrypted backup file from Settings and
  keep its password safe. Recovery through trusted contacts is planned.
- <a id="own-device-forward-secrecy"></a>**Old sync traffic between your own
  devices can be opened if your key leaks later** — When you link a second
  phone, updates between your own devices use keys made from your main
  identity key. Those keys do not rotate away yet. Someone who records that
  encrypted traffic now and later steals an unlocked device or your backup
  password could open those old updates. Updates to your contacts already
  rotate keys; rotating keys between your own devices is planned.
- <a id="identity-key-rotation"></a>**You cannot move your contacts to a new
  identity key yet** — If someone copies an unlocked device or steals your
  backup and its password, you cannot yet move your contacts to a replacement
  key and shut the old one out. Tell your contacts outside Vauchi to ignore
  the old profile. Then start a fresh profile on a clean device and exchange
  again in person. Moving an identity to a pre-agreed next key is planned.
- <a id="post-quantum"></a>**Encryption is not yet quantum-resistant**
  — Today your phone and a contact's phone agree on their secret key
  with an older method that a large enough quantum computer could
  break. Someone who records encrypted traffic now could read it later
  if such a computer is ever built. A method designed to resist quantum
  computers, used alongside today's, is planned; the
  [cryptography page](../developers/crypto.md) has the details.
- <a id="one-operator"></a>**Vauchi runs both relay hops for now** —
  Your requests pass through two hops so that neither one alone sees
  both who you are and what you send. Until an independent operator
  runs one of them, Vauchi operates both, so the two halves are not yet
  held by different parties. The
  [security claims](../developers/security-claims.md) mark this as
  partial.
- <a id="identity-addressed-requests"></a>**Some requests to the relay
  name your identity** — Your updates go to addresses that change every
  day and mean nothing on their own. A few requests do not: the one that
  erases your data from the relay when you delete your identity, and the
  ones that recovery through guardians uses, are addressed by your
  identity key (the long-term key that identifies you) or by a fixed code
  made from it. So the relay can tell that these requests come from the
  same identity, however far apart they are sent. Two more things are not
  settled for the daily addresses: that the relay cannot link one day's
  addresses to the next day's is shown in a mathematical model but has
  not been tested against a running relay, and for requests your phone
  sends straight away, the relay sees when they were sent. There is no
  setting that changes this today; single-cohort mailbox cohorts are
  active in alpha for card updates, while multi-cohort routing,
  traffic-analysis measurement, external review, and identity-free
  control routes remain on the
  [roadmap](../roadmap.md#mailbox-cohorts-design-under-review).
- <a id="padding-unmeasured"></a>**Hiding the size of your updates has
  not been tested against an attacker** — Before an update leaves your
  phone, Vauchi pads it to one of a few fixed sizes (256 bytes, 512 bytes,
  1 KB or 4 KB; larger updates to the next multiple of 256 bytes), so the
  relay sees which size it fell into, not its exact length. Whether that
  stops someone who studies the sizes and times of your traffic from
  guessing what kind of update you sent has not been measured. An update
  much larger than usual still looks larger. There is no setting that
  changes this.

---

## Reporting Issues

Found something not listed here?

- **GitLab Issues**: [Report a bug](https://gitlab.com/vauchi/vauchi/-/issues/new)
- **Email**: [support@vauchi.app](mailto:support@vauchi.app)
- **Security issues**: [security@vauchi.app](mailto:security@vauchi.app)
  (see our [security policy](https://vauchi.app/.well-known/security.txt))

!!! warning "Privacy reminder"
    Never include QR codes, key material, or contact card content in
    bug reports — these contain cryptographic data.
