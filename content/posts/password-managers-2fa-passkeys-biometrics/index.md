---
title: "Password Managers, 2FA, Passkeys and Biometrics: Which Job Does Each One Do?"
date: 2026-11-27T00:00:00+01:00
draft: false
description: "Password managers, 2FA, passkeys and face or fingerprint unlock all protect your accounts, but they do different jobs. Here is how they fit together, and how not to lock yourself out."
tags: ["security", "open-source", "personal"]
series: []
showTableOfContents: true
showReadingTime: true
showDate: true
showAuthor: true
showComments: true
---

{{< lead >}}
Password managers, 2FA, passkeys and biometrics all keep my accounts safe. So what is the difference, and which one does what?
{{< /lead >}}

Before I started studying for my first certificate, CompTIA ITF+, my password system was the same as most people's. One password, plus a handful of variations when a site demanded a number or a symbol. Then I would forget which variation I had used, hit "forgot password", and pick yet another variation. Round and round.

Studying security changed that. These days a password manager remembers everything, I turn on two-factor authentication wherever I can, and I set up a passkey whenever a site offers one. I have also just moved to a Fairphone 6+, which means face and fingerprint unlock again, after a year of an iPhone whose cracked screen could no longer see my face.

Even so, I still had to stop and ask myself how these four things fit together. So this post is me working that out, with links to the sources I checked so you can read further and check what I am saying.

## Four tools, four jobs

| Tool | Its job | What it helps against |
| --- | --- | --- |
| Password manager | Creates and remembers a long, unique password for every account | Reused and weak passwords |
| 2FA | Asks for a second proof after your password | Someone who has stolen your password |
| Passkey | Replaces the password with a pair of cryptographic keys | Phishing and stolen passwords |
| Biometrics | Unlocks your device, or the passkey on it | Someone picking up your phone |

### Password manager

A password manager is a locked vault for all your logins. It generates a long random password for each account and fills it in for you, so you only need to remember one strong master password. I use **Bitwarden**.

