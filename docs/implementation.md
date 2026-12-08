# Implementation and operational notes

## Environment

VMware Workstation; Windows Server 2025 domain controller; Windows workstation; Ubuntu 24.04 LTS SIEM. Wazuh manager reported version 4.14.10 during the lab session. The SIEM guest had approximately 7.7 GiB RAM and 54 GiB root filesystem, with 24 GiB available during recovery.

## Build sequence

1. Create the virtual network and assign unique static addresses. DC01: .10; SIEM01: .20; CLIENT01: .30 on 10.10.10.0/24.
2. Establish the companylab.test Active Directory domain and DNS on DC01; join CLIENT01 and configure domain accounts and policy.
3. Configure Windows auditing and PowerShell script-block logging. Install and configure Sysmon on CLIENT01.
4. Configure source-initiated WEF using the Workstation Event Collection GPO. Subscription manager: `Server=http://DC01.companylab.test:5985/wsman/SubscriptionManager/WEC,Refresh=60`.
5. Configure the collector subscriptions `CompanyLab-Sysmon-Events` and `CompanyLab-Workstation-Events`. Both use push delivery, RenderedText, ForwardedEvents, and no historical event read on creation. The workstation subscription selects Security 4624, 4625, 4634, 4688 and PowerShell 4104. Sysmon subscription selects its operational channel. NETWORK SERVICE channel-read access was separately validated during troubleshooting.
6. Deploy Wazuh on SIEM01, enroll DC01, and add ForwardedEvents collection to the Windows agent. Relevant agent configuration fragment (not a complete ossec.conf):

```xml
<localfile>
  <location>ForwardedEvents</location>
  <log_format>eventchannel</log_format>
</localfile>
```

7. Verify the original computer field in Wazuh (`data.win.system.computer`) rather than relying on the reporting agent name, since DC01 represents forwarded endpoint events.
8. Add the custom authentication rule in `/var/ossec/etc/rules/local_rules.xml`, validate with `sudo /var/ossec/bin/wazuh-analysisd -t`, restart the manager, and verify positive and negative controls.

## Verification

On DC01 (elevated PowerShell):

```powershell
Get-Service WinRM,Wecsvc,WazuhSvc,EventLog
wecutil gr "CompanyLab-Sysmon-Events"
wecutil gr "CompanyLab-Workstation-Events"
Get-WinEvent -LogName ForwardedEvents -MaxEvents 15 | Select-Object TimeCreated,Id,MachineName,ProviderName
```

On CLIENT01 (elevated PowerShell):

```powershell
Get-Service WinRM,*Sysmon*,EventLog
Test-ComputerSecureChannel -Verbose
Test-WSMan DC01.companylab.test
```

On SIEM01:

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
ip -4 addr show ens33
```

These are implementation notes reconstructed from the actual lab checkpoints, not a complete unattended installation guide. Full GPO exports, exact Sysmon XML, and full Wazuh configuration were not exported into this portfolio.
