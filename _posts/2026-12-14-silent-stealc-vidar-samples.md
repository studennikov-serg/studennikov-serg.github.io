---
layout: post
title: "Why StealC and Vidar samples stay silent in an emulator, and how to make them give up their C2"
date: 2026-12-14 02:00:00 +0000
description: "75 of 401 StealC and Vidar samples gave no address in our emulation pipeline. Here are the reasons, what opened 40 of them, and a shortcut for memory dumps that still hold the decrypted configuration."
---

**TL;DR**
- We run StealC and Vidar samples from MalwareBazaar through an offline pipeline: CPU emulation, then string decryption. Nothing is executed on a real Windows system, and no C2 server is contacted.
- 75 of 401 samples gave no address. After sorting them by the reason, we opened 40 more. The total is now 366 of 401.
- Five obstacles explain 39 of the 40: a .NET bitmap crypter, Go loaders, damaged files, a search for system DLLs in memory, and self-extracting archives.
- Separately, some files on YARAify that match Vidar rules are memory dumps with the decrypted configuration in plain text after the last PE section. No decryption is needed.

"An address" here means a C2 server or a public Telegram or Steam page that Vidar reads to find its server.

## What stopped the samples

**1. A .NET crypter with pictures (14 samples).** A small bitmap holds the second-stage DLL in its colour channels. A large PNG holds the third stage, hidden behind a repeating key, with a useless margin 177 pixels wide on the right and at the bottom. The last layer is native StealC in a byte array. The keys can be recovered from bytes of the PE header that are known in advance, so the whole chain can be unpacked statically. Example: `018cff3b8d3d9ecd0cdff35222c83d0859933652f5b368246a8641d96fa7154c`

**2. Go loaders (14 samples).** The emulator (Speakeasy) got stuck in the Go scheduler. Eight times more run time did not help. What helped was not running the program at all. The loader copies one large encrypted block to the stack with `rep movsq` and then decrypts it in the same function. We emulate only that part in Unicorn, starting just before the copy, and replace Go's memory allocation functions with stubs found through the Go function table. It takes about five seconds per file, and there is no need to identify the cipher or the key. Example: `a1e17215620c5d6344e4708cade11bcc22581d5a023d053d6622c6b9801c8717`

**3. Damaged files (4 samples).** Bytes are missing from the header, so PE parsers refuse the file. StealC's RC4 string table does not need a header: we search the raw bytes for it.

**4. Looking for DLLs in memory (2 of 4 samples opened).** The loader reads memory from `0x7ff800000000` in steps of 64 KB until it finds a system DLL. In the emulator the DLLs sat elsewhere, so the search never ended. Placing them at addresses realistic for 64-bit Windows was enough for two samples. The other two still run out of time. Example: `30f84f378656c7025317fc996e1455d6d083c2364b99f371ae2022c0b115fb50`

**5. Self-extracting archives (5 samples).** The archive carries several programs and DLLs, and only one of them gives an address. In one case that program was itself a self-extracting archive. Each file has to be taken out and treated as a sample of its own.

One more sample simply needed more time: about 12 minutes instead of one.

## Memory dumps that already hold the answer

YARAify has files that match Vidar rules but are not on MalwareBazaar. We looked at 539 of them. The upload date says little about the age of the malware. All were first seen on YARAify since mid-September 2026, but by the PE timestamp only one was built after September: 313 date from 2026, 203 from earlier years or carry an implausible date, and 23 had no readable header. Timestamps can be zeroed or forged, so treat these as a rough guide.

A few were stranger. The PE sections looked normal, our decryptors found nothing, and about 1.3 MB of mostly zero bytes followed the last section. That tail is the memory of the running program, stored so that the file offset equals the RVA: live data begins exactly at the RVA of `.data`, and it includes pointers into the address range of system DLLs. The `.data` section in the file holds the initial values, while the tail holds the live ones, including the configuration Vidar had already decrypted.

Reading plain URLs from that tail gave a C2 address for 25 files. Our decryptors had missed 20 of them. The 25 files point to 14 servers, and ThreatFox already listed 11 of those, all as Vidar. Example: `4d0cf733daca388785ac7426bd298c74e8ed13f56c3f3c3e483f419062c9297f`

If you handle dumps like this, search the bytes after the last section before you start on the decryption.

## Can the addresses be trusted?

Emulated strings contain garbage: version numbers, half-written URLs, links from libraries. We report an address without manual review only if all of these hold:
- two different methods find it in the same sample (emulation, the RC4 string table, or emulated decryption functions);
- it is a bare URL, not a link to a file;
- the sample was first seen in the last 90 days;
- it is not a popular site.

On our samples, 72 hosts passed the first two conditions. Other people had already reported 64 of them to ThreatFox as malware infrastructure, 60 under the same family name. Of the remaining eight, six were listed only because we had reported them earlier, and two were not listed, so for these eight there is no outside confirmation. The numbers also show the limit of this work: most servers in public samples are already known.

We added two addresses to ThreatFox in this round. `new[.]pkbet999[.]org` (Vidar) passed the rule. `api[.]spx-auth-google[.]com` (StealC) was checked by hand: the RC4 string table gave it, and funcstrings confirmed it in a separate run.

## Limits

- 35 samples are still silent. At least two of the 401 hold a different program than their label says.
- The servers were not contacted, so we do not know which are still active.
- The pipeline was developed on these same 401 samples. Expect a lower rate on new ones.
- FLOSS can read many of these strings too. On 16 Vidar files chosen because our method had already found an address, it found the address in 14 when given up to an hour per file and enough memory.

## Tools

The second decryption method is open source: [funcstrings](https://github.com/studennikov-serg/funcstrings) runs each function of an unpacked program in an emulator and collects the strings it produces. Version 0.1.1, released today, is about four times faster. The thread support for Speakeasy is in [speakeasy-threads](https://github.com/studennikov-serg/speakeasy-threads).

## Credits

The samples and listings come from abuse.ch (MalwareBazaar, YARAify, ThreatFox) and the people who report to it. The pipeline is built on Mandiant's Speakeasy and on Unicorn.

The code, the analysis and this text were produced largely by an AI agent (Claude) working under my direction.
