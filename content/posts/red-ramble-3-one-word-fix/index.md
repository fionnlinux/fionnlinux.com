---
title: "Red Ramble #3: A One-Word Fix and Four Letters I Had to Look Up"
date: 2026-12-23
draft: false
description: "How reading AerynOS's docs before trying it led to a one-word fix, a nervous pull request, and a reply in tech shorthand I had to look up."
series: ["Red Ramble"]
series_order: 3
tags: ["open-source", "linux", "personal"]
---

{{< lead >}}
What's it actually like to send a fix to an open source project when you're new to all this?
{{< /lead >}}

It started with curiosity about [immutable](/glossary/#immutable) Linux. I'd tried Fedora Silverblue and Kinoite, where the core of the system can't be changed while it's running, and updates go on as one piece that can be rolled back if something goes wrong. I wanted to see what other people were doing with the idea. That's how I found [AerynOS](https://aerynos.com/).

AerynOS does things its own way. It's an [atomic](/glossary/#atomic) [distro](/glossary/#distribution-distro), and the team builds its own tools for the core jobs, like its [package manager](/glossary/#package-manager), moss. I liked the whole philosophy behind it, so before trying it in a [virtual machine](/glossary/#virtual-machine-vm), I sat down and read through their documentation.

## The typo

In the packaging docs, a note about turning on their testing [repository](/glossary/#repository-repo) said "ensure you volatile repository", where it should have said "your". One missing letter.

Fixing it seemed too easy, almost too small to count, and I kept wondering if I'd missed something obvious. I didn't want to get the process wrong on someone else's project.

So I read the project's README first (the file that explains what a project is and how to help), then made my own copy of the docs on GitHub (a [fork](/glossary/#fork)), changed the one word, and opened a [pull request](/glossary/#pull-request): a request asking the maintainers to pull my change into their version. I wrote the commit message in their style, "packaging: Fix typo in building and testing packages note". A bot asked me to sign their contributor licence agreement, a short agreement that lets the project use my change, and then I waited.

{{< figure src="merged-pr.png" alt="My pull request number 146 on the aerynOS/dotcom repository on GitHub, marked Merged, showing my one-line description, the signed contributor licence agreement and a maintainer's approval with the comment LGTM" caption="Pull request #146: one word changed, one approval, merged." >}}

## LGTM

A maintainer approved it with a four-letter comment: "LGTM". I had no clue what it meant, so I searched for it. It stands for "looks good to me", and it turns out it's a common shorthand in code reviews, on GitHub and across open source projects in general. It was [merged the same day](https://github.com/aerynOS/dotcom/pull/146).

GitHub also gave me a badge for it, Pull Shark, for having pull requests merged. Its history said "2nd pull request merged", which puzzled me until I remembered my first: back in July, I added fionnlinux.com to the [showcase on the Blowfish theme's website](https://blowfish.page/users/). That felt more like joining in than contributing, so this is the first time I've fixed something in someone else's project.

{{< figure src="pull-shark.png" alt="GitHub's Pull Shark achievement for fionnlinux, a cartoon shark holding a pull request, unlocked on 18 December, with aerynOS/dotcom number 146 listed as the second pull request merged" caption="The Pull Shark badge, and the reminder that this wasn't my first." >}}

## What surprised me

Mostly, how easy it was. And how much open source projects need that isn't writing code: docs to tidy, things to test, images and videos to make. Big projects or small ones, there's a way in for almost anyone, and a one-word fix is as good a place to start as any.

Next, I'd like to learn how AerynOS packages are made, and maybe help with package updates one day.

It's made me keen to do more, get stuck in and keep learning.

Spotted a mistake or have a question? Leave a comment below or email me.