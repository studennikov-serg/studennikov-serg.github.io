---
layout: post
title: "Getting C2 addresses out of Go-packed stealers: teaching Speakeasy to switch threads"
date: 2026-12-12 10:00:00 +0000
description: "A small add-on gives the Speakeasy emulator thread switching. Go-packed StealC and Vidar samples then reveal their addresses: 73 of 97 instead of 49."
---

**TL;DR**
- [Speakeasy](https://github.com/mandiant/speakeasy) emulates Windows programs on a software CPU, so a sample can be studied without really running it. It runs threads one after another, and the Go runtime cannot live with that.
- We added cooperative thread switching and a few missing APIs, in a small wrapper. Speakeasy itself is not modified.
- On 97 recent StealC and Vidar samples, the number that reveal a network address went from 49 to 73. The largest silent group, mostly loaders written in Go, went from 1 of 19 to 18 of 19.
- The whole batch (100 samples; 3 had no earlier result to compare) gave 34 distinct IP addresses. ThreatFox already had 29 of them. Four were new; we reported them.
- The code is here: https://github.com/studennikov-serg/speakeasy-threads.

## The symptom

Nineteen samples stopped after about 30 distinct API calls, with no error in the report. It looked like an anti-emulation check. It was not. Speakeasy had recorded the calls to `WriteFile`, but not the text. Once we saved what the program wrote to its console, it explained itself:

    fatal error: NtCreateWaitCompletionPacket failed

That is the Go runtime talking, not the malware. New versions of Go use this function for timers, and Speakeasy does not implement it. If the function is hidden, Go falls back to an older method. So we hid it, and got the next message:

    fatal error: stoplockedm: not runnable

We looked at 16 of the Go samples closely, and 14 stopped with exactly this one.

## The cause

Go starts several system threads, even for a trivial program, and they hand work to each other through events. One thread waits; another sets the event.

Speakeasy queues a new thread and runs it after the current one ends. If a program waits on an event nobody has set yet, Speakeasy reports success at once, because there is no one to wait for. Go wakes up, sees that nothing it was promised has happened, and aborts.

A related problem, waits on thread handles, is open upstream as [issue #618](https://github.com/mandiant/speakeasy/issues/618).

## The fix

A blocked thread is put aside and another one continues:

1. Each thread gets its own stack, CPU registers and copy of the thread block (TEB). Go keeps its current goroutine in a TLS slot there, so this part matters.
2. The switch happens right after a blocking API returns: waits on events, timers, threads and completion ports, and `Sleep`.
3. If no thread can run, the emulated clock jumps to the nearest timeout. A ten-minute sleep costs nothing.
4. If every thread waits forever, the oldest wait is forced to succeed, which is what Speakeasy did before. That happened in 4 of 100 samples, once in each.
5. A thread that calls no API for 200 ms gives way to the others. Our own test program needed this: Go's garbage collector has a loop that waits for another thread without calling Windows at all.

The test is in the repository: a harmless Go program that crashes in plain Speakeasy, crashes with the second message if only the first problem is fixed, and finishes with the add-on, on x64 and x86.

## Two more walls

With threads working, the samples got further and hit missing APIs. Speakeasy answers an unknown API with "1" and writes nothing.

- **Vidar's loader** asks `NtQueryInformationThread` for the address of its thread block. It got "success" and an empty buffer, then read address `0 + 0x60`, where the pointer to the process block should be.
- **StealC's loader** prepares a child process with `InitializeProcThreadAttributeList` and stopped there.

## Results

| Group | Samples | Address before | Address after |
|---|---|---|---|
| Stopped at 30 API calls (mostly Go) | 19 | 1 | 18 |
| Already worked | 48 | 48 | 48 |
| Other silent samples | 30 | 0 | 7 |
| **Total** | **97** | **49** | **73** |

"Address" means a C2 server or a dead-drop page (a Steam or Telegram profile that holds the real address).

**Is it right?** ThreatFox is a good independent check. Of the 34 IP addresses:

- 25 were already listed under the family we expected;
- 4 were already listed, but under another name (Stadia, RedLine, TinyLoader). Two of our "StealC" samples probably carry something else;
- 4 were new and looked like the known servers of these families. We reported them, for example `151[.]243[.]28[.]105:80`, which a StealC sample contacts over HTTP. Three of the four were found before threads were added;
- 1 looks like a different loader, so we left it out.

## A mistake worth sharing

Our first version also raised Speakeasy's limits on API calls for every sample. The silent samples gained, but when we repeated the old ones, 9 of 48 lost something: one lost a server address, two failed to produce a report, six lost a Telegram link because the program had time to overwrite it. Now the higher limits apply only to samples that gave nothing the first time and were stopped by a limit.

## What this does not show

- 97 samples, two families, taken from MalwareBazaar (StealC from late September to early December 2026, Vidar from two weeks in late November and December). Other packers will behave differently.
- 24 samples still reveal nothing, for many unrelated reasons.
- Most of these addresses were already public. The gain is coverage and speed per sample, not early warning.
- We never contact the servers, so we do not know which are alive.
- We have not compared this with other emulators or with a real sandbox.

## Credit

Speakeasy is by Mandiant and its contributors (MIT licence). Samples come from MalwareBazaar, checks from ThreatFox (abuse.ch). Go loaders that carry these stealers were described earlier by [SonicWall](https://www.sonicwall.com/blog/goloader-in-the-wild-abusing-syscall-syscall-to-execute-vidar-stealc-and-remus-stealer) (August 2026), [Gen](https://www.gendigital.com/blog/insights/research/goflateloader-delivers-multiple-infostealers) (June 2026) and [Unit 42](https://unit42.paloaltonetworks.com/vidar-stealer-xmrig-miner-campaign-analysis/) (July 2026). Gen notes that its loader has no sandbox checks, which fits what we saw: the samples were not hiding, the emulator was missing a feature. We have not checked whether our samples are the same loaders.

The add-on, the analysis and this text were made with an AI assistant (Claude, by Anthropic), directed and approved by the author.
