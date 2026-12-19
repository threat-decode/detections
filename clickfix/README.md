<p align="center">
  <img src="assets/episode-thumbnail.png" alt="One Paste to Ransomware: How ClickFix breaks into companies" width="100%">
</p>

<p align="center">
  <a href="https://www.youtube.com/@threat.decode"><img src="https://img.shields.io/badge/Watch_the_episode-@threat.decode-D7263D?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/threat.decode"><img src="https://img.shields.io/badge/Instagram-@threat.decode-171414?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <img src="https://img.shields.io/badge/License-DRL_1.1-F4EDE1?style=for-the-badge" alt="DRL 1.1">
</p>

[← All detections](../README.md)

# 🔍 ClickFix Detections

Hunting queries and detection rules from the Threat Decoded episode **"One Paste to Ransomware: How ClickFix Breaks Into Companies"**.

ClickFix is a fake "I'm not a robot" page that tells you to press **Win + R**, paste a command and hit **Enter**. The victim runs the malware themselves, so many tools never see a malicious download. This repo gives your SOC ready-to-run queries for every stage of the attack, from the paste to persistence to the AI agent used as a data thief.

## 📦 What's inside

| # | Detection | Sigma | KQL (Microsoft) | ES\|QL (Elastic) | ATT&CK |
|---|---|:-:|:-:|:-:|---|
| 1 | Pasted command saved in Run dialog history (RunMRU) | [yml](sigma/01_clickfix_runmru_registry.yml) | [kql](kql/01_clickfix_runmru_registry.kql) | [esql](esql/01_clickfix_runmru_registry.esql) | T1204.004, T1059.001 |
| 2 | Explorer starts a hidden PowerShell / mshta / msiexec downloader | [yml](sigma/02_clickfix_explorer_spawns_downloader.yml) | [kql](kql/02_clickfix_explorer_spawns_downloader.kql) | [esql](esql/02_clickfix_launch_hidden_downloader.esql) ¹ | T1204.004, T1105 |
| 3 | TerminalFix (Win + X, I): Windows Terminal downloads to ProgramData / Temp | [yml](sigma/03_terminalfix_terminal_spawns_downloader.yml) | [kql](kql/03_terminalfix_terminal_spawns_downloader.kql) | ¹ | T1204.004, T1059.001 |
| 4 | Hourly hidden PowerShell "repair" task | [yml](sigma/04_hourly_hidden_powershell_task.yml) | [kql](kql/04_hourly_hidden_powershell_task.kql) | ² | T1053.005 |
| 5 | AI coding agent (OpenCode) started by a script from AppData | [yml](sigma/05_ai_agent_from_user_profile_by_script.yml) | [kql](kql/05_ai_agent_from_user_profile_by_script.kql) | ² | T1059, T1005 |
| 6 | **Kill-chain roll-up**: hosts with 2+ stages in 24 hours | | [kql](kql/06_clickfix_killchain_rollup.kql) | [esql](esql/03_clickfix_killchain_rollup.esql) | |

¹ The ES|QL launch hunt covers both Explorer and Windows Terminal.
² Covered as stages of the ES|QL kill-chain roll-up. For a standalone ES|QL version, convert the Sigma rule (see below).

```
clickfix/
├── sigma/   Sigma rules (vendor-neutral YAML)
├── kql/     Microsoft Defender XDR advanced hunting / Microsoft Sentinel
└── esql/    Elastic Security ES|QL (Elastic Defend data)
```

## 🚀 How to use

**Microsoft Defender XDR / Sentinel (KQL)**
Open *Hunting → Advanced hunting*, paste a `.kql` file and run. The queries use the `DeviceProcessEvents` and `DeviceRegistryEvents` tables, so in Sentinel you need the Microsoft Defender XDR connector streaming those tables.

**Elastic Security (ES|QL)**
Open *Discover*, switch to ES|QL, paste a `.esql` file and run. Written for Elastic 8.15+ / 9.x with Elastic Defend data (`logs-endpoint.events.*`).

**Any other SIEM (Sigma)**
Convert the rules with [sigma-cli](https://github.com/SigmaHQ/sigma-cli), for example:

```bash
pip install sigma-cli
sigma plugin install elasticsearch
sigma convert -t esql -p ecs_windows clickfix/sigma/
```

### Telemetry you need

- Process creation with full command lines (Sysmon Event ID 1, or Windows Event 4688 with command-line logging on, or an EDR)
- Registry value changes for `RunMRU` (Sysmon Event ID 13, or an EDR)
- PowerShell Script Block Logging (Event ID 4104) helps when you investigate a hit

## 🧪 Testing status

- All five Sigma rules parse and convert cleanly with pySigma (Elastic and Microsoft Defender backends).
- The KQL and ES|QL queries are hand-written and **have not yet been run against live data**.
- Treat everything here as `experimental`. Run as hunts first, tune the allowlists for your admins and developers, then promote to alerts.

Found a false positive or a better filter? Open an issue or a pull request.

## 🧭 Also use the maintained community rules

- SigmaHQ: [Potential ClickFix Execution Pattern - Registry](https://github.com/SigmaHQ/sigma/blob/master/rules/windows/registry/registry_set/registry_set_potential_clickfix_execution.yml)
- Elastic prebuilt rule: *Potential ClickFix Command via Windows Run Dialog*

## 📰 Sources

- Microsoft Threat Intelligence: [ClickFix campaign targets crypto users with AI coding agent](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/) (8 Dec 2026)
- Microsoft Threat Intelligence: [TerminalFix campaign deploys reverse tunnel through multistage intrusion](https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/) (28 Aug 2026)
- Microsoft Threat Intelligence: [Think before you Click(Fix)](https://www.microsoft.com/en-us/security/blog/2025/08/21/think-before-you-clickfix-analyzing-the-clickfix-social-engineering-technique/) (21 Aug 2025)
- Halcyon: Clipboard to Encryption, ClickFix in ransomware campaigns (2026)
- Sekoia: Interlock ransomware (Apr 2025) · ReliaQuest: ClickFix, Deno and LeakNet (Mar 2026)

## 🛡️ Not a defender? Two habits that stop ClickFix

- No real CAPTCHA ever asks you to press Win + R or paste anything. Close the page.
- On a work laptop? Don't fix it yourself. Report it to your security team right away.

In India, call the cyber crime helpline **1930** or report at [cybercrime.gov.in](https://cybercrime.gov.in).

## 📜 License

Rules and queries are released under the [Detection Rule License (DRL) 1.1](../LICENSE). Keep the `author: Threat Decoded` credit and a link back to this repo when you share them.

<p align="center"><sub>Threat Decoded · Hacks explained in 60 seconds · Educational and defensive use only 🔐</sub></p>
