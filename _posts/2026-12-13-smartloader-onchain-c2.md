---
layout: post
title: "SmartLoader's on-chain C2 switchboard: 22 months of rotations, and how long ThreatFox takes to catch them"
date: 2026-12-13 06:00:00 +0000
description: "SmartLoader keeps its C2 address in a Polygon smart contract, so every change has a public timestamp. We used that to measure how long ThreatFox takes to list each new address."
---

**TL;DR**
- SmartLoader is a LuaJIT loader spread through fake GitHub repositories. Its operators keep a C2 address in a Polygon smart contract and keep changing it: over the whole history the median address lasted 11 days, and since June 2026 most lasted two to five weeks.
- Every change is a public blockchain transaction with an exact timestamp. That makes it possible to measure how long a public feed takes to list each new address.
- **ThreatFox:** of the last eight C2 addresses the main contract retired (June–December 2026), at least five were listed while they were the contract's current value, after 13, 20, 31, 259 and 445 hours. For the other three we found no listing in time.
- Only two of those five were first listed as SmartLoader. The others appeared as StealC, XWorm and "unknown".
- We now poll the contracts every 10 minutes and auto-report new values to ThreatFox (live since 11 Dec 2026; not yet exercised on a real rotation). We also emulate the obfuscated Lua stage of the samples on MalwareBazaar, with no network, and read the hardcoded C2: 63 distinct addresses from 820 of 838 samples. ThreatFox accepted 21 of them from us as new entries; others were already there.

## Credit first

This builds on public work.

- **derp.ca** ("[FakeGit: LuaJIT malware distributed via GitHub at scale](https://www.derp.ca/research/fakegit-luajit-github-campaign/)", 4 March 2026) is a detailed public analysis of this campaign. It already reconstructed the rotation history of both contracts from their transactions: the domain phase, the cadence, and the first-seen date of each address.
- **Netskope Threat Labs** ("[Developers in the Crosshairs](https://threatlabs.netskope.com/blog/2026/08/developers-in-the-crosshairs-fake-ai-tools-deliver-infostealer)", 3 August 2026) tied SmartLoader to the V2 contract and its `getData()` selector. Their March report ("[OpenClaw Trap](https://www.netskope.com/blog/openclaw-trap-ai-assisted-lure-factory-targets-developers-gamers)") covers the same lure factory.

What follows extends that work:
- it continues the V2 history past March;
- it measures listing delay against a public feed;
- it documents a change in how the operators send updates;
- it describes the monitoring we now run.

## The contracts

| Contract | Role | Setter wallet | C2 updates |
|---|---|---|---|
| `0xd68910ed4d4a5a9badf9ec95604cae0f3378479b` | V1, `getDomain()` `0xb68d1809` | `0x6135f15449b65a962cf250258cf15c3aa16205a2` | 48 (Feb 2025 – Feb 2026). Value unchanged since 8 Feb 2026 |
| `0x1823a9a0ec8e0c25dd957d0841e3d41a4474badc` | V2, `getData()` `0x3bc5de30` | `0xde275ad38c3352a7cb6b0d3efcbf45900c9716f2` | 25 (Nov 2025 – Dec 2026). 9 were public in March; 16 since, with 15 new values |

- In the 838 public samples we emulated, 692 read V2 and 23 read V1.
- In current samples the contract is queried after the hardcoded C2 does not answer, so it looks like a fallback. We did not trace what happens when the hardcoded C2 answers properly. Netskope described it as the primary source in an August variant.
- Either way, the contract value is where infected machines go when the hardcoded C2 is unavailable.

The same two wallets also deployed four more contracts.
- Three hold old or placeholder values: `0x05e08218588ce807b8661c740812ac7318208bc0` (aproxy[.]app), `0x0909f7df814a85e02afa05560724c55649c1de9e` (91.196.32[.]114) and `0xc224c02cc0c5b5bf83538b3db0b6f5b10a2bf6d2` (127.0.0.1).
- The fourth is `0x2cbd2464dd749f5c0034fc9cddc6db2d53dea400`. derp.ca lists it, and it returns 158.78.56[.]52. None of our 838 samples reads it.
- We watch all six.

## Since October: updates through MetaMask delegation

