# From endpoint inventory to a hunting lead

[Lab overview](README.md) · Windows 11 Home Single Language · Agent `001`

My first check after enrollment was whether the dashboard could answer a question about this specific laptop. I used the agent ID throughout. The inventory told me what was present, then I switched to a time-bounded view to investigate what changed.

## 1. Build a baseline

In IT Hygiene I selected the Windows endpoint and opened its software inventory. The dashboard showed **325 unique packages across 359 hits**, with Windows, PyPI and npm represented. That distinction mattered later when I needed to locate a particular Python package.

![Software inventory showing 325 unique packages, 359 hits and three package types](https://github.com/user-attachments/assets/c6b318f0-4873-4953-bd9e-59b5e25c3cad)

| View | Captured observation | Why I checked it |
| --- | --- | --- |
| Operating system | Windows 11 Home Single Language, 24H2 | Confirm the edition before judging a benchmark. |
| Updates and browser inventory | 78 Windows update entries, 65 extensions | Establish which software sources need review. |
| Processes and services | 382 processes, 811 unique services across 822 hits | Build a list to compare with services and processes seen during a future alert. |
| Users and groups | 10 users, 17 unique groups | Identify the local account context to investigate if a rule mentions an account. |
| Network | 18 addresses, 119 listeners | Check interface and binding details before inferring network exposure. |
| FIM inventory | 41 files and 12,112 registry keys | Identify which monitored objects could produce a change record. |

These are snapshots of a running laptop. A listener can be bound to a loopback interface, and an installed package can be unused. Neither count measures the number of externally accessible services.

## 2. Compare the views

I selected the last 24 hours in Threat Hunting and kept the Windows agent filter. Adding the visible severity buckets gave **81 findings**.

![Threat Hunting for agent 001 showing zero critical, zero high, 61 medium, 10 low and 10 informational hits](https://github.com/user-attachments/assets/e7e9c999-7ef1-4be9-a99f-eaee0cece744)

| Dashboard view | Hits shown | How I used the result |
| --- | ---: | --- |
| Threat Hunting | 81 | Started with the 61 medium findings, the highest severity visible in this window. |
| MITRE ATT&CK | 77 | Reviewed mapped techniques, including T1112 and T1078. |
| File Integrity Monitoring | 71 | Opened a registry change and read its individual fields. |
| Malware Detection | 0 IOC matches | Recorded a negative result for this filter and time window only. |

I opened these views several minutes apart. Their rolling time windows differed and the same registry event could appear in several views. Adding the counts would double-count activity. For an exact comparison I would freeze the start and end times and correlate individual event identifiers.

## 3. Reproduce the registry pivot

In the dashboard, use the filter controls to narrow the results one field at a time. The field values below come from the inspected document. To reproduce this on another endpoint, substitute its agent ID and choose a window that contains its own events.

| Field | Value for this investigation |
| --- | --- |
| `wazuh.agent.id` | `001` |
| `event.dataset` | `wazuh.fim` |
| `event.category` | `registry` |
| `event.action` | `modified` |
| `wazuh.rule.mitre.technique.id` | `T1112` |

Open a matching document and compare the timestamp, hive, key, value name and changed fields. Check surrounding documents for context. A rule can identify the operation while leaving the responsible process unknown.

## 4. Choose the right next check

- A failed configuration check led to [a comparison with Windows account policy](PASSWORD-POLICY.md).
- A medium-severity event led to [an investigation of a VSS registry value](REGISTRY.md).
- A critical package match led to [a version and advisory comparison](VULNERABILITY.md).

No controlled attack simulation was required to obtain these records. They came from the enrolled endpoint during normal lab use.
