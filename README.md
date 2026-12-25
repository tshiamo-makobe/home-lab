# Active Directory Home Lab

A small Windows company network that I built on my laptop with VirtualBox. I use it for IT support practice and later on blue team work.

It has a domain controller, a Windows 11 PC joined to the domain, a help desk ticketing system on a Linux server, and staff accounts in four departments. The names and accounts are all made up.

## What it's for

- **Support:** handle the kind of requests staff send to a help desk, like password resets and new starters
- **Break and fix:** break things on purpose, work out what went wrong, and fix it
- **Attack and defend:** later on, attack my own domain, find the attack in the logs, then close the gap and test again

I only attack my own VMs, on their own private network.

## The lab

| VM | System | IP | What it does | Status |
|---|---|---|---|---|
| DC01 | Windows Server 2025 | 10.10.10.10 | Domain controller, DNS and DHCP | Running |
| CLIENT01 | Windows 11 Enterprise | 10.10.10.100 (from DHCP) | A staff PC joined to the domain | Running |
| HELPDESK01 | Ubuntu Server 24.04 | 10.10.10.20 | Help desk ticketing system (osTicket) | Running |
| WAZUH01 | Ubuntu Server | 10.10.10.30 | Wazuh SIEM to collect logs and raise alerts | Planned |

Domain: `lab.local`. All the VMs share one private VirtualBox network, 10.10.10.0/24.

## Departments

| Department (OU) | Group |
|---|---|
| HR | HR-Staff |
| IT | IT-Staff |
| Sales | Sales-Staff |
| Finance | Finance-Staff |

Each person sits in their department's OU and group. Access goes to the group, not to each person, so a new starter only has to be added to one group.

## Progress

- [x] Domain controller with DNS and DHCP
- [x] Windows 11 PC joined to the domain
- [x] Departments, users and groups
- [x] Audit logging with Group Policy
- [x] Account lockout policy
- [ ] Shared folders for each department
- [x] Help desk ticketing system (osTicket)
- [x] PowerShell script that breaks something at random and logs a ticket for it
- [ ] Wazuh SIEM
- [ ] Attack my own lab, investigate the alerts and fix what let it in

## Write-ups

- [How I set it up](setup/README.md), with the problems I ran into
- [Audit logging](audit-logging/README.md)
- [Help desk ticketing system](help-desk/README.md)

## Tickets

A PowerShell script breaks something at random and logs a ticket for it, then I find the problem and fix it. [How the tickets work](tickets/README.md)

- [001: Account locked out](tickets/001-account-lockout.md)

## Tools

VirtualBox, Windows Server 2025, Windows 11, Active Directory, DNS, DHCP, Group Policy, PowerShell, Ubuntu Server, Apache, MariaDB, osTicket
