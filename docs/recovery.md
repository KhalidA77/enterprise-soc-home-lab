# Recovery and startup runbook

## Observed issues and recovery

- VMware host storage became full during the SIEM session. Host disk space was freed; guest storage was checked separately. Never delete VMDK or snapshot files manually to reclaim space.
- CLIENT01 and SIEM01 shared 10.10.10.20. Windows marked the address Duplicate and fell back to 169.254.x.x. CLIENT01 was reassigned 10.10.10.30/24 with gateway 10.10.10.2 and DNS 10.10.10.10. DNS cache was flushed and registration requested. WinRM and domain secure-channel tests then succeeded.
- WEF sources remained inactive after network recovery. Collector logs reported exhausted retries. The Sysmon subscription was backed up and recreated from saved XML; WEC was restarted and the workstation subscription temporarily disabled. Fresh Sysmon events appeared. The workstation subscription was then backed up and recreated from its saved XML. Both subscriptions subsequently reported active sources and recent heartbeats. The exact individual action responsible for restoring all forwarding was not isolated.
- Wazuh manager and indexer experienced startup timeouts. Starting the indexer, stopping the manager cleanly, then starting the manager restored services. No permanent timeout change was established.

## Safe shutdown

1. CLIENT01: `shutdown /s /t 0` in elevated PowerShell; verify powered off.
2. DC01: same command; verify powered off.
3. SIEM01: `sudo shutdown -h now`; verify powered off.

## Tested startup order

1. DC01: confirm DNS, NTDS, Netlogon, KDC, EventLog, WinRM, Wecsvc and WazuhSvc running.
2. SIEM01: confirm all four Wazuh-related services active. Indexer may initially show activating; recheck before intervention.
3. CLIENT01: confirm services running, secure channel healthy and WinRM reachable.
4. Generate benign endpoint activity; verify fresh timestamps on DC01 and a fresh alert in Wazuh.

On December 8 all three VMs passed this ordered cold-start procedure without manual repairs. Fresh Sysmon and Security events reached DC01, and rule 100100 fired in Wazuh. This establishes one successful controlled restart, not a guarantee of recovery after every outage.

If a future test fails, collect service status, current IP/DNS settings, WEF runtime status and recent collector/source logs before changing configuration. Avoid deleting subscriptions or logs unless the evidence warrants it and configuration is backed up.
