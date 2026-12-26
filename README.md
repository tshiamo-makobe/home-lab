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

```mermaid
flowchart TB
    NET["Internet"] --- GW["VirtualBox NAT network<br/>10.10.10.0/24, gateway 10.10.10.1"]
    GW --- DC["DC01, 10.10.10.10<br/>Windows Server 2025<br/>Active Directory, DNS, DHCP"]
    GW --- PC["CLIENT01, 10.10.10.100<br/>Windows 11, joined to lab.local"]
    GW --- HD["HELPDESK01, 10.10.10.20<br/>Ubuntu Server, osTicket"]
    GW -.- WZ["WAZUH01, 10.10.10.30<br/>planned"]
```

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

I set up an API key in osTicket and then deployed a PowerShell script on DC01 to mimic a real workplace help desk.

The script's job is to break things, and mine is to fix them. It picks a problem at random, causes it for real in Active Directory, and logs a ticket in osTicket as the user. I don't know what the problem is until I open the ticket and look into it.

The staff are made up, so when a ticket says I phoned or logged in as someone, I was playing that person.

| Ticket | Problem | Caused by |
|---|---|---|
| [001](tickets/001-account-lockout.md) | Account locked out | Me |
| [002](tickets/002-forgotten-password.md) | Forgotten password | Script |
| [003](tickets/003-account-expired.md) | Account expired | Script |
| [004](tickets/004-account-locked-by-script.md) | Account locked by wrong passwords | Script |

## Tools

VirtualBox, Windows Server 2025, Windows 11, Active Directory, DNS, DHCP, Group Policy, PowerShell, Ubuntu Server, Apache, MariaDB, osTicket
