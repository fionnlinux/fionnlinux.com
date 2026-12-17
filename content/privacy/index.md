---
title: "Privacy"
date: 2026-12-14
draft: false
description: "What this site collects and what it doesn't: no cookies, no ads, no tracking across sites. What each service behind fionnlinux.com can see."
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
The short version: no cookies, no ads, nothing that follows you around the web, and nothing sold. Below is what each service behind this site can see, as of December 2026.
{{< /lead >}}

I care about privacy, so I'd rather tell you exactly what happens when you visit than hide it in legal wording. This site is a set of static pages. There are no accounts, no forms and no newsletter, so there's very little to collect in the first place.

## What This Site Doesn't Do

- It doesn't set cookies.
- It doesn't show ads.
- It doesn't use Google Analytics, Facebook pixels or anything that tracks you from site to site.
- It doesn't sell or share anything about you.
- It doesn't load fonts or scripts from Google. Both fonts are stored on this site.

## Hosting: GitHub Pages

The site's files are stored and served by GitHub Pages. GitHub says that when a Pages site is visited, the visitor's IP address is logged and stored for security purposes. I can't see those logs.

[GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

## Domain and Security: Cloudflare

Cloudflare sits in front of the site. It speeds up loading and blocks attacks, such as bots probing for weaknesses. Because every visit passes through it, Cloudflare handles your IP address and the page you asked for. For normal visits, I only see totals, such as how many visits came from which country. For requests Cloudflare blocks as attacks, its dashboard shows me the IP address and the page requested, for a short time. Cloudflare's bot-blocking feature that sets a cookie is turned off on this site.

[Cloudflare's Privacy Policy](https://www.cloudflare.com/privacypolicy/)

## Visitor Counts: Umami

I use Umami Cloud to see which posts people read. It records page views, where visitors came from (for example, a search engine), browser, operating system, device type and rough location, such as the country. It doesn't use cookies and doesn't follow you to other sites. I only see totals, never individual people. If your browser sends a Do Not Track signal, Umami doesn't count your visit.

[What Umami collects, from its own FAQ](https://docs.umami.is/docs/faq)

## Comments: Giscus

Posts have a comments section powered by Giscus, which stores comments in GitHub Discussions. It only loads on posts, not on pages like this one.

- **Reading comments** needs nothing from you. Giscus says it doesn't collect any data.
- **Leaving a comment** means signing in with your GitHub account. Giscus then keeps an encrypted sign-in token in your browser's local storage, so you stay signed in. Your comment is posted publicly on GitHub under your GitHub name, and GitHub's privacy statement applies to it.

If you'd rather not sign in, you can email me instead.

[Giscus's Privacy Policy](https://github.com/giscus/giscus/blob/main/PRIVACY-POLICY.md)

## Email

If you email me, I see your email address and whatever you write. I only use it to reply to you, and I never add anyone to a mailing list.

## Links to Other Sites

Posts link to lots of other sites, such as documentation and free courses. Once you follow a link, that site's own privacy policy applies.

## Changes

If anything here changes, such as adding or removing a service, I'll update this page and its date.

## Questions

If you have a question about any of this, or spot something I've got wrong, I'd like to hear it.

{{< cta url="mailto:contact@mail.fionnlinux.com" label="Email me" style="outline" >}}