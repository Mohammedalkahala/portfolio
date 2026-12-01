---
title: "Detection-as-code in the cloud: standing up Microsoft Sentinel next to my Wazuh lab"
date: 2026-12-01
slug: sentinel-detection-as-code
summary: I extended my detection lab to the cloud - built Microsoft Sentinel from scratch, wired identity and control-plane telemetry, and deployed three detections to it as code from the same Git repo that ships my Wazuh rules. Here is the build and the four bugs it took to get there.
---

All my detections have lived on-prem in Wazuh. But a VM-based SIEM can't see the attacks that start in the cloud - a phished Microsoft 365 account, a stolen token, a role quietly granted in Azure. So I built the other half: Microsoft Sentinel, standing next to Wazuh, fed detections from the same Git repo. Three detections, two attack surfaces, and four bugs that taught me more than the finished rules did.

## The setup

Everything was built from the terminal, in a fresh lab tenant kept separate from anything real:

- an Azure subscription with a small budget alert as a tripwire,
- a Log Analytics workspace (the log store),
- Microsoft Sentinel enabled on top of it (the rules engine),
- and two free-to-ingest data connectors: Azure control-plane activity, and Entra ID sign-in, audit, and risk logs.

If you know Wazuh, the mapping is one to one: the workspace is the indexer, Sentinel is the manager, the connectors are agents, and an incident is an alert.

## Detection as code, to two platforms

This is the part I care about. My Wazuh rules live as XML in Git and deploy with a script. I did the exact same thing for Sentinel: each rule is a JSON file in a `sentinel/` folder, and one `deploy-sentinel.sh` pushes the whole set to the workspace through the Sentinel API. Rule IDs are derived from the filenames, so re-running the script updates rules in place instead of duplicating them - safe to wire into CI. Same discipline, same repo, two platforms.

## The three detections

All three are deployed as code and firing against real triggers:

1. **Azure RBAC role assignment created** (Privilege Escalation / Persistence). Someone granting cloud access is a common escalation and persistence step. Keys on `AzureActivity` where the operation is a successful `roleAssignments/write`.
2. **Logging setting deleted** (Defense Evasion, T1562.008). The attacker turning off the cameras. Fires when an Azure diagnostic setting is deleted - telemetry being disabled is itself a high-signal event.
3. **Failed sign-in brute force** (Credential Access, T1110). Repeated failed Entra ID sign-ins for a single account in a short window. Runs against `SigninLogs`.

Two surfaces: cloud control-plane and identity.

## Four things that broke

The finished rules are three small JSON files. Getting them to fire took four separate bugs, and they're the useful part.

**1. Diagnostic settings aren't retroactive.** My first test fired the attack before the data pipe finished connecting, and the event simply never arrived. Nothing was wrong with the rule - the telemetry predated the connector. Always generate the test activity *after* wiring the pipe, not before.

**2. KQL `has` versus `contains`.** My rule filtered on `OperationNameValue has 'roleAssignments/write'` and never matched a thing. Azure stores the operation uppercase as `MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE`, and `has` matches whole terms - a string with slashes in it isn't one. Switching to `contains` (case-insensitive substring) fixed it instantly. Same class of bug as the doubled-backslash escaping that bit me in Wazuh: the logic was right, the field format wasn't what I assumed.

**3. Lookback wider than cadence.** My first rule looked back one hour but ran every five minutes, so a single event sat inside the lookback window for a dozen runs and spawned a fresh incident each time - ten duplicates from one action. The fix is to match the lookback to the run frequency so the windows don't overlap: one event, one incident.

**4. Sign-in logs are slow.** The first batch of Entra sign-in logs took about half an hour to land after I enabled the connector, and I nearly chased a non-bug. The lesson: verify the diagnostic-setting config is correct, then trust it and wait, rather than assuming the pipe is broken.

## Where this leaves the lab

Detections now ship as code to both Wazuh (endpoint, on-prem) and Sentinel (cloud and identity) from one repository. The next step is to port my Windows detections - like the ClickFix paste-and-run chain - into KQL against Defender endpoint telemetry, so the same attack is caught in both systems at once.

The rules and the deploy script are in the [PurpleLoop repo](https://github.com/Mohammedalkahala/purpleloop/tree/main/sentinel).
