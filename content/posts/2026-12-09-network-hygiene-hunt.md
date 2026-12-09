---
title: "No Threats Found ≠ Nothing Found: A Network-Hygiene Hunt"
date: 2026-12-09
slug: network-hygiene-hunt
summary: "I went hunt-first for once: a network-hygiene sweep of my lab with ATHF and the LOCK pattern. It came back clean on the adversary axis — and caught a five-week cleartext-credential leak I'd been walking past. Hunt to detection to fix, start to finish."
---

Most of my PurpleLoop work so far has been detection-first: take a known attacker technique, rebuild it, catch it. This time I went hunt-first, and it changed what I found.

The idea came from two things I'd been reading about threat hunting. First, that the smartest thing to do in a new environment isn't to chase an adversary — it's to hunt your own hygiene: weak protocols, stale accounts, forgotten services, credentials going where they shouldn't. Second, that a hunt which finds no attacker is still a win, because it sets a baseline and tells you what "normal" looks like.

So I ran a structured network-hygiene hunt across my lab using an agentic threat-hunting framework (ATHF) and its simple per-hunt pattern — Learn → Observe → Check → Keep — driven by an AI coding assistant against my Wazuh data. Here's what happened, including the part where the hunt found a problem I'd created myself.

## The hypothesis

Before looking for an intruder, look for the conditions that let one in. I wrote the hunt around the hygiene weaknesses that actually get people owned:

- Kerberos still permitting RC4 or DES
- NTLMv1 or other cleartext logons
- Credentials crossing the network unencrypted
- Stale, orphaned, or over-privileged accounts
- Services exposed where they shouldn't be

Then I mapped each one to the telemetry I actually had — Windows Security and Sysmon logs, Suricata from the firewall, and Active Directory attributes — and wrote the queries. That mapping step matters: a hunt is only as good as the data you can really see, and naming the gaps up front keeps you honest about what a "clean" result does and doesn't prove.

## The clean half — which is the point

Most of it came back clean, and I want to dwell on that instead of skipping past it:

- Every Kerberos service ticket and TGT in the archive used AES256. Zero RC4, zero DES, and no accounts with pre-authentication disabled.
- NTLMv1 was effectively absent — a single anonymous null session in the entire window.
- No Windows host was sending cleartext internally.

That's not an empty result. It's a documented baseline. I now know what my authentication surface looks like when nothing is wrong, which means the next time something *is* wrong, it stands out. "We looked and found nothing" is only worthless if you don't write down what you looked at.

## The one thing that wasn't clean

Suricata had been firing *"outgoing Basic Auth password detected unencrypted"* about 280 times a day, every day, for five weeks. The source was a desktop sync client talking to an internal file server over plain HTTP — sending its credentials base64-encoded, which is to say in the clear, on every single sync.

Here's the honest part: it was my own machine. The sync client on the box I work from had been pointed at `http://` instead of `https://`, and I'd never noticed, because it just worked. No attacker. Just me, quietly pushing a credential across the network in the clear for over a month.

That is exactly what a hygiene hunt is for, and exactly the kind of thing that never raises an alert — because from the tooling's point of view nothing is *wrong*. It's just insecure. You only catch it if you go looking.

## From hunt to detection

A finding worth fixing is a finding worth detecting. Before I touched the misconfiguration, I turned it into standing detection content — the point where a hunt stops being a one-off and becomes part of the SOC:

- **A base rule** that fires when Basic-auth-over-HTTP is seen heading to an internal (RFC1918) destination. Each event is kept as evidence at low severity — no paging, just a record.
- **A correlation rule** on top: the same client hitting the same server five times in thirty minutes. One cleartext request might be noise; a client doing it on a schedule is a misconfiguration, and that escalates.

Mapped to ATT&CK **T1040 (Network Sniffing)** and **T1552 (Unsecured Credentials)**. I validated it against the live traffic before changing anything — about twelve hits an hour, firing exactly as designed.

## The fix, verified by the detection

Then I fixed the root cause: I put the file server behind TLS with a reverse proxy and an internal certificate, and repointed the client at `https://`.

The payoff of having built the detection *first* is that I didn't have to guess whether the fix worked. I watched the rule. It went from ~12 hits an hour to zero, with the client still actively syncing. The detection going silent is the proof the fix landed — not a hopeful assumption, a measured result.

That's the whole loop in one sitting: **hunt found it → detection caught it → fix → detection verified the fix by going quiet.**

## What I learned (and got wrong)

- **Hunt the archive, not the alerts, for Kerberos in Wazuh.** Under the default ruleset, most service-ticket events score at level 0 and never reach the alerts index — only a small fraction did. If I'd hunted the alerts index I'd have gotten a confident, completely wrong "clean."
- **Field names shift in the decoder.** Logon event 4776 lands as `workstation`, not the raw Windows `workstationName`. A query keyed on the wrong name returns empty — and empty reads as clean when it isn't.
- **Certificates on an IP need a default SNI.** When I first put TLS on the server by its IP, the handshake failed outright. Clients connecting to an IP send no SNI, so the proxy couldn't choose which cert to present. Setting a default SNI fixed it. Small thing; easy to lose an hour to.
- **The uncomfortable one:** a clean hunt and a self-inflicted finding in the same sweep. Hunting your own environment honestly means being willing to find your own mistakes and write them up anyway.

## Takeaway

"No threats found" was not "nothing found." The hunt gave me a documented authentication baseline *and* caught a real, ongoing credential exposure that no alert would ever have raised. And because I ran it hunt-first, both outcomes became permanent: a baseline to watch against, and a detection that's still running.

The best argument for threat hunting isn't the attacker you catch. It's everything else you finally see.
