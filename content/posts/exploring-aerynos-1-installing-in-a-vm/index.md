---
title: "Exploring AerynOS #1: Installing It in a VM on Fedora"
date: 2026-12-26
draft: false
description: "Installing AerynOS, an atomic Linux distro with its own Rust tools, in a virtual machine on Fedora KDE: the VM settings, the partitions, the lichen installer, and the one thing that tripped me up."
series: ["Exploring AerynOS"]
series_order: 1
showTableOfContents: true
tags: ["linux", "open-source"]
---

{{< lead >}}
How do I install AerynOS in a virtual machine, and what's different from a normal Linux install?
{{< /lead >}}

I started this series for three reasons. The first is to slow down and do things on purpose, writing each step up as I go so it sticks. The second is to share an open source project that takes a different road from the better-known options like Fedora Silverblue, bootc, Universal Blue's Aurora and Bluefin, and NixOS. The third is that I'd love to be part of a small project like this one, even if for now that means using it, testing things and reporting what I find while my skills catch up.

How I found AerynOS, and the one-word fix that came out of reading its documentation, is in [Red Ramble #3](/posts/red-ramble-3-one-word-fix/). This post is the install, start to finish, in a virtual machine on my Fedora KDE laptop.

## What is AerynOS?

AerynOS is an independent Linux [distro](/glossary/#distribution-distro), built from scratch rather than based on Fedora, Debian or Arch. It was called Serpent OS until 2025. A few things make it different:

- **It's [atomic](/glossary/#atomic).** Every install, removal or update happens as one complete step, and the previous **states** of the system are kept, so you can roll back if something goes wrong.
- **It's [stateless](/glossary/#stateless).** Packages only put files in `/usr`, which belongs to the system. Your own settings live in `/etc` and override the defaults rather than overwriting them.
- **It builds its own tools,** mostly in Rust: **moss** is the [package manager](/glossary/#package-manager) and keeps track of system states, and **boulder** builds the packages.
- **It feels like a normal Linux desktop.** The project says it does all this [without immutable system images that need a reboot for every update](https://aerynos.com/), so it isn't [immutable](/glossary/#immutable) in the Silverblue sense. You install software with moss, much as you would with `dnf`.
- **It can be declarative if you want.** There's an optional system model file listing the packages and repositories a machine should have. It covers the software side of a machine, not your settings or home folder.

That mix is what drew me in: atomic like Silverblue, a NixOS-style config file if you want one, and its own tools so it can stand on its own two feet.

{{< badge >}}Alpha{{< /badge >}} One honest warning first: AerynOS is an alpha. Its own homepage says it [isn't yet recommended for daily driving](https://aerynos.com/) if you need a stable system. That's exactly why a virtual machine is the right place to start.

## Why a virtual machine first?

A [virtual machine](/glossary/#virtual-machine-vm) (VM) takes the stress out of trying something new. If I break it, my laptop doesn't care. Once it's set up, I can take a [snapshot](/glossary/#snapshot) and get a fresh, clean system back whenever I like, or clone it and experiment on the copy.

What a VM can't tell me is how AerynOS gets on with real hardware: battery life, sleep, Wi-Fi and graphics drivers. That can wait.

## What you'll need

- **A Linux computer with virt-manager.** I use Fedora KDE. If virt-manager isn't installed yet, Fedora's [Virtualization Getting Started guide](https://docs.fedoraproject.org/en-US/quick-docs/virtualization-getting-started/) covers it.
- **A CPU at the x86-64-v2 level or newer**, which is most computers from the last ten years or so. There's a check for this further down.
- **Spare resources for the VM.** AerynOS's [requirements page](https://aerynos.com/users/getting-started/requirements/) asks for at least 4 GB of RAM and 40 GB of disk space (as of December 2026). I gave mine 8 GB and 100 GB.
- **An internet connection.** The installer downloads everything as it goes, so it won't work offline.

Commands checked on my Fedora KDE laptop and in the AerynOS VM, 17 December 2026, with the 2026.11 ISO.

> [!TIP]
> If virt-manager asks for your password every time it opens, add yourself to the `libvirt` group with `sudo usermod -aG libvirt "$USER"`. For me, logging out wasn't enough: it only took effect after a full reboot.

## Step 1: Download and check the ISO

The [download page](https://aerynos.com/download/) has one [ISO file](/glossary/#iso-file), which is a complete disc image in a single file. It boots into a live GNOME desktop that carries the installer, **lichen**. Grab the checksum file from the same page too.

A [checksum](/glossary/#checksum) proves the download arrived exactly as published. In the folder holding both files, run:

```bash
sha256sum -c aerynOS-2026.11-GNOME-live-x86_64.iso.sha256sum
```

If the download is fine, you'll see this:

```text
aerynOS-2026.11-GNOME-live-x86_64.iso: OK
```

Anything other than `OK` means the file doesn't match the one they published. That's usually a download that got cut short, but it could also mean the file has been tampered with, so don't use it. Delete it and download it again.

## Step 2: Create the VM in virt-manager

virt-manager is a friendly front end for KVM, the [hypervisor](/glossary/#hypervisor) built into the Linux kernel.

{{< steps >}}
{{< step number="1" title="Start a new VM" >}}
Choose **File → New Virtual Machine**, then **Local install media** and pick the ISO. virt-manager didn't recognise AerynOS, so I chose **Generic Linux 2024** as the operating system.
{{< /step >}}
{{< step number="2" title="Memory and CPUs" >}}
I gave it 8192 MiB (8 GB) of memory and 4 of my laptop's 8 CPUs.

{{< figure src="vm-memory-cpu.png" alt="virt-manager's New VM window at step 3 of 5, with memory set to 8192 MiB out of 31926 available and CPUs set to 4 out of 8" caption="8 GB of memory and 4 CPUs: plenty for a desktop VM." >}}
{{< /step >}}
{{< step number="3" title="Disk size" >}}
I set the disk to 100 GiB. It's a qcow2 file, which only grows as it's actually used, so it doesn't take 100 GiB from your drive straight away.
{{< /step >}}
{{< step number="4" title="Customise before installing" >}}
On the last page, name the VM and tick **Customise configuration before install**. You need this for the next two steps.

{{< figure src="vm-ready-to-install.png" alt="virt-manager's New VM window at step 5 of 5, showing the name aerynos, Generic Linux 2024, 8192 MiB memory, 4 CPUs, a 100 GiB disk and the Customise configuration before install box ticked" caption="The summary, with Customise configuration before install ticked." >}}
{{< /step >}}
{{< step number="5" title="Choose UEFI firmware" >}}
In **Overview**, set **Firmware** to the UEFI option without Secure Boot (on my Fedora it's `OVMF_CODE_4M.qcow2`). AerynOS needs [UEFI](/glossary/#uefi), and its own list of missing features says Secure Boot support is planned [further down the line](https://aerynos.com/faq/lacking-features/), so a Secure Boot firmware won't help.

{{< figure src="vm-uefi-firmware.png" alt="virt-manager's Overview page for the aerynos VM, with the chipset set to Q35 and the firmware set to UEFI x86_64 using OVMF_CODE_4M.qcow2" caption="UEFI firmware without Secure Boot." >}}
{{< /step >}}
{{< step number="6" title="Check the CPU setting" >}}
In **CPUs**, check that **Copy host CPU configuration (host-passthrough)** is ticked. It was already on for me. It lets the VM see your real CPU's features, and AerynOS won't run without some of them.
{{< /step >}}
{{< step number="7" title="Begin the installation" >}}
Click **Begin Installation** and the VM boots into the live desktop.
{{< /step >}}
{{< /steps >}}

> [!TIP]
> If the live desktop sits in the middle of the window with black bars around it, turn on **View → Scale Display → Auto resize VM with window**.

## Step 3: Check the CPU in the live desktop

Open a [terminal](/glossary/#terminal) in the live session and it greets you with a short welcome:

```text
Welcome to aerynOS!

To install, run 'sudo lichen'. Needs an entire disk. Dual boot not yet supported.
To try the new installer, run 'lichen-tui'. Same constraints as above apply.
```

Then check the CPU level:

```bash
/usr/lib64/ld-linux-x86-64.so.2 --help | grep "x86-64-"
```

On my laptop, that prints:

```text
  x86-64-v4
  x86-64-v3 (supported, searched)
  x86-64-v2 (supported, searched)
```

The words **supported, searched** next to `x86-64-v2` are what you want to see. My CPU stops at v3, which is fine, since AerynOS only needs v2.

If `x86-64-v2` doesn't say **supported** and your computer isn't very old, shut the VM down and check that **host-passthrough** is ticked in virt-manager's **CPUs** page.

## Step 4: Partition the disk with GParted

This is the part that's different from most distros. The documented installer doesn't make [partitions](/glossary/#partition) for you, so you set them up first with GParted, which is already in the live session. AerynOS's guide to [installing aerynOS](https://aerynos.com/users/getting-started/installing-aerynos/) gives the layout, and lichen prints the same checklist when it starts.

You need three partitions on a GPT disk:

- **ESP (EFI system partition):** at least 256 MiB (I used 512 MiB), FAT32, with the `boot` and `esp` flags. It's where the firmware looks for the boot loader.
- **XBOOTLDR:** about 4 GiB, FAT32, with the `bls_boot` flag. It holds the kernels and their boot files, with room for several at once.
- **Root (`/`):** the rest of the disk, formatted as XFS. Everything else lives here.

Here's how the disk ends up, from the whole drive down to the three partitions:

{{< mermaid >}}
graph TD
    D["Virtual disk, 100 GiB, GPT"] --> E["ESP: 512 MiB, FAT32<br/>flags: boot, esp"]
    D --> X["XBOOTLDR: 4 GiB, FAT32<br/>flag: bls_boot"]
    D --> R["Root: 95.5 GiB, XFS"]
{{< /mermaid >}}

Open GParted from the live desktop's app list, then:

1. **Device → Create Partition Table**, choose `gpt` and apply. This wipes the disk, which in a fresh VM is nothing.
2. Create the three partitions with the sizes and formats above. Giving them labels (ESP, XBOOTLDR, root) makes the next steps easier to read.
3. Set the flags with **Partition → Manage Flags**: tick `boot` and `esp` on the first, `bls_boot` on the second.
4. Click the green tick to apply everything.

{{< figure src="gparted-layout.png" alt="GParted showing the 100 GiB virtual disk with three partitions: vda1 FAT32 labelled ESP, 512 MiB, flags boot and esp; vda2 FAT32 labelled XBOOTLDR, 4 GiB, flag bls_boot; vda3 XFS labelled root, 95.5 GiB" caption="The finished layout. The little warning triangles are harmless." >}}

> [!NOTE]
> The warning triangles next to the FAT32 partitions only mean GParted's FAT tools (`mtools`) aren't on the live ISO, so it can't read how full those partitions are. They don't stop anything working.

**Why XFS?** lichen itself recommends it ("fast w/ moss hardlink rollbacks"), and the project's [About page](https://aerynos.com/about) says ext4 works but limits how many system states can be kept.

**Why not the new installer?** `lichen-tui` makes the partitions for you, but it's new, it's experimental, and it's on the ISO for testing. I wanted the documented route with no extra surprises. AerynOS's guides are written around a USB stick rather than a VM, but nothing about the steps changes inside one.

## Step 5: Install with lichen

Back in the terminal, start the installer:

```bash
sudo lichen
```

It's a text installer, and each answer stays on screen as a log, which I liked. It asks, in order:

1. **Whether your partitions are ready**, after showing the checklist from step 4.
2. **The ESP and XBOOTLDR partitions**, as one question, then the **root partition**.
3. **The root file system.** XFS, as above.
4. **The desktop.** GNOME, KDE Plasma or COSMIC. Plasma was marked "Recommended for most users", and it's what I use every day, so that was an easy one.
5. **Locale and time zone.**
6. **A root (administrator) password**, then a **username and password** for your own account.

{{< figure src="lichen-desktop.png" alt="The lichen installer in a terminal, with earlier answers logged above it: partitions ready, vda1 and vda2 for the ESP and XBOOTLDR, vda3 for root, XFS. Below, the desktop question offers GNOME Desktop, Plasma Desktop marked recommended for most users, and COSMIC Desktop" caption="lichen's desktop question, with the earlier answers logged above it." >}}

> [!WARNING]
> lichen takes the keyboard layout from the live session's **Settings**. If yours isn't US, change it there before the password steps, or your passwords may not be what you think you typed.

The 2026.11 release post lists Budgie as an option in both installers, but my lichen only offered those three. I'll ask about that rather than guess why.

Before anything happens, lichen shows a summary of every choice:

{{< figure src="lichen-summary.png" alt="lichen's installation summary: Plasma Desktop with plasma-login-manager, English United States locale, US/Eastern time zone, the bootloader on vda1 with XBOOTLDR on vda2, root on vda3 with XFS, and the question Do you want to install, with Yes and No options" caption="The summary. Last chance to change your mind." >}}

Say yes, and it downloads the latest packages rather than copying them from the ISO, so a fresh install is already up to date. Mine pulled in 917 packages and took about seven minutes: long enough to put the kettle on, not quite long enough to drink the tea.

{{< figure src="lichen-installing.png" alt="lichen installing packages, with a list of packages marked Installed, several downloading with progress percentages, and an overall counter showing 107 of 917" caption="917 packages, straight from AerynOS's repository." >}}

When it finishes, it says **Successfully installed aerynOS! Reboot now to start using it!** Shut the VM down, and virt-manager takes the ISO out by itself.

## The bit that tripped me up

My first attempt didn't get that far.

> [!WARNING]
> **My first run failed at step 10 of 27**, right after lichen added AerynOS's repository. The VM could reach virt-manager's virtual network and look up names, but couldn't get any further onto the internet. The cause was on my laptop, not AerynOS: Docker, which I use for another project, had changed the firewall so that virt-manager's VMs couldn't get out. I had help working this one out. Nothing had been installed, so after the fix I ran lichen again with the same answers and it went through.

{{< accordion >}}
{{< accordionItem title="The error and the quick fix, in full" >}}
This is what lichen printed:

```text
Error: repo: repo manager: resolve history index uri from root index: fetch & decode root index file: https://cdn.aerynos.dev/main/moss-root-index.json: fetchError:

   0: command `moss` exited with exit status: 1

Location:
   lichen_cli/src/main.rs:361
```

The address worked from my laptop, so the server was fine. Inside the VM, `ping` reached libvirt's virtual gateway (`192.168.122.1`) and names resolved, but `ping 1.1.1.1` got nothing back. Docker sets the firewall's `FORWARD` policy to `DROP`, which blocks traffic from libvirt's VMs.

The quick fix I used that night, on the Fedora host:

```bash
sudo systemctl stop docker.service docker.socket
sudo iptables -P FORWARD ACCEPT
```

That lasts until the next reboot, and it opens forwarding for the whole laptop, so treat it as a stopgap. I've since set up a narrower fix that survives reboots, which deserves a post of its own.
{{< /accordionItem >}}
{{< /accordion >}}

If you don't run Docker, you'll probably never see this.

## First boot

The VM boots straight to the login screen, with no boot menu on the way.

{{< figure src="first-login.png" alt="The KDE Plasma login screen in the VM showing the time and date, two accounts to choose from, Super User and fionnlinux, a password box, and Sleep, Restart, Shut Down and Other buttons" caption="Two accounts on the login screen: Super User (root) and mine." >}}

One thing I noticed: the login screen sometimes shows **Super User** (that's root) next to my own account, and sometimes only mine. I don't know why yet, so it's on my list to ask about.

Log in, and KDE's Welcome Center says hello. Konqi, KDE's mascot, is celebrating KDE's 30th anniversary.

{{< figure src="first-desktop.png" alt="KDE Plasma's Welcome Center on the new AerynOS desktop, welcoming the user to the aerynOS operating system running KDE Plasma, with links to learn more about KDE and aerynOS and Konqi the dragon celebrating the 30th anniversary" caption="AerynOS with KDE Plasma, first login." >}}

Then I opened Konsole to meet moss. `moss --help` lists commands such as `pkg`, `repo`, `state` and `sync`. There's no `moss install` at the top level any more: adding a package is `moss pkg add`. Some older guides still show `moss install`, so keep that in mind if you're reading around.

Which state am I on?

```bash
moss state get-active
```

It answers with the state's number:

```text
1
```

Any updates?

```bash
sudo moss sync --update
```

moss checks the repository and reports back:

```text
Refreshed unstable-stream
No packages to sync
```

None, which makes sense when lichen had installed the latest packages minutes earlier. And the list of states:

```bash
moss state list
```

There's only one so far:

```text
State #1 - Install
Created: 2026-12-17 14:01:42 -05:00
Packages: 917
```

That's the whole system as **State #1**: 917 packages, created by the install. Every change from here on makes a new state, and that's what part 2 is about.

## Take a snapshot

Before touching anything, I shut the VM down and took a virt-manager snapshot called `fresh-install`. Now I can always get back to this exact moment. I also made a full clone of the VM, kept clean for comparing against later in the series.

{{< figure src="fresh-install-snapshot.png" alt="virt-manager's snapshot view for the aerynos VM, showing a snapshot named fresh-install taken on 17 December 2026 at 14:30, with the VM shut off and the description State 1, clean install, 17 Dec 2026" caption="The fresh-install snapshot: a clean start whenever I need one." >}}

## What's next

Part 2 asks the question that makes AerynOS interesting: what happens when I change something, and can I undo it? I'll add GNOME alongside Plasma, watch a new state appear, and roll it back.

If you'd like to know how I came across AerynOS in the first place:

{{< article link="/posts/red-ramble-3-one-word-fix/" showSummary=true compactSummary=true >}}

If words like *distro*, *kernel* and *desktop* are still settling in:

{{< article link="/posts/kernel-distro-desktop-linux-words/" showSummary=true compactSummary=true >}}

## Resources

- [AerynOS documentation](https://aerynos.com/users/getting-started/requirements/): requirements, downloading and installing, in the project's own words.
- [What features are missing?](https://aerynos.com/faq/lacking-features/): AerynOS's honest list, including Secure Boot, dual booting and disk encryption.
- [AerynOS on GitHub](https://github.com/AerynOS): moss, boulder and the package recipes, all open source.
- [Fedora's Virtualization Getting Started guide](https://docs.fedoraproject.org/en-US/quick-docs/virtualization-getting-started/): setting up KVM and virt-manager on Fedora.
- [GParted's documentation](https://gparted.org/documentation.php): the manual for the partition editor used in step 4.

Spotted a mistake or have a question? Leave a comment below or email me.