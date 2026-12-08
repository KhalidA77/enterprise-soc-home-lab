# CompanyLab | Enterprise SOC Home Lab

**Active Directory · Windows Event Forwarding · Sysmon · Wazuh SIEM · Detection Engineering**

I built and tested a three-VM security monitoring environment in VMware Workstation to practice the responsibilities of a SOC analyst and enterprise IT administrator. The lab collects Windows endpoint telemetry centrally, generates security alerts, and supports investigation of simulated incidents.

## Architecture

```mermaid
flowchart TD
  C[CLIENT01 / Windows workstation / 10.10.10.30] -->|WEF via WinRM| D[DC01 / Windows Server 2025 / 10.10.10.10]
  D -->|Wazuh agent| S[SIEM01 / Ubuntu 24.04 LTS / 10.10.10.20]
  S --> W[Wazuh dashboard / threat hunting]
  D -. AD and DNS .-> C
```

| System | Responsibilities |
|---|---|
| CLIENT01 | Domain-joined endpoint; Sysmon, Security and PowerShell telemetry |
| DC01 | Active Directory, DNS, Group Policy, Windows Event Collector, Wazuh agent |
| SIEM01 | Wazuh manager, indexer, dashboard and Filebeat |

Domain: `companylab.test`; subnet: `10.10.10.0/24`; gateway: `10.10.10.2`. These are private lab addresses.

## Implementation and skills

- Configured Active Directory, domain users, groups, workstation membership and Group Policy.
- Configured centralized source-initiated Windows Event Forwarding for Security, PowerShell and Sysmon logs.
- Deployed Wazuh and configured its Windows agent on the collector to monitor ForwardedEvents.
- Investigated DNS, Kerberos, WinRM, duplicate addressing and subscription runtime errors.
- Built and validated a custom Wazuh authentication detection, including positive and negative tests.
- Conducted alert triage, authentication timeline analysis, and an orderly cold-start recovery test.

## Detection results

| Scenario | Evidence | Result |
|---|---|---|
| Failed authentication | Windows 4625, Wazuh 60122, level 5 | Passed |
| Encoded PowerShell | Sysmon 1, Wazuh 92057, level 12; MITRE T1059.001 | Passed |
| Monitored account failed authentication | Custom rule 100100, level 8 | Passed |
| Non-monitored username | Default rule 60122; custom rule absent in test result | Passed |
| Cold-start recovery | Fresh forwarded events and custom alert after ordered startup | Passed |

![Encoded PowerShell detection](evidence/03-encoded-powershell.png)

![Custom rule after cold start](evidence/07-post-restart-custom-alert.png)

![Negative control](evidence/08-negative-control.png)

## Documentation

- [Implementation and operational notes](docs/implementation.md)
- [SOC investigation and test report](docs/investigations.md)
- [Troubleshooting and recovery runbook](docs/recovery.md)
- [Custom rule example](rules/custom-authentication.xml)
- [Evidence index](evidence/README.md)
- [Resume and interview notes](docs/resume.md)

## Scope and limitations

All activity took place in an authorized personal lab. This is a single-collector, single-SIEM design, not a production high-availability deployment. The cold-start test demonstrated recovery once using an ordered boot sequence; long-term uptime and arbitrary startup order have not been validated. The custom rule matches a username, not a specific domain SID or brute-force threshold. Some forwarded PowerShell script-block events were visible on DC01 without a corresponding Wazuh alert; an alerts view is not a complete raw-event archive. No claim of actual malware compromise is made.

Technical validation completed December 8, 2026. Public documentation uses a generic monitored username in the sample rule; screenshots are selectively redacted. No production credentials are included.
