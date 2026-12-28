# Case 01 | Did Windows enforce password history?

[Lab overview](README.md) · Security Configuration Assessment · Agent `001`

**Decision.** Windows confirmed the failed check. I recorded a local configuration gap and left remediation open.

## Start with the scope of the scan

I opened the assessment for the Windows agent. Wazuh evaluated the **CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0** against a machine running **Windows 11 Home Single Language**. I needed to check which controls made sense for this edition before interpreting the score.

![Assessment summary showing 122 passed, 351 failed, 9 not applicable and a 25.793 percent score](https://github.com/user-attachments/assets/a5f3c11c-80ce-4f31-bcf2-8b295cf4cd5c)

The dashboard listed 482 checks. Removing the nine marked N/A left 473 applicable checks. Dividing 122 by 473 gives **25.793%** after rounding. That is the share of applicable checks passed in this scan. It cannot tell me the probability of compromise or certify an organization against CIS.

## Test a single result

I picked a check that Windows could answer directly. In the failed results I opened check `26000`. The benchmark expected the system to remember at least 24 previous passwords.

![Failed check 26000 for Enforce password history in the selected CIS Windows 11 policy](https://github.com/user-attachments/assets/56a3e557-cd0a-4a8a-98b6-c823bd1909bd)

I ran the local account policy query in Windows PowerShell.

```powershell
net accounts
```

![Windows reports Length of password history maintained as None](https://github.com/user-attachments/assets/f8672b1d-48c5-47f8-b647-294129b48217)

| Evidence | Value |
| --- | --- |
| Expected history | At least 24 previous passwords |
| Windows output | `Length of password history maintained: None` |
| Wazuh result | Failed |
| Scope | Local Windows policy at the time of collection |

**Why it matters.** This policy did not enforce a list of previously used passwords. A user could reuse an earlier password without this control stopping them. The output tells me nothing about whether anyone actually reused one. It also cannot establish the policy of a cloud identity provider.

## What would close the finding?

1. Verify which local accounts are governed by the setting and choose an appropriate baseline for the Windows edition.
2. Review minimum password age alongside history so users cannot immediately cycle back through the list. Agree on the values before changing a working laptop.
3. After an authorized change, repeat `net accounts`, allow the assessment to run again and compare the new result for the same agent, policy version and check ID.
4. Record before and after evidence or document a justified exception. This lab captured the **before** state only.

[Wazuh documentation on Security Configuration Assessment](https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html)
