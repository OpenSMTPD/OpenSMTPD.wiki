# FreeBSD Jails
FreeBSD is capable of running processes or (nearly) whole systems inside jails. A jail is a very lightweight kind of virtualization (something like a very advanced chroot). By sharing the same kernel with the host-system it has a very small footprint. For security reasons jails can have an own network-stack each.

# Problems running OpenSMTPd inside a FreeBSD-Jail
If using the loopback IP 127.0.0.1 inside a jail, the kernel intercepts those calls and redirects them to the IP associated to the jail during jail-creation.

## Listening on IP 127.0.0.1
You can not listen on IP 127.0.0.1 inside a jail. If you however try OpenSMTPd can not be started and throws a fatal error.

To bypass this problem you should use the IP 0.0.0.0 inside the jail to listen on.

## Using 127.0.0.1 as source IP for outgoing mails
You could want to tag spam by looping your mail through a local mail-proxy. This proxy might, for security-reasons, reject mails coming from an other source IP as 127.0.0.1. 
Let's assume your mail-proxy would listen on port 10024 inside your jail you would use something similar to the following inside your smtpd.conf
`... relay via smtp://localhost:10024 hostname localhost source 127.0.0.1`

Because the redirection from 127.0.0.1 to the associated jail-IP done by the kernel your mail-proxy listening on port 10024 will always see your associated IP (NOT 127.0.0.1). Currently there seems to be no valid workaround. You have to reconfigure your mail-proxy to listen on your associated IP and secure the listening port by using a packet filter.