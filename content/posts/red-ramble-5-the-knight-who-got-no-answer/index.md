---
title: "Red Ramble #5: The Knight Who Got No Answer"
date: 2027-01-01
draft: false
description: "A character in the game I play with my kids stopped talking, so I went looking for the reason, and the fix ended up in the real project."
series: ["Red Ramble"]
series_order: 5
tags: ["open-source", "troubleshooting", "personal"]
---

{{< lead >}}
What can you do when the game you're playing with your kids has a bug in it?
{{< /lead >}}

I run a small [server](/glossary/#server) at home so my kids and I can play Tibia, the online game I grew up on. I'd just discovered that one config file controls how fast you level up and how much loot you find. So I turned things up, helped my sons make new characters, and we started again from level 1 to test it out.

> [!NOTE]
> **New to all this?**
>
> - **[Tibia](https://www.tibia.com/)** is an online fantasy game with pixel graphics, made by a German company called CipSoft. You explore, fight monsters and go on quests alongside other players, and it's free to start.
> - **Open Tibia** is the name for community projects that let people run their own servers based on the game. They're made by fans, not by CipSoft. The one I use is [Canary](https://github.com/opentibiabr/canary).

At level 8 you pick your vocation, which is what kind of fighter you'll be. One son picked sorcerer and was soon headed for the boat to the mainland. The other called me over to say something wasn't working.

He wanted to be a knight. The character who gives you your vocation is called Oressa, and when he said "knight" to her, nothing happened. I tried clicking the word and I tried typing it, to no avail.

That's the annoying part. I just want to have fun and play with my kids, and young kids just want to play the game.

## Looking inside

The sorcerer worked and the knight didn't, so I knew something had to be wrong with the knight part. Canary is [open source](/glossary/#open-source), so I could go and look.

Its characters are written in Lua, a small programming language I'm only beginning to learn. I used Claude to help me find the right file, and it spotted the problem: three lines were in the wrong place, so the game never got to her answer about knights.

I sat with it for a while, going over it until I understood why moving those three lines would fix it. Then I made a test character, gave it enough levels to reach 8, and went to see Oressa. This time it worked, and I was teleported to the right room.

## Sending it back

If it was broken for us, it was broken for anyone else running the same version. So I opened a [pull request](/glossary/#pull-request), and it was [merged within hours](https://github.com/opentibiabr/canary/pull/4280) with the comment "Good catch, thanks!"

{{< figure src="merged-pr.png" alt="My pull request number 4280 on the opentibiabr/canary repository on GitHub, titled fix: restore Oressa's knight dialogue and marked Merged. A maintainer's comment starts Good catch, thanks! My reply says it's awesome playing Open Tibia with my son and fixing code on the game of my youth" caption="Three lines moved, and knights can be knights again." >}}

I'd [fixed a typo in some docs](/posts/red-ramble-3-one-word-fix/) before, but this was the first time I'd fixed code in someone else's project. It was exciting, and it's made me want to keep playing, find more bugs and learn more Lua, so I can make our own fun changes to the game.

## Fresh eyes

Tibia took up a lot of my spare time for at least ten years. I met brilliant people, learned about different cultures, and there was a lot of camaraderie. I played on "OTs" too, and never knew what the letters meant. It was only after learning about open source in the last couple of years that I realised OT just stood for Open Tibia.

Tibia turns 30 this month. It's awesome to explore it again with fresh eyes, next to my kids, as part of a community of tinkerers who still love it.

What would you fix in a game you love?

Spotted a mistake or have a question? Leave a comment below or email me.

