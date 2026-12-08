# Resume and interview notes

## Enterprise SOC & Active Directory Home Lab | Personal Project

- Built a three-VM enterprise-style SOC lab using VMware, Windows Server Active Directory, Sysmon, Windows Event Forwarding and Wazuh SIEM to centralize endpoint security telemetry.
- Developed and validated a custom Wazuh detection for targeted account authentication failures; tested positive and negative controls and persistence across a full shutdown/restart.
- Investigated failed logons, encoded PowerShell execution and likely benign file-creation alerts using event logs, MITRE ATT&CK mappings and authentication timelines.
- Troubleshot duplicate IP addressing, DNS/WinRM connectivity, event subscription failures and SIEM service startup timeouts; documented an ordered recovery procedure.

## Interview talking point

The most challenging part was distinguishing a functioning service from a functioning data pipeline. Both the collector and agent could be running while endpoint events were absent. I checked network addressing, DNS and domain trust, then source subscription runtime status and fresh event timestamps. I validated recovery at the dashboard rather than relying only on service status. Finally I tested a custom rule against both a monitored and a non-monitored username to verify its behavior.
