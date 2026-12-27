---
title: "Red Ramble #4: The Desktop That Scrolls Sideways"
date: 2026-12-27
draft: false
description: "Why tiling windows never worked for me on a small laptop screen, and how Niri, a scrolling window manager, changed that."
series: ["Red Ramble"]
series_order: 4
tags: ["linux", "open-source", "personal"]
---

{{< lead >}}
Can tiling windows work on a small laptop screen?
{{< /lead >}}

On a traditional desktop, windows overlap and you drag them around yourself. A tiling one splits the screen between them for you, so nothing covers anything else. I've dabbled with it before, because I like the idea of more keyboard and less mouse.

I tried COSMIC once and enjoyed it, but my laptop's screen is small. Two windows side by side was fine. Every window after that split the space up again, and anything more than two was too cramped to work in.

I had a go at installing Sway once too. It didn't work first time, I didn't have the time to faff about with it, and I went back to a desktop that worked. That's how I settled on KDE Plasma, a great, customisable [desktop environment](/glossary/#desktop-environment) with plenty of keyboard shortcuts built in.

Then, while I was looking into [AerynOS](/posts/exploring-aerynos-1-installing-in-a-vm/), I spotted a name I'd never heard of: [Niri](https://niri-wm.github.io/niri/).

## Windows on a strip

Most tiling desktops squeeze every window onto the screen, so each new one makes the others smaller. Niri doesn't. Your windows sit side by side on one long strip, and you scroll left and right along it. Open another and it joins the strip, while the rest stay the size they were.

Workspaces, for keeping different jobs apart, are stacked above and below. So it's sideways for windows, and up and down for workspaces.

That fixed my small screen problem. Nothing gets cramped, because nothing has to fit.

{{< figure src="overview.png" alt="Niri's overview, zoomed out to show four windows side by side: this website hanging off the left edge of the screen, then a terminal, VSCodium and a file manager. Another workspace sits below with a calculator, virt-manager and Podman Desktop" caption="Zoomed out: windows run sideways, workspaces run up and down." >}}

It felt natural from the start. It's quick, it's less cluttered, and it's a modern project, written in Rust and built for [Wayland](/glossary/#wayland), the newer way Linux puts windows on the screen. I changed the colours to match this site, but I've kept nearly all of its own shortcuts, because they're already good.

{{< figure src="desktop.png" alt="My Niri desktop with this website open on the left and a terminal on the right showing system details beside a pixel crown, all in navy, teal and coral" caption="My Niri desktop, in the same colours as this site." >}}

## The day I thought I'd broken my laptop

The first time I locked my screen, it went plain white. I thought I'd broken my laptop. I had to look up what was going on, and found out the lock screen was still working in the background. I just couldn't see it. So I typed in my password, hit Enter and hoped for the best, and it unlocked.

Niri is a [window manager](/glossary/#window-manager), so it only looks after your windows. Things like the lock screen, the top bar and notifications are separate programs that you add yourself. Mine was one called swaylock, and it's plain white until you change it.

Other desktops like Plasma come with all of that already set up, so I'd never thought about it. That's something I like about switching: I got to see how the pieces fit together, which I wouldn't have if I'd stayed where I was.

## Trying it yourself

You can add Niri next to the desktop you already have and pick between them when you log in. That's what I did, and Plasma is still there if I ever need it, though I doubt I will. On Fedora, this installs it with a terminal, an app launcher and that lock screen:

```bash
sudo dnf install niri alacritty fuzzel swaylock
```

> [!TIP]
> Four shortcuts to get you going (Super is the Windows key on most keyboards):
>
> - **Super+T** opens a terminal
> - **Super+D** opens the app launcher
> - **Super+Shift+/** shows the main shortcuts
> - **Super+Shift+E** logs you out, back to the desktop you know

If you'd rather test it in a [virtual machine](/glossary/#virtual-machine-vm) first, turn on 3D acceleration in the VM's settings, as Niri needs it.

My setup is in my [dotfiles](https://github.com/fionnlinux/dotfiles), the [repo](/glossary/#repository-repo) where I keep my settings, if you'd like to borrow any of it.

What does your desktop do that you'd miss if you switched?

Spotted a mistake or have a question? Leave a comment below or email me.