The big win is that reusing passwords stops. If one site leaks its passwords, the damage ends at that one account. The NCSC explains exactly this: [reuse a password, and one compromised account hands an attacker the key to the others](https://www.ncsc.gov.uk/collection/top-tips-for-staying-secure-online/password-managers).

### 2FA

Two-factor authentication adds a second check after your password. Usually that is a six-digit code that changes every 30 seconds in an authenticator app, a text message, or a prompt on your phone. Even if someone has your password, they still need that second step.

{{< alert "lightbulb" >}}
**2FA, 2SV and MFA** — you will see all three in this post, because my sources use different names. Two-factor authentication (2FA) and two-step verification (2SV, the NCSC's term) both mean a second check after your password. Multi-factor authentication (MFA) is the umbrella term for using two or more checks.
{{< /alert >}}

I use [Proton Authenticator](https://proton.me/authenticator) for my codes. It is open source, end-to-end encrypted, and lets you export your codes, so you are never stuck with one company.

Authenticator apps are a step up from text message codes. A [2023 Microsoft study](https://www.microsoft.com/research/publication/how-effective-is-multifactor-authentication-at-deterring-cyberattacks/) found dedicated apps outperformed SMS, though both were far better than no 2FA at all. Text messages can be intercepted through attacks like SIM swapping, where a criminal gets your number moved onto their own SIM card.

### Passkeys

This is the one I had to read up on most.

As I understand it, when you create a passkey, your device makes a pair of keys. The **public key** goes to the website. The **private key** stays with you, on your phone or in your password manager. When you sign in, the website sends a challenge, your device signs it with the private key, and the website checks that signature against the public key it holds. The private key never leaves your side, and every website gets its own unique pair. The [FIDO Alliance explains the details here](https://fidoalliance.org/how-fido-works/).

{{< mermaid >}}
sequenceDiagram
    participant Phone as My phone
    participant Site as Website
    Site->>Phone: Sends a sign-in challenge
    Phone->>Phone: Face or fingerprint unlocks the passkey
    Phone->>Site: Returns the challenge signed with the private key
    Site->>Site: Checks the signature with my public key
    Site-->>Phone: Signed in
{{< /mermaid >}}

#### Synced or stuck to one device?

Where a passkey gets saved matters more than I first realised. There are two kinds:

- **Synced passkeys** live in something like a password manager and follow you across devices. Mine are in **Bitwarden**, so I can use them from my phone, my laptop or the Bitwarden website, and they are protected by the same [end-to-end encryption](https://bitwarden.com/help/storing-passkeys/) as my passwords.
- **Device-bound passkeys** stay on one piece of hardware, like a single phone or a security key. The FIDO Alliance uses this exact term for them.

When you create a passkey, your phone or browser asks where to save it. On Android you can choose your password manager as the place passkeys go, which is how I have Bitwarden set up. It is worth paying attention to that prompt, because it decides how you would get back in if the device disappeared.

{{< alert "triangle-exclamation" >}}
If the only passkey for an account is on one device and that device is lost, broken or reset, you need another way in. Before relying on a device-bound passkey, make sure the account still has a backup, such as recovery codes or a second passkey.
{{< /alert >}}

## Why passkeys beat 2FA codes

This is the part that answered my own question. The big threat here is phishing, where a fake email or website tricks you into handing over your login details. A 2FA code is still something you type, which means a convincing fake login page can ask you for it, and an attacker can use it straight away. A passkey is tied to the real website, so there is nothing to hand over to a lookalike site.

That is why security agencies call this kind of sign-in **phishing-resistant**. The US Cybersecurity and Infrastructure Security Agency (CISA) describes phishing-resistant MFA as [the gold standard](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf), while being clear that any 2FA is better than none.

The UK's National Cyber Security Centre went further in 2026. It now [recommends passkeys wherever a service supports them, and 2FA where it does not](https://www.ncsc.gov.uk/blogs/passkeys-are-more-secure-than-traditional-ways-to-log-in). So setting up a passkey whenever a site offers one turns out to be exactly the right habit, as long as you know where it is being saved.

{{< alert "circle-info" >}}
A passkey is only as safe as wherever it lives. If your passkeys are in a password manager, that vault needs a strong master password and 2FA of its own.
{{< /alert >}}

## Where biometrics fit

This is where I had it slightly wrong in my head. My face or fingerprint is not sent to the website and does not log me in by itself. It unlocks my phone, or the passkey stored on it, and my phone does the rest. The FIDO Alliance is clear that biometric information never leaves your device.

After a year of typing a passcode every single time, getting fingerprint and face unlock back on the Fairphone 6+ has been a real treat. Passkey sign-ins now take a glance or a thumb, and I am done.

The worry I had straight away was: what if it stops recognising me? The answer is that biometrics are never the only way in. Android makes you set a backup PIN, pattern or password, and [asks for it after a restart, or if your fingerprint is not recognised](https://support.google.com/nexus/answer/6285273?hl=en). The face and fingerprint are a shortcut sitting on top of that PIN, so the PIN is the thing you must never forget.

## Don't lock yourself out

All this security works against you if you lose your own way back in. These are the habits I would pass on:

- **Treat your master password as unforgettable.** Bitwarden uses zero-knowledge encryption, meaning Bitwarden itself never has your master password. That is also why it has [no way to retrieve or reset it](https://bitwarden.com/help/forgot-master-password/). Forget it and the vault is gone.
- **Turn on 2FA for the password manager itself.** The NCSC recommends it, so that a stolen master password is still not enough.
- **Save every recovery code the moment you get it.** When you turn on 2FA, most services give you backup codes. Bitwarden's [two-step login recovery code](https://bitwarden.com/help/two-step-recovery-code/) has to be saved somewhere outside your vault, and Bitwarden cannot retrieve it for you. Print them or write them down, and keep them somewhere safe and offline.
- **Remember that backup codes run out.** The NCSC notes [each code only works once](https://www.ncsc.gov.uk/guidance/setting-2-step-verification-2sv), so make new ones when you get low.
- **Protect your email first.** The NCSC points out that whoever controls your inbox can reset your other passwords, so email is the account to lock down before anything else.
- **Know your phone PIN.** Biometrics will not save you after a restart.

{{< alert "triangle-exclamation" >}}
Never store your password manager's recovery code inside the password manager. If you are locked out of the vault, you are locked out of the code too.
{{< /alert >}}

## Security keys, the next level up

A physical security key is a small USB or NFC device that holds a passkey in hardware. You plug it in or tap it on your phone to sign in. It is the same phishing-resistant technology, just on a separate piece of hardware you carry, which makes it a device-bound passkey.

They are worth considering for your most important accounts, like email and your password manager. The catch is the same one as above: a lost key is a locked door, so the usual advice is to register a spare and keep your recovery codes handy too.

## The numbers behind it

I wanted to check whether "turn on 2FA" really makes the difference people claim. It does.

- **Microsoft, 2023:** the same Microsoft study looked at business accounts and found MFA reduced the risk of compromise by 99.22%, and by 98.56% even where the password had already leaked.
- **Verizon, 2026:** the [Data Breach Investigations Report](https://www.verizon.com/business/resources/reports/dbir/) found that stolen credentials have dropped to 13% as the first way into a breach, overtaken by software vulnerabilities. Look across the whole attack, though, and credential abuse still shows up in 39% of breaches, more than anything else.

Most of that data comes from businesses, not personal accounts, but the lesson carries over. Stolen passwords are still one of the main ways in, and a second factor stops most of those attempts cold.

## What I would do this week

{{< icon "check" >}} **Install a password manager** and move your most important logins into it.

{{< icon "check" >}} **Turn on 2FA** for your email first, then your password manager, then your bank.

{{< icon "check" >}} **Save the recovery codes** for each one somewhere safe and offline.

{{< icon "check" >}} **Say yes** the next time a site offers you a passkey, and check where it is being saved.

{{< icon "check" >}} **Know your phone's PIN** without needing your face or finger.

## Free resources

- [NCSC: Passkeys are more secure than traditional ways to log in](https://www.ncsc.gov.uk/blogs/passkeys-are-more-secure-than-traditional-ways-to-log-in)
- [NCSC: Setting up 2-Step Verification](https://www.ncsc.gov.uk/guidance/setting-2-step-verification-2sv)
- [FIDO Alliance: How FIDO works](https://fidoalliance.org/how-fido-works/)