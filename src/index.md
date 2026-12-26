<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: Vauchi documentation: a living contact card you exchange face to face that stays current for everyone who holds it. Guides for users, developers, researchers. -->

# Vauchi Documentation

**Stay reachable, on your own terms.**

Your number, your inbox, your job and your city will
all change at some point. The people you chose to
meet shouldn't have to keep up — and no company
should have to sit in the middle to make that work.

---

## What is Vauchi?

Vauchi is an end-to-end encrypted contact card. Meet in person for the
strongest bond; verify people you already know remotely through a
single-use secret you share over any channel you trust (labeled `Remote`
on the card). From then on, when your details change, the Vauchi contacts
you chose receive the update on their next sync — through an untrusted
relay server that cannot read your card and holds no account or contact
list (it does see encrypted traffic, timing, and padded sizes, and during
alpha Vauchi operates both the OHTTP hop and the relay).

Vauchi is in active development and not yet publicly released.

- **Two-tier trust** — in-person exchange assumes nothing about any
  channel; remote Link exchange inherits the channel carrying the secret
- **No sign-up, no phone number** — your device is your identity
- **End-to-end encrypted** — no readable copy on any server (once a
  contact sees a detail, they can still remember or copy it)
- **Open source** — verify every claim yourself

We are also clear about the other half:
[what Vauchi is not](about/what-vauchi-is-not.md).

## Quick Links

| | |
|---|---|
| 👤 **[Getting Started](users/getting-started.md)** | Set up and exchange |
| ❓ **[FAQ](users/faq.md)** | Common questions |
| 🔒 **[Security](about/security.md)** | Data protection |
| 💜 **[Our Principles](about/principles.md)** | Why we built it |

## For Developers

- [Contributing Guide](developers/contributing.md)
  — How to contribute to Vauchi
- [Architecture Overview](developers/architecture.md)
  — System design and components
- [Cryptography Reference](developers/crypto.md)
  — Encryption and key management details

## Get the App

- **Desktop**: Coming soon
  (macOS, Windows, Linux)
- **CLI/TUI**: Coming soon
- **iOS**: Coming soon
- **Android**: Coming soon

## Source Code

[GitLab](https://gitlab.com/vauchi) ·
[GitHub Mirror](https://github.com/vauchi)

---

*Exchange once. Stay in touch — whatever changes.*
