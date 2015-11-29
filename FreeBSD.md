# Install FreeBSD 10

If you haven't already, see the [Introduction](Virtual).

On the host, install the latest version of FreeBSD 10 from
[FreeBSD-10.N-RELEASE-amd64-disk1.iso](ftp://ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-amd64/),
where N is the latest available version. During the install, select the
appropriate keyboard map (usually default), and hostname. Disable all
the optional installs and use an automatic ZFS-on-root file system. If
you only have one disk, use the default stripe method. A mirrored pair of SSD disks are highly recommended. Enable boot time services ssh, ntpd, and powerd.

## Prepare the Host

### Apply security updates

After installation and reboot, update the system with the latest
security updates and an up-to-date ports tree:

```sh
freebsd-update fetch install
pkg update
portsnap fetch update || portsnap fetch extract
```

### Local customizations

Add a user account, install sudo, and log in via SSH to continue.

```sh
adduser
pkg install -y sudo
echo 'matt ALL=(ALL) NOPASSWD: ALL' >> /usr/local/etc/sudoers
```

### use bourne shell (or bash)

We need a decent programming shell, so switch now:

```sh
chpass -s /bin/sh
sh
```

### NTPd

It is very important for mail systems to have accurate clocks. If you
didn't during the OS install, enable the built-in ntpd daemon.

```sh
sysrc -f /etc/rc.conf ntpd_enable=YES
sysrc -f /etc/rc.conf ntpd_sync_on_start=YES
/etc/rc.d/ntpd restart
```

To increase security, edit /etc/ntp.conf and comment out the two lines
under 'only allow time queries' and uncomment the entries under the
description that says, 'block all unauthorized access'. For even greater
security, consider installing openntpd from ports.

### disable network services that bind to \*

```sh
sysrc -f /etc/rc.conf syslogd_flags=-ss
service syslogd restart
```

```sh
sysrc -f /etc/rc.conf sendmail_enable=NO
service sendmail onestop
```

Edit /etc/ssh/sshd\_config and set the ListenAddress directive to the
primary IP address of the jail host. Then restart sshd:

```sh
service sshd restart
```

Confirm that nothing besides ntpd is listening on all IP addresses:

    sockstat | grep \* | grep -v 123
    root     sshd       707   3  tcp4   10.0.1.7:22           *:*

All is well.

## devfs ruleset enabling BPF

This permits the jailed p0f daemon to inspect the raw packets and
TCP fingerprint the remote OS.

```sh
tee -a /etc/devfs.rules <<EO_DEVFS
[devfsrules_jail_bpf=7]
add include \$devfsrules_hide_all
add include \$devfsrules_unhide_basic
add include \$devfsrules_unhide_login
add path zfs unhide
add path 'bpf*' unhide
EO_DEVFS
```

### NAT & port mapping

Add PF firewall rules which:

- route incoming POP3, and IMAP connections to the vpopmail jail
- route incoming SMTP to the smtp jail
- establish NAT, permitting each jail to make outbound connections

```sh
sysrc -f /etc/rc.conf pf_enable=YES
export NETIF=`netstat -i | awk 'NR==2{print $1;exit}'`
export EXTIP=`ifconfig $NETIF | grep inet | grep -v fe80 | awk '{ print $2 }' | sed 'N;s/\n/ /'`
grep -q bruteforce /etc/pf.conf || tee -a /etc/pf.conf <<EO_PF_RULES
ext_if="$NETIF"
table <ext_ips> { $EXTIP }
table <bruteforce>  persist

# default route to the internet for jails on loopback IPs
nat on \$ext_if from 127.0.0.1/8 to any -> (\$ext_if)

# POP3 & IMAP traffic to vpopmail jail
rdr proto tcp from any to <ext_ips> port { 110 143 993 995 } -> 127.0.0.8

# SMTP traffic to the Haraka jail
rdr proto tcp from any to <ext_ips> port { 25 465 587 } -> 127.0.0.9

# HTTP traffic to HAproxy
rdr proto tcp from any to <ext_ips> port { 80 443 } -> 127.0.0.12

block in quick from <bruteforce>
EO_PF_RULES
/etc/rc.d/pf restart
pfctl -f /etc/pf.conf
```

Check /etc/pf.conf and make sure the detected network interface and IP
address are the ones you prefer.

## jail.conf

Install a jail.conf file with the settings needed for each jail.

```sh
pkg install -y ca_root_nss
fetch -o /etc/jail.conf http://mail-toaster.org/install/mt6-jail-conf.txt
sysrc -f /etc/rc.conf jail_enable=YES
sysrc -f /etc/rc.conf jail_list="dns mysql vpopmail webmail haproxy clamav avg rspamd spamassassin haraka dspam monitor"
fetch -o /usr/local/sbin/jailmanage http://www.tnpi.net/computing/freebsd/jail_manage.txt
chmod 755 /usr/local/sbin/jailmanage
```

Review /etc/jail.conf, making changes as desired or necessary.

### patch rc.d/jail

So that jail shutdown order is reversed. This patch is currently [making
it's way through the FreeBSD
review/acceptance](https://reviews.freebsd.org/D2088) process.

```sh
fetch -o - http://mail-toaster.com/install/mt6-jail-rcd.txt | patch -d /
```

## create jail 'base'

```sh
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/mail-toaster.sh
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/provision-base.sh
sh provision-base.sh
```

It will take a couple minutes to download the FreeBSD archive and extract it.


### install SSL/TLS certificate

A number of daemons use SSL to encrypt connections. Setting up SSL in the base jail save having to do it in each subsequent one.

```sh
. mail-toaster.sh && openssl req -x509 -nodes -days 2190 \
    -newkey rsa:2048 \
    -keyout $BASE_MNT/etc/ssl/private/server.key \
    -out $BASE_MNT/etc/ssl/certs/server.crt
```

#### install CA $igned certificate

If you have a SSL certificate purchased from a Certificate Authority, install it:

```sh
cp /path/to/private.key $BASE_MNT/etc/ssl/private/server.key
cp /path/to/certificate.crt $BASE_MNT/etc/ssl/certs/server.crt
```

Don't forget to append any CA chain files to the cert:

`cat ca-bundle >> $BASE_MNT/etc/ssl/certs/server.crt`


# Continue to [DNS](DNS)

Using the install steps in the right side navigation bar.