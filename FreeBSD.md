## Install FreeBSD

If you haven't already, see the [Introduction](https://github.com/msimerson/Mail-Toaster-6/wiki).

On the host, install the latest version of FreeBSD 10 from
[FreeBSD-10.N-RELEASE-amd64-disk1.iso](ftp://ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-amd64/),
where N is the latest available version. During the install, select the
appropriate keyboard map (usually default), and hostname. Disable all
the optional installs and use an automatic ZFS-on-root file system. If
you only have one disk, use the default stripe method. A mirrored pair of SSD disks are highly recommended. Enable boot time services ssh, ntpd, and powerd.

## Set REQUIRED env variables

**Do** use valid settings here!

```sh
sudo sh
pkg install -y ca_root_nss
export TOASTER_SITE=https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master
fetch $TOASTER_SITE/mail-toaster.sh && sh mail-toaster.sh
```

When running this command, you will be prompted to set `TOASTER_HOSTNAME` and `TOASTER_MAIL_DOMAIN`. The setting will be saved to a mail-toaster.conf file. You can edit the file and customize these other settings as well:

### Consider these settings

These are the settings you get by default. To customize, edit mail-toaster.conf setting your preferred values.

Setting | Default |
--------|---------|
JAIL_NET_PREFIX | 172.16.15
JAIL_NET_INTERFACE | lo1
ZFS_VOL | zroot |
ZFS_JAIL_MNT | /jails |
ZFS_DATA_MNT | /data  |
FBSD_MIRROR  | ftp://ftp.freebsd.org |
TOASTER_MYSQL | 1 |

## Prepare the Host

```sh
. mail-toaster.sh && provision host
```

[Sample output](https://gist.github.com/msimerson/ec7fb081203e89e9970e).

Each install step will perform a bunch of actions and either end with an error or a proclaimation of success. Do not continue until that step succeeds. If you get an error, open an Issue and be sure to include the console session output in the issue.

## create jail 'base'

*Base* is an up-to-date FreeBSD jail that will be the template used to create all subsequent jails.

```sh
provision base
```

[Sample output](https://gist.github.com/msimerson/d4ae6be9e15241283f07). It may take a couple minutes to download the FreeBSD archive and extract it.

#### install CA $igned certificate

If you have a SSL certificate purchased from a Certificate Authority, install it:

```sh
cp /path/to/private.key /etc/ssl/private/server.key
cp /path/to/certificate.crt /etc/ssl/certs/server.crt
```

Don't forget to append any CA chain files to the cert:

```sh
cat ca-bundle >> /etc/ssl/certs/server.crt
```


# Continue to [Jails](Jails)

Using the install steps in the right side navigation bar.