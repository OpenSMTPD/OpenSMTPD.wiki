Sometimes you need to send e-mails, but don’t want to receive any. Typical example are notification emails from various applications. For this purpose, something like `no-reply@example.org` address is often used; it says that one should not reply to this address.

The problem is that you _should not_ send emails from an email address that doesn’t exist — it’s against RFC, you must be able to receive [bounces](https://en.wikipedia.org/wiki/Bounce_message). But what if you really don’t care about them, because the application is simply unable to handle incoming emails?

You can use OpenSMTPD as a relay server ([MSA](https://en.wikipedia.org/wiki/Mail_submission_agent)) for one or many applications for sending emails, configure it to accept emails for “no-reply” address, but instead of delivery throw them to a black hole. Well, this is quite controversial and some people don’t like it, but let the decision up to you. Be aware that you will _not_ get any information about the problems with delivery of emails sent from this address, nor replies of confused users!

One possible way to achieve this in OpenSMTPD:

````conf
# Discard emails for no-reply@example.org.
accept from any \
    for domain "example.org" recipient "no-reply@*" \
    virtual { "no-reply" = "nobody" } \
    deliver to mda "/bin/true"
````