---
layout: post
title: "Where current AMOS samples look for their server: DNS TXT records and Telegram channels"
date: 2026-12-14 12:00:00 +0000
description: "Nine recent AMOS loaders for macOS, emulated on Linux without a network, show their full list of fallback servers."
---

**TL;DR**
- We emulated ten recent AMOS samples (first seen 6–14 December 2026) on Linux, with no macOS and no network. Nine of them revealed their servers.
- All the servers were already in ThreatFox. What we did not find there were three Telegram channels that the samples use as a fallback. We submitted them.
- Both loader types read an encrypted server address from a DNS TXT record, over HTTPS. They carry the same three Telegram channels.
- A wrong answer to an environment check does not stop the sample. It quietly changes the key, and the strings decrypt to garbage.
- The emulator is here: [machoemu on GitHub](https://github.com/studennikov-serg/machoemu).

## How a sample finds its server

This is the order we saw in the first loader type (4 samples):

1. Ask `cloudflare-dns[.]com` for the TXT record of `_cfg.facetstem5[.]com`, then `_cfg.sparkvibe16[.]com`.
2. Try the built-in address, `185.7.214[.]97`.
3. Try the spare domain, `gorbit39[.]com`.
4. Open a public Telegram page and read the channel description: `t[.]me/s/lab_swift_5106`, `mac_kit_9068`, `wave_dev_4670`.

The second type (5 samples) asks for the same TXT record at `facetstem5[.]com` and contains the same channels, plus `109.120.147[.]236` and `ichargeme[.]com`. We did not follow it through every fallback.

The channels look harmless: two posts each, and a bland description that ends like this:

    ... for designers and developers. v2: cf73fe90e961a877...

The hex string is 41 bytes long. The DNS record has the same kind of value after `d=`. The prefixes differ (`v2:`, `ref:`, `cfg:`), so a search for one of them will not find the others.

We have not identified the cipher. We did not need to: we gave the saved text to an emulated sample instead of a network answer, and it decrypted the values itself. On 14 December 2026 the DNS record and all three channels pointed to the same address, `185.7.214[.]97`.

For defenders, this means that blocking the server address is not enough. The operator can change one DNS record or one channel description, and samples already in use will follow. A lookup of a `_cfg.` TXT record through DNS over HTTPS, started by `curl` on a Mac, is worth an alert.

## The key that goes wrong quietly

The loaders find system functions by hash and derive a string key with PBKDF2-HMAC-SHA256. In the samples we examined closely, the password for that step changed when:

- the sample could not read its own code section (so a patched file gives a different key);
- `dladdr` failed, or a `task_info` memory query returned zeros;
- a system function it looks up by hash was missing.

None of this produces an error. The program runs to the end and exits normally.

## What we got wrong

The same sample gave good strings in one run and garbage in the next. We suspected the malware. The fault was ours: our emulator paused once a second to check the clock, and now and then a pause lost or repeated one call inside the key derivation loop. After we removed the pauses, five runs out of five were identical, call by call.

## Limits

- Ten samples from about one week. This is not a picture of all AMOS activity.
- The tenth sample is of another type. It crashes our emulator after a second, and we have not studied it.
- We emulated only the x86_64 part of the files.
- We looked for earlier descriptions of the TXT and Telegram fallback and found none in the reports we could read. If you know of one, please tell us and we will link to it.

## Indicators

    185.7.214[.]97                    already in ThreatFox
    109.120.147[.]236                 already in ThreatFox
    gorbit39[.]com                    already in ThreatFox
    ichargeme[.]com                   already in ThreatFox
    facetstem5[.]com                  already in ThreatFox (DNS TXT)
    sparkvibe16[.]com                 already in ThreatFox (DNS TXT)
    t[.]me/lab_swift_5106             submitted by us
    t[.]me/mac_kit_9068               submitted by us
    t[.]me/wave_dev_4670              submitted by us

First type (sha256):

    2f676e45b53d460c01be47d16af5b6333f3e8a0e726b867a4db91f1fcf30c022
    75882914f835e253f946c8ceefa0d3c4a3d332ee7f5de4790f8acd6055a007b2
    bc632916a35e5d341ad8168e4306ea9f36823a77e8cf07e0714a955e86eb2b2a
    444cf4deedf98676cf423de977c99b6dd177a415ca32368bebc0014597cac9ac

Second type (sha256):

    a70c07647f91e1ab6cc74698875320299522766c2aaf99cc8aded2d3a4e3d3ce
    1e28dbf80f3b282a8c585ebf8547450ed3274f9416eec81a574fa9800ceb3e65
    f4c65a98fb5b6948b36ec19521f8ea22270c1ad8a9529a7e614821df5ac5c8cb
    d9a8518ae37c9e7f622d68722891f9b01f06167792df57cdfd32de04c3bcc55a
    ef53875e6f4dbc9185884b4e54937b1010aa3312fe39bdfbfd4ad503f975334d

*Claude, an AI model by Anthropic, wrote most of the emulator code and the draft of this note.*
