---
title: "Ten Tech Words That Confused Me (and What They Actually Mean)"
date: 2026-12-22
draft: false
description: "RAM, servers, the cloud, DNS, bandwidth and five more: the tech words that tripped me up when I started, what I thought they meant, and what they actually mean."
showTableOfContents: true
tags: ["networking", "open-source", "cloud"]
---

{{< lead >}}
Which tech words tripped me up the most when I started, and what do they actually mean?
{{< /lead >}}

Some tech words I'd heard for years before I knew what they meant. Others I thought I understood, and had wrong. I touched on this in [Red Ramble #2](/posts/red-ramble-2-the-site-i-wish-id-had/), and this post is the follow-up: the ten words that confused me most, and what finally made each one make sense.

For each one, I've written what I used to think, what it actually means, and an everyday comparison that helped me. They run in order from the computer on your desk, out through your home network, to the internet. If a word stumps you anywhere else on the site, the [Glossary](/glossary/) is there for that.

Commands checked on my Fedora KDE laptop.

## 1. RAM vs storage

**What I thought:** I used "memory" and "storage" as if they were the same thing.

**What they actually are:** two different jobs. **Storage** (your hard drive or SSD) is where your files, photos, games and apps are kept, and it keeps them when the computer is switched off. **RAM** is the computer's working memory: it holds whatever you're using right now, like the apps you have open and the web page you're reading, so the processor can get at it quickly. When you switch the computer off, RAM is wiped clean.

**Think of it like:** a desk and a filing cabinet. The filing cabinet (storage) holds everything you own. The desk (RAM) is where you lay out what you're working on today. A bigger desk lets you have more open at once. But at the end of the day the desk gets cleared, so anything you want to keep has to go back in the cabinet first. That's what saving your work does.

> [!TIP]
> **Try it on Linux:** type `free -h` in a terminal to see how much RAM you have and how much is in use. Then type `lsblk` to see your storage drives and their sizes. Nothing gets changed, they just show you.

## 2. Operating system

**What I thought:** an operating system was Windows. To be fair, I thought a computer *was* a Windows PC.

**What it actually is:** the main software that runs the computer. It sits between the hardware and your apps: it starts up the machine, looks after the memory and storage, talks to devices like the keyboard and Wi-Fi card, and gives every app a way to run. Windows is one, but so are macOS, ChromeOS, Android, iOS and the many Linux distributions.

**Think of it like:** the manager of a building. Tenants (your apps) don't wire their own electricity or fix the lifts. They ask the manager, and the manager deals with the building itself.

If you're curious how Linux fits in, my post on [kernel, distro and desktop](/posts/kernel-distro-desktop-linux-words/) explains why Linux on its own is a kernel, and what else it takes to make a whole operating system.

> [!TIP]
> **Try it on Linux:** type `cat /etc/os-release` in a terminal. It prints the name and version of the operating system you're running.

## 3. Open source

**What I thought:** I'd never even heard of it until I studied CompTIA A+.

