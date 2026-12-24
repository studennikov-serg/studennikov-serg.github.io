---
layout: post
date: 2026-12-24 12:00:00 +0000
title: "They encrypted their malware domains on the blockchain, then used the same key again"
description: "Attackers hid server addresses in smart contracts under encryption. One reused key was enough to read 38 domains without ever having the key."
---

Some malware campaigns keep their server addresses in smart contracts. A script on a hacked website asks the blockchain where to go next. The contract cannot be taken down, and the attacker can change the address with one transaction.

Some operators now encrypt that address, so anyone who opens the contract sees only a meaningless string. On 24 December I read 14 of these strings, without the key and without the script that decrypts them.

## The clue

I was looking at contracts created by one wallet. Seven of them held different encrypted strings, but all seven strings started with the same characters.

Good encryption does not do that. Even if two messages start with the same word, the encrypted versions should look unrelated. An identical start suggested two things: the messages begin with the same text, and they were encrypted with the same key stream.

The first part was easy to guess. An address usually starts with `https://`.

## Why reusing a key is fatal

A stream cipher mixes the message with a long sequence of key bytes. That is safe if the sequence is used once. If it is used twice, a correct guess in one message reveals the same position in every other message.

It is like seven crosswords that share their answers. A wrong guess in one produces nonsense in the other six. A right guess makes all seven readable at once.

This mistake is much older than blockchains. In the 1940s, reused one-time pads let American codebreakers read part of the Soviet traffic in the Venona project.

## Seven texts at once

I wrote a program that builds all seven messages together, letter by letter, and prefers combinations that look like domain names.

The first run gave broken text, but with real words in it: "telemetry", "heartbeat", "account vault". It also showed what I had missed. Each message held several addresses, not one. Once the program knew they were separated by a semicolon, every line became clean:

```
hxxps://accountvaulthub[.]com;hxxps://ssoinfolink[.]com;hxxps://traceropszone[.]net
hxxps://heartbeatpipe[.]net;hxxps://metricsfeedware[.]com;hxxps://pixelsoftzone[.]net
```

The names imitate monitoring and login services, so they are easy to miss in a network log.

Two more groups of contracts had the same weakness, each with its own key. Together the three groups gave 38 domains. The ends of three names were not certain from the text alone, so I completed them by checking ThreatFox.

## How I know it is right

Readable text is not proof. A program that prefers domain names will tend to produce domain names.

So I looked the results up in ThreatFox, a public database of malware indicators. It already had 36 of the 38. In most cases, domains that I found in one contract had also been added there within the same minute or two. The program knew nothing about that.

This also means that others had found most of these domains before me, between August and October. The new part for me is the way of reading them, not the list.

Two domains did not show up in ThreatFox or URLhaus on 24 December:

- `telemetryspace[.]com`
- `ingestlabapp[.]com`

They were written to a contract on 12 October 2026. I have not contacted them and do not know whether they still work.

## A key can connect wallets

In two of the three groups, the contracts with a shared key belonged to different wallets that I had been treating as separate.

A shared key does not prove a shared owner. Two customers of the same kit could have received the same key. But it is a link that does not depend on payments or domain names. For one of the two pairs there is a second sign: six hacked websites load contracts from both wallets, where chance alone would give about one.

## What defenders can take from this

- An encrypted value in a contract is still evidence. Keep it, even if you cannot read it today.
- Compare encrypted values with each other. A repeated beginning is worth a closer look.
- Old values stay on the blockchain. If the attackers fix this mistake tomorrow, what they have already written remains readable.
