<p align="center">
  <img src="assets/episode-thumbnail.png" alt="The $6.3 Billion Job Interview" width="100%">
</p>

[← All detections](../README.md)

# 🎭 Binance Job Interview Detections

Hunting queries and detection rules from the Threat Decoded episode **"The $6.3 Billion Job Interview: Inside the Binance Heist"**.

A fake company interviews a developer and asks them to run a "coding test" on their work Mac. A setup script swaps a trusted tool (`pyenv`) for a malicious copy, and the attackers move from that laptop to a stolen container deployment token. These rules look for each of those steps.

## 📦 What's inside

| # | Detection | Sigma | KQL (Microsoft) | ES\|QL (Elastic) | ATT&CK |
|---|---|:-:|:-:|:-:|---|
| 1 | Git clone from a host outside your allowlist, on a Mac | [yml](sigma/01_macos_git_clone_unapproved_host.yml) | [kql](kql/01_macos_git_clone_unapproved_host.kql) | ¹ | T1204.002 |
| 2 | Homebrew tool replaced by something other than Homebrew | [yml](sigma/02_macos_homebrew_tool_replaced.yml) | [kql](kql/02_macos_homebrew_tool_replaced.kql) | ¹ | T1554 |
| 3 | pyenv starts a network or scripting tool | [yml](sigma/03_macos_pyenv_spawns_downloader.yml) | [kql](kql/03_macos_pyenv_spawns_downloader.kql) | ¹ | T1059.004, T1071 |
| 4 | Kubernetes workload created outside the deployment pipeline | [yml](sigma/04_k8s_workload_created_outside_pipeline.yml) | [kql](kql/04_k8s_workload_created_outside_pipeline.kql) |  | T1610, T1528 |
| 5 | Pipeline deployment token used from outside the build network | [yml](sigma/05_k8s_deploy_token_new_source.yml) | [kql](kql/05_k8s_deploy_token_new_source.kql) |  | T1528, T1078 |
| 6 | **Roll-up**: Macs with 2+ stages in 24 hours | | | [esql](esql/01_binance_job_interview_rollup.esql) | |
| 7 | **Template**: signed payment with no matching withdrawal request | | | [esql](esql/02_signing_without_withdrawal.esql) | |

¹ Covered as a stage of the ES|QL roll-up. For a standalone version, convert the Sigma rule.

## ✏️ Edit before you run

- `YOUR-ORG` and `git.your-company.example`: your approved code hosts
- `YOUR-CI-DEPLOYER`: the service account your pipeline deploys with
- `10.20.30.0/24`: your build server network
- `signing-audit` and `withdrawals`: placeholder index names that need a shared `request_id`

## 🔌 Telemetry you need

- Process and file events from your Macs (an EDR on every Mac, not only on Windows)
- Kubernetes audit logs. The KQL uses the AKS resource-specific table `AKSAudit`
- Logs from the system that signs or approves payments

## 🧪 Testing status

- All five Sigma rules parse and convert with pySigma (Elastic backend). Rules 1 to 4 also gave the right answer on 16 made-up events. Rule 5 was only checked for conversion.
- The KQL and ES|QL queries are hand-written and **have not been run**.
- Rule 1 is noisy with developers. Use it as a clue or inside the roll-up, not as an alert.
- Treat everything here as `experimental`. Hunt first, tune, then alert.

## 🚨 If you get a hit

1. Isolate the Mac, but don't wipe it. Keep the repository too.
2. Ask the developer, kindly, if anyone sent them code to run.
3. Cancel every token, session and key on that Mac. Changing a password doesn't cancel a token.
4. Check which internal tools that developer can publish to, and who installed recent updates.
5. Search every other Mac for the same host and file.

## 📰 Sources

- [FBI alert I-121726-PSA](https://www.ic3.gov/PSA/2026/PSA261217) (17 Dec 2026), which also lists the fake company's domains
- [Binance incident report](https://www.binance.com/en/blog/community/3229153443759566763)
- [ReversingLabs: what we know about the Binance heist](https://www.reversinglabs.com/blog/binance-heist-what-we-know-and-what-rl-sees-in-tradertraitors-toolkit)
- [Bitdefender Hot for Security](https://www.bitdefender.com/en-us/blog/hotforsecurity/job-interview-binances-6-3-billion-crypto-heist) (23 Dec 2026)

## 📜 License

[Detection Rule License (DRL) 1.1](../LICENSE). Keep the `author: Threat Decoded` credit and a link back to this repo when you share them.

<p align="center"><sub>Threat Decoded · Hacks explained in 60 seconds · Educational and defensive use only 🔐</sub></p>
