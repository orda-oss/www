---
layout: ../layouts/BaseLayout.astro
title: Privacy Policy — orda.chat
---

<section class="page">

<div class="page-header">
<div class="page-title">

# Privacy Policy

**Last updated:** April 12, 2026

</div>
<img src="/logo.png" alt="Orda logo" class="page-logo" width="64" height="64" />
</div>

<div class="notice">
<strong>Beta software notice.</strong> Orda is in public beta and operated by an
individual, not a company. Read this whole policy before signing up. If anything
here is unclear, email <a href="mailto:hello@joinorda.com">hello@joinorda.com</a>.
</div>

## 1. Who we are

The Orda service is operated as a sole proprietorship registered in Turkey.
References in this policy to "we", "us", or "Orda" mean the operator. The
operator's full legal identity and registered address are on file with the
relevant authorities and can be provided on valid legal request. For everyday
inquiries, write to [hello@joinorda.com](mailto:hello@joinorda.com).

For the purposes of TR KVKK and EU GDPR, the operator described above is the
data controller for personal data processed by the central Orda service.

## 2. What we collect

When you create an account on Orda, we store:

- **Email address** — used for login, password reset, and verification.
- **Username and discriminator** — your public identity inside the app.
- **Hashed password** — passwords are never stored in plaintext. We hash them with HMAC-SHA512 followed by BCrypt.
- **Account status** — created, updated, last login, and (if applicable) soft-delete timestamps.

For each session you start (logging in from the desktop app):

- **IP address** — captured from the request that created the session.
- **Device name and device type** — sent by the desktop app, for example "MacBook Pro" or "DESKTOP-ABC123".
- **Last active timestamp** — updated as you use the app.
- **Session expiry timestamp** — sessions expire after a fixed period.

For each <code>orda-server</code> instance you provision or join through Orda:

- **Server address** — the public IP address of the server, plus a random subdomain we generate for you under a domain Orda manages, so the desktop app has a stable name to connect to.
- **Server metadata** — name, status, visibility, organization, owner, creation timestamp.
- **Membership records** — which Orda accounts are members of which servers, and when they joined. This effectively gives us a member list for every server registered with the central service.
- **Database encryption key** — when you provision a server through Orda, the central API generates and stores the SQLCipher encryption key for that server's database. This key is held centrally and is never exposed in the API, the desktop app, or to the server operator.

## 3. What we explicitly do NOT collect

This is the part most chat services skip. We want to be clear about it.

- **Message content.** Your messages live on the <code>orda-server</code> instance you (or your friend) operate. They never touch the central API. We have no way to read them.
- **Voice and video content.** Voice and video are routed through LiveKit, peer-to-peer where possible. We do not record, transcribe, or store voice or video.
- **Browsing analytics or telemetry.** No Google Analytics, no PostHog, no Sentry on the desktop app, no tracking pixels on this website.
- **Third-party advertising IDs.** We do not run ads, do not work with ad networks, and have no ad SDKs.
- **Contact lists, address books, calendar data.** None of this is requested or stored.

None of the data we hold — account information, server records, session metadata, or anything else listed above — is used to train, fine-tune, or evaluate any machine learning model, ours or anyone else's. We do not run a training pipeline. If that ever changes, we will say so explicitly before it happens, and you will have the option to delete your account first.

We also do **not share the database encryption keys for self-hosted servers**, even with the operators of those servers themselves.

Holding the keys centrally is intentional. It lets us guarantee that the contents of a server's database cannot be silently modified or forged by anyone, including the person who runs the machine.

## 4. How we use what we collect

- **Authentication and account security.** Email and password to sign you in; sessions to keep you signed in.
- **Transactional email.** Verification, password reset, security notifications. Sent via Amazon SES.
- **Service operation.** Looking up which <code>orda-server</code> instances you're a member of when you sign in.
- **Server integrity.** Holding the database encryption key for each self-hosted server centrally — and never sharing it with anyone, including the server operator — prevents tampering with messages, member records, or server context after the fact.
- **Legal and abuse review.** Soft-deleted accounts and session records are retained so we can respond to lawful requests from authorities and review past abuse. See Section 6 for retention periods and Section 9 for what we share with authorities.

## 5. Third parties

A few third parties touch your data, only because we have to:

- **Amazon Web Services (SES)** — transactional email delivery. Email content is limited to verification and account-related messages.
- **Cloudflare** — Cloudflare handles a lot of our infrastructure. It serves DNS for orda.chat (this website), for our central API, and for the random subdomain assigned to every self-hosted <code>orda-server</code>. It also fronts this website and our central API as a CDN and reverse proxy, and stores desktop app installers in R2 for downloads. Your IP and request metadata pass through Cloudflare any time you use this website, hit our API, or download the app. Self-hosted server subdomains are not proxied through Cloudflare because WebSocket and WebRTC traffic must reach the server directly.
- **LiveKit** — voice and video signaling and routing for calls. For self-hosted <code>orda-server</code> instances, LiveKit always runs on the same self-hosted infrastructure that your server runs on. If the host operator chooses to run a multi-tenant setup, a single LiveKit instance can be reused across multiple <code>orda-server</code> instances on the same machine, but channels and calls are kept isolated by the unique server ID assigned by the central API.

