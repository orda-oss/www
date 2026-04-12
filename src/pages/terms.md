---
layout: ../layouts/BaseLayout.astro
title: Terms of Service — orda.chat
---

<section class="page">

<div class="page-header">
<div class="page-title">

# Terms of Service

**Last updated:** April 12, 2026

</div>
<img src="/logo.png" alt="Orda logo" class="page-logo" width="64" height="64" />
</div>

<div class="notice">
<strong>Beta software notice.</strong> Orda is in public beta. Things may break. Data
loss is possible. There is no service level agreement. Use Orda at your own risk.
By signing up, you agree to these terms.
</div>

## 1. Acceptance of these terms

By creating an account, downloading the Orda desktop app, or otherwise using the Orda service, you agree to be bound by these Terms of Service. If you do not agree, this service is not for you.

## 2. The service

Orda is a self-hosted communication platform. There are two parts:

- **The central service** — operated by us. Handles user accounts, authentication, and account-related metadata.
- **Self-hosted servers** — operated by **you or someone you know**. These run on infrastructure you control. They handle messages, voice, video, channels, and members. **The central service does not have access to message content.**

When we say "Orda" or "the service" in these terms, we mean the central service we operate. When we say "your server" or "self-hosted servers", we mean <code>orda-server</code> instances run by users.

## 3. The operator

The Orda central service is operated as a sole proprietorship registered in Turkey. The operator's full legal identity and registered address are on file with the relevant authorities and can be provided on valid legal request.

## 4. Eligibility

You must be **at least 16 years old** to use Orda. By creating an account, you confirm you are at least 16. We do not currently perform any age verification, so we rely on users to honor the minimum age. If we discover an account belongs to a minor, we will delete it.

## 5. Account registration

You agree to provide accurate information when registering, and to keep that information up to date. You are responsible for keeping your password secure. You are responsible for all activity that happens under your account. Notify us at [hello@joinorda.com](mailto:hello@joinorda.com) if you suspect your account has been compromised.

## 6. Beta software disclaimer

**Orda is in public beta.** This means:

- Features may change, break, or be removed without warning.
- Data loss is possible. We do not guarantee backups, recovery, or migration of your data.
- There is no service level agreement (SLA). Downtime is expected.
- The service may be discontinued at any time, with reasonable notice where possible.

**You are using beta software at your own risk. Do not rely on Orda for anything critical.**

## 7. Acceptable use policy

You may NOT use Orda, or any server connected to Orda, for any of the following:

- **Terrorism** — including planning, promoting, recruiting for, or financing terrorist acts, or distributing terrorist propaganda.
- **Child sexual abuse material (CSAM)** — including any material that sexually exploits or abuses minors. We will report all suspected CSAM to authorities.
- **Sexual abuse, harassment, stalking, doxxing, or threats** — directed at any person.
- **Hate speech** — content that incites violence or hatred against people based on race, ethnicity, religion, gender, sexual orientation, disability, or other protected characteristics.
- **Distribution of malware, viruses, or other harmful code.**
- **Distribution of illegal goods or services** — including drugs, weapons, or stolen property prohibited by your jurisdiction or ours.
- **Copyright infringement at scale** — sharing pirated software, films, music, books, or other copyrighted material in a way that infringes on the rights of the copyright holder.
- **Spam, fraud, phishing, or impersonation** — including pretending to be Orda, the operator, or anyone else.
- **Attempting to break the service** — including DoS attacks, attempting to gain unauthorized access to accounts or systems, scraping the service in bulk, or evading bans.

### What we can and cannot see

We want to be clear about this so there's no confusion later:

- **We do NOT have access to the content of your messages.** Messages live on user-operated servers. The central service never sees them.
- **We DO retain:**
  - Your account information (email, username, password hash, etc.)
  - Session metadata (IP address, device, last active time)
  - Server membership records — which accounts are members of which servers, and when they joined
  - The SQLCipher database encryption key for each self-hosted server provisioned through Orda
  - Auth and account event records (registration attempts, login attempts, password changes) used for security review

