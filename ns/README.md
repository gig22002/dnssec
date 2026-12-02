# BIND9 Nameserver

## Configuration

In `/etc/bind/` are the `named.conf.options` file and `named.conf.local` for the zone setup. In the latter, inline-signing is disabled to allow manual modification of the `/var/lib/bind/db.cse4402.internal.signed`. If automatic signing and updating is desired, uncomment `inline-signing yes;` AND modify the zone file to be `/var/lib/bind/db.cse4402.internal` instead of the (current) signed version.

###### Created by Gio Girasoli for cse4402
