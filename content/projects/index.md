---
title: "Projects"
date: 2026-05-19
draft: false
description: "The repos behind this site: the site itself, dotfiles, Python and Bash scripts, and the services I self-host."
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
This page collects the projects I am building and learning from. Each one started as something I wanted to understand by doing, and most of them taught me more by breaking than by working. It grows as I do.
{{< /lead >}}

## <span class="px">This</span> Site {{< icon "px-tools" >}} {#this-site}

### fionnlinux.com

This site itself. Built with Hugo static site generator and the Blowfish theme, source mirrored on GitHub and Codeberg, deployed automatically via GitHub Actions to GitHub Pages.

**Stack:** Hugo, Blowfish, GitHub Actions, GitHub Pages

{{< cta url="https://github.com/fionnlinux/fionnlinux.com" label="GitHub" >}} {{< cta url="https://codeberg.org/fionnlinux/fionnlinux.com" label="Codeberg" style="outline" >}}

## Scripts {{< icon "px-ampersand" >}}<span class="sr-only">and</span> Config {{< icon "px-git-branch" >}} {#scripts-and-config}

### dotfiles

My personal dotfiles, version controlled and publicly mirrored on GitHub and Codeberg. The goal is a reproducible environment, so a fresh Fedora or AlmaLinux machine can be brought close to my setup from a single clone. Documents how I work, how my tools are configured, and evolves alongside my Linux learning.

**Stack:** Vim, Bash, Git

{{< cta url="https://github.com/fionnlinux/dotfiles" label="GitHub" >}} {{< cta url="https://codeberg.org/fionnlinux/dotfiles" label="Codeberg" style="outline" >}}

### python-projects

A collection of Python projects written while learning to program. Started small and building towards scripting and automation. First project written with my son.

**Stack:** Python 3

{{< cta url="https://github.com/fionnlinux/python-projects" label="GitHub" >}} {{< cta url="https://codeberg.org/fionnlinux/python-projects" label="Codeberg" style="outline" >}}

### bash-toolkit

A collection of Bash scripts for Linux administration and automation, built on Fedora Linux. Scripts are written to be readable and well commented. It grows as I learn, and the Bash scripts from my Linux Essentials posts will land here.

**Stack:** Bash, Linux, GNU coreutils

{{< cta url="https://github.com/fionnlinux/bash-toolkit" label="GitHub" >}} {{< cta url="https://codeberg.org/fionnlinux/bash-toolkit" label="Codeberg" style="outline" >}}

## <span class="px">Home</span> Services {{< icon "px-test-tube" >}} {#home-services}

### homelab-services

A few services I run in Podman containers on my laptop, mostly to learn how containers, systemd and SELinux fit together. Right now that's AdGuard Home for blocking ads and trackers, and Ollama for trying out local AI models now and then.

The READMEs are my notes on what went wrong along the way and how I got it working.

**Stack:** Podman, Quadlet, systemd, SELinux

{{< cta url="https://github.com/fionnlinux/homelab-services" label="GitHub" >}} {{< cta url="https://codeberg.org/fionnlinux/homelab-services" label="Codeberg" style="outline" >}}

## Get in Touch

Spotted a bug, got an idea for one of these, or tried something similar yourself? I'd like to hear about it.

{{< cta url="mailto:contact@mail.fionnlinux.com" label="Email me" style="outline" >}}