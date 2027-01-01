---
title: "Glossary"
date: 2026-12-14
draft: false
description: "Plain-English explanations of the tech words that confused me when I started, from kernel and distro to DNS, VLANs and passkeys."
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
Tech is full of words that sound harder than they are. These are the ones that tripped me up, explained in plain English, with a link to the post that goes deeper where there is one.
{{< /lead >}}

**Jump to:** [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [H](#h) · [I](#i) · [K](#k) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Z](#z)

This page grows as I write. If there's a word you'd like explained, there's a link to email me at the bottom of the page.

## A

### ABI

Application Binary Interface. The agreed way a ready-to-run program talks to the system's libraries and kernel. If two systems share the same ABI, a program built for one runs on the other without being rebuilt. AlmaLinux aims to be ABI compatible with RHEL, so software built for RHEL runs the same on AlmaLinux.

[Read more: Red Ramble #1](/posts/red-ramble-1-red-hat-history/)

### Atomic

A way of updating a system where each update goes on as one complete piece: either all of it happens or none of it does, so you're never left with a half-updated system. The previous version is kept, so you can roll back if something goes wrong. AerynOS and Fedora Silverblue both update this way.

[Read more: Exploring AerynOS #2](/posts/exploring-aerynos-2-changing-and-undoing/)

## B

### Bandwidth

The most data a connection can carry each second, measured in megabits per second (Mbps). It's the number your internet plan is sold on. It isn't the same as latency, the delay for data to get there and back, which is what `ping` measures.

[Read more: Why the Wi-Fi Drops Near the Warehouse Doors](/posts/recognising-performance-issues/)

### Biometrics

Using your face or fingerprint to unlock a device. On a phone, your biometric data stays on the device and is never sent to websites. It unlocks the phone, or a passkey stored on it, and the phone does the rest.

[Read more: Password Managers, 2FA, Passkeys and Biometrics](/posts/password-managers-2fa-passkeys-biometrics/)

### Boot loader

The small program that runs just after you switch a computer on, and starts the operating system. If there's more than one system or version to choose from, it's what shows you the menu. Fedora uses one called GRUB, and AerynOS uses systemd-boot.

[Read more: Exploring AerynOS #2](/posts/exploring-aerynos-2-changing-and-undoing/)

## C

### CentOS Stream

The distro where the next minor version of RHEL is developed in the open, a step ahead of RHEL rather than behind it. Since 2023, it has been the only public home for RHEL-related source code.

[Read more: Red Ramble #1](/posts/red-ramble-1-red-hat-history/)

### Certificate

A digital ID card for a website or service. It ties a public key to a name, such as fionnlinux.com, and is signed by a certificate authority that browsers already trust. It's what sits behind the padlock in your browser's address bar.

[Read more: Encryption, Certificates, and the Many Ways to Log In](/posts/encryption-certificates-and-iam/)

### Checksum

A short string of letters and numbers worked out from a file's contents. Change even one bit of the file and the checksum changes completely, so comparing yours with the one the publisher lists proves your download arrived intact. On Linux, `sha256sum` is the usual tool.

[Read more: Exploring AerynOS #1](/posts/exploring-aerynos-1-installing-in-a-vm/)

### Cloud (the cloud)

Servers in someone else's data centre that you use over the internet, for things like storing photos or running apps. You rent what you need instead of owning the hardware, which is why people sum it up as "someone else's computer".

[Read more: The Cloud Is Just Someone Else's Computer](/posts/cloud-concepts/)

## D

### Denial-of-service (DoS)

An attack that tries to knock a website or service offline rather than steal anything, by flooding it with more traffic or requests than it can handle. When the flood comes from many machines at once, it's called a distributed denial-of-service (DDoS) attack.

[Read more: The Attacks Aimed at the Network Itself](/posts/network-and-protocol-attacks/)

### Desktop environment

The part of a Linux system you see and click: windows, panels, menus and settings. KDE Plasma and GNOME are the two best known. It sits on top of the rest of the system, so the same desktop can run on many different distros.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

### Developer tools

A set of panels built into web browsers such as Firefox and Chrome, opened with F12. They show the code, files and network requests behind a web page, and let you change the page on your own screen. Nothing you change reaches the real website, and reloading the page puts it back.

[Read more: Five Tech Experiments to Try Tonight](/posts/five-tech-experiments-to-try-tonight/)

### DHCP

Dynamic Host Configuration Protocol. The service that hands a device its network settings when it joins a network: an IP address, which router to use, which DNS server to ask, and how long it can keep that address before checking in again.

[Read more: DHCP, SLAAC, and Keeping Clocks in Sync](/posts/dhcp-and-time/)

### Directory

Another word for a folder. Linux commands use it a lot: `pwd` stands for "print working directory", and `cd` for "change directory".

[Read more: Five Tech Experiments to Try Tonight](/posts/five-tech-experiments-to-try-tonight/)

### Distribution (distro)

A complete Linux system: the kernel plus tools, apps, a desktop and default settings, packaged together and kept up to date. Fedora, Ubuntu, Linux Mint and AlmaLinux are all distros. Most are built on top of a few big base distros.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

### DNS

Domain Name System. The internet's phone book: it turns a name you can remember, like fionnlinux.com, into the IP address your device actually connects to.

[Read more: The Beauty of DNS](/posts/the-beauty-of-dns/)

### Driver

A small piece of code that tells the kernel how to work a particular piece of hardware, such as a Wi-Fi card or a graphics card.

## E

### /e/OS

An operating system built on Android by Murena. It removes Google's apps and services, and uses microG to stand in for some of the Google pieces that apps expect.

[Read more: Leaving the iPhone](/posts/iphone-to-android-fairphone-6-plus/)

### Encryption

Scrambling data so only someone with the right key can read it. Data can be encrypted at rest, such as a laptop's disk, and in transit, such as a web page travelling over HTTPS.

[Read more: Encryption, Certificates, and the Many Ways to Log In](/posts/encryption-certificates-and-iam/)

## F

### F-Droid

An app store for Android that only lists free and open source apps. You install it from its own website rather than from Google Play.

[Read more: Leaving the iPhone](/posts/iphone-to-android-fairphone-6-plus/)

### Firewall

A gatekeeper that decides which network traffic is allowed in and out, based on a set of rules. It can be a dedicated box, or software running on a router, a server or your own laptop.

[Read more: From Router to Reverse Proxy](/posts/network-appliances/)

### Flathub

The main place to find and download Flatpak apps.

### Flatpak

A way of packaging an app so it runs on almost any Linux distro, whichever family it comes from. Each app runs in a sandbox, walled off from the rest of the system.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

### Fork

Your own copy of someone else's project on a site like GitHub or Codeberg. You can make changes in your fork without touching the original, then ask the project to take them with a pull request.

[Read more: Red Ramble #3](/posts/red-ramble-3-one-word-fix/)

## H

### Hypervisor

The software that runs virtual machines, sharing the real computer's processor, memory and disk between them. On Linux it's usually KVM, which is built into the kernel, with a program like virt-manager on top to make it friendly.

[Read more: Exploring AerynOS #1](/posts/exploring-aerynos-1-installing-in-a-vm/)

## I

### IP address

The number that identifies a device on a network, so data knows where to go. An IPv4 address is four numbers from 0 to 255 separated by dots, such as `192.168.1.20`. IPv6 is the newer, much longer format, created because the world ran out of IPv4 addresses.

[Read more: IPv4 Addressing](/posts/ipv4-addressing/)

### Immutable

A Linux system whose core files can't be changed while it's running, even by you. Changes and updates go on through the system's own update tool instead. Fedora Silverblue and Kinoite work this way. It's often paired with atomic updates, but the two words mean different things.

### ISO file

A whole disc image in one file. The name comes from ISO 9660, the standard for CD file systems. Linux distros are downloaded as ISO files, which you write to a USB stick or boot in a virtual machine.

[Read more: Exploring AerynOS #1](/posts/exploring-aerynos-1-installing-in-a-vm/)

## K

### Kernel

The core program that sits between your hardware and everything else. It loads early when the computer starts, runs the whole time, and decides what gets to use the processor, the memory and the devices. Strictly speaking, Linux is a kernel.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

## M

### MAC address

A hardware address built into a network card. Switches use MAC addresses to deliver data between devices on the same local network, while IP addresses get data between networks.

[Read more: From Router to Reverse Proxy](/posts/network-appliances/)

### Malware

Software written to cause harm, such as viruses, worms and ransomware. It often arrives through a trick, like a link in a phishing email.

[Read more: Social Engineering and Malware](/posts/social-engineering-and-malware/)

### microG

An open source replacement for some of Google's background services on Android. It lets many apps work on phones that have no Google apps installed, such as those running /e/OS.

### Modem

The device that translates the signal from your internet provider's line, such as a cable, phone line or fibre, into data your home network can use. Most home internet boxes combine a modem and a router in one.

[Read more: Ten Tech Words That Confused Me](/posts/ten-tech-words-that-confused-me/)

### Multi-factor authentication (MFA)

The umbrella term for signing in with two or more checks, such as a password plus a code or a passkey. Two-factor authentication is the most common kind.

[Read more: Password Managers, 2FA, Passkeys and Biometrics](/posts/password-managers-2fa-passkeys-biometrics/)

## N

### NAT

Network Address Translation. How your home router lets every device in the house share the one public IP address your internet provider gives you, by swapping each device's private address for the public one on the way out.

[Read more: IPv4 Addressing](/posts/ipv4-addressing/)

## O

### Open source

Software whose source code anyone can read, change and share, under a licence that allows it. A lot of it is free of charge too, but the main idea is freedom: you can see what the software is doing instead of taking it on trust.

[Read more: Ten Tech Words That Confused Me](/posts/ten-tech-words-that-confused-me/)

### Operating system

The main software that runs a computer. It starts the machine, looks after the memory, storage and devices, and lets apps run. Windows, macOS, ChromeOS, Android, iOS and Linux distros are all operating systems.

[Read more: Ten Tech Words That Confused Me](/posts/ten-tech-words-that-confused-me/)

### OSI model

A way of splitting networking into seven layers, from the physical cable at the bottom to the app you're using at the top. It's mostly a thinking tool: it helps you work out where a problem is, one layer at a time.

[Read more: Seven Layers, One Web Page, and a Movie Night That Would Not Start](/posts/osi-model/)

## P

### Package

A program, or a piece of one, bundled up with the details needed to install it. Most programs need other packages to work, called dependencies, and your package manager fetches those for you.

### Package manager

The tool that installs and updates software from your distro's repositories. On Fedora it is `dnf`. On Debian, Ubuntu and Mint it is `apt`.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

### Partition

A section of a disk that the computer treats as a separate drive, with its own format (file system). A partition table at the start of the disk lists them. GPT is the modern kind, used by UEFI computers.

[Read more: Exploring AerynOS #1](/posts/exploring-aerynos-1-installing-in-a-vm/)

### Passkey

A way to sign in without a password. Your device creates a matched pair of keys for each website: the website keeps the public key, and the private key never leaves your device or password manager. Passkeys are resistant to phishing, because they only work on the real website.

[Read more: Password Managers, 2FA, Passkeys and Biometrics](/posts/password-managers-2fa-passkeys-biometrics/)

### Password manager

A locked vault for all your logins. It creates a long, unique password for every account and fills it in for you, so you only need to remember one strong master password.

[Read more: Password Managers, 2FA, Passkeys and Biometrics](/posts/password-managers-2fa-passkeys-biometrics/)

### Phishing

A trick where a fake email, message or website gets you to hand over your login details. Passkeys and security keys are the best protection, because there is nothing to type into a fake page.

[Read more: Password Managers, 2FA, Passkeys and Biometrics](/posts/password-managers-2fa-passkeys-biometrics/)

### Ping

A command that sends a small message to another computer and times how long the reply takes to come back, in milliseconds. It's a quick way to check whether you can reach something. Some servers are set up to ignore pings, so no reply doesn't always mean something is down.

[Read more: Five Tech Experiments to Try Tonight](/posts/five-tech-experiments-to-try-tonight/)

### Port

A number that tells a computer which service an incoming connection is for. If the IP address gets data to the right building, the port gets it to the right room. Port 443 is HTTPS, for example, and port 22 is SSH.

[Read more: The Network Ports Worth Memorising](/posts/network-ports-worth-memorising/)

### Private and public IP addresses

Your router gives each device at home a private IP address, from ranges set aside for local networks, such as addresses starting `192.168`. Millions of homes reuse the same private ranges without clashing. The rest of the internet sees one public address for your whole home, and your router swaps between the two using NAT.

[Read more: Five Tech Experiments to Try Tonight](/posts/five-tech-experiments-to-try-tonight/)

### Prompt

The text at the start of a line in the terminal, such as `fionnlinux@aerynos:~`. It shows who you're logged in as, which computer and which folder you're in, and that the terminal is ready for your next command. The `~` is shorthand for your home folder.

[Read more: Five Tech Experiments to Try Tonight](/posts/five-tech-experiments-to-try-tonight/)

### Protocol

An agreed set of rules for how devices talk to each other: who speaks first, what format the data takes, and what happens if something goes missing. HTTPS, DNS, TCP and UDP are all protocols.

[Read more: TCP/IP — The Acronym I Ignored](/posts/tcp-ip-the-acronym-i-ignored/)

### Public and private keys

A matched pair of keys used to prove who you are. The public key is safe to share, because it can only check things. The private key stays with you and is never sent anywhere. Passkeys work this way.

[Read more: Password Managers, 2FA, Passkeys and Biometrics](/posts/password-managers-2fa-passkeys-biometrics/)

### Pull request

A request asking a project's maintainers to pull your changes into their version. They can review it, comment, ask for changes, and merge it when they're happy. Often shortened to PR.

[Read more: Red Ramble #3](/posts/red-ramble-3-one-word-fix/)

## R

### RAM and storage

RAM is a computer's working memory: it holds whatever you're using right now, and it's wiped when the computer switches off. Storage, such as an SSD or hard drive, keeps your files, photos and apps when the power is off.

[Read more: Ten Tech Words That Confused Me](/posts/ten-tech-words-that-confused-me/)

### Rebuild

A distro made by taking another distro's published source code and building it again, without that distro's name and logos. CentOS Linux was a rebuild of RHEL, and AlmaLinux and Rocky Linux started out as free rebuilds of it.

[Read more: Red Ramble #1](/posts/red-ramble-1-red-hat-history/)

### Repository (repo)

An online collection of software that your distro looks after, a bit like an app store. Your system checks it for software and updates, and every package in it is signed so you know where it came from.

On sites like GitHub and Codeberg, a repo is something different: one project's folder of files, along with the history of every change made to them.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

### RHEL

Red Hat Enterprise Linux. Red Hat's Linux distro for businesses, with paid support and each major version looked after for many years. Fedora is where new ideas get tried first, and some of them reach RHEL later. Individuals can use it for free through Red Hat's Developer Subscription.

[Read more: Red Ramble #1](/posts/red-ramble-1-red-hat-history/)

### Router

A device that moves data between different networks, such as your home network and the internet. It keeps a routing table, a list of networks it knows about and which way to send traffic for each.

[Read more: Routing — How Networks Decide Where Traffic Goes](/posts/routing-how-networks-decide/)

### RSS

A way to follow websites without giving anyone your email address. You add a site's feed to an app called a feed reader, and new posts from all the sites you follow show up in one place. I use Feeder on Android, and there are readers for every kind of computer and phone.

## S

### Sandbox

A walled-off space where an app runs, separate from the rest of the system. By default the app can only see its own space, and needs permission to reach things like your files. Flatpak apps run in a sandbox.

### Server

A computer or program that does a job for other computers, such as sending web pages, storing backups or running a game world. It's a job rather than a special kind of machine, so even a laptop can be a server.

[Read more: Ten Tech Words That Confused Me](/posts/ten-tech-words-that-confused-me/)

### Shell

The program that reads the commands you type, runs them and shows you the result. Bash is the default on most Linux distros. Zsh and Fish are popular alternatives.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

### Snapshot

A saved copy of a virtual machine (or a disk) at one moment, which you can go back to later. Take one before trying something risky and you can undo the lot in seconds.

[Read more: Exploring AerynOS #1](/posts/exploring-aerynos-1-installing-in-a-vm/)

### Social engineering

Attacking people rather than computers: tricking someone into giving away a password, clicking a link or opening a door. Phishing is the best-known kind.

[Read more: Social Engineering and Malware](/posts/social-engineering-and-malware/)

### SSH

Secure Shell. A way to log in to another computer over the network and type commands on it, with everything encrypted along the way. It often uses public and private keys instead of a password.

[Read more: VPNs, SSH, and the Other Ways Networks Let You Work Remotely](/posts/network-access-and-management/)

### Stateless

A design that keeps the system's own files and your changes apart. Programs ship their default settings in the system's area, and anything you change goes in a separate place that overrides the defaults instead of editing them, so deleting your change brings the default back. AerynOS works this way.

[Read more: Exploring AerynOS #1](/posts/exploring-aerynos-1-installing-in-a-vm/)

### Subnet mask

The second set of numbers that sits alongside an IPv4 address, such as `255.255.255.0`. It shows which part of the address is the network and which part is the device, like a street name and a house number.

[Read more: IPv4 Addressing](/posts/ipv4-addressing/)

### Sudo

A command that runs another command with administrator rights. It asks for your password first. For example, `sudo dnf upgrade` updates every package on a Fedora system.

### Switch

A device that connects computers on the same local network and passes data between them, using MAC addresses to send each piece only where it needs to go.

[Read more: From Router to Reverse Proxy](/posts/network-appliances/)

### System call

A request a program makes to the kernel, asking it to do something with the hardware, such as reading a file or sending data over the network. Programs never touch the hardware directly.

## T

### TCP and UDP

The two main ways data travels across a network. TCP checks that everything arrives, in order, which suits web pages and email. UDP just sends and doesn't check, which suits video calls and games, where speed matters more than the odd missing piece.

[Read more: TCP/IP — The Acronym I Ignored](/posts/tcp-ip-the-acronym-i-ignored/)

### Terminal

The window you type commands into. On KDE it is called Konsole. The terminal shows the text, and the shell inside it does the work.

[Read more: Kernel, Distro, Desktop](/posts/kernel-distro-desktop-linux-words/)

### Two-factor authentication (2FA)

A second check after your password, such as a code from an authenticator app, a text message or a prompt on your phone. The UK's NCSC calls it two-step verification (2SV). Both mean the same thing.

[Read more: Password Managers, 2FA, Passkeys and Biometrics](/posts/password-managers-2fa-passkeys-biometrics/)

## U

### UEFI

The firmware that starts a computer before the operating system loads, replacing the old BIOS. It looks for the boot loader on a small partition called the EFI system partition (ESP). Secure Boot is an optional UEFI feature that only lets signed software start.

[Read more: Exploring AerynOS #1](/posts/exploring-aerynos-1-installing-in-a-vm/)

### Upstream and downstream

Upstream is the original project where the code is written, such as the Linux kernel or KDE Plasma. Downstream is everything built from it, such as the distros that package it. When a fix goes upstream, every distro downstream can pick it up. In the Red Hat family, Fedora is upstream of CentOS Stream, which is upstream of RHEL.

[Read more: Red Ramble #1](/posts/red-ramble-1-red-hat-history/)

## V

### Virtual machine (VM)

A whole computer running as a program inside your real one, with its own operating system. It's a safe place to try things out: if something breaks, your real computer isn't touched.

### VLAN

Virtual LAN. A way of splitting one physical switch into separate networks, so devices on one VLAN can't talk directly to devices on another.

[Read more: Switching and VLANs](/posts/switching-and-vlans/)

### VPN

Virtual Private Network. An encrypted tunnel between your device and a server somewhere else. People on your local network, and your internet provider, can see that you're connected to the VPN, but not what you're doing inside it.

[Read more: What a VPN Actually Does](/posts/what-a-vpn-actually-does/)

## W

### Wayland

The newer way Linux programs get their windows onto your screen. It replaces X11, a much older system that dates back to the 1980s. You don't usually need to think about it, because your desktop takes care of it.

### Window manager

The part of a desktop that decides where your windows go, how big they are and how you move between them. Desktops like KDE Plasma have one built in. Some people run one on its own instead, such as Niri or Sway, and add the other pieces themselves.

[Read more: Red Ramble #4](/posts/red-ramble-4-the-desktop-that-scrolls-sideways/)

## Z

### Zero Trust

A security approach summed up as "never trust, always verify". Instead of trusting anything already inside the network, every request has to prove who it is and that it's allowed, every time.

[Read more: Where Networking Is Heading](/posts/where-networking-is-heading/)

## Suggest a Word

Is there a tech word that confused you, or one you'd like explained? I'd like to hear it.

{{< cta url="mailto:contact@mail.fionnlinux.com" label="Email me" style="outline" >}}