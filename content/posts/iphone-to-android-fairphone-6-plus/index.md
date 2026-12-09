---
title: "Leaving the iPhone: Why I Switched to Android and the Fairphone 6+"
date: 2026-12-08T00:00:00+01:00
draft: false
description: "After more than a decade on iPhone, I moved to Android and a Fairphone 6+. Why I switched, what I like, what caught me out, and why I have not tried Murena's /e/OS yet."
tags: ["open-source", "personal"]
series: []
showTableOfContents: true
showReadingTime: true
showDate: true
showAuthor: true
showComments: true
---

{{< lead >}}
I used iPhones for more than a decade without ever thinking about it. So what finally made me switch, and has it been worth it?
{{< /lead >}}

Before my first iPhone I had an HTC running Windows, around 2011. After that it was iPhone after iPhone. Not because I had strong feelings about Apple, but because it was familiar and it did everything I needed. I never had a reason to look anywhere else.

Then I started learning Linux, and that changed how I looked at the phone in my pocket.

## Why I wanted off the iPhone

The more I learned about Linux and open source, the more locked down the iPhone felt. Apple decides which apps you can install, where they come from, and how much of the system you are allowed to change. For years that never bothered me, because I did not know there was another way.

Android caught my interest because it is built on the Linux kernel, the same core that sits under the systems I am studying. I also liked the idea that one day I could run a fully open source operating system on my phone, which was never going to happen on an iPhone.

So I had already decided my next phone would not be an iPhone. What I had not decided was when. That settled itself when the screen on my paid-off iPhone smashed. The phone still worked, but face unlock did not, and I spent the best part of a year typing in a passcode while I waited to buy something new.

## Why the Fairphone 6+

I came across Fairphone while looking for alternatives to Samsung and Apple, specifically phones where I could install my own open source operating system later on. What sold me was the hardware. The Fairphone is modular, and you can replace parts like the battery, screen and cameras yourself with a screwdriver.