We do **not** sell your data, share it with advertisers, or provide bulk data to data brokers. Period.

## 6. Data retention

- **Active accounts** — kept as long as your account exists.
- **Soft-deleted accounts** — when you delete your account, we mark it as deleted and retain the record for **365 days (one year) starting from the moment of deletion** for security review and to support law enforcement requests. After that window, the record is permanently deleted along with everything tied to the account, including (but not limited to) server memberships, join requests, and sessions. There is no recovery flow. Signing up again with the same email or username after deleting creates a brand new account with no link to the old one.
- **Sessions** — retained while active. After you log out or revoke a session, the record is soft-deleted and kept for **365 days (one year) starting from the moment of revocation** for security review and to support law enforcement requests, then permanently deleted.
- **Invites** — invites you create on a server outlive your account. If your account is purged, the invites you created remain valid until the server owner or an admin revokes them. The link back to your (now-deleted) account is set to null, but the invite itself, its server, and its usage history are unaffected.

## 7. Your rights

Under TR KVKK and EU GDPR, you have the following rights:

- Right to know whether we hold data about you.
- Right to access that data and request correction.
- Right to request deletion (subject to legal retention requirements above).
- Right to object to processing.
- Right to data portability.
- Right to lodge a complaint with the relevant data protection authority in your jurisdiction.

To exercise any of these rights, email [hello@joinorda.com](mailto:hello@joinorda.com).

## 8. Security

- Passwords are hashed with HMAC-SHA512 followed by BCrypt. We never store, log, or transmit plaintext passwords.
- Connections to the central Orda API use HTTPS, terminated at Cloudflare and at our reverse proxy.
- Self-hosted <code>orda-server</code> instances ship with a bundled Caddy reverse proxy that terminates TLS and stores data in an encrypted SQLite database (SQLCipher) at rest. The encryption key for that database is held by the central Orda API and is never disclosed to the operator of the machine.
- **VPS security is your responsibility.** When you operate your own <code>orda-server</code>, the security of the host machine — operating system updates, SSH access, firewall rules, physical access, and everything else outside the Orda binary itself — is on you. We are not responsible for breaches that result from compromised host infrastructure. The encrypted database is one layer of defense, but it is not a substitute for keeping your machine secure.

No system is perfectly secure, and Orda is in beta. Use a strong, unique password, and consider what you share.

## 9. Prohibited use and law enforcement cooperation

Some uses of Orda are absolutely prohibited, regardless of which server they happen on. The list below covers the worst of them, but it is not exhaustive. The full set of prohibited behaviors is defined in our [Terms of Service](/terms).

- **Child sexual abuse material (CSAM)** in any form.
- **Terrorism**, terrorist content, recruitment, or financing.
- **Sexual abuse, harassment, stalking, doxxing, or threats** directed at any person.
- **Hate speech** that incites violence against protected groups.
- **Distribution of malware** or coordination of cyberattacks.

The short version is simple. Do not use Orda for anything that would land you in front of a judge.

If we become aware — through abuse reports, lawful process, or any other means — **that an account or a self-hosted server is being used for any of the above**, we will cooperate fully with the relevant authorities. Cooperation includes, but is not limited to, providing:

- The server's public IP address and the domain we assigned to it
- The full membership list of the server
- Account information for each member (email, username, account creation timestamp, last login)
- Session records for the implicated accounts (IP addresses, device names, timestamps)
- The SQLCipher database encryption key for the server in question, which authorities can use as part of their own lawful process to recover the full server data.

<strong class="emph">This is the part you should read twice.</strong>

The architecture means we cannot see message content in real time. It does **not** mean message content is unrecoverable after the fact. Because we hold the database encryption keys centrally, we can hand them over with a warrant. Do not use Orda thinking it provides anonymity for illegal activity. It does not.

## 10. International transfers

Our central API and database run on Hetzner in the EU. None of our infrastructure is hosted in Turkey. Some third parties (Amazon SES, Cloudflare) may process your data globally according to their own privacy policies and standard contractual clauses.

## 11. Children's privacy

**Orda is not for children under 16.** We do not currently perform any age verification, so we rely on users to honor the minimum age. We do not knowingly collect data from anyone under 16. If we discover that an account belongs to a minor, we will delete it.

## 12. Changes to this policy

We may update this policy from time to time. Material changes will be announced via email and/or on this website. Continued use of Orda after a change means you accept the updated policy.

## 13. Contact

Questions about this policy, or about your data?

[hello@joinorda.com](mailto:hello@joinorda.com)

</section>
