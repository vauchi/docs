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
