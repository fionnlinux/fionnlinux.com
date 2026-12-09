---
title: "Kernel, Distro, Desktop: The Linux Words I Used to Mix Up"
date: 2026-12-09T00:00:00+01:00
draft: false
description: "Linux is a kernel, not a whole operating system. Here are the pieces that make up a Linux distro, explained the way I wish someone had explained them to me."
tags: ["linux", "open-source", "personal"]
series: []
showTableOfContents: true
showReadingTime: true
showDate: true
showAuthor: true
showComments: true
---

{{< lead >}}
I used to tell people I was running "a Linux OS". It turns out that is not quite right. So what is Linux, and what are all the other pieces?
{{< /lead >}}

When I started out, "Linux" was one big thing in my head. You installed it, it looked like a desktop, and that was Linux. The first time I opened Konsole, I could not have told you whether I was "in the terminal", "in Bash" or "in Linux". I thought they were all the same thing.

Choosing where to start was just as confusing. There seemed to be hundreds of Linuxes, and I did not understand why. So I installed [Linux Mint](https://linuxmint.com/), because that was the one everyone recommended for beginners. A few different distros later, I have ended up on [Fedora KDE](https://fedoraproject.org/kde/), and somewhere along the way the pieces finally separated in my head.

Once I could name them, a lot of other things made sense: why there are so many distros, why two Linux desktops can look nothing alike, and why the same commands work on almost all of them. This post is everything I wish someone had explained to me at the start.

## Linux is the kernel

The word Linux, strictly speaking, means the **kernel**.

{{< alert "lightbulb" >}}
**Kernel:** the core program that sits between your hardware and everything else. It loads early when the computer starts, runs the whole time, and decides what gets to use the processor, the memory and the devices.
{{< /alert >}}

This was the part I was most confused about, because you never see the kernel. There is no window for it. As I understand it now, it does a handful of jobs that everything else depends on:

- **Shares out the processor**, so dozens of programs can run at once without fighting.
- **Manages memory**, giving each program its own space and keeping them from trampling on each other.
- **Talks to hardware** through drivers, small pieces of code that know how to work a particular device, so your Wi-Fi card, keyboard and screen all work.
- **Handles files** on your drives.
- **Runs networking**, the same layered model I wrote about in the Network+ posts.

Programs never touch the hardware directly. They ask the kernel to do it for them, using requests called system calls. That is why the kernel matters so much: it is the gatekeeper for everything.

On its own, though, a kernel is not much use. You cannot log in to it or open a browser on it. It needs the rest of the pieces.

## So what do people mean by "Linux"?

When most people say "Linux", they mean a whole system built around the Linux kernel. Many of the core tools in that system come from the GNU Project, which is why you will sometimes see it called **GNU/Linux**. The GNU Project explains its side of that naming story in its [GNU/Linux FAQ](https://www.gnu.org/gnu/gnu-linux-faq).

I am not going to settle that argument here. What helped me was simply knowing that the kernel and the full system are not the same thing.

## The pieces that make up a distro

This is how I picture the layers on my own laptop, from what I see down to the hardware:

{{< mermaid >}}
graph TD
    A[Apps: Firefox, VSCodium] --> B[Desktop environment: KDE Plasma]
    B --> C[Shell and system tools: Bash, systemd, dnf]
    C --> D[Linux kernel]
    D --> E[Hardware]
{{< /mermaid >}}

Here is each piece in plain words. Each one gets its own section below.

| Term | What it is | On my laptop |
| --- | --- | --- |
| Kernel | The core that manages hardware, memory and running programs | Linux |
| Distribution (distro) | A complete system: the kernel plus tools, apps and settings, packaged together | Fedora |
| Desktop environment | What you see and click: windows, panels, menus, settings | KDE Plasma |
| Terminal | The window you type commands into | Konsole |
| Shell | The program that reads and runs the commands you type | Bash |
| Package manager | The tool that installs and updates software | dnf |
| App store | A friendly, point-and-click way to install apps | Discover |

## Why there are so many distros

This is the thing I wish someone had told me before I started. Most distros are not built from scratch. They start from a handful of big **base** distros and add their own choices on top: a desktop, some pre-installed apps, default settings and their own look.

| Family | Base | Distros built on it |
| --- | --- | --- |
| Debian | Debian | Ubuntu, and through Ubuntu, Linux Mint and Zorin OS |
| Red Hat | Fedora and Red Hat Enterprise Linux (RHEL) | Fedora is where new ideas are tried before they reach RHEL, and AlmaLinux is built to be compatible with RHEL |

So Mint, the distro I started on, is built on Ubuntu, which is built on Debian. The kids' computers run [Zorin OS](https://zorin.com/os/), which is also built on Ubuntu. And the AlmaLinux virtual machines I use for lab work come from the Red Hat side of the family.

Once I saw it that way, the hundreds of distros stopped feeling overwhelming. Within a family they share the same way of packaging software and most of the same tools. What changes is the packaging around them: which apps come pre-chosen for you, how it looks, and how quickly it updates.

{{< alert "circle-info" >}}
**Not sure which distro to try?** The quickest way is [DistroSea](https://distrosea.com/), a free website that runs dozens of distros in your browser, so you can click around a desktop without installing anything. It can be slow, and popular distros sometimes have a queue. Each session runs on someone else's computer, so do not sign in to anything or type anything personal.

When you have narrowed it down, most distros also let you write them to a USB stick and boot a "live" version on your own machine. That shows you how it really runs on your hardware, still without installing.
{{< /alert >}}

## Desktop environment

The **desktop environment** is the part I used to think *was* Linux. [KDE Plasma](https://kde.org/plasma-desktop/) and GNOME are the two big ones, and they look and feel very different. But they are only the top layer. You can run KDE Plasma on Fedora, on Ubuntu or on plenty of others, and underneath it is the same kernel.

That was the moment it came together for me: Fedora is the distro, KDE is the desktop, and Linux is the kernel underneath both.

## Terminal and shell, finally untangled

These two sound like the same thing, and I used them interchangeably for a long time.

- The **terminal** is the window. On KDE it is called Konsole. Its job is to show text and pass on what you type.
- The **shell** is the program running inside that window. It reads your commands, runs them and shows you the result.

A handy way to think of it: the terminal is the screen and keyboard, and the shell is the person on the other end answering you.

### Bash is not the only shell

Fedora, like most distros, uses **Bash** by default, and it is what I use. But it is only one option. You can swap the shell without changing anything else about your system:

- **Bash** is the standard almost everywhere, so anything you learn in it works on nearly every Linux machine you will ever touch.
- **Zsh** is very similar to Bash but adds extras like smarter tab completion, and is popular with people who like to customise their prompt. It is also the default shell on macOS.
- **Fish** goes further on friendliness, suggesting commands as you type based on what you have typed before.

Scripts are usually written for Bash precisely because it is everywhere, which is why I have stuck with it while learning.

### Why the terminal is fun

The terminal looked intimidating at first, but it has become one of my favourite parts of using Linux. You type what you want, and it happens. No hunting through menus. A single line can update every package on the system, find a file buried somewhere on the drive, or show exactly what your network is doing.

It also rewards curiosity. Most commands come with a manual page, which you open by typing `man` followed by the command's name. For example, this opens the manual for `ls`, the command that lists files:

```bash
man ls
```

Press `q` to close it again. Every time I learn a new command, it feels like unlocking a new tool, and that small feeling of "I made the computer do that" never really gets old.

## Package manager

On Windows, you usually download an installer from a website. On Linux, you rarely do. Instead, software comes from **repositories**, and this was another one I struggled with at first.

{{< alert "lightbulb" >}}
**Repository (repo):** an online collection of software that your distro looks after. Think of it like the Google Play Store or Apple's App Store: one trusted place your system checks for software and updates.
{{< /alert >}}

The app store comparison helped me, but there are two differences worth knowing:

- **Repos hold the whole system, not just apps.** The kernel, the desktop, the system tools and your apps all come from the same repos, and all get updated together.
- **Each distro runs its own.** Fedora looks after Fedora's repos. Linux Mint uses Ubuntu's repos plus a few of its own, which is part of what being "built on" another distro means. The people who run the repo check and package the software before it reaches you.

Every package in a repo is also signed, a bit like a tamper-proof seal. Your system checks that seal before installing anything, so you know the software really came from your distro and has not been changed along the way.

You can add extra repos too. When I installed VSCodium, I added its own repo to Fedora, so it now updates alongside everything else.

The **package manager** is the tool that talks to the repos. It downloads software, installs it, and keeps everything you installed up to date. On Fedora it is `dnf`. This one line updates every package on the system (`sudo` runs it with administrator rights, so it will ask for your password):

```bash
sudo dnf upgrade
```

On the Debian family, including Mint, the package manager is `apt` instead. That is one of the clearest differences between the two families, and why install instructions online often give separate commands for each.

An **app store** like KDE's Discover is a friendlier, point-and-click way of doing the same job. Under the hood it uses the same repos, and it can install Flatpaks too.

## Flatpak: one app for every distro

Distro packages have one catch: each family packages software in its own format, so the same app has to be packaged separately for Fedora, for Debian, for Ubuntu and so on. **Flatpak** gets around that.

{{< alert "lightbulb" >}}
**Flatpak:** a way of packaging an app so it runs on almost any Linux distro, whichever family it comes from.
{{< /alert >}}

As I understand it, it works in three parts:

- **Runtimes** are shared bundles of the common building blocks apps need. They do not depend on any particular distro, so the same runtime works on Fedora, Mint or Zorin, and many apps share one.
- **Bundling** lets an app ship anything extra it needs that the runtime does not include.
- **The sandbox** runs each app walled off from the rest of the system. By default it can only see its own space, and it has to be given permission to reach things like your files.

The main place to find Flatpak apps is [Flathub](https://flathub.org/), and the [Flatpak website](https://flatpak.org/) explains how to set it up on your distro. Some distros, Fedora included, ask you to switch Flathub on first.

There are trade-offs. The first Flatpak you install can be a big download, because it brings its runtime with it. Flatpaks also update separately from your distro's packages. Discover handles both for you, or from the terminal:

```bash
flatpak update
```

For a beginner, it means one less thing to worry about: if an app is on Flathub, it will almost certainly run on whichever distro you pick.

## The same kernel turns up everywhere

Once you know the kernel is its own piece, you start spotting it in places you would not expect. Servers, routers and smart TVs often run the Linux kernel. So does Android, which is part of why I was drawn to it when I [left the iPhone for a Fairphone](/posts/iphone-to-android-fairphone-6-plus/). Same kernel, very different system on top.

## Free resources

- [Linux Foundation: Introduction to Linux (LFS101)](https://training.linuxfoundation.org/training/introduction-to-linux/), a free course that covers all of this and much more
- [GNU Project: GNU/Linux FAQ](https://www.gnu.org/gnu/gnu-linux-faq)
- [Flathub](https://flathub.org/), to browse Flatpak apps