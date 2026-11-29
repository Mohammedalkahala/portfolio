---
title: "Catching ClickFix: detecting paste-and-run, and everything that broke on the way"
date: 2026-11-29
slug: clickfix-paste-run
summary: I rebuilt Red Canary's paste-and-run (ClickFix) technique, caught it on two independent artifacts, and hit a wall of lab problems getting there. The debugging is the real story.
---

I rebuilt the paste-and-run technique Red Canary describes as [Malicious Copy and Paste](https://redcanary.com/threat-detection-report/techniques/malicious-copy-and-paste/), better known as ClickFix, then detected it in Wazuh on two independent artifacts. The detection works. But getting there took five separate failures, and the debugging is more useful than the finished rule, so this write-up spends most of its time there.

ClickFix is an initial-access technique that skips the exploit entirely and gets the victim to run the command for the attacker. A fake CAPTCHA, a "fix this error," or a "verify you're human" page copies a command to the clipboard and tells the user to press Win+R, paste, and hit Enter. Red Canary observed it grow sharply through 2025, delivering LummaC2, NetSupport Manager and Remcos.

## Two artifacts to key on

When a user runs a command through the Windows Run dialog, two things happen that a defender can see:

1. **The paste is recorded.** `explorer.exe` writes the pasted command to `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU`, the Run dialog's history of the last 26 commands.
2. **The command runs under explorer.** The interpreter the command launches (`powershell.exe`, `cmd.exe`, `mshta.exe`, and so on) is a child of the `explorer.exe` that owns the Run dialog.

Those are two independent signals for the same action, which is what you want: a rule on each, plus a correlation rule that calls it confirmed when both fire on one host.

## The rules

Seven Wazuh rules (100520–100526), mapped to ATT&CK T1204.004:

- **100520 / 100521** — `explorer.exe` spawned a script interpreter (PowerShell; or cmd, mshta, wscript, a LOLBin). Low level on their own, because launching a shell from Explorer is sometimes legitimate.
- **100522** — the same, but the command carries download or encoded arguments (`-enc`, `-w hidden`, `iwr`, `Invoke-WebRequest`, `curl`, `http`). High confidence, level 12.
- **100523** — a suspicious command written to RunMRU. The paste artifact.
- **100524** — correlation: two paste-and-run signals on the same host inside five minutes. Critical.
- **100525 / 100526** — the same coverage from Security 4688 and PowerShell 4104, for endpoints without Sysmon.

## What broke, in order

The rules all passed a local lint. Then reality.

**1. The rules never reached the manager.** My deploy script only ships the master `local_rules.xml`; a detection's rules have to be merged into that file first. They weren't, so the first few test runs were checking against rules that were never loaded. Nothing I did on the endpoint could have worked.

**2. One attribute rolled back everything.** Once the rules were merged, Wazuh refused to load the whole file: `Invalid frequency: 1. Must be higher than 1`. My correlation rule used `frequency="1"`, which Wazuh rejects, and a single bad rule rolls back the entire ruleset. The manager stayed safely on the old rules, which is good design, but it also meant a green lint told me nothing. Fixed by reworking the rule to `frequency="2"` with `if_matched_group`.

**3. My simulation lied about the parent.** My first emulation used the `Shell.Application` COM object's `ShellExecute` to launch the interpreter, assuming it would be parented to `explorer.exe`. It wasn't. The process came back with `powershell.exe` as its parent, so the explorer-based rules correctly did not match. The only faithful reproduction is the real Run dialog, driven by hand: Win+R, type, Enter. The lesson is that a convenient shortcut in a simulation can quietly change the exact field your detection depends on.

**4. Sysmon wasn't watching the key.** With the parent fixed, the execution rules fired, but RunMRU stayed silent. The default SwiftOnSecurity Sysmon config doesn't monitor RunMRU, so there was no registry event to detect. In production this signal usually comes from an EDR, which records it natively; with Sysmon you have to opt in. I added a registry include for `\Explorer\RunMRU\` and reloaded Sysmon, which made the Event ID 13 appear.

**5. The same command doesn't write twice.** Even with monitoring on, RunMRU still produced nothing useful, because I kept testing with the same command string. Windows only writes a new RunMRU value for a command it hasn't seen; re-running one just reshuffles the ordering list (`MRUList`, with a value like `dcba`). The moment I ran a command I hadn't used before, explorer wrote the value, Sysmon caught it, and the rule fired. This one is only a testing artifact: a real paste-and-run command is always unique, so it always writes a fresh value.

After all five, every rule fired against a genuine Win+R paste-and-run: execution at level 12, the RunMRU paste at level 10, and the correlation at critical.

## The gaps I'm not papering over

- **Windows Terminal variant.** If the victim pastes into an already-open PowerShell tab instead of the Run dialog, there is no Run dialog, no RunMRU, and no `explorer.exe` parent. Only Script Block Logging can see it. Red Canary notes attackers actively moving this way.
- **FileFix.** The File Explorer address-bar variant is still `explorer.exe`-parented, so the execution rules catch it, but it writes `TypedPaths`, not RunMRU. A follow-up rule.
- **Obfuscated commands.** Character-substituted or heavily obfuscated `curl` commands can slip past the keyword lists on the high-confidence rule; the plain explorer-parent rules still fire underneath as a backstop.

## The takeaway

For a defender, the cheapest reliable signal is `explorer.exe` spawning a command interpreter with download or encoded arguments. It needs only ordinary Sysmon process logging, and it catches the Run dialog and the address-bar variant both. RunMRU is a strong second signal, but it depends on registry monitoring you have to turn on, and it is the one attackers are learning to avoid. Detecting it is worth doing. Relying on it alone is not.

The rules, the Sysmon config, a Sigma version and a safe test are in the [PurpleLoop repo](https://github.com/Mohammedalkahala/purpleloop/tree/main/detections/clickfix-paste-run).
