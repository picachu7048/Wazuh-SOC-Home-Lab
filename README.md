<h1 align="center">🛡️ Wazuh SOC Home Lab</h1>

<p align="center"><a href="https://picachu7048.github.io/#wazuh"><strong>View Wazuh SOC Home Lab on my portfolio</strong></a></p>

<p align="center"><strong>Medium</strong> &nbsp;·&nbsp; <a href="https://medium.com/@picachuarmy199114/why-wazuh-showed-4-critical-vulnerabilities-and-0-critical-alerts-22ab72f0162e">Why Wazuh Showed 4 Critical Vulnerabilities and 0 Critical Alerts</a></p>

<p align="center">
  <strong>Windows endpoint monitoring, alert triage and vulnerability assessment</strong><br>
  <a href="https://github.com/picachu7048">Raj Kumar</a> &nbsp;·&nbsp; 27–28 December 2026
</p>

<p align="center">
  <a href="SETUP.md"><strong>⚙️ Setup guide</strong></a> &nbsp; · &nbsp;
  <a href="MONITORING.md"><strong>🔍 Threat hunting</strong></a> &nbsp; · &nbsp;
  <a href="SETUP.md#5-recovery-checklist-for-the-later-wi-fi-change"><strong>🧰 Recovery checklist</strong></a>
</p>

## 💻 Tech Stack

![Wazuh 5.0.0](https://img.shields.io/badge/Wazuh%205.0.0-0068B4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEyIDEgMiA1djZjMCA2IDUgMTAgMTAgMTIgNS0yIDEwLTYgMTAtMTJWNVpNNiAxMWwyLTIgMyAzIDUtNSAyIDItNyA3WiIvPjwvc3ZnPg%3D%3D)
![Windows 11](https://img.shields.io/badge/Windows%2011-137DD0?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEgM2w5LTF2OUgxWm0xMC0xIDEyLTJ2MTFIMTFaTTEgMTJoOXY5bC05LTFabTEwIDBoMTJ2MTJsLTEyLTJaIi8%2BPC9zdmc%2B)
![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu%2024.04-D74615?style=for-the-badge&logo=ubuntu&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-354D70?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEyIDAgMSA1djE0bDExIDUgMTEtNVY1Wk01IDZsNy0zIDcgMy03IDNabS0xIDIgNyAzdjlsLTctM1ptOSAzIDctM3Y5bC03IDNaIi8%2BPC9zdmc%2B)
![PowerShell](https://img.shields.io/badge/PowerShell-6243A8?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTUgM2gxOWwtNSAxOEgwWk05IDYgNyA4bDQgNC02IDQgMiAyIDgtNlptMiAxMHYyaDZ2LTJaIi8%2BPC9zdmc%2B)
![Bash](https://img.shields.io/badge/Bash-087B61?style=for-the-badge&logo=gnubash&logoColor=white)

I ran Wazuh in an Ubuntu VM and monitored the Windows laptop hosting it. I followed three findings from the dashboard back to the evidence on the endpoint.

## 🔎 Investigations

| Case report | What I found | Decision |
| :--- | :--- | :--- |
| [**01 · Password history**](PASSWORD-POLICY.md) | CIS check `26000` failed. Windows reported `None` for password history. | 🟢 **Verified** · The local policy fell short of the selected benchmark. |
| [**02 · Registry change**](REGISTRY.md) | Wazuh mapped a change under `VSS\Diag\VolSnap` to MITRE ATT&CK `T1112`. | 🟠 **Open** · The event alone could not establish whether anyone deleted shadow copies. |
| [**03 · Critical CVE**](VULNERABILITY.md) | Wazuh matched `certifi 2025.6.15` to `CVE-2026-144304` with a score of **9.1**. | 🔴 **Update needed** · Check the Python environment, patch and rescan. Remediation remains unverified. |

## 📊 Dashboard snapshot

![Agent summary with one active Windows endpoint in the default group and no disconnected agents](https://github.com/user-attachments/assets/eda04eb9-8330-424f-aa23-ede8f5075b7e)

| Dashboard view | Observation | Breakdown |
| --- | ---: | --- |
| Configuration assessment | **25.793%** passed | 122 passed · 351 failed · 9 N/A |
| Threat hunting | **81** findings | 61 medium · 10 low · 10 informational |
| Vulnerability detection | **330** matches | 4 critical · 191 high · 126 medium · 9 low |

**Why four critical vulnerabilities and zero critical hunting hits?** The vulnerability scan compared installed packages with known advisories. Threat Hunting counted events that matched detection rules during the selected 24 hours.

The configuration score uses the CIS Windows 11 Enterprise benchmark against a Windows 11 Home endpoint. I checked the [password history finding](PASSWORD-POLICY.md) directly with `net accounts`.

## 🌐 Lab architecture

```mermaid
flowchart TB
    subgraph Laptop["Windows 11 Home · physical host"]
        OS["Event logs, registry and inventory"] --> Agent["Wazuh agent 001"]
        Browser["Analyst browser"]
    end
    subgraph VM["Ubuntu 24.04 LTS · VirtualBox guest"]
        Manager["Wazuh manager"] --> Indexer["Wazuh indexer"]
        Dashboard["Wazuh dashboard"] -->|Search| Indexer
        Dashboard -->|Agent status| Manager
    end
    Agent -->|TCP 1517| Manager
    Browser -->|HTTPS 443| Dashboard

    classDef endpoint fill:#123A60,stroke:#459DE4,color:#FFFFFF
    classDef server fill:#084D48,stroke:#2BBFA5,color:#FFFFFF
    classDef client fill:#493486,stroke:#AB94F4,color:#FFFFFF
    class OS,Agent endpoint
    class Manager,Indexer server
    class Browser,Dashboard client
```

The browser reached the dashboard over HTTPS on port `443`. The agent sent telemetry to the manager on port `1517`. To verify both paths, I checked that agent `001` was active and opened its inventory and registry events in the dashboard.

## 🧰 Recovery notes

The dashboard became unreachable after a Wi-Fi switch. The VM had received different addresses during setup, so a stale host mapping was one possible cause. I could not verify the service state or recovery after the switch. The captures above show the earlier working session.

[**Open the recovery checklist →**](SETUP.md#5-recovery-checklist-for-the-later-wi-fi-change)

<details>
<summary><strong>📷 Evidence and privacy</strong></summary>

The six pages use 14 excerpts from my own lab captures. I cropped them to keep the relevant fields readable and exclude credentials, enrollment tokens, local IP addresses, personal paths and device identifiers. Some excerpts are in grayscale. Times follow the dashboard display.

</details>

## 👨‍💻 More from Raj

[![GitHub](https://img.shields.io/badge/GitHub-24292F?style=flat&logo=github&logoColor=white)](https://github.com/picachu7048)
[![Toolbox](https://img.shields.io/badge/Toolbox-097151?style=flat&logo=android&logoColor=white)](https://github.com/picachu7048/Toolbox)
