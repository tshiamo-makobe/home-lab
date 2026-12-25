# Audit logging with Group Policy

## Why
Without logs there is nothing to look at when someone can't log in, or when someone is guessing passwords. Audit logging makes Windows write these events to the Security log.

## What I did
I made a new Group Policy Object called `Lab Audit Policy` and linked it to the whole domain. These settings record both success and failure:

| Setting | Main events | What they show |
|---|---|---|
| Logon | 4624, 4625 | A login that worked, a login that failed |
| Credential Validation | 4776 | An NTLM password check |
| Kerberos Authentication Service | 4768, 4771 | A Kerberos login on the domain, a failed one |
| User Account Management | 4720, 4724, 4740 | Account created, password reset, account locked out |
| Security Group Management | 4728, 4732 | Someone added to a group |

## How I checked it
I ran `gpupdate /force` on DC01, then `auditpol /get /category:*`. All five settings showed **Success and Failure**.

## Which machine logs what
- A failed login at CLIENT01 is written as 4625 **on CLIENT01**, because that is where the login was tried.
- DC01 checks the password, so it logs its own event: 4771 for Kerberos or 4776 for NTLM.

To investigate a failed login I need the logs from both machines.

## Account lockout policy
A new domain never locks accounts by default, so I set this in the Default Domain Policy and checked it with `net accounts`:

| Setting | Value |
|---|---|
| Wrong passwords before lockout | 5 |
| How long the account stays locked | 10 minutes |
| Counter resets after | 10 minutes |

I then locked out a test user and found event 4740 on DC01. The write-up is in [ticket 001](../tickets/001-account-lockout.md).

## Still to do
- Check that CLIENT01 has picked up the audit policy
- Find the failed logins themselves: 4625 on CLIENT01 and 4771 on DC01
