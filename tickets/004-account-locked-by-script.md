# Ticket 004: Account locked by a script

## The problem
Karabo Modise from Sales logged a ticket to say they couldn't log in and had a deadline today. It is ticket 131276 in osTicket.

![The ticket and my reply in osTicket](../screenshots/004/01-ticket.png)

## How I confirmed it
I logged in as Karabo on CLIENT01 first. It said "The user name or password is incorrect". Then I checked the account in Active Directory. It wasn't locked, but "User must change password at next logon" was ticked.

![The login error on CLIENT01](../screenshots/004/02-login-error.png)

## What the log showed
- Event 4771 several times within about a second, with failure code 0x18, which means wrong password
- Event 4740 at 16:33, which means the account was locked out
- The client address was ::1 and the caller computer was DC01, so the wrong passwords came from DC01 itself

It looked like a brute force attack, but it was a false positive. It was the script I run on DC01 to create tickets.

![Event 4740 with the 4771 events before it](../screenshots/004/03-event-4740.png)

## What I did
1. The lock had already cleared by itself after 10 minutes.
2. Logged in with Karabo's temporary password and changed it when Windows asked.
3. Checked for event 4723, which showed Karabo changed their own password.
4. Replied to Karabo, added an internal note and closed the ticket.

![Logged in as Karabo on CLIENT01](../screenshots/004/04-logged-in.png)

![Event 4723, the password change](../screenshots/004/05-event-4723.png)

## What went wrong
- I first thought someone had reset the password. The log didn't show that.
- My first login failed because I used the wrong password.
- I thought the wrong passwords came from HELPDESK01, then CLIENT01. CLIENT01 was still off at that time.

## What I learnt
- 127.0.0.1 and ::1 mean the computer itself.
- 4723 is when a user changes their own password. 4724 is when someone else resets it.
