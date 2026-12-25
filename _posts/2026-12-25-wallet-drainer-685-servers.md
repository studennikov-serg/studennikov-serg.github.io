---
layout: post
date: 2026-12-25 19:50:52 +0000
title: "This wallet drainer changed its server 685 times. A daily check sees one in eight"
description: "The full five-month history of one malicious smart contract: how fast the addresses change, why lists of them are always late, and the three things that did not change."
---

A fake airdrop page needs a server. If the page carries the server's name, defenders can block that name. So the wallet drainer that [Ohey](https://ohey.ca/research/clickfix-blockchain-contract-to-pasted-command/) calls BaseTask keeps the name somewhere else: in a smart contract on the Base blockchain. The page asks the contract, gets an encrypted answer, decrypts it and connects.

The operator can change that answer with one cheap transaction. I wanted to know how often this happens. The blockchain keeps every change, with the time, so I read all of them.

**Between 5 August and 25 December 2026, 18:55 UTC, the contract named 685 different servers. Half of them were replaced within 40 minutes.**

## What was already known

Two good reports came before this one, and I build on both.

- **Ohey**, 16 November: described the kit among others, and counted 72 servers between 1 September and 16 November, from daily reads of the contract.
- **OpenmindProjects Dev on [HackerNoon](https://hackernoon.com/anatomy-of-a-multi-stage-web3-phishing-campaign-5-hop-funnels-and-on-chain-c2)**, 23 December: took apart a page that imitates Hyperliquid, down to the module that asks for wallet signatures, and published the key that decrypts the contract's answer.

With that key anyone can read not only today's answer but every earlier one. All 685 opened. Nothing in this post needs a private source.

## The history

| Period | Servers written | Half were replaced within |
|---|---|---|
| 5 to 31 August | 2 | too few to say |
| September | 14 | 29 hours |
| October | 376 | 32 minutes |
| November | 154 | 4.8 hours |
| 1 to 25 December, 18:55 UTC | 139 | 3.1 hours |

The pace comes in bursts. The record is 43 new servers on 31 October. On most days of December there were two to five, then 35 on 24 December.

Of the 684 servers that were replaced, 402 lasted less than an hour in the contract, and 670 less than a day.

No server name was used twice. The 685 names belong to 576 different Cloudflare accounts, so blocking an account helps little more than blocking a name.

## What a daily check sees

I replayed the history and asked: if I had read the contract at regular times between 1 September and 16 November, how many of its servers would I have seen?

| One read every | Servers seen, of 494 |
|---|---|
| 24 hours | 59 or 60, depending on the hour |
| 1 hour | 315 |
| 10 minutes | 488 |

So a daily read sees about one server in eight. Ohey's published count, 72, is close to what the replay predicts. This is no fault of theirs: a daily read is a sensible choice until you know the pace.

The same happens to any report, however good. The server named in the HackerNoon article was written to the contract on 25 November and replaced after about six hours. By the day of publication, 89 more had followed it.

**A list of these servers describes the past.** It is useful for searching old logs. It will not stop the next visitor.

## What did not change

Three things stayed the same for almost five months, and they are worth more than the 685 names.

**1. The contract.** Every server came through one address on Base:

`0x623f65e5945c0fecf8f68ff9d98ce56fece6bc6a`

A page that reads this contract is a BaseTask page. Wallets, browser extensions and operators of public Base nodes can refuse the read, whatever the server is called today. The HackerNoon author also advises to flag such reads, and the history shows why that is right.

**2. The key.** The one published in December also opens the first value, from August.

**3. The form of the names.** All 685 begin with one of twelve words and eight hexadecimal characters, on `workers.dev`:

```
^(api|app|cdn|edge|gate|hub|net|proxy|relay|run|svc|web)-[0-9a-f]{8}\.[a-z0-9-]+\.workers\.dev$
```

I have not measured how many honest sites match, so treat a match in DNS logs as a reason to look, not to block. A match soon after a request to a public Base node is much stronger.

## Check it yourself

This reads the current answer. It talks to a public Base node and never to the attacker's server. It needs the `pycryptodome` package.

```python
import json, urllib.request
from Crypto.Cipher import AES

KEY = bytes.fromhex("a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6")  # published on HackerNoon
call = {"jsonrpc": "2.0", "id": 1, "method": "eth_call", "params": [
    {"to": "0x623f65e5945c0fecf8f68ff9d98ce56fece6bc6a", "data": "0x3bc5de30"}, "latest"]}
request = urllib.request.Request("https://base-rpc.publicnode.com", json.dumps(call).encode(),
    {"Content-Type": "application/json", "User-Agent": "curl/8"})
answer = bytes.fromhex(json.load(urllib.request.urlopen(request, timeout=20))["result"][2:])
size = int.from_bytes(answer[32:64], "big")
value = bytes.fromhex(answer[64:64 + size].decode())
server = AES.new(KEY, AES.MODE_GCM, nonce=value[:12]).decrypt_and_verify(value[12:-16], value[-16:])
print(server.decode().replace(".", "[.]"))  # defanged: do not open it
```

For the history, take the contract's transactions from any block explorer and decrypt each input in the same way.

## If you defend something

- **Read the contract, not the reports,** and do it every few minutes.
- **Block the read of the contract** where you control the wallet, the browser or the node.
- **Use old names for old logs.** A match from October still tells you who visited a drainer page.

## What I do not know

- Replaced does not mean switched off. An old server may keep working for pages that are already open. I did not contact any of them.
- I do not know why the pace changes. It may be a reaction to blocking, a script, or something else.
- This is one contract of one kit. Do not apply its numbers to others.
- The operator can move to a new contract, key or naming form at any time. All three facts above are true on the day of writing.

If you visited such a page and signed something, revoke the token approvals of that wallet now and move what is left to a new one.
