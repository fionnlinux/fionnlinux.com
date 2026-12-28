---
title: "Exploring AerynOS #2: Changing Things and Undoing Them"
date: 2026-12-28
draft: false
description: "I update AerynOS, add a second desktop, then roll the whole lot back with one command. What a system state is, what happens to your own files, and the boot menu bug I ran into along the way."
series: ["Exploring AerynOS"]
series_order: 2
showTableOfContents: true
tags: ["linux", "open-source", "troubleshooting"]
---

{{< lead >}}
What happens when I change something on AerynOS, and can I undo it?
{{< /lead >}}

Touch wood, I've never had an update break a computer. I've heard plenty of stories, though, and once I read how updates traditionally work, I could see why. Files get replaced one after another on the system you're using, so if the power goes or something crashes halfway through, you can be left with half of the old system and half of the new one. That didn't seem like the most reliable way to do it.

AerynOS does it differently. Its [package manager](/glossary/#package-manager), **moss**, gets the whole update ready first, and only switches over once it's complete. That's what [atomic](/glossary/#atomic) means, and it sounded a lot safer to me. So I wanted to see it for myself: change something big, then try to take it back.

## What you'll need

- **An AerynOS VM.** This carries on from [part 1](/posts/exploring-aerynos-1-installing-in-a-vm/), where I installed AerynOS with KDE Plasma in a [virtual machine](/glossary/#virtual-machine-vm).
- **A way back.** I started from the `fresh-install` [snapshot](/glossary/#snapshot) I took at the end of part 1.
- **An internet connection**, for the updates and the new desktop.

Commands checked in my AerynOS VM on 28 December 2026, with moss v0.26.10.

## Where I'm starting from

AerynOS keeps track of your system as numbered **states**. A state is a complete record of every [package](/glossary/#package) you had at one moment, a bit like a save point in a game. To list them:

```bash
moss state list
```

A fresh install has just the one:

```text
State #1 - Install
Created: 2026-12-17 14:01:42 -05:00
Packages: 917
```

## Change 1: update the system

Eleven days had gone by since I installed it, so there was plenty to update:

```bash
sudo moss sync --update
```

moss lists everything it's about to do before it does any of it. Mine was long, so this is only part of it:

```text
Refreshed unstable-stream
The following packages will be added:

desktop-file-utils      0.29-7   vulkaninfo   1.4.370.0-18
dragon-media-backend  0.91.0-2

The following packages will be updated:

ark             26.08.3-27 -> 26.12.0-28
dolphin         26.08.3-35 -> 26.12.0-36
firefox          162.0-100 -> 162.0.2-102
...

The following orphaned packages will be removed:

kcalutils  26.08.3-20   vulkan-tools  1.4.363.0-17   phonon-qt6  4.12.0-4
ktnef      26.08.3-19   boost-container  1.92.0-13

Do you wish to continue?
```

**Orphaned** packages are ones that nothing else needs any more, so moss tidies them away. The answer is "no" unless you say otherwise, which I like.

I said yes, and the last line it printed was this:

```text
157892 entries blitted in 10.08s (15.7k / s)
```

That's moss putting together the new version of the system, nearly 158,000 files and folders, in about ten seconds. Now the list of states has two in it:

```text
State #2 - Sync
Created: 2026-12-28 01:47:21 -05:00
Packages: 915

State #1 - Install
Created: 2026-12-17 14:01:42 -05:00
Packages: 917
```

The update didn't replace State #1. It made a new state beside it, and the old one is still there if I want it.

### No reboot needed (mostly)

I've tried Fedora Silverblue, which is atomic too. There, an update [starts being used after you reboot](https://docs.fedoraproject.org/en-US/fedora-silverblue/updates-upgrades-rollbacks/). AerynOS doesn't make you wait. Before rebooting, I asked which state I was on:

```bash
moss state get-active
```

It had already moved over:

```text
2
```

The one thing that did wait was the [kernel](/glossary/#kernel), the core of the system, which can't be swapped while it's running. You can see which one you're using with this:

```bash
uname -r
```

Before the reboot, mine said:

```text
7.3.8-80.stable
```

And after it:

```text
7.3.10-83.stable
```

So the new system is there straight away, but it's still worth rebooting after a big update. Programs that were already open are the old versions until you restart them, too.

## Change 2: add a whole second desktop

An update is one thing. I wanted something big and messy, so I added GNOME, a completely different [desktop environment](/glossary/#desktop-environment), next to KDE Plasma.

First, I left myself a note in my home folder, to see what would happen to it later:

```bash
echo "still here" > ~/note.txt
```

Then I added the smallest of AerynOS's three GNOME package sets:

```bash
sudo moss package add pkgset-aeryn-gnome-minimal
```

> [!NOTE]
> If you want GNOME for keeps, AerynOS [recommends choosing it in the installer](https://aerynos.com/users/desktops/gnome/) rather than adding it to a system you already have. I did it the untidy way on purpose, so I'd have something worth undoing.

That made State #3, with 106 more packages than before:

```text
State #3 - Install
Created: 2026-12-28 02:02:29 -05:00
Packages: 1021
```

I logged out, with no reboot this time, and the login screen had a new menu on it with both desktops to choose from:

{{< figure src="login-two-desktops.png" alt="The Plasma login screen in the VM, with a Desktop Session menu open under the password box listing two choices, Plasma and GNOME, with GNOME highlighted" caption="Two desktops to pick from, without a reboot." >}}

And GNOME just worked:

{{< figure src="gnome-desktop.png" alt="GNOME's Activities view on AerynOS, with a search box at the top, a terminal window over a wallpaper of snowy pine trees seen from above, and a dock holding Firefox, a terminal, the file manager and the app list" caption="GNOME 51 on AerynOS." >}}

It went in smoothly, and it even felt a little quicker than Plasma in my VM. That's only how it seemed to me, and a VM isn't a real computer, but I'm tempted to use it for the rest of this series.

Then I opened the list of apps:

{{< figure src="gnome-app-list.png" alt="GNOME's app list with KDE programs mixed in, including Ark, Discover, Dolphin, Kate and Konsole, along with two separate Calculator apps, GNOME's Settings and KDE System Settings" caption="Two calculators, two settings apps, and KDE's programs all mixed in with GNOME's." >}}

There are two of everything! Picking all of that out again by hand, without taking anything Plasma needs, isn't how I'd want to spend an evening.

## Undoing it

So I didn't. I logged back into Plasma, as I didn't want to be sitting in GNOME when it disappeared, and told moss to go back to State #2:

```bash
sudo moss state activate 2
```

It printed one line:

```text
State 2 activated (3 archived)
```

I rebooted, and here's the same login screen again:

{{< figure src="login-after-rollback.png" alt="The same Plasma login screen, now with only a password box and no Desktop Session menu" caption="No GNOME, and no menu, because there's only one desktop to choose." >}}

GNOME was gone. **Archived** means State #3 has been put away rather than deleted, so I could bring GNOME back the same way, with `sudo moss state activate 3`.

### What about my own files?

This was the part I most wanted to see. Was my note still there?

```bash
cat ~/note.txt
```

It was:

```text
still here
```

I knew that was how it was meant to work, but it was good to see it with my own eyes. moss's packages [only put files in `/usr`](https://aerynos.com/aerynos/philosophy/), so going back a state changes the programs, not the things you've made. Your home folder is left alone.

Here's the whole journey, from the first install to adding GNOME and going back again:

{{< mermaid >}}
graph TD
    A["State #1: fresh install<br/>917 packages"] -->|"sync --update"| B["State #2: updated<br/>915 packages"]
    B -->|"package add (GNOME)"| C["State #3: Plasma and GNOME<br/>1021 packages"]
    C -->|"state activate 2"| B
{{< /mermaid >}}

## Undoing it from the boot menu

There's a second way to go back. If a change ever stopped the computer from starting properly, you couldn't log in to type a command. So AerynOS also puts its [most recent states in the boot menu](https://aerynos.com/aerynos/philosophy/). That's a list the [boot loader](/glossary/#boot-loader) can show you before the system loads, and you can pick an older state from it.

I brought GNOME back with `sudo moss state activate 3`, then rebooted straight into the menu:

```bash
systemctl reboot --boot-loader-menu=60
```

The `60` keeps the menu on the screen for 60 seconds.

{{< figure src="boot-menu.png" alt="A plain text boot menu with four lines: aerynOS 2026.11 with kernel 7.3.10-83 ending in stable-3.conf, which is highlighted, the same kernel ending in stable-2.conf, aerynOS 2026.11 with kernel 7.3.8-80, and Reboot Into Firmware Interface" caption="The number before .conf is the state: 3, then 2. The older kernel is State #1." >}}

It confused me at first, because the lines are named after the kernel rather than the state. The clue is the number near the end: `stable-3.conf` is State #3 and `stable-2.conf` is State #2. It only shows the state you're on and older ones, so when I'd looked at it from State #2, State #3 wasn't there.

I picked State #2, and got this:

{{< figure src="emergency-mode.png" alt="White text on a black screen saying Entering emergency mode, then Cannot open access to console, the root account is locked, and Press Enter to continue" caption="Not what I was hoping for." >}}

That was odd, because I'd just seen the same thing work from inside the running system. I pressed Enter, it carried on, and I ended up in State #2 after all. But on the next normal reboot I got the same screen, and it had put me **back on State #3**.

> [!WARNING]
> **Going back from the boot menu didn't work properly for me** on 28 December 2026, with moss v0.26.10. It's a [known issue, reported on AerynOS's GitHub](https://github.com/aerynOS/os-tools/issues/907), and I've added what I found to it.
>
> If it happens to you, press **Enter** to carry on. Once you've logged in, run `sudo moss state activate 2`, with the number of the state you want in place of the `2`, and reboot. That made it stick for me.

It's a shame, as this is one of the best things about AerynOS, but it's also what alpha means. My files were fine, I was never locked out, and one command put it right. Finding things like this and passing them on is a big part of why I'm doing this series.

## So, can I undo it?

Yes. With the command, a whole desktop came and went, and my own file never noticed. From the boot menu, not reliably yet.

It also feels cleaner than what I'm used to. Back in August I added the COSMIC desktop to my Fedora laptop, and it brought 179 packages with it, including an email program, a music player and a chat app. When I took it off again in November with `dnf remove cosmic-*`, that only removed 52. I checked while writing this, and those three apps were still there a month later. Clearing out those and two others removed 33 packages in all, and freed 455 MiB. Fedora does have an undo of its own, `dnf history undo`, which I didn't know about at the time. But it works back through the changes package by package, where AerynOS puts the whole earlier system back in one go.

I'm chuffed with how this is going. One day I'd like to find a spare laptop and put AerynOS on real hardware, where I can tinker with it, report what I find and see how it gets on day to day. It's still an alpha, so my main laptop stays on Fedora for now, but that's part of the fun: I get to watch it grow into an everyday desktop, and help a little along the way.

## What's next

Part 3 asks the next obvious question: what can I actually run on it? If you haven't set up a VM yet, start here:

{{< article link="/posts/exploring-aerynos-1-installing-in-a-vm/" showSummary=true compactSummary=true >}}

## Resources

- [AerynOS's philosophy](https://aerynos.com/aerynos/philosophy/): how the project explains atomic updates, states and the boot menu.
- [GNOME on AerynOS](https://aerynos.com/users/desktops/gnome/): the three package sets, and why the installer is the better route.
- [The boot menu issue](https://github.com/aerynOS/os-tools/issues/907): the bug I ran into, and where to look for news of a fix.
- [Updates and rollbacks on Fedora's Atomic Desktops](https://docs.fedoraproject.org/en-US/fedora-silverblue/updates-upgrades-rollbacks/): how Fedora does the same job, if you'd like to compare.

Spotted a mistake or have a question? Leave a comment below or email me.