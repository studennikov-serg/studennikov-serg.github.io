---
layout: page
title: About
permalink: /about/
---

I am a software engineer with a reverse-engineering background. I track malware campaigns that reach
developers through fake GitHub repositories, and I publish what I find.

**How the work is done.**
- Samples come from public sources (MalwareBazaar). They are never run on Windows. The script layer is
  emulated in an isolated virtual machine with no network access, and command-and-control servers are
  never contacted.
- New command-and-control addresses go to [ThreatFox](https://threatfox.abuse.ch/) under the account
  `Serge_stu`, and to the open tracker.
- Much of the tooling and analysis is done with an AI agent (Claude). I review the results and take
  responsibility for every claim published here.

**Open data.** [smartloader-c2-tracker](https://github.com/studennikov-serg/smartloader-c2-tracker):
current SmartLoader C2 addresses, the Polygon contracts the loader reads, and every analysed sample.
It updates automatically, every 15 minutes.

**Contact.** Open an issue in the [tracker repository](https://github.com/studennikov-serg/smartloader-c2-tracker/issues).
