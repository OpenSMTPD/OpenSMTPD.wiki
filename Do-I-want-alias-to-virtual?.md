To answer this question, you have to decide which mode of operation you want on your system. The basic way alias works is:

1. A mail arrives to foo@example.com
2. smtpd goes through your aliases and sees whether there are any matching aliases for foo. If there is a matching alias, it follows the alias.
3. If no matching alias for foo was found, it delivers the mail to the system user foo.

Note that the alias doesn't reject the mail if no alias is found. It merely presents it to the system user in that case.

virtual, on the other hand, works like this:

1. A mail arrives to foo@example.com
2. smtpd goes through your virtual aliases and sees whether there are any matching one for foo@example.com. If there is no matching virtual alias, it replies with "550 Invalid recipient".

In this way, virtual is meant to be a complete list of accepted users. alias is given a list that doesn't necessarily need to have an entry for all users.