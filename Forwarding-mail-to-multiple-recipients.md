Let’s say that you want to make a very simple mailing-list. For example, all e-mails send to `admins@lists.grid.org` (or postmaster) should be forwarded to `kevin.flynn@encom.com` **and** `alan.bradley@encom.com` using relay server `relay.encom.com`.

_/etc/opensmtpd/smtpd.conf:_
````conf
# Table of trusted hosts that can send mails.
table trusted { "192.168.1.0/24", "local" }

# Table of virtual aliases for @lists.grid.org.
table lists "/etc/opensmtpd/lists.table"

accept from any \
    for domain "lists.grid.org" \
    virtual <lists> \
    forward-only

accept from source <trusted> \
    for any \
    relay via "relay.encom.com"
````

_/etc/opensmtpd/lists.table:_
````
postmaster admins
admins kevin.flynn@encom.com, alan.bradley@encom.com
programs tron@grid.org, clue@grid.org
isos quorra@grid.org
````