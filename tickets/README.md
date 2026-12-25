# Tickets

I set up an API key in osTicket and then deployed a PowerShell script on DC01 to mimic a real workplace help desk.

The script's job is to break things, and mine is to fix them. It picks a problem at random, causes it for real in Active Directory, and logs a ticket in osTicket as the user. I don't know what the problem is until I open the ticket and look into it.

This started with ticket 002. For ticket 001, I locked the account myself to test the lockout policy.

The staff are made up, so when a ticket says I phoned or logged in as someone, I was playing that person.

| Ticket | Problem | Made by |
|---|---|---|
| [001](001-account-lockout.md) | Account locked out | Me |
