# Ticket 001: Account locked out

## The problem
The user zinhle.zuma got locked out of her account.

## How I confirmed it
I ran `Search-ADAccount -LockedOut` and it showed "True", which confirmed that she was locked out. To be sure, I opened Active Directory Users and Computers, clicked on her department and double-clicked her name. There was a small tick box that said "Unlock account. This account is currently locked out".


<img width="447" height="567" alt="02-account-tab-locked" src="https://github.com/user-attachments/assets/44a88e04-04a8-46cb-8e36-ee77a9305ffd" />

## What I did
I ticked the box and clicked OK, which unlocked her account.

I didn't reset her password because she knows it. The lockout may have come from typos and not paying attention. She also didn't send a "forgot password" request.

## What the log showed
I found event 4740 in the Security log, under the category User Account Management. It showed me the exact date and time, the user who was locked out, the domain, and the computer the lockout came from.
<img width="1915" height="962" alt="03-event-4740-caller-client01" src="https://github.com/user-attachments/assets/a1bea5b4-006a-4b21-8133-1cd3a661ff47" />

## What went wrong
After unlocking the account, I went to the second VM and tried to log in, but it didn't let me in. I thought the password was correct until I clicked the eye icon and saw that I had made a typo.

## What I learnt
- To slow down and check the details. A small "u" instead of a capital "U" in the password kept me out, and typos in my PowerShell commands gave me errors until I read them and fixed them.
- What event 4740 means, and how to filter the Security log to find it.
- When to unlock an account instead of resetting the password.
