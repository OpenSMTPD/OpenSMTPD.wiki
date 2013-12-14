Accepting a mail is a two phases process. First selecting which rule apply, second, after that rule, accepts or rejects the mail.

Accept rules are selected by trying from the top to the bottom until the first one which matches.

Match or not match decisions are made only after informations obtained from the smtp session, never on looking up in any _alias_, _virtual_, _getpwnam_() or _userbase_.

That means that `tagged, from, senders, for, recipient` are the only informations used for matching a rule. 
(Beware that no `from` in a rule, means `from local`)

Once a rule match, if the looking up in _alias_, _virtual_, _getpwnam_() or _userbase_ fails, the message obtains a definitive 

smtp-in: Failed command on session 1d63401d0a496b5c: "RCPT TO:<user@domain.org>" => 550 Invalid recipient

To make it very clear, would have any rule written **after** accepted mail, it would be rejected altogether.

So you have to take care of the order the rules ! 

After selecting a rule, a **recursive** look up in made in _alias_ or _virtual_, if any. If successful, processing goes on if the result is only a username but if the result has a user@domain, a new rule matching search is started from the beginning of the accept rules using the new dest obtained from this looking up.
If this looking fails, it depends. In case of an _alias_ table the process goes on, in case of _virtual_ table the mail is rejected. 

After this looking the dest is searched first with _getpwnam_() the second in _userbase_, if any.

**Debugging**: `smtpd -d -T lookup` and, on another terminal `smtpctl trace rules`