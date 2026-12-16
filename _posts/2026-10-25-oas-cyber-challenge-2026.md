---
title: "Competing Solo in the OAS Cyber Challenge México 2026"
description: "Competing alone against teams in a 24-hour CTF: setup, strategy, hints and what I learned going from 6 to 9 solved challenges."
date: 2026-10-25 09:00:00 -0700
categories: [CTF, OAS Cyber Challenge 2026]
tags: [ctf, oas, oea, hackrocks, experience]
---

> The competition rules don't allow sharing challenge solutions, so this post covers the setup, the strategy and what I learned, not how any specific challenge was solved.
{: .prompt-info }

## Result

The OAS Cyber Challenge México 2026 (OEA in Spanish) is a cybersecurity exercise organized by the **Organization of American States (OAS)** and **hackrocks**, with Mexico's Ministry of Foreign Affairs (SRE), the Digital Transformation and Telecommunications Agency and Citi Foundation. It took place on October 25, 2026.

I solved all 9 challenges and finished 6th in the global individual ranking with 472 points. My one-person team, axSHE, placed 11th overall against teams of up to three.

![Final ranking: 6th global, 472 points, 9 challenges completed](/assets/img/posts/oas-cyber-challenge-2026/01-ranking.png)

![Certificate of participation](/assets/img/posts/oas-cyber-challenge-2026/03-certificate.png)

## Background

In 2025 I found out about SheSecures México through Instagram, a CTF for women also organized by the OAS and hackrocks. Back then I had no real cybersecurity background beyond some videos I watched a few days before the event. I competed alone, solved 6 challenges and was the top-ranked individual player, which surprised me more than anyone.

This year the OAS Cyber Challenge was open to everyone, not only women, and I wanted to see if my performance would change much against a bigger field. I honestly thought it would go badly. One year isn't a lot of time, most people compete in teams, and I study Software Engineering while working part time. Cybersecurity isn't offered as a degree where I live, so I chose Software Engineering because it gives me a practical understanding of how a lot of things work: networks, web development, apps. Everything security specific I've learned has been on my own time, and I do it because I enjoy it.

I lean toward blue team work and investigation. I've always liked puzzles, and solving a CTF challenge scratches the same itch.

## Setup

I decided to compete from my own laptop running Arch Linux instead of using a Kali VM, so nothing would slow me down. The laptop isn't in great shape: the screen won't stay up unless I hold it, and the built-in keyboard doesn't work, so I use it with an external monitor and peripherals. The hardware is still decent, it just can't handle Windows and all its bloat anymore (no offense, Microsoft). The Kali VM stayed as plan B in case something broke.

I installed everything I thought I might need: Burp Suite, ffuf, Ghidra, Wireshark, John the Ripper, hashcat, pwntools and a few others. Halfway through, an update broke the graphical environment and the screen froze completely. Keyboard and mouse stopped responding, a few hours before the competition. I forced a reboot, it came back up, I rebuilt what had broken and went back to installing.

Lesson learned: don't update the whole system days before an event.

## Strategy

Competing alone, I couldn't split categories with anyone. The challenges covered forensics, cryptography, web, reversing, pwn, exploitation and one on artificial intelligence.

![The 9 challenges by category and difficulty](/assets/img/posts/oas-cyber-challenge-2026/02-challenges.png)

The AI one was the one I was most curious about. I work with AI agents, and I'm really interested in the security side of LLM tools: right now they're an attack surface and also a tool for attacking, and that overlap is still very new.

In 2025 I left the hardest challenges for the end and ran out of time on one I was very close to solving. To avoid repeating that, the plan this time was:

1. Go through all the challenges first.
2. Work from lowest to highest points.
3. Set a time limit for each one. If I got stuck, move to the next one instead of getting tangled up, and come back later with fresh ideas.

## During the event

The event lasted 24 hours. Some challenges came out quickly and others kept me going in circles for hours without progress. There were points where I was completely drained.

The one that gave me the hardest time was a web challenge. I left it, worked on others, and came back to it because I couldn't let it go. I had sworn I wouldn't use hints and ended up using all three. I made a lot of attempts that went nowhere, to the point of thinking I was done. In the end it wasn't solved by any of the tools I had installed, but by a small script I wrote myself.

Another one felt really heavy, so I looked for anything similar documented elsewhere. I found an old challenge from a different competition that was very close to it and took the idea from there. I couldn't reuse it as is, because mine was set up differently, but it helped me change my approach instead of testing things blindly. Looking up similar cases that are already documented is part of the work too.

Some other things I noticed:

- **Hints.** Last year I didn't use any because they take away points. This year, after trying for a reasonable amount of time, I preferred to use a hint and keep moving rather than stay stuck. If I hadn't, or if I'd waited too long, I would have finished fewer challenges. I ended up finishing everything with hours to spare, so maybe I could have solved some of them without hints. But I had work the next day, so no thanks.
- **Python and netcat.** I installed a lot of tools, and the ones I used the most were Python and netcat. Several times the answer came from writing a short script to test combinations the tools weren't trying.
- **Flag formats.** In 2025 I had the right answer to one challenge, but it was never accepted because I assumed every flag followed the same format and kept trying to adapt it to that format. I went looking for something else when I already had it.
- **Using AI for the AI challenge.** If you try to use an AI assistant to help with the AI challenge, it reads the request to build a script or payload as a threat, refuses, flags the conversation and starts adding guardrails. Ask me how I know.

## Takeaways

- Setting a time limit for each challenge works, even when it's hard to let one go.
- Being able to write quick scripts is sometimes worth more than having a lot of tools. Tools still save a lot of manual work, but they don't cover every case.
- Hints aren't giving up. Used carefully and at the right time, they're one more resource. Without them I would have solved fewer challenges, not more.
- Researching documented cases is part of solving, even when they don't fit exactly.
- Get the environment ready early. Mine almost cost me the start of the competition.

I didn't reach the top 3, but last year I solved 6 challenges and this year all 9, competing alone against teams. Personally, I count that as real progress.
