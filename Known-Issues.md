## FreeBSD & Boost ASIO

On FreeBSD the IPv4 / IPv6 address translation is not enabled by default. This leads to problems using the ASIO multiplexer.

This issue can be fixed by editing `/etc/rc.conf` and adding the line `ipv6_ipv4mapping=“YES”`. Restart your machine afterwards (using `service netif restart` was not enough).