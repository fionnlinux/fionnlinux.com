---
title: "Resources"
date: 2026-05-26
draft: false
description: "Tools, docs and learning links for Linux, coding, certification study and everyday privacy, picked up along the way."
showDate: false
showReadingTime: false
showTableOfContents: false
showWordCount: false
showComments: false
showAuthor: false
showHero: true
heroStyle: "big"
imagePosition: "center"
showPagination: false
---

{{< lead >}}
Tools, docs and learning links I've picked up along the way. Some I use every day, and some I've saved to try next. I hope a few help you too.
{{< /lead >}}

**Jump to:** [Linux](#linux) · [Code & Automation](#code-and-automation) · [Study](#study) · [Everyday Tools](#everyday-tools) · [Watching and Listening](#watching-and-listening) · [How This Site Is Made](#how-this-site-is-made)

New to some of the words on this site? The [Glossary](/glossary/) explains them in plain English.

## <span class="px">Linux</span> {{< icon "px-terminal" >}} {#linux}

### Getting started

- [Linux Foundation: Introduction to Linux (LFS101)](https://training.linuxfoundation.org/training/introduction-to-linux/) — a free course from the Linux Foundation, the home of the Linux kernel. A thorough first step.
- [DistroSea](https://distrosea.com/) — try dozens of Linux distros in your browser without installing anything. Slow at times, but a fun way to see what's out there.
- [Flathub](https://flathub.org/) — the main store for Flatpak apps, which run on almost any distro.

### Documentation

- [Fedora Documentation](https://docs.fedoraproject.org) — official Fedora docs. My first stop for anything Fedora specific.
- [AlmaLinux Wiki](https://wiki.almalinux.org) — AlmaLinux's own wiki, from installation to administration.
- [Red Hat Documentation](https://docs.redhat.com) — official RHEL documentation, and the place to check how Red Hat says something should be done.
- [Red Hat Developer Subscription](https://developers.redhat.com/products/rhel/download) — a free RHEL subscription for individuals, handy for practising for RHCSA.
- [Arch Wiki](https://wiki.archlinux.org) — handy whatever distro you run, and often the clearest explanation of how something works.

### Containers

- [Podman Documentation](https://docs.podman.io) — rootless, daemonless containers from the Red Hat world. What I run most of my containers with.
- [Docker Documentation](https://docs.docker.com) — the container tool most tutorials assume. Worth knowing alongside Podman.

### Raspberry Pi

A Raspberry Pi is a small, low-power computer and a popular first step into tinkering, home projects and running your own services. These are the official places to start.

- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/) — the official docs, from getting started and installing an operating system to remote access over SSH, plus a Linux section for beginners.
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) — the official tool for putting an operating system onto an SD card.
- [Raspberry Pi Projects](https://projects.raspberrypi.org) — free step-by-step project tutorials from the Raspberry Pi Foundation. A good way to spend a first afternoon with a new Pi, and to work through with the kids.
- [The MagPi](https://magpi.raspberrypi.com) — the official Raspberry Pi magazine, with free PDFs of every issue.

## Code {{< icon "px-ampersand" >}}<span class="sr-only">and</span> Automation {{< icon "px-tools" >}} {#code-and-automation}

### Rust

Rust is the language I'm starting on next, so this is my reading list for it.

- [The Rust Programming Language](https://doc.rust-lang.org/book/) — the official free book, known as "the Book". Where most people start.
- [Rustlings](https://github.com/rust-lang/rustlings) — small exercises to work through alongside the Book. Most have an error to fix before they will compile.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) — the same ideas shown through short, runnable examples.
- [Exercism Rust track](https://exercism.org/tracks/rust) — free practice exercises, with optional feedback from mentors.
- [Comprehensive Rust](https://google.github.io/comprehensive-rust/) — Google's free Rust course. It's built for classroom teaching, so it works best as a second look alongside the Book.
- [rustup](https://rustup.rs) — the official way to install Rust and keep it up to date.
- [macroquad](https://macroquad.rs) — a simple game library that avoids Rust's trickier ideas, which makes it friendly for beginners. On my list for small games with the kids.

### Bash

- [ShellCheck](https://www.shellcheck.net) — paste in a script and it points out mistakes and bad habits, with an explanation for each. I use it on my scripts.
- [LearnShell.org](https://www.learnshell.org) — interactive shell scripting lessons in the browser, so there's nothing to set up first.
- [The Bash Guide (Wooledge)](https://mywiki.wooledge.org/BashGuide) — a well-respected free guide. Good once the basics make sense.
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/) — the official reference. Dense but complete.

### Ansible

- [Ansible Documentation](https://docs.ansible.com) — the official docs. The getting started guide is the place to begin.

### Git

- [GitHub Documentation](https://docs.github.com) — Git workflows, Actions, Pages and the rest of GitHub. Clear and well maintained.
- [Pro Git](https://git-scm.com/book/en/v2) — the free official Git book, from a first commit to branching and beyond.

### Editors

- [Vim Cheat Sheet](https://vim.rtorr.com) — a quick reference for Vim keybindings. Pair it with `vimtutor`.

## <span class="px">Study</span> {{< icon "px-fish" >}} {#study}

### CompTIA

- [Professor Messer](https://www.professormesser.com) — free video courses for A+, Network+ and Security+, plus pop quizzes and study group replays. A favourite for CompTIA study.
- [CompTIA Exam Objectives](https://www.professormesser.com/objectives/) — links to the official objectives for A+, Network+ and Security+. Every exam topic is listed, so it doubles as a study checklist.
- [BurningIceTech](https://www.youtube.com/@burningicetech) — practice for CompTIA's performance-based questions. Pairs well with Professor Messer.
- [SubnettingPractice.com](https://subnettingpractice.com) — free subnetting practice, and the one I leaned on most for Network+.

### Microsoft and Azure

- [Microsoft Learn](https://learn.microsoft.com) — free learning paths for AZ-900 and SC-900.
- [Microsoft Azure Documentation](https://learn.microsoft.com/en-us/azure/) — the official Azure docs.
- [Azure Free Account](https://azure.microsoft.com/free/) — a $200 credit for 30 days, plus free monthly amounts of popular services for 12 months and some that are always free. Set a budget alert before you build anything, because once you move to pay as you go, anything beyond the free amounts is billed.

### Windows

- [Windows Client Documentation](https://learn.microsoft.com/en-us/windows/resources/) — Microsoft's documentation for deploying, securing and managing Windows.
- [Microsoft Intune Documentation](https://learn.microsoft.com/en-us/intune/) — managing devices and apps from the cloud. How organisations look after fleets of Windows machines.
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/) — the official docs, including the PowerShell 101 series for beginners. The Windows counterpart to Bash.
- [Sysinternals](https://learn.microsoft.com/en-us/sysinternals/) — Microsoft's free troubleshooting tools, including Process Explorer, Process Monitor and Autoruns.

## <span class="px">Everyday</span> Tools {{< icon "px-tea" >}} {#everyday-tools}

The tools I actually use day to day.

- **[Tor Browser](https://www.torproject.org)** — privacy focused browser that routes traffic through the Tor network. Used alongside Firefox for situations requiring stronger anonymity.
- **[Bitwarden](https://bitwarden.com)** — open source password manager, and the first security tool I would recommend to anyone. Self-hostable if you want full control.
- **[Proton Mail](https://proton.me/mail)** — privacy respecting email with end to end encryption. My primary email provider via a custom domain.
- **[Proton VPN](https://protonvpn.com)** — open source VPN with a no logs policy. Part of the Proton ecosystem and audited independently.
- **[Proton Authenticator](https://proton.me/authenticator)** — open source 2FA app with end to end encrypted backup. Replaces Google Authenticator without the privacy trade-off.
- **[SimpleLogin](https://simplelogin.io)** — open source email alias service. Every account gets its own alias, compartmentalising exposure if a service is breached.
- **[NextDNS](https://nextdns.io)** — DNS based content filtering configured per device. Blocks trackers and malicious domains before a connection is made.
- **[Firefox](https://www.mozilla.org/firefox/)** — open source browser and my daily driver, hardened with uBlock Origin, Multi-Account Containers for session isolation, and telemetry disabled.
- **[Signal](https://signal.org)** — end to end encrypted messaging, open source and widely trusted.

### On my phone

- **[F-Droid](https://f-droid.org/)** — an app store for Android that only lists free and open source apps.
- **[KDE Connect](https://kdeconnect.kde.org/)** — links your phone and Linux computer over your home Wi-Fi, for sharing files, the clipboard and notifications.
- **[Linux Command Library](https://f-droid.org/packages/com.inspiredandroid.linuxcommandbibliotheca/)** — a pocket reference for Linux commands that works offline. A fun way to learn commands away from the laptop.
- **[Exodus](https://f-droid.org/packages/org.eu.exodus_privacy.exodusprivacy/)** — shows which trackers and permissions are built into the apps on your phone.

## Watching and Listening

### YouTube

- [Learn Linux TV](https://www.youtube.com/@LearnLinuxTV) — practical Linux tutorials focused on real administration skills. Good for RHCSA topics.
- [Into the Terminal — Red Hat](https://www.youtube.com/@IntotheTerminal) — Red Hat's own channel for RHEL and enterprise Linux.
- [Jeff Geerling](https://www.youtube.com/@JeffGeerling) — Linux, homelab and hardware projects, from the author of *Ansible for DevOps*.
- [Adam Marczak — Azure for Everyone](https://www.youtube.com/@AdamMarczakYT) — Azure fundamentals, well regarded for AZ-900.

### Podcasts

- [Linux Matters](https://linuxmatters.sh) — one of my regulars. Linux news and discussion, with good conversation rather than just headlines.
- [Late Night Linux](https://latenightlinux.com) — my other regular. Linux and open source discussion, and more opinionated than most.
- [Hybrid Cloud Show](https://hybridcloudshow.com) — public cloud, private cloud and everything in between. Part of the Late Night Linux family.
- [2.5 Admins](https://2.5admins.com) — two sysadmins and a producer talking through real-world admin topics.
- [The Raspberry Pi Podcast](https://www.raspberrypi.com/news/welcome-to-the-raspberry-pi-podcast/) — the official Raspberry Pi podcast, covering hardware, software and the community around it.

## How This Site Is Made

- [Hugo Documentation](https://gohugo.io/documentation/) — the official Hugo docs. The functions and templates reference is where I end up most.
- [Blowfish Theme Documentation](https://blowfish.page/docs/) — every configuration option for the theme this site uses.
- [Pixelarticons](https://pixelarticons.com) — the free pixel icon set used across this site, by Gerrit Halfmann, under the MIT licence.
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) — the pixel font for titles and headings, under the SIL Open Font License.
- [Roboto Mono](https://fonts.google.com/specimen/Roboto+Mono) — the font for everything else.

This list grows as I find things. If something has helped you and you think it belongs here, I'd like to hear about it.

{{< cta url="mailto:contact@mail.fionnlinux.com" label="Email me" style="outline" >}}