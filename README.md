# Wazuh SOC Home Lab

**Windows 11 endpoint monitoring with Wazuh 5.0.0 on Ubuntu 24.04 LTS**  
VirtualBox · 27 and 28 December 2026 · [Raj Kumar](https://github.com/picachu7048)

I built a single-node Wazuh lab and enrolled the Windows laptop hosting the VM as its first monitored endpoint. I followed three findings back to their sources. One I could verify from Windows, one needed more context, and one led to a specific package update.

## Investigation results

| Question | Evidence | Decision |
| --- | --- | --- |
| Did Windows remember previous passwords? | CIS check `26000` failed. Windows reported `None` for password history. | Confirmed a local policy gap against the selected benchmark. |
| Did a registry change mean someone deleted shadow copies? | File Integrity Monitoring recorded a change under `VSS\Diag\VolSnap` mapped to ATT&CK `T1112`. | The change is real. Its cause and impact remain open. |
| Which package should I check first? | Wazuh matched `certifi 2025.6.15` to `CVE-2026-144304` with a 9.1 score. | Identify the Python environment, then update and rescan. Patch status is unverified. |

## How telemetry reached the dashboard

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
```

The browser and the agent used different connections to the same VM. Getting a dashboard login working only proved the browser path. The useful milestone was seeing **one active agent**, then finding inventory and registry events associated with agent `001`.

![Agent summary with one active Windows endpoint in the default group and no disconnected agents](https://github.com/user-attachments/assets/eda04eb9-8330-424f-aa23-ede8f5075b7e)

## What I measured

| Dashboard view | Observation | Interpretation |
| --- | ---: | --- |
| Security Configuration Assessment | 122 passed, 351 failed, 9 N/A | 25.793% of applicable checks passed against the selected Enterprise benchmark. The endpoint ran Home. |
| Threat Hunting | 81 findings | 61 medium, 10 low, 10 informational. No high or critical hits in this view. |
| Vulnerability Detection | 330 matches | 4 critical, 191 high, 126 medium, 9 low. This view measures software exposure. |

The critical package matches and the absence of critical hunting hits can coexist. One view asks whether an installed version has a known vulnerability. The other asks which events matched detection rules during a time window.

## Where the lab stopped

The dashboard became unreachable after a Wi-Fi switch. I had already seen the VM receive different addresses during setup. A stale host mapping was a plausible explanation. I did not capture the post-switch service state or verify recovery. The results here describe the earlier working session.

I kept credentials, enrollment tokens, private addresses, personal directories and host-specific identifiers out of the published evidence.