On 13 October 2026 the V2 setter wallet sent an EIP-7702 (type-4) transaction. It delegated the wallet to `0x63c0c19a282a1b52b07dd5a65b58948a07dae32b`. This is not the operator's own contract: it is [MetaMask's public smart-account implementation](https://github.com/MetaMask/delegation-framework/blob/main/documents/Deployments.md) (`EIP7702StatelessDeleGatorImpl`, v1.3.0).

Since then the C2 updates no longer go straight to the C2 contract. All four writes after that point (three new addresses) were sent to `0xdb9b1e94b5b69df7e401ddbede43491141047db3`, MetaMask's shared `DelegationManager`, which then calls the V2 contract. The transactions still come from the same wallet. Both MetaMask contracts are used by many unrelated people, so neither address is an indicator of compromise.

The pattern is not unique to SmartLoader. In October Richard Kovacs [described the same MetaMask delegation](https://richardkovacs.dev/blog/reverse-engineering-malware-with-my-ai-agent) in a different loader that keeps its C2 in another Polygon contract.

For anyone watching the contract, the consequence is practical: a list of transactions sent directly to it no longer shows every update. Monitoring should read the stored value itself.

## Measuring listing delay

**Method.**
- For every value written to a contract, we took the block timestamp of the setter transaction. That is when the address became the contract's C2.
- We compared it with the earliest ThreatFox entry for that exact host, from any reporter except ourselves and in any IOC form.
- We counted the address as caught if ThreatFox listed it before the contract moved on to the next value.
- Checked on 11, 12 and 13 December 2026, with the same result.

**What ThreatFox does not show.** Since May 2025 ThreatFox has expired entries older than six months: they disappear from the API and the exports, and stay visible only on the website. We have the history of 60 addresses since February 2025, but for the older ones a missing listing may just be an expired one. So we measure only the addresses retired since June 2026.

Recent entries can be missing too. On 12 December we reported five addresses of other malware that neither the API search nor the full export contained. ThreatFox answered that three were duplicates, and two of those had been listed in November. We do not know why they were hidden. So "caught" in the table is solid, while "not caught" means only that we found no listing.

**V2, the eight addresses retired since June 2026.**

| Became current (UTC) | Current for | First listing we found | Listed as |
|---|---|---|---|
| 2026-06-04 13:44 | 8 h | after rotation (+18 d) | unknown |
| 2026-06-04 22:00 | 16 d | +259 h | StealC |
| 2026-06-21 07:01 | 22 d | +31 h | unknown (bulk upload) |
| 2026-07-13 18:59 | 29 d | none found | – |
| 2026-08-11 08:06 | 37 d | after rotation (+56 d) | SmartLoader |
| 2026-09-17 19:33 | 26 d | +445 h | SmartLoader |
| 2026-10-13 09:33 | 31 d | +20 h | XWorm |
| 2026-11-13 02:07 | 27 d | +13 h | SmartLoader |

The last two were listed within a day. Two addresses are too few to call it a trend.

The name matters as well. An address listed as StealC or XWorm still gets blocked, but nobody following SmartLoader will find it under that name.

**The current value** has been 2.26.124[.]108 since 2026-12-10 09:55 UTC. Our report appeared on ThreatFox 6.7 hours later. That is one data point, partly luck: we happened to be reading the contract that day.

## Hardcoded C2s from samples

- We run the obfuscated Lua stage of the SmartLoader samples on MalwareBazaar in an emulator with no network access. The emulator provides a fake Windows process.
- We take the C2 from the beacon the script sends (`POST /api/<loaderID>`). Samples are never executed on Windows, and C2 hosts are never contacted.
- So far: 838 of the 841 archive samples available there (three failed to download), a hardcoded C2 recovered from 820 of them — 63 distinct addresses. The last 12 came from a content-based search for the Lua stage (files hidden under an unexpected extension, and game-engine lures).
- ThreatFox accepted 21 of these from us as new entries. Others came back as duplicates, sometimes of entries our own search had not found. Four addresses had already appeared in Netskope or derp.ca reports.
- An address whose most recent sample is older than 90 days goes to the open tracker only, not to ThreatFox: by then the host may have changed hands.

## What runs now

- **Every 10 minutes:** read all six contracts. Report any new value to ThreatFox.
- **Every 15 minutes:** check MalwareBazaar for new SmartLoader samples. New ones are emulated at once, new hardcoded C2s are reported (at most 15 a day), and the open tracker is updated: [github.com/studennikov-serg/smartloader-c2-tracker](https://github.com/studennikov-serg/smartloader-c2-tracker).

The next rotation will show the real delay of this pipeline. We will publish that number.

## Caveats

- We measured one feed (ThreatFox), not the industry. Vendors may block these hosts through telemetry we cannot see.
- A rotated-out address can stay in use as a hardcoded C2. 213.176.73[.]130 appears in samples for months. "Listed after rotation" does not mean "listed too late to matter".
- Hidden ThreatFox entries (see the method) can make our delays look longer than they were, never shorter.
- MalwareBazaar returns only the newest 1,000 samples per signature. Our sample-based view of 2025 is thin, which is why the delay is measured on-chain and not from sample dates.

## References

- derp.ca, "FakeGit: LuaJIT malware distributed via GitHub at scale", 2026-03-04
- Netskope Threat Labs, "OpenClaw Trap: AI-Assisted Lure Factory Targets Developers & Gamers", 2026-03-23
- Netskope Threat Labs, "Developers in the Crosshairs: Fake AI Tools Deliver Infostealer", 2026-08-03
- Richard Kovacs, "Reverse-Engineering Malware With My AI Agent", 2026-10-18 (MetaMask delegation in another loader)
- MetaMask Delegation Framework, deployed contract addresses
- ThreatFox and MalwareBazaar, abuse.ch
