# Ticket 002: Forgotten password

## The problem
User Shandre Patel logged a ticket to say he had been on leave and couldn't remember his password. It is ticket 188618 in osTicket.

![The ticket in osTicket](../screenshots/002/01-ticket.png)

## How I confirmed it
With social engineering, anyone can pose as Shandre, so I had to authenticate him first. I gave him a call and asked him security questions, like his employee number. The phone call was role-played.

I also checked his account in Active Directory Users and Computers. It wasn't locked, so he needed a password reset, not an unlock.

![The Account tab before I changed anything](../screenshots/002/02-account-tab.png)

## What I did
1. Unticked "Password never expires".
2. Generated a random passphrase in Bitwarden and reset his password with it.
3. Ticked "User must change password at next logon".
4. Gave him the temporary password over the phone, not in the ticket.
5. Posing as Shandre, I logged in on CLIENT01 with the temporary password. Windows asked me to change it, which I did.
6. Resolved the ticket once the login worked.

![Windows asking for a new password](../screenshots/002/03-must-change-password.png)

![Logged in as Shandre on CLIENT01](../screenshots/002/04-logged-in.png)

## What the log showed
- **Event 4724 at 16:27:28:** Administrator reset Shandre's password.
- **Event 4723 at 17:15:17:** Shandre changed his own password.

![Event 4724](../screenshots/002/05-event-4724.png)

![Event 4723](../screenshots/002/06-event-4723.png)

## What went wrong
- I saw the "Unlock account" box and thought he had tried wrong passwords. That box is on every account.
- The first questions I wanted to ask were his email address, date of birth and department. Those are too easy to find out.
- I was going to send the temporary password to his work email, but he couldn't have opened it.
- I wrote event 4726 in my notes at first. That one means an account was deleted. The right one is 4724.
- osTicket wouldn't load because the HELPDESK01 VM was powered off.

## What I learnt
- Authenticate a user before taking any action.
- Never write a password in a ticket.
- If I can't open osTicket, check that HELPDESK01 is on first.
