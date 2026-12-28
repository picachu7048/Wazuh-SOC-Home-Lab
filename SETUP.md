# Build notes and recovery checklist

[Back to the lab](README.md)

I wanted one laptop to play two roles. Windows would generate endpoint telemetry and give me a browser for triage. An Ubuntu guest would run the Wazuh stack. This made the connection between the host and the VM the first dependency to test.

## 1. Prepare the guest

| Resource | Starting point | Lab configuration |
| --- | --- | --- |
| CPU | 1 vCPU | 4 vCPUs |
| Memory | About 3 GB | 8 GB of the host's 16 GB |
| Dynamically allocated disk | About 30.6 GB | About 81.7 GB |
| Guest | Ubuntu 24.04 LTS | Single node, managed from the terminal |

The [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html) sizes its smallest 90-day example at 4 vCPUs, 8 GB RAM and 120 GB of storage. My disk was smaller. This was a short lab and I did not measure long-term retention.

### Make the extra space usable

Growing the VirtualBox disk increased the capacity visible to Linux. The partition and filesystem still had their original boundaries. I checked both before making changes.

```bash
lsblk -f
findmnt -no SOURCE,FSTYPE /
df -h /
```

For a rebuild, first back up the guest and power it off before expanding its virtual disk in VirtualBox. After booting, confirm that free space immediately follows the partition to expand. My root filesystem was ext4 directly on `/dev/sda2`. These commands apply to that layout only. An LVM, encrypted or XFS layout needs a different procedure.

```bash
sudo apt update
sudo apt install cloud-guest-utils
sudo growpart /dev/sda 2
lsblk -f
sudo resize2fs /dev/sda2
df -h /
```

The last check showed about **81G total, 15G used and 63G available** on `/`. I used the guest's available space to plan the install.

## 2. Install and validate the single node

I checked listeners with `sudo ss -tulpn` before installation. Other services already occupied ports including 80 and 8000. My browser needed TCP 443 and my Wazuh 5 agent needed TCP 1517. I kept these services limited to the lab network.

For a **fresh** Ubuntu VM, these are the equivalent [5.0.0 installation assistant](https://documentation.wazuh.com/current/user-manual/reference/installation-utilities/installation-assistant.html) commands. Review the downloaded script before granting it root access. Skip this step on an existing installation.

```bash
curl -fsSO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh
sudo bash ./wazuh-install-5.0.0.sh -a -id
```

The `-a` option puts the manager, indexer and dashboard on one guest. The `-id` option installs dependencies. I kept the generated credentials and installation archive private.

```bash
sudo grep -F 'Installation finished' /var/log/wazuh-install.log
sudo systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard
hostname -I
```

I missed the live completion screen. The installer log preserved the finish line on 27 December. A `ClosedSelectorException` also appeared in the output. I used later dashboard access and live endpoint data to establish what worked. An installer finish line alone cannot establish current service health.

![Installer log showing Installation finished on 27 December 2026](https://github.com/user-attachments/assets/b27f3ae5-dc20-4a06-8792-aa6c184dcb42)

## 3. Connect from Windows

I opened the HTTPS dashboard from the Windows browser. The dashboard account was `admin`. I changed its generated password with the [Wazuh passwords tool](https://documentation.wazuh.com/current/user-manual/reference/installation-utilities/passwords-tool.html) on the indexer. The tool in this installation was at `/usr/share/wazuh-indexer/tools/wazuh-passwords-tool.sh`. I used the account-specific option to avoid rotating unrelated service accounts.

If a browser presents a certificate warning, verify the server identity and chain first. For a rebuild, use the hostname listed in the certificate and trust the verified lab CA on the intended client. Keep the CA private key and installer archive off the endpoint.

### Enroll the host

1. Open **Agents management → Summary → Deploy new agent**. Select Windows and the MSI installer.
2. Use the manager name covered by its certificate. The short name in this lab was `ubuntu`. Confirm the name resolves to the reachable VM address before generating the deployment command.
3. Choose a unique name or keep the hostname default if unique. My lab used the alias `Windows11-Host` and the `default` group.
4. Use the wizard's generated command in an elevated PowerShell session. Protect the enrollment token. Exclude that command from screenshots and public shell transcripts.
5. Check the service, its log and the dashboard independently.

```powershell
Start-Service WazuhSvc
Get-Service WazuhSvc
Get-Content 'C:\Program Files (x86)\ossec-agent\ossec.log' -Tail 25
```

## 4. Investigate the startup failure

The service initially failed with `NET HELPMSG 3534`. The agent log included codes `4114` and `1215`. A forced IPv4 ping reached the VM, but a Windows resolver check returned only a link-local IPv6 address. Those tests were taking different paths. The Windows hosts file lacked the intended IPv4 mapping.

```powershell
ping -4 ubuntu
[System.Net.Dns]::GetHostAddresses('ubuntu')
Get-Content "$env:windir\System32\drivers\etc\hosts" |
    Select-String '\bubuntu\b'
```

I checked the current IPv4 address inside Ubuntu, added the corresponding entry to the Windows hosts file as an administrator, and flushed the resolver cache. The example below uses a documentation-only address. Substitute the actual lab address and update any stale entry for the same name.

```text
192.0.2.10    ubuntu
```

```powershell
ipconfig /flushdns
[System.Net.Dns]::GetHostAddresses('ubuntu')
Start-Service WazuhSvc
Get-Service WazuhSvc
```

![PowerShell reports WazuhSvc running after the host mapping was corrected](https://github.com/user-attachments/assets/5a872dff-1288-4b04-b704-b780c38ca066)

The agent log then showed configuration assessment, inventory synchronization and file integrity monitoring activity. The dashboard showed agent `001` active in the default group. I checked the dashboard because a running Windows service cannot by itself prove data is arriving at the manager.

**What I would retain for another build.** Match the name in the certificate, the address returned by Windows and the routable VM interface. Changing a password cannot correct a name resolution failure.

## 5. Recovery checklist for the later Wi-Fi change

Dashboard access failed after switching networks. The VM had received different IP addresses during the build. Windows `localhost` still referred to Windows and the VM had its own loopback interface. A stale mapping is one possibility. I did not establish the root cause or run the full checks below after the interruption.

| First question | Check | Decision |
| --- | --- | --- |
| Is the guest running? | VM console, `ip -br -4 addr`, `df -h /` and `free -h` | Check the guest and storage first if its console is unhealthy. |
| Are the services ready? | `sudo systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard` and `sudo ss -ltnp` | If a service is down, inspect its current boot journal before reinstalling anything. |
| Is Windows reaching the right VM? | Compare `[System.Net.Dns]::GetHostAddresses('ubuntu')` with the active guest interface. | Correct a stale address or DNS record. Flush and check again. |
| Which connection fails? | Run `Test-NetConnection ubuntu -Port 443` and `Test-NetConnection ubuntu -Port 1517` separately. | For a failed TCP test, check the virtual adapter, routes, listening service and narrowly scoped firewall rules. |
| Is the identity trusted? | Check system time, the CA and certificate names, then inspect fresh agent log lines. | Resolve certificate or enrollment errors at their source. Replace exposed tokens. |
| Has ingestion resumed? | Check agent status, last check-in and a new timestamped event for `001`. | Mark recovery complete only after a fresh event appears. |

For a laptop that changes networks, I would use a stable private host-only interface for the Windows-to-VM path and a separate NAT adapter for guest updates. The manager name would resolve to that private interface and match the certificate. This is a proposed redesign.

### References

- [Wazuh 5 enrollment requirements and network paths](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/requirements.html)
- [Install and validate the Windows agent](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