When required by valid legal process, we will cooperate with law enforcement and provide the data we have. See the [Privacy Policy](/privacy) for the full list of data we share in those cases.

## 8. Your responsibility for content on self-hosted servers

Because messages live on user-operated servers, you are responsible for what you post and what happens on servers you operate.

- **If you operate your own <code>orda-server</code> instance**, you are responsible for who you allow on it, for the communities and channels you let form on it, for moderating what you can see, and for complying with the laws of your jurisdiction. Operating the server does not give you a backend view of all messages — the encryption model means even operators moderate as regular users with the appropriate role, the same as anyone else. We are not responsible for content on servers we do not operate.
- **If you join someone else's server**, you are responsible for the content you post there. The server operator may have additional rules.
- **The central Orda service** is not the publisher of user content on user-operated servers, but **we will revoke access for accounts found to be violating this acceptable use policy**, regardless of where the violation occurred.

## 9. Reporting abuse

To report a violation of these terms, email [hello@joinorda.com](mailto:hello@joinorda.com) with `[abuse]` in the subject line.

For suspected CSAM, report immediately. We will act quickly and cooperate with authorities.

## 10. Suspension, termination, and appeals

We may suspend your account if you violate these terms, if we have reason to believe you are engaging in prohibited use, or to comply with a legal obligation. When we suspend an account, we will tell you the reason.

**You may appeal a suspension.** Email [hello@joinorda.com](mailto:hello@joinorda.com) with `[appeal]` in the subject line and we will review the decision. If the appeal succeeds, your account is restored as it was before the suspension. While your suspension is being reviewed, the username and email tied to it remain reserved so nobody else can claim them.

You may delete your own account at any time from inside the desktop app. **Self-deletion is permanent and is not subject to appeal.** Your data is retained for the periods described in the [Privacy Policy](/privacy) before permanent purge. If you change your mind after deleting, you can sign up again with the same email and username, but that will create a brand new account with no link to the old one.

## 11. Disclaimer of warranties

Orda is provided **AS IS** and **AS AVAILABLE**, without warranties of any kind, either express or implied. We do not warrant that the service will be uninterrupted, error-free, secure, or free from data loss. To the maximum extent permitted by law, we disclaim all warranties, express or implied, including warranties of merchantability, fitness for a particular purpose, and non-infringement.

## 12. Limitation of liability

To the maximum extent permitted by Turkish law, the operator shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or for any loss of data, profits, revenue, or business, arising out of or in connection with your use of Orda, even if advised of the possibility of such damages.

The operator's total cumulative liability for any direct claim arising out of or related to your use of Orda is capped at **the total amount you have paid to the operator for Orda in the twelve months immediately preceding the claim**. For users on free tiers — including the public beta and any other free plan the operator may offer — and for any user who has not paid the operator, **this cap is zero**.

Where mandatory consumer protection law applies (including but not limited to EU and Turkish consumer protections for individual consumers), those protections override this section to the extent they cannot be waived by agreement.

## 13. Indemnification

You agree to indemnify and hold the operator harmless from any claim, demand, loss, liability, or expense (including reasonable attorneys' fees) arising out of your use of Orda, your violation of these terms, or your violation of any third party's rights.

## 14. Governing law and jurisdiction

These terms are governed by the laws of the **Republic of Turkey**, without regard to its conflict of laws provisions. Any dispute arising out of or in connection with these terms shall be resolved in the courts of Turkey.

If you are a consumer in the EU or another jurisdiction with mandatory consumer protections, those protections still apply to you to the extent they cannot be waived by agreement.

## 15. Changes to these terms

We may update these terms from time to time. Material changes will be announced via email and/or on this website. Continued use of Orda after a change means you accept the updated terms.

## 16. Contact

Questions about these terms?

[hello@joinorda.com](mailto:hello@joinorda.com)

</section>
