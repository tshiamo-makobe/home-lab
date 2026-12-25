# Help desk ticketing system

## Why
I want to handle requests the way they come in at work: as tickets in a queue. I use osTicket, which is free and open source.

## The server
osTicket runs on its own Linux server, so if I break it, the domain controller is not affected.

| | |
|---|---|
| Name | HELPDESK01 |
| System | Ubuntu Server 24.04 |
| IP | 10.10.10.20 (static) |
| Size | 2 GB memory, 1 CPU, 25 GB disk |
| Web server | Apache |
| Database | MariaDB |
| PHP | 8.3 |
| osTicket | 1.18.5 |

I chose Ubuntu 24.04 because it comes with PHP 8.3. This version of osTicket supports PHP 8.2 to 8.4, and the newest Ubuntu has a later version than that.

## Steps
1. Installed Ubuntu Server with a static IP and used DC01 as its DNS server.
2. Turned on SSH, so I can manage the server from PowerShell on DC01.
3. Installed Apache, MariaDB and PHP.
4. Made a database for osTicket, with its own user.
5. Set up the osTicket site in Apache.
6. Added a DNS record on DC01, so `helpdesk.lab.local` points to 10.10.10.20.
7. Ran the osTicket installer in the browser.
8. Deleted the setup folder and made the settings file read-only, so nobody can run the installer again or change the settings through the website.

## How I checked it
The setup folder is gone, and I logged in to the staff side and saw the first ticket in the queue. It is the welcome ticket that osTicket makes by itself.

![Ticket queue in osTicket](ticket-queue.png)

## Problem I ran into

### The Ubuntu installer got stuck
It hung at "Loading essential drivers" when the VM had 2 CPUs.

**Fix:** I changed the VM to 1 CPU and the install went through.

## Limits
There is no mail server in the lab, so osTicket can't send real emails.

## Next
- Add help topics, so tickets are sorted by the type of problem
- Write a PowerShell script on DC01 that causes a random problem and logs a ticket for it, without telling me what it broke
