# Ticket 003: Account expired

## The problem
James Brown from Sales logged a ticket to say he got a message about his account when he logged in. He said his contract was renewed last week. It is ticket 827614 in osTicket.

![The ticket in osTicket](../screenshots/003/01-ticket.png)

## How I confirmed it
I opened his account in Active Directory Users and Computers. The account was still there, but it had expired. The Account tab said "End of: Wednesday, 23 December 2026".

![The account had expired](../screenshots/003/02-account-expired.png)

## What I did
1. Phoned HR to check his employment status, because only James had told me about the renewal. The call was role-played.
2. HR confirmed it and gave me an end date of 30 June 2027.
3. Changed the account expiry to that date.
4. Posing as James, I logged in on CLIENT01 and it worked.

![The new expiry date](../screenshots/003/03-new-expiry-date.png)

![Logged in as James on CLIENT01](../screenshots/003/04-logged-in.png)

## What the log showed
Event 4738, "A user account was changed", showed Administrator changing james.brown. "Account Expires" was the only detail that changed.

## What went wrong
- I first thought his account had been removed when his contract ended, and that he needed a new onboarding. I was wrong. The account was there, it had just expired.
- The event showed 11 PM instead of midnight. DC01 was set to the Helsinki time zone, which has daylight saving. I changed it to Harare, Pretoria and set the date again. The new event, at 21:03:41, showed midnight.

Before:

![Event 4738 showing 11 PM](../screenshots/003/05-event-4738-11pm.png)

After:

![Event 4738 showing midnight](../screenshots/003/06-event-4738-midnight.png)

## What I learnt
- Check the account before deciding what is wrong.
- Next time, log in as the user first and see the error for myself before I fix it.
