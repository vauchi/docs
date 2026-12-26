<!-- SPDX-FileCopyrightText: 2026 Mattia Egloff <mattia.egloff@pm.me> -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- description: The limits of Vauchi in plain words: what sharing and withdrawing a detail cannot undo, and the protections it does not offer, so nobody relies on them. -->

# What Vauchi Is Not

Most software describes only the shape of what it does. A shape also has
edges, and the edges are where people get hurt — usually because they
believed a promise nobody actually made.

So here is the other half of the pitch, in plain words. If any of it
ever stops matching the code, the code is the truth: it is public, and
you can check.

---

## It is not a way to un-share something

You choose which details each contact can see, and you can change or
withdraw that at any time. Withdrawing stops the next update. It does
not reach into someone's memory, their screenshots, or the copy they
pasted into another address book.

Once a person has read your number, they have it. That is how sharing
works everywhere, and Vauchi does not pretend otherwise.

## It is not anonymity

Vauchi shares real contact details — your phone number, your email,
sometimes your address — with people you deliberately chose. That is
the entire point. It is not an alias service, a burner number, or a
forwarding proxy.

What it avoids is the *middleman*: there is no account, no public
handle, and no company holding the list of who you know. Anonymity from
your own contacts was never on offer.

## It is not protection from someone dangerous

Vauchi can stop sending someone updates, and it does so quietly, with
no "you have been blocked" notice. That is a useful property. It is not
safety.

It cannot make you unfindable, undo what someone already learned, or
help with a person who has physical access to you or your phone. If you
are dealing with an abusive or stalking situation, please talk to
people who do that work — a local support service or hotline — before
you rely on any app, including this one.

## It is not a messenger or a social network

There is no feed, no follower count, no profile to perform, and no chat.
Vauchi carries contact details between people who already met. If you
want to say something to someone, you use whichever channel their card
gives you.

## It is not independent of the network

Exchanging in person works without internet. *Updates* do not: a change
to your card travels to your contacts through a relay server.

The relay holds sealed, end-to-end encrypted envelopes and cannot read
what changed. In the current alpha, updates are routed through mailbox
cohorts (with fixed-size records) behind an Oblivious HTTP hop. However,
**Vauchi currently operates both the OHTTP hop and the application relay**
on separate hosts — a known pre-release limitation until an independent
outer-relay operator is onboarded. The relay still sees that encrypted
traffic arrived, when, and its padded size (relay-side delivery jitter
is not active today), so a patient network observer — or the operator
controlling both hops — may still infer connections from online patterns,
as the [threat model](../developers/threat-model.md) states plainly.

**Remote exchange inherits its channel:** meeting in person assumes
nothing about any network channel. Vauchi also offers a remote Link
exchange using a single-use secret shared over another channel; that
contact is explicitly marked `Remote` and inherits the security
properties of whichever channel carried the secret.

You can run your own relay if you would rather not take our word for
any of it. For now, the people you exchange with must use the same
relay, or you stop syncing with them
([known issue](../users/known-issues.md#own-relay)).

## It is not stronger than your device

If someone unlocks your phone, they have your Vauchi identity, the same
way they would have your messages and your email. Encryption protects
data in transit and at rest; it cannot protect an unlocked screen.

## It is not finished

Vauchi is being built in the open, and the apps are not released yet.
Everything described in these docs is what we are building and testing,
not a shipped consumer product you can install today. Progress is
visible in the repositories, commit by commit.

---

## How to check any of this

- [Threat Model](../developers/threat-model.md) — the exact list of
  what the design defends against, and the known limitations table
- [Security](security.md) — how data is protected, in plainer language
- [Principles](principles.md) — the commitments the rest of it follows
  from
- [Source code](https://gitlab.com/vauchi) — the final authority
