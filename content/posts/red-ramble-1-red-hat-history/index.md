---
title: "Red Ramble #1: How a Small Linux Company Became an Enterprise Giant"
date: 2026-12-14T00:00:00-05:00
draft: false
description: "From Linux CDs sold out of a catalogue to RHEL, Fedora, CentOS, IBM, AlmaLinux and Rocky Linux: a short history of the Red Hat family of Linux, and why it split the way it did."
tags: ["linux", "open-source"]
series: ["Red Ramble"]
series_order: 1
showTableOfContents: true
showReadingTime: true
showDate: true
showAuthor: true
showComments: true
---

{{< lead >}}
How did one person's Linux CDs turn into an enterprise giant, with a whole family of distros growing up around it?
{{< /lead >}}

Welcome to Red Ramble, a weekly ramble about the Fedora and RHEL family of Linux. Posts #1 to #10 build up the basics in order, starting with how the family began. After that, it gets looser: commands, news and whatever I've been poking at that week.

## Why this family

When I started looking for "the perfect Linux computer", one of the first things I learned was that Linux isn't a computer, or even a whole operating system. It's the [kernel underneath a distro](/posts/kernel-distro-desktop-linux-words/), and most distros come from a few big families, with Debian (and Ubuntu, built on it) on one side and Red Hat on the other.

When I looked into what to study, one thing kept coming up: Red Hat's exams are hands-on, with no hiding behind multiple choice. So I picked Fedora for my laptop, hoping some of the Red Hat way of doing things would rub off on me before I ever sat an exam.

What keeps me here is the mix. Fedora is cutting edge and great for tinkering. AlmaLinux is stable enough for servers at home one day. There's a structured certification path to work through. And the family keeps pushing forward with things like SELinux, atomic desktops such as Fedora Silverblue, and bootc. To understand how all those pieces fit together, it helps to know where they came from.

## How it happened

{{< timeline >}}

{{< timelineItem icon="terminal" header="Red Hat Linux" badge="1994–1995" >}}
Marc Ewing was building his own Linux distribution and selling it on CDs. Bob Young ran a computer supplies catalogue and kept selling out of Ewing's CDs, so the two joined forces, and Red Hat Software was born in 1995. The name comes from a red Cornell lacrosse cap Ewing wore in his college computer lab.
{{< /timelineItem >}}

{{< timelineItem icon="server" header="The first enterprise release" badge="2002" >}}
Red Hat released Red Hat Linux Advanced Server, later renamed Red Hat Enterprise Linux (RHEL), on 23 March 2002. It started at version 2.1, because 1.0 releases were seen as risky. RHEL became the company's flagship product.
{{< /timelineItem >}}

{{< timelineItem icon="layers" header="Fedora" badge="2003" >}}
Red Hat stopped making Red Hat Linux and split it in two: RHEL for businesses, and the Fedora Project for the community. Fedora Core 1 came out on 6 November 2003. Fedora is where new ideas get tried first, before some of them reach RHEL.
{{< /timelineItem >}}

{{< timelineItem icon="git-branch" header="CentOS" badge="2004 and 2014" >}}
CentOS first appeared in 2004, built from RHEL's published source code: RHEL without the logos and without a support contract, free for anyone. In January 2014, CentOS joined forces with Red Hat, with some of its core team taking up jobs there.
{{< /timelineItem >}}

{{< timelineItem icon="link" header="IBM" badge="2019" >}}
On 9 July 2019, IBM completed its purchase of Red Hat for about $34 billion. IBM said Red Hat would keep its headquarters, its brands and its independence as a separate unit.
{{< /timelineItem >}}

{{< timelineItem icon="git-branch" header="CentOS Stream" badge="2020" >}}
On 8 December 2020, the CentOS Project announced it was shifting its focus from CentOS Linux to CentOS Stream, which tracks just ahead of RHEL rather than just behind it. CentOS Linux 8 updates ended on 31 December 2021, much earlier than many users had planned for.
{{< /timelineItem >}}

{{< timelineItem icon="star" header="AlmaLinux and Rocky Linux" badge="2021" >}}
Two new free rebuilds of RHEL stepped in. AlmaLinux, started by CloudLinux and now run by the non-profit AlmaLinux OS Foundation, had its first stable release on 30 March 2021. Rocky Linux, founded by CentOS co-founder Gregory Kurtzer, followed with its first stable release on 21 June 2021.
{{< /timelineItem >}}

{{< timelineItem icon="code" header="The source code change" badge="2023" >}}
On 21 June 2023, Red Hat announced that CentOS Stream would be the only public home for RHEL-related source code, with RHEL's own sources available to customers and partners through Red Hat's portal.
{{< /timelineItem >}}

{{< /timeline >}}

## Why the family split

That last change is where the divide comes from, so here's how each side explained it.

Red Hat's view, from a follow-up post by Mike McGrath, who leads RHEL development: Red Hat once valued rebuilders like CentOS and made its sources easy to rebuild, but now sees no value in rebuilds of RHEL and no obligation to make their work easier. He also pointed out that Red Hat contributes its fixes upstream and offers free RHEL subscriptions for developers.

The rebuilders chose different paths. Rocky Linux said it would stay bug-for-bug compatible with RHEL by gathering source code from other places, including CentOS Stream and the original upstream projects. AlmaLinux decided in July 2023 to aim for ABI compatibility instead, meaning software built for RHEL should still run the same on AlmaLinux, even if the two aren't identical.

Where do I stand? My heart is with AlmaLinux and the idea that open source should stay open. But I can't pretend Red Hat hasn't been good for Linux. When Red Hat fixes a bug or writes a feature, it says it contributes that code upstream, so the work ends up in other distros too, not just its own. It's a bit of a catch-22: the company that makes the family possible is also the one that decides how open the top of it stays.

## Free resources

All checked in December 2026:

- [Red Hat's own history page](https://www.redhat.com/en/about/brand/standards/history)
- [RHELvolution: a brief history of RHEL releases](https://www.redhat.com/en/blog/rhelvolution-brief-history-red-hat-enterprise-linux-releases-early-days-rhel-5), from Red Hat's blog
- [Celebrate fifteen years of Fedora](https://fedoramagazine.org/celebrate-fifteen-years-fedora/), from Fedora Magazine
- [CentOS Project shifts focus to CentOS Stream](https://blog.centos.org/2020/12/future-is-centos-stream/), the 2020 announcement
- [Furthering the evolution of CentOS Stream](https://www.redhat.com/en/blog/furthering-evolution-centos-stream), Red Hat's 2023 announcement
- [Keeping Open Source Open](https://rockylinux.org/news/keeping-open-source-open), Rocky Linux's response
- [The Future of AlmaLinux is Bright](https://almalinux.org/blog/future-of-almalinux/), AlmaLinux's response

Next time in Red Ramble #2: how Fedora, CentOS Stream, RHEL, AlmaLinux, Rocky and Universal Blue fit together today.

Spotted a mistake or have a question? Leave a comment below or email me.