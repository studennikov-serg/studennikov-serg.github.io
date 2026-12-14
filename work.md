---
layout: page
title: Work with me
permalink: /work/
description: "Malware analysis and reverse engineering: C2 extraction from Windows stealers and loaders. Open to contract and full-time remote work."
---

Software engineer with a reverse-engineering background. I build tools that extract command-and-control (C2) addresses from current Windows stealers and loaders, and I publish the results. Open to contract and full-time remote work.

## Selected work

**1. SmartLoader C2 tracking.** SmartLoader spreads through fake GitHub repositories and keeps a C2 address in a Polygon smart contract.
- Emulated the obfuscated Lua stage, with no network access, and read the hardcoded C2 from 820 of 838 samples: 63 distinct addresses.
- Measured how long ThreatFox took to list new addresses: from 13 to 445 hours for the five listed while still current.
- Built a public tracker that checks the contracts every 10 minutes.
- derp.ca, which first mapped the campaign in detail, [updated its report](https://www.derp.ca/research/fakegit-luajit-github-campaign/) on 13 December 2026 with these findings and links to the tracker and article.
- [Article](https://studennikov-serg.github.io/2026/12/13/smartloader-onchain-c2.html) · [Tracker](https://github.com/studennikov-serg/smartloader-c2-tracker)

**2. speakeasy-threads.** An add-on that gives Mandiant's Speakeasy emulator cooperative threads, so Windows malware packed with Go loaders runs further.
- On 97 recent StealC and Vidar samples, those revealing a network address rose from 49 to 73.
- [Code, MIT](https://github.com/studennikov-serg/speakeasy-threads) · [Articles](https://studennikov-serg.github.io)

**3. funcstrings.** A tool that reads the encrypted strings of an unpacked Windows program without knowing the cipher: it runs each function of the program in a CPU emulator.
- In its release check it found a StealC server address in a sample where my other methods found none. ThreatFox already listed that address, which confirms the result.
- [Code, MIT](https://github.com/studennikov-serg/funcstrings)

**4. C2 extraction from StealC and Vidar (pipeline, not released).** A pipeline of emulation, rebuilding of unpacked files, string decryption, and static unpacking of AutoIt, .NET and Go loaders.
- On 401 samples, 366 gave an address, including public pages that Vidar uses to find its server: Vidar 188 of 201, StealC 178 of 200. A few needed a manual run. [Article](https://studennikov-serg.github.io/2026/12/14/silent-stealc-vidar-samples.html)
- Servers found in fresh samples go to ThreatFox automatically when two independent methods agree.

**Contribution to public data.** 35 C2 entries on ThreatFox, account `Serge_stu`.

## What I can do for a team
- Extract configurations and C2 addresses from Windows malware, and automate it for a family or a sample feed.
- Extend emulators when a sample stops early.
- Build isolated analysis pipelines with regression tests on samples with known answers.
- Write up findings with their limits stated.

## How I work
Samples stay in an isolated virtual machine. They are studied by static analysis and emulation without network access, and C2 servers are never contacted. Much of the code and analysis is produced with an AI agent (Claude). I direct the work, review the results and answer for every published claim.

**Contact:** [studennikov.sergey.26@gmail.com](mailto:studennikov.sergey.26@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sergey-studennikov-7b948a184/) · [GitHub](https://github.com/studennikov-serg)
