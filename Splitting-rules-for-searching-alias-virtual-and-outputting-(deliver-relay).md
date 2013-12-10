You can prefer this style of writing rules

accept from any for domain \<domaines.locaux\> recipient \<local.users\> relay via lmtp://localhost:2026

accept from any for domain \<domaines.locaux\> alias  \<virtual.aliases\>

Because of the order, you are sure that the second rule will only apply for non \<local.users\> so, if alias looking-up is successful, the entire rule matching search is restarted from the beginning, if it fails the mail has to be rejected, so there is never a need for a relay/deliver in this rule.

Advantage of this splitting, OpenSMTP can ignore the destiny of the mail once it is sent to the LMTP server, it doesn't have to take care of mailboxes, you don't duplicate mailboxes related information between OpenSMTPD and the IMAP/LMTP server. The _recipient_ table contains only names.