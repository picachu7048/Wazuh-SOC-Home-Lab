# Case 02 | A registry change under Volume Shadow Copy

[Lab overview](README.md) · File Integrity Monitoring · Agent `001` · 28 December 2026

**Decision.** I confirmed a registry value changed. I left the cause open because the event did not identify the writing process or establish whether a shadow copy was deleted.

## The lead

The File Integrity Monitoring (FIM) view returned 71 hits in its selected window. I opened a medium-severity change and inspected the document fields. The word `DeleteProcess` in the value name caught my attention. It was a label under a diagnostics key. I needed independent evidence to determine what happened to the backups.

| Field | Observed value |
| --- | --- |
| `@timestamp` | 28 Dec 2026, 21:25:10.312, as displayed in the dashboard |
| `event.created` | 21:25:11.049 on the same date |
| `event.dataset` | `wazuh.fim` |
| `event.category` / `event.action` | `registry` / `modified` |
| `event.type` / `event.outcome` | `change` / `success` |
| Registry key | `HKLM\System\CurrentControlSet\Services\VSS\Diag\VolSnap` |
| Value name | `Volume{redacted}DeleteProcess (Leave)` |
| Data type | `REG_BINARY` |

![Wazuh FIM document showing the registry modification, changed digest fields and event creation time](https://github.com/user-attachments/assets/18c20a73-858f-4441-ac8f-d269b098caa5)

The three changed fields describe the MD5, SHA-1 and SHA-256 digests of the registry data. A single change to the binary value can change all three digests. I counted this as **one event**. The outcome field alone says nothing about the success of a backup or restore operation.

![Registry key under the VSS diagnostics branch with type REG_BINARY and hive HKLM](https://github.com/user-attachments/assets/d7f7c847-b8ed-4566-9b16-14782cb785c8)

## Interpreting the rule

The rule mapped the event to [ATT&CK T1112, Modify Registry](https://attack.mitre.org/techniques/T1112/). Wazuh displayed Persistence and Defense Impairment as associated tactics. A technique label gives me a way to organize the investigation. Attributing intent requires the process, account and surrounding activity.

![The Wazuh rule has medium severity and maps to T1112 Modify Registry](https://github.com/user-attachments/assets/b691c2e4-7537-4d6c-b415-fcee9a179e30)

## Follow-up plan

These are the pivots I would run on the next available session. The original collection ended before I could correlate them.

1. **Rebuild the timeline.** Confirm the dashboard and Windows time zones, then start with a five-minute window on either side of the event. Filter by agent `001`, dataset `wazuh.fim` and the registry key above.
2. **Check the backup explanation.** Review VSS entries in the Windows Application log, VolSnap entries in System, scheduled jobs and backup history. Look for a corresponding operation, its result and an expected maintenance window.
3. **Look for the writer.** If available, correlate registry telemetry with process creation, account, parent process and command line. Check whether the process belongs to the expected backup software. Document missing audit coverage explicitly.
4. **Check impact.** Compare restore-point or backup inventory with a known earlier state. A current list alone cannot show what existed before the event.

| If the additional records show… | Disposition |
| --- | --- |
| A scheduled backup, matching expected process and consistent backup inventory | Document the expected activity and close with the supporting records. |
| An unexpected process, unexplained backup loss or other defense changes | Preserve the timeline and escalate for incident review. |
| No logs covering the time window | Keep the result inconclusive and record the telemetry gap. |

[How Wazuh monitors changes to files and registry entries](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
