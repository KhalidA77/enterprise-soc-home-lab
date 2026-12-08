# SOC investigation and validation report

Date: December 7–8, 2026 (dashboard local time). Scope: authorized personal lab.

## 01 — File creation alert triage

Wazuh rule 92213 (level 15) matched Sysmon event 11 from CLIENT01. Three alerts involved `copilotapp.exe` creating files under a temporary unpacking directory, including manifest.json and domain_actions.dll. The executable's Authenticode signature was valid and identified Microsoft Corporation. The observed context was consistent with legitimate application unpacking. Disposition: likely benign/false positive, not conclusive proof of safety; hashes and behavior of all created files were not independently validated. MITRE mapping shown by Wazuh: T1105.

## 02 — Encoded PowerShell

A harmless encoded command was run inside CLIENT01. Wazuh generated rule 92057, level 12, based on Sysmon process creation (event 1); rule 67027 also recorded process creation. The alert exposed parent/child PowerShell processes, command line and account context. MITRE mapping: T1059.001 (PowerShell). Disposition: true detection of simulated suspicious behavior, not actual malware execution. PowerShell event 4104 was also visible in DC01 ForwardedEvents; it was not established that it generated a Wazuh alert.

## 03 — Custom authentication rule

A custom child of default rule 60122 raises failed authentication for a selected username from level 5 to level 8. Rule 100100 triggered during an intentional incorrect-password test. Event 4625 showed CLIENT01 as origin, the monitored account as target, logon type 2, local loopback ::1, and substatus 0xc000006a (wrong password). DC01 was the forwarding agent, SIEM01 the manager.

### Authentication timeline

| Local time (Dec 7) | Detection | Rule | Level |
|---|---|---|---|
| 21:46:10 | Failure | 60122 | 5 |
| 21:46:17 | Failure | 60122 | 5 |
| 22:30:32 | Failure | 100100 | 8 |
| 23:34:53 | Failure | 100100 | 8 |
| 23:35:07 | Failure | 100100 | 8 |
| 23:36:19 | Success | 60118 | 3 |
| 23:38:06 | Success | 60118 | 3 |

Five failed-login alerts and two successful-login alerts appeared in the selected window. In a production SOC, such a sequence warrants correlation with user activity, source and session context. Here the activity was authorized. No containment was performed; the exercise focused on triage and investigation rather than actual account isolation.

### Post-restart and negative controls

- Dec 8, 00:12:08: custom rule 100100 triggered after complete shutdown and ordered restart.
- Dec 8, 00:15:39: a test against a nonexistent username triggered default rule 60122 (level 5), not 100100.

The two controls support rule persistence and selectivity for the tested cases, not exhaustive coverage. The custom rule is username-specific; it does not correlate repeated failures or independently verify the domain.