The software support matters just as much. Fairphone commits to Android version upgrades and [security updates until 2033](https://support.fairphone.com/hc/articles/9979180437393) for this generation. I have not had to repair anything yet, but knowing I can, and that the phone will keep getting updates, means I expect to keep it for a long time.

The timing worked out too. The Gen 6+ is the first Fairphone sold officially in the US, and it is [supported on AT&T and T-Mobile](https://support.fairphone.com/hc/en-us/articles/38054346764434). We have been with AT&T for years, so I could keep our existing plan. I may change carrier at some point, because their contracts feel overpriced, but that is a job for another day.

## What I like about Android

It feels newer. That might sound odd coming from someone who had recent iPhones, but Android feels like it is moving and changing, with more going on.

### The apps I already use

The apps I rely on most came straight across. **Bitwarden** and **Proton Authenticator** work just as they did on the iPhone, and I covered both in my post on [password managers, 2FA, passkeys and biometrics](/posts/password-managers-2fa-passkeys-biometrics/), so I will not repeat it here.

### New finds on F-Droid

The biggest difference is choice. I am not tied to one app store, and I install open source apps from **F-Droid**.

{{< alert "lightbulb" >}}
**F-Droid** is an app store for Android that only lists free and open source apps. You install it from [its own website](https://f-droid.org/) rather than from Google Play.
{{< /alert >}}

Two F-Droid apps I keep going back to:

- **[Linux Command Library](https://f-droid.org/packages/com.inspiredandroid.linuxcommandbibliotheca/)** is a pocket reference for Linux commands, with man pages, the basics and terminal tips, and it works offline. Every now and then I open it, pick a command and read up on it. It is a fun way to learn commands when I am nowhere near the laptop.
- **[Exodus](https://f-droid.org/packages/org.eu.exodus_privacy.exodusprivacy/)** shows which trackers and permissions are built into the apps on your phone, using reports from the Exodus Privacy project. Seeing what some everyday apps include is eye-opening, and it is a good prompt to ask whether you need an app at all. One catch: it can only check apps installed from the Google Play Store.

### One I have not tried yet: KDE Connect

My laptop runs Fedora KDE, so **[KDE Connect](https://f-droid.org/packages/org.kde.kdeconnect_tp/)** caught my eye straight away. It links your phone and computer over your home Wi-Fi. On Android it can send files both ways, share the clipboard, show your phone's notifications on the computer and let you reply, and turn the phone into a touchpad or a remote for media.

I have not set it up yet, but I wondered whether I could have done this on the iPhone all along. It turns out there is an official iPhone app, but it [does not do everything the Android version does](https://www.omgubuntu.co.uk/2022/05/kde-connect-iphone-app-available), mostly because of limits Apple puts on iOS. Syncing text messages is one example of what is missing. Setting it up properly will probably be a post of its own.

More than anything, I feel like I have more control over my own phone than I did before, and I am no longer locked into one company's way of doing things.

## What caught me out

I have not missed anything about the iPhone, but the move was not completely smooth.

Moving my data was the easy part. I had already moved to Proton for email and was using Proton Drive for backups instead of iCloud, so there was not much left in Apple's cloud to bring across.

The subscriptions were another matter. A few of mine had been bought through the App Store, which means Apple handles the billing rather than the company behind the app. Those cannot move to Android. I had to cancel them and let them run out before I could subscribe again directly.

I may also have been paying more than I needed to. Apple takes a cut of App Store subscriptions, and some companies charge more there to cover it. Proton has been open about this, saying that being able to sell to iOS users outside the App Store would let it [lower prices for them](https://www.techradar.com/vpn/vpn-privacy-security/no-apple-tax-means-we-will-lower-prices-proton-promises-price-drop-after-us-ruling-against-apple).

{{< alert "circle-info" >}}
If you are planning the same switch, check which of your subscriptions are billed through Apple before you go, so you can cancel them in good time.
{{< /alert >}}

## What about Murena /e/OS?

When I first looked at Fairphone, I was keen to try **/e/OS** from Murena. I have not done it yet, partly because of time and partly because I could not see what I would actually gain. So I read up on it.

{{< alert "lightbulb" >}}
**/e/OS** is an operating system built on Android by Murena. It removes Google's apps and services, and uses an open source replacement called **microG** to stand in for some of the Google pieces that apps expect, such as push notifications.
{{< /alert >}}

As I understand it, this is how it compares with the Android my Fairphone came with:

| | Fairphone's stock Android | Murena /e/OS |
| --- | --- | --- |
| Google apps and services | Included | Removed |
| App store | Google Play | Murena's App Lounge |
| Data sent to Google | As on any Android phone | Much less |
| App compatibility | Everything | Most apps, but some banking apps refuse to run |
| Updates come from | Fairphone | Murena |

The appeal is privacy. [iFixit's write-up](https://www.ifixit.com/News/111634/why-the-fairphone-6-should-be-your-next-phone) explains that you keep most Android apps without your phone regularly sending your location and other data to Google. The trade-offs are compatibility and convenience: some banking apps refuse to run, and you lose Google Wallet.

There is also an ongoing argument about security. The GrapheneOS developers have been publicly critical of /e/OS, and of Fairphone's security more widely, and [Murena has pushed back on their claims](https://www.androidauthority.com/fairphone-murena-software-response-grapheneos-claims-3579637). I do not know enough yet to judge who is right.

For now, stock Android with open source apps wherever I can get them is a good middle ground for me. /e/OS stays on my maybe-one-day list, for when I understand it well enough to know what I would be giving up.

## Free resources

- [Fairphone: How long will my Fairphone receive updates?](https://support.fairphone.com/hc/articles/9979180437393)
- [F-Droid](https://f-droid.org/)
- [KDE Connect](https://kdeconnect.kde.org/)
- [Fairphone with /e/OS](https://www.fairphone.com/fairphone-e-operating-system)