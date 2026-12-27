<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: What Vauchi is: a living contact card you exchange face to face that updates itself for everyone who holds it, with no sign-up and end-to-end encryption. -->

# About Vauchi

Privacy-focused updatable contact cards via in-person exchange.

---

## What We're Building

Vauchi is an end-to-end encrypted contact card (currently in active
pre-release development). Meet in person for the strongest bond; verify
people you already know remotely through a single-use secret you share
over any channel you trust (explicitly labeled `Remote`). When your
details change, the Vauchi contacts you allowed receive the update on
their next sync through an untrusted relay that cannot read your card
and holds no account or directory (everyone not on Vauchi still needs
to be told directly).

- **Two-tier exchange** — in-person exchange assumes nothing about any
  channel; remote Link exchange inherits the channel carrying the secret
- **No sign-up, no phone number** — your device is your identity
- **End-to-end encrypted** — no readable card copy on any server
- **Open source** — verify every claim yourself

## Why We Built It

Your address book quietly rots. You change jobs, move
cities, get a new number — and one by one, the people
who matter drift out of reach. The usual fix is to let
a platform — a social network, a messaging app — be
the keeper of who you know. That works, but the price
is handing your relationships to a company.

Vauchi keeps your details current for the Vauchi
contacts you chose, without handing your contact list
or readable cards to a central account provider.

## What We Believe

Three convictions sit underneath every decision in
this project:

**Contact details were never meant to be permanent.**
The internet handed everyone a fixed address — a
number, an inbox, a profile — and then made it
expensive to leave. People change jobs, countries,
phones and names. The way we reach each other should
be allowed to change too.

**A relationship belongs to the two people in it.**
Staying reachable should not require a company to
hold your contact list. The usual alternative —
trusting friendlier operators on nicer servers — is
a philosophy we respect and deliberately step past:
Vauchi is built so you do not have to trust an
operator with your card or your contact graph in the
first place. An untrusted relay still sits in the
middle to hold encrypted updates while phones are
offline (and in alpha Vauchi operates both the OHTTP
hop and the relay — a known limitation tracked for
independent operators before full release).

**A claim you cannot check is not a claim.** Every
security property here is written down in the
[threat model](../developers/threat-model.md), with
its limitations in the same table, and the code that
implements it is public. That includes the parts that
are unfinished or imperfect.

This is a position, not a marketing line, so it comes
with its opposite:
[what Vauchi is not](what-vauchi-is-not.md) — the
things people reasonably hope for that we cannot
deliver, written down so nobody has to find out the
hard way.

## Learn More

- [**Our Principles**](principles.md) — The values that guide every decision
- [**What Vauchi Is Not**](what-vauchi-is-not.md) — The limits, stated plainly
- [**Security**](security.md) — How we protect your data
- [**Community**](community.md) — How to participate
- [**Supporters**](supporters.md) — Those who help make Vauchi possible

## Open Source

Vauchi is open source. The core library and the relay
servers are licensed under AGPL-3.0-or-later; the apps
are licensed under GPL-3.0-or-later. You can:

- Inspect the code
- Verify security claims
- Contribute improvements
- Run your own relay server (for now, your contacts must use the same
  one: [known issue](../users/known-issues.md#own-relay))

**GitLab:** [https://gitlab.com/vauchi](https://gitlab.com/vauchi)
**GitHub Mirror:** [https://github.com/vauchi](https://github.com/vauchi)

## Contact

- **Issues:** [GitLab Issues](https://gitlab.com/vauchi/vauchi/-/issues)
- **Email:** hello@vauchi.app
- **Security:** security@vauchi.app
