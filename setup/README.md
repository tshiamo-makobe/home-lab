# How I set it up

## Host
ThinkPad T14 with 16 GB RAM, running Windows 11 and VirtualBox 7.2.

## Steps
1. Made a private NAT network in VirtualBox (10.10.10.0/24) and turned off its built-in DHCP, so that DC01 hands out the addresses.
2. Installed Windows Server 2025, gave it a fixed IP and named it DC01.
3. Installed the AD DS, DNS and DHCP roles and promoted DC01 to a domain controller for `lab.local`.
4. Pointed DC01 at itself for DNS, with 8.8.8.8 and 1.1.1.1 as forwarders for everything outside the lab.
5. Set up a DHCP scope, 10.10.10.100 to 10.10.10.200.
6. Installed Windows 11 on CLIENT01, checked that it got its address from DC01, and joined it to the domain.
7. Took snapshots along the way, so I can go back if I break something.

## Checks

| Command on CLIENT01 | Result | What it proves |
|---|---|---|
| `ipconfig` | 10.10.10.100, DNS suffix lab.local | DHCP on DC01 is working |
| `whoami` | lab\administrator | Domain login is working |

## Problems I ran into

### VMs with EFI showed a black screen
**Cause:** Windows security features on my laptop keep a hypervisor running, so VirtualBox has to run on top of it. The VirtualBox log showed this with its NEM lines. On this laptop, EFI VMs would not start that way.

**What I tried:** Turning the hypervisor off with `bcdedit`. After a restart, msinfo32 still showed it running.

**Fix:** I ran both VMs in BIOS mode, which works.

### Windows 11 refused to install
**Cause:** Windows 11 checks for TPM and Secure Boot, and a BIOS mode VM has neither.

**Fix:** I added the `BypassTPMCheck` and `BypassSecureBootCheck` registry values during setup. That is fine for a lab, but not something to do on a work PC.

### Installing server roles froze
**Cause:** Windows Update was using the disk at the same time.

**Fix:** I stopped the Windows Update service until the install was done.
