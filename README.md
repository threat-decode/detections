<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="Threat Decoded: Hacks explained in 60 seconds" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.youtube.com/@threat.decode"><img src="https://img.shields.io/badge/YouTube-@threat.decode-D7263D?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/threat.decode"><img src="https://img.shields.io/badge/Instagram-@threat.decode-171414?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <img src="https://img.shields.io/badge/License-DRL_1.1-F4EDE1?style=for-the-badge" alt="DRL 1.1">
</p>

# 🛡️ Threat Decoded Detections

Detection rules and hunting queries from Threat Decoded episodes. Every time we break down an attack on YouTube, the rules your SOC can use to catch it land here, in their own folder.

Each folder has the same layout:

```
<attack>/
├── README.md   what the attack is, what each rule catches, how to run it, sources
├── sigma/      Sigma rules (vendor-neutral YAML)
├── kql/        Microsoft Defender XDR advanced hunting / Microsoft Sentinel
└── esql/       Elastic Security ES|QL
```

## 📚 Episodes

| Attack | Episode | What's inside | Added |
|---|---|---|---|
| [**ClickFix**](clickfix/) | One Paste to Ransomware: How ClickFix Breaks Into Companies | 5 Sigma · 6 KQL · 3 ES\|QL, incl. a kill-chain roll-up | Dec 2026 |
| [**Binance job interview**](binance-job-interview/) | The $6.3 Billion Job Interview: Inside the Binance Heist | 5 Sigma · 5 KQL · 2 ES\|QL, incl. a roll-up for Macs | Dec 2026 |

## 🚀 Quick start

- **Microsoft Defender XDR / Sentinel:** paste a `.kql` file into *Advanced hunting*.
- **Elastic Security:** paste a `.esql` file into *Discover* in ES|QL mode.
- **Anything else:** convert the Sigma rules with [sigma-cli](https://github.com/SigmaHQ/sigma-cli).

Everything starts as `experimental`. Run it as a hunt, tune it on your own data, then turn it into an alert.

## 🤝 Contributing

Found a false positive, a better filter, or a new variant? Open an issue or a pull request against the attack's folder.

## 📜 License

All rules and queries are released under the [Detection Rule License (DRL) 1.1](LICENSE). Keep the `author: Threat Decoded` credit and a link back to this repo when you share them.

<p align="center"><sub>Threat Decoded · Hacks explained in 60 seconds · Educational and defensive use only 🔐</sub></p>
