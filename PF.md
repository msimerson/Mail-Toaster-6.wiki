Mail Toaster runs all the micro-services (both jails and VMs) on private addresses. Jails are isolated from public networks so redirection, network address translation (NAT) and firewall rules are used to pass only the necessary traffic.

## Host

The pf.conf file on the host is similar to this:

````
## Macros

ext_if="em0"
table <ext_ip4> { 10.0.1.209 }
table <ext_ip6> { 2602:61:7e0a:8400:20c:29ff:fedb:44d8 }

table <bruteforce> persist
table <sshguard> persist

## Translation rules

# default route to the internet for jails
nat on $ext_if inet  from 172.16.15.0/12 to any -> ($ext_if)
nat on $ext_if inet6 from (lo1) to any -> <ext_ip6>

nat-anchor "nat/*"

## Redirection

rdr-anchor "rdr/*"

## Filtering rules

# block everything by default. Test before enabling!
#block in log on $ext_if

block in quick from <bruteforce>

block in quick inet  proto tcp from <sshguard> to any port { 22 }
block in quick inet6 proto tcp from <sshguard> to any port { 22 }

anchor "allow/*"
````

### Jails

Each jail inserts PF rules when it starts and removes them when it stops. This happens using jail.conf hooks to call a shell script that loads named config files. From /etc/jail.conf.d/dovecot.conf:

````
$data = "/data/dovecot";
dovecot	{
    #....other stuff
    exec.created = "$data/etc/pf.conf.d/do.sh load";
    exec.poststop = "$data/etc/pf.conf.d/do.sh unload";
}
````

#### do.sh

do.sh lists all .conf files in its directory and attempts to load them based on the file's name. Therefore, the base name of each config file must match an anchor in /etc/pf.conf. Example:

```sh
ls /data/dovecot/etc/pf.conf.d/
do.sh*    nat.conf  rdr.conf allow.conf
```

