---
title: "Five Tech Experiments to Try Tonight"
date: 2026-12-21
draft: false
description: "Five small, safe experiments that show what your computer and the internet are doing behind the scenes, shown on Linux."
showTableOfContents: true
tags: ["networking", "linux"]
---

{{< lead >}}
What can you actually do with tech tonight, in ten minutes, without breaking anything?
{{< /lead >}}

Reading about how computers work only gets you so far. Trying something yourself and seeing a result is what makes it real and enjoyable.

These five experiments each take about ten minutes. I've shown them all on Linux, because that's what I use every day.

## What you'll need

- A laptop or desktop. A phone won't do for these, sadly.
- A web browser, such as Firefox or Chrome.
- An internet connection.
- No special software and no admin password.

> [!NOTE]
> Nothing here installs anything or changes your files or settings. You're only looking at what's already there, and you can close any window at any point.

> [!TIP]
> **Not on Linux?** Experiments 3 and 4 work in any browser on any computer. Experiment 4 gives you a Linux desktop in a browser tab, and you can do experiment 5 inside it. For experiments 1 and 2 on Windows, Microsoft has its own guides to [ping](https://learn.microsoft.com/windows-server/administration/windows-commands/ping) and [ipconfig](https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig).

Commands checked on my Fedora KDE laptop and an AerynOS virtual machine.

## Before you start: open a terminal

Three of the experiments use a **terminal**, a window where you type commands instead of using the mouse. It looks more serious than it is, and it's a bit addictive.

On many Linux desktops, **Ctrl + Alt + T** opens one (I've set mine to **Meta + Enter**, so shortcuts can vary). If neither works, search your apps for **Terminal** (on KDE Plasma it's called **Konsole**).

## 1. Ping a website

**What it shows:** how long it takes a message to reach one of Wikipedia's servers and come back.

```bash
ping -c 4 wikipedia.org
```

The `-c 4` tells it to send four and stop. Without it, ping keeps going until you press **Ctrl + C**.

Here's what mine showed on my Fedora laptop:

```text
PING wikipedia.org (208.80.154.224) 56(84) bytes of data.
64 bytes from text-lb.eqiad.wikimedia.org (208.80.154.224): icmp_seq=1 ttl=52 time=31.7 ms
64 bytes from text-lb.eqiad.wikimedia.org (208.80.154.224): icmp_seq=2 ttl=52 time=29.2 ms
64 bytes from text-lb.eqiad.wikimedia.org (208.80.154.224): icmp_seq=3 ttl=52 time=31.7 ms
64 bytes from text-lb.eqiad.wikimedia.org (208.80.154.224): icmp_seq=4 ttl=52 time=35.7 ms

--- wikipedia.org ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 29.196/32.062/35.664/2.316 ms
```

Look for the `time=` part of each line. That's the round trip in milliseconds: your message going out to the server and the reply coming back. A few tens of milliseconds is normal. The last two lines sum it up: all four got a reply, and the average was about 32 milliseconds.

> [!TIP]
> Some servers are set up to ignore pings. So "Request timed out" doesn't always mean a site is down. It can just mean it isn't answering.

## 2. Find your IP address (you have two)

**What it shows:** the address your device uses at home, and the different one the rest of the internet sees.

An **IP address** is how devices find each other on a network. Your **local address** is the one your router gave your device inside your home.

```bash
ip -brief address
```

Here's what my AerynOS virtual machine showed:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp1s0           UP             192.168.122.121/24 fe80::deb:dce7:5b72:8f06/64
```

Ignore the `lo` line. Your address is on the line for your Wi-Fi or Ethernet connection, before the `/`. Linux gives connections names like `enp1s0` (wired, using an Ethernet cable) or `wlp2s0` (Wi-Fi), so look for the one that says `UP`. In mine, that's `192.168.122.121`.

It probably starts with `192.168`, `10.` or something between `172.16` and `172.31`. Those ranges are [set aside for private networks](https://www.iana.org/help/private-addresses), so millions of homes use the same ones without clashing.

You might also see a longer address starting with `fe80`. That's an IPv6 address that only works on your local network. You can ignore it for now.

Your **public address** is the one the rest of the internet sees. Visit [icanhazip.com](https://icanhazip.com/), a plain page that shows your public address and nothing else.

The diagram below shows why the two are different. Every device in your home gets its own local address, but they all reach the internet through your router, which uses one public address for the whole house.

{{< mermaid >}}
graph TD
    A["Laptop<br/>192.168.1.20"] --> R["Your router<br/>public address 203.0.113.7"]
    B["Phone<br/>192.168.1.21"] --> R
    C["Smart TV<br/>192.168.1.22"] --> R
    R --> I["The internet"]
{{< /mermaid >}}

(The addresses in the diagram are examples, not real ones.) If you use a VPN, icanhazip.com will show the VPN's address instead of your own, which is what a VPN is for.

## 3. Change a web page

**What it shows:** that a web page is just code your browser downloads and draws, and you can look at it and even change it.

In Firefox or Chrome, press **F12** or **Ctrl + Shift + I** (**Cmd + Option + I** on a Mac). A panel full of code and buttons opens at the bottom or side of the window. These are the browser's **developer tools**. Don't worry about all the buttons; you only need one thing.

1. Right-click any heading on the page and choose **Inspect**.
2. In the panel, one line is now highlighted. That's the code for the heading you right-clicked, and you'll see its words in there.
3. Double-click those words in the highlighted line, type something daft, and press **Enter**.
4. Look back up at the page. The heading now says whatever you typed.

{{< figure src="devtools.png" alt="The fionnlinux.com homepage in Firefox with the developer tools' Inspector open below it. The headline has been changed to read: This is just a test edit, for the fun of it." caption="My own homepage headline, changed with the Inspector." >}}

> [!TIP]
> Any change you make only happens on your own screen. Nobody else sees it, and reloading the page puts it back.

**Bonus:** open the **Network** tab in the same panel and reload the page. Every file the page fetches appears in a list: text, styles, images, fonts and scripts. Even a simple page is often dozens of files.

## 4. Try Linux without installing it

**What it shows:** what a Linux desktop looks and feels like, without touching your own computer.

[DistroSea](https://distrosea.com/) runs Linux on its own servers and streams the screen to your browser. Pick a distro (Linux Mint or Fedora KDE Plasma are good first looks; I tried AlmaLinux), wait for it to start, then have a look around: open the menu, the file manager, the settings. Closing the tab throws it all away.

{{< figure src="distrosea.png" alt="AlmaLinux running inside a browser tab on distrosea.com, with its welcome window offering to install AlmaLinux or carry on with the temporary live system" caption="AlmaLinux running in a browser tab on DistroSea. Choose Not Now and it's yours to explore." >}}

> [!WARNING]
> You're using someone else's computer through your browser, so don't sign in to anything personal there: no email, banking, social media or passwords. Look around and leave it at that.

As of December 2026, DistroSea is free and you don't need an account, though you might wait in a short queue and fill in a captcha to prove you're a real person. If you're not on Linux, keep the session open for the next experiment.

## 5. Explore your files from the terminal

**What it shows:** that the terminal does the same things you already do with a mouse.

When I started, watching people type in a terminal looked like a magic trick. What I eventually realised is that most of it is the same things you do every day with a mouse, just written out as the raw commands behind them.

By the end, you'll have your file manager and your terminal side by side, showing the same folder two ways, like this:

{{< figure src="terminal-files.png" alt="Dolphin and Konsole side by side in my AerynOS virtual machine, both showing the same home folder" caption="My file manager and terminal side by side, showing the same home folder." >}}

If you're not on Linux, do this one inside your DistroSea desktop from experiment 4.

**How the terminal works:** you type a command and press **Enter**, and its answer appears straight underneath. The `$` means it's ready for your next command, and `~` is shorthand for your home folder. Made a typo? Press **Ctrl + C** to cancel and start again.

{{< steps >}}
{{< step number="1" title="Put them side by side" >}}
Open your file manager (Dolphin on KDE Plasma, Files on many other desktops) and go to your home folder, the one with Documents, Downloads and Pictures in it. Open a terminal too, and put the two windows next to each other.
{{< /step >}}
{{< step number="2" title="Ask where you are" >}}
Type this and press **Enter**:

```bash
pwd
```

**You'll see:** one line with the full address of your home folder. Here's mine:

```text
fionnlinux@aerynos:~
$ pwd
/home/fionnlinux
```

**What it means:** `pwd` stands for "print working directory", and directory is another word for folder. The terminal is telling you it's in your home folder, the same folder your file manager has open.
{{< /step >}}
{{< step number="3" title="See what's in it" >}}
Type this and press **Enter**:

```bash
ls
```

**You'll see:** a list of names. Here's mine:

```text
fionnlinux@aerynos:~
$ ls
Desktop/    Downloads/       Pictures/     Projects/   Videos/
Documents/  fionnlinux.com/  pkg-list.txt  Public/
dotfiles/   Music/           projects/     Templates/
```

**What it means:** `ls` stands for "list". These are the same folders and files your file manager is showing, just as words. Folders are usually coloured (blue in mine).

> [!TIP]
> Spot the two folders called `Projects` and `projects` in my list? (On a phone, swipe the box sideways to see them.)
{{< /step >}}
{{< step number="4" title="Go into a folder" >}}
Type this and press **Enter**, then type `ls` and press **Enter** again:

```bash
cd Documents
```

**You'll see:** the prompt changes from `~` to `~/Documents`. Here's mine (the `/` on the end appeared because I pressed **Tab**, which finishes names for you):

```text
fionnlinux@aerynos:~
$ cd Documents/
fionnlinux@aerynos:~/Documents
$ ls
fionnlinux@aerynos:~/Documents
$
```

**What it means:** `cd` stands for "change directory". You've just opened your Documents folder, the same as double-clicking it in your file manager. Mine is empty, so `ls` printed nothing. The terminal only prints something when there's something to say.

If you see "No such file or directory", check the spelling, capital letters included.
{{< /step >}}
{{< step number="5" title="Come back out" >}}
Type this and press **Enter**:

```bash
cd ..
```

That's `cd`, a space, then two dots.

**You'll see:** the prompt goes back to `~`. Here's mine:

```text
fionnlinux@aerynos:~/Documents
$ cd ..
fionnlinux@aerynos:~
$
```

**What it means:** the two dots mean "the folder above", so you've gone back up to your home folder, like pressing the back arrow in your file manager.
{{< /step >}}
{{< /steps >}}

That's the whole idea of a terminal: no magic, just your computer without the mouse.

## Where to go next

I hope you had fun with these. If one of them made you curious, follow that thread: every experiment here is a small door into a much bigger subject, and there's no wrong one to start with. Pick whichever you enjoyed most and see where it takes you.

If the words *distro* and *desktop* were new in experiment 4:

{{< article link="/posts/kernel-distro-desktop-linux-words/" showSummary=true compactSummary=true >}}

If the public address and VPN part got you curious:

{{< article link="/posts/what-a-vpn-actually-does/" showSummary=true compactSummary=true >}}

And for going further:

- My [Network+ series](/series/comptia-network+/) goes much deeper into ping, IP addresses and how networks work.
- [Linux Journey](https://linuxjourney.com/) is a free, friendly course for getting started with Linux and the command line.
- [LinuxCommand.org](https://linuxcommand.org/) has a free book, *The Linux Command Line*, for when you want to get stuck in properly.
- The [Firefox DevTools user docs](https://firefox-source-docs.mozilla.org/devtools-user/) explain every panel in the developer tools.

Spotted a mistake or have a question? Leave a comment below or email me.