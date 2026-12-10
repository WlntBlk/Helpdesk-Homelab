# Helpdesk-Homelab

My personal practice lab for learning Windows Server, Active Directory, Microsoft 365, and basic IT troubleshooting.



## Prior Experience

### Hardware
* Built, flashed and setup drivers for 3 separate systems for a client in the past year, parts provided
* Diagnosed 1 HP Slimline to have a bad ram stick preventing POST, fixed and turned into a Plex media server with access via ssh
* Currently maintain both daily machine and server
---
### Software
* Have used Oracle VirtualBox for about 5 years now for messing around with linux distros
* Currently able to use bash to navigate, create/remove directories, kill processes and change permissions, limited knowledge
* Very limited knowledge of powershell for secure copy (scp) and ssh


## What I'm Building
* **Virtualization:** Oracle VirtualBox (running virtual computers on my PC)
* **Server:** Windows Server 2022 (Active Directory & DNS)
* **Client PC:** Windows 10 laptop/workstation connected to my test network
* **Cloud:** Microsoft 365 Admin Center & Entra ID


## Completed Labs & Notes
* Configured static IP (`10.0.2.10`), DNS, and promoted Windows Server 2022 to a Domain Controller (`citylab.local`).
* Structured Organizational Units (OUs) by department (`Administration`, `Finance`, `Public_Works`) and created user accounts with temporary passwords.

![Active Directory Organizational Units and Users](./Active-Directory-Users.png)
---

## Workstation Domain Join & User Authentication
* Configured static IPv4 (`10.0.2.20`) and internal DNS (`10.0.2.10`) on a Windows 10 Pro client VM inside the isolated NAT network.
* Joined the workstation (`PC01`) to `citylab.local` and verified domain login and forced first-time password reset using a department user account.

![Windows 10 Domain Login Verification](./Domain-Join-VBox-Client-Login.png)

### Troubleshooting Log
**Domain Join DNS Failure:** Initially could not resolve `citylab.local` from the Windows 10 client due to a dumb typo of "01" instead of "10". Diagnosed by testing IP and getting a response, leading to the typo being fixed back in control panel.
