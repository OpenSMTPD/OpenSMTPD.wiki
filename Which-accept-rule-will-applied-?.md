If you read thoroughly `man smtpd.conf` you can understand than the rule matching criteria never include looking up in local user tables.

That means that `tagged, from, senders, for, recipient` are the only information used for matching a rule. The first one to match is the winner, the others will never get a try.

Beware that no `from` in a rule, means `from local`. 

This first rule matched will trigger looking up in local users databases.
If the rule fails at this look-up, the message is rejected, no other rule get a chance to find out the user in its tables.

Looking up for user follows this order:

-1- In ALIAS **or** VIRTUAL if any, recursively until not found 

-2- In `getpwnam()` **or** `userbase` if any

Debugging: `smtpd -dv -T lookup`