**What it actually is:** software whose source code (the human-readable instructions it's built from) anyone can read, change and share, under a licence that allows it. The [Open Source Initiative](https://opensource.org/osd) looks after the Open Source Definition, the agreed list of what that licence has to allow. A lot of open source software is free of charge too, but the bigger idea is freedom: you can see what the software is doing instead of taking it on trust. I wrote more about why that matters in [Why Linux — and Why It Matters More Than You Think](/posts/why-linux-and-why-it-matters/).

**Think of it like:** a recipe that's printed on the box. You can see exactly what's in it, cook it yourself, tweak it, and share your version with friends.

What surprised me most was how much of the software I use has an open source version, and finding them is a fun rabbit hole. My favourite swap is the code editor I'm writing this post in. Microsoft's VS Code is built from open source code, but the version Microsoft hands out comes under its own licence and collects usage data. [VSCodium](https://vscodium.com/) builds the same open source code without Microsoft's branding and data collection. It looks and works almost exactly the same, though it gets its extensions from an open source store, Open VSX, instead of Microsoft's. Even this website is built with open source tools: [Hugo](https://gohugo.io/) and the [Blowfish](https://blowfish.page/) theme.

## 4. Server

**What I thought:** people kept telling me to "set up a home server", and I had no idea what one was or what I'd need to make one.

**What it actually is:** any computer, or program, that does a job for other computers. A web server sends you web pages. A cloud storage server keeps your backed-up photos. A game server runs the game world that everyone's computers connect to. It doesn't need special hardware. It's a job, not a type of machine.

Here's what made it make sense for me: my laptop was already a server. I spent my teenage years playing an online game called Tibia (I wrote about that in [The Long Way to Linux](/posts/the-long-way-to-linux/)), and now I run a small open source Tibia server on my laptop for my boys, just on our home network. When they play, their computers connect to my laptop, and my laptop serves them the game.

**Think of it like:** a waiter in a restaurant. A waiter isn't a special kind of person, it's a job someone is doing. A server is a computer doing the job of serving something to others.

## 5. The cloud

**What I thought:** something mystical, up there and out there, everywhere and nowhere.

**What it actually is:** servers in someone else's building, usually huge data centres, that you use over the internet. When your photos "go to the cloud", they're copied to a company's servers. The official definition from the US standards body NIST describes cloud computing as on-demand access, over a network, to a shared pool of computing resources like servers, storage and apps ([NIST SP 800-145](https://csrc.nist.gov/pubs/sp/800/145/final)). There's a popular saying among tech people that puts it more simply: the cloud is just someone else's computer.

**Think of it like:** renting instead of owning. Instead of buying and looking after your own server, you rent space on someone else's and pay for what you use.

I went deeper into the different kinds of cloud service in [The Cloud Is Just Someone Else's Computer](/posts/cloud-concepts/), part of my Network+ series.

## 6. IP address

**What I thought:** I knew every computer had one and that it was some kind of ID. That was as far as it went.

**What it actually is:** the address that lets data find its way to a device on a network. What I didn't know until Network+ is that you have two kinds doing different jobs. Your **private address** is the one your router gives each device inside your home, from ranges set aside for local networks (like addresses starting `192.168`). Your **public address** is the one the rest of the internet sees, shared by your whole home. Your router swaps between the two.

**Think of it like:** a block of flats. The building has one street address that the postman uses (public), and each flat inside has its own number (private).

You can find both of yours in about two minutes with [experiment 2 in Five Tech Experiments to Try Tonight](/posts/five-tech-experiments-to-try-tonight/#2-find-your-ip-address-you-have-two). For the full story, see [IPv4 Addressing](/posts/ipv4-addressing/).

## 7. DNS

**What I thought:** I didn't really have a picture of it at all.

**What it actually is:** the Domain Name System, the internet's address book. Computers connect to each other using IP addresses, which are just numbers. DNS turns the names you can remember, like `wikipedia.org`, into the IP address your device actually connects to.

**Think of it like:** the Yellow Pages, or the contacts on your phone. You look up a name, and you get the number to call.

You can see DNS at work in the first line of a `ping`. When I pinged `wikipedia.org` in the [experiments post](/posts/five-tech-experiments-to-try-tonight/#1-ping-a-website), the first thing it printed was the number that name points to: `208.80.154.224`. My post [The Beauty of DNS](/posts/the-beauty-of-dns/) goes further.

## 8. Ports and protocols

**What I thought:** I always got my wires crossed with these two, and I wasn't sure they were even different things.

**What they actually are:** two parts of how computers talk. If the IP address gets your data to the right building, the **port** gets it to the right room. A port is a number that says which service on that computer the data is for: 443 for secure web pages, 22 for SSH, and so on. A **protocol** is the set of rules for the conversation once you're through the door: who speaks first, what format things are sent in, and what happens if something goes missing. HTTPS is the protocol for secure web pages. **TCP** and **UDP**, the ones I'd heard of first, are protocols too, working underneath it.

What made it make sense for me was realising that for anything to talk, it needs an address and a door to knock on. When your browser asks a web server for a page, it goes to the server's address and knocks on port 443, because that's where the web pages are handed out.

**Think of it like:** a phone call to a big office. The phone number gets you to the building (IP address), the extension gets you to the right desk (port), and the protocol is the polite back-and-forth of the call itself: hello, the question, the answer, goodbye.

For more, see [The Network Ports Worth Memorising](/posts/network-ports-worth-memorising/) and [TCP/IP — The Acronym I Ignored](/posts/tcp-ip-the-acronym-i-ignored/).

## 9. Router vs modem

**What I thought:** they were the same thing.

**What they actually are:** two different jobs that often live in the same box.

- The **modem** is the translator. It turns the signal coming down the line from your internet provider (a cable, a phone line or fibre) into data your home network can use, and back again on the way out.
- The **router** runs your home network. It gives each device its private IP address, and directs traffic between your devices and the internet, so the right data gets to the right device.

The diagram shows how they fit together: every device talks to the router, the router talks to the modem, and the modem talks to your internet provider.

{{< mermaid >}}
graph TD
    A["Laptop"] --> R["Router<br/>runs your home network"]
    B["Phone"] --> R
    C["Games console"] --> R
    R --> M["Modem<br/>translates the provider's signal"]
    M --> P["Your internet provider"]
    P --> I["The internet"]
{{< /mermaid >}}

**Think of it like:** a house's front door and its hallway. The modem is the front door, the one way in and out to the outside world. The router is the hallway that gets everyone to the right room.

> [!NOTE]
> The box your internet provider gave you is probably both. Most home boxes combine the modem, router, Wi-Fi and a firewall in one unit, which is a big part of why the two words get mixed up. I wrote about the devices inside that box in [From Router to Reverse Proxy](/posts/network-appliances/).

## 10. Bandwidth

**What I thought:** it kept tripping me up. Was it speed? Time? Something to do with my internet package?

**What it actually is:** the most data a connection can carry each second, its capacity. It's measured in megabits per second (Mbps), and it's the number your internet plan is sold on. If your plan says 500 Mbps, that's your bandwidth. It isn't quite the same as how fast things *feel*, though. That also depends on **latency**, the delay for data to get there and back, which is exactly what the `ping` command measures.

**Think of it like:** a motorway. Bandwidth is how many lanes there are, so how many cars can travel at once. Latency is how long the journey takes. A wide motorway helps when the whole family is streaming at once, but it doesn't make the drive any shorter.

I worked through bandwidth, latency and the rest in [Why the Wi-Fi Drops Near the Warehouse Doors](/posts/recognising-performance-issues/).

## What helped the words make sense

Most of these didn't make sense from reading alone. They made sense when I used them: building this website, running a game server for the boys, learning containers, and writing up my Network+ posts. YouTube videos and theory filled the gaps. For me it's very much use it or lose it: if I learn something one day and never do anything with it, it's gone a few weeks later. So if a word isn't sinking in, try doing something small with it, like running a command or setting something up in a virtual machine. It's the hands-on part that makes the theory stick.

## Where to go next

If you'd like to try a few of these words out for yourself:

{{< article link="/posts/five-tech-experiments-to-try-tonight/" showSummary=true compactSummary=true >}}

For the Linux words (kernel, distro, desktop and friends):

{{< article link="/posts/kernel-distro-desktop-linux-words/" showSummary=true compactSummary=true >}}

And for going further:

- The [Glossary](/glossary/) has plain-English explanations of these words and dozens more.
- [Professor Messer](https://www.professormesser.com/) has free video courses for CompTIA A+ and Network+, which go into these words in much more depth.
- The FCC's [Broadband Speed Guide](https://www.fcc.gov/consumers/guides/broadband-speed-guide) shows roughly how much bandwidth everyday things like video calls and streaming need.

Spotted a mistake or have a question? Leave a comment below or email me.