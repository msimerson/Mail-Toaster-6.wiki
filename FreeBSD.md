## Install FreeBSD

If you haven't already, see the [Introduction](https://github.com/msimerson/Mail-Toaster-6/wiki).

On the target host, install the latest version of FreeBSD 11 from the image 
[FreeBSD-11.N-RELEASE-amd64-disk1.iso](ftp://ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-amd64/),
where N is the latest available version. During the install, select the
appropriate keyboard map (usually default), and hostname. Disable all
the optional installs and use an automatic ZFS-on-root file system. If
you only have one disk, use the default stripe method. A mirrored pair of SSD disks are highly recommended. Enable boot time services ssh, ntpd, and powerd.

## Set REQUIRED settings

Install the root TLS certificates (so HTTPS works) and download the mail-toaster.sh script, that bootstraps the installation.

```sh
sudo sh
pkg install -y ca_root_nss
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/mail-toaster.sh
```

Run the script the first time. You will be prompted to set `TOASTER_HOSTNAME` and `TOASTER_MAIL_DOMAIN`. The setting will be saved to a mail-toaster.conf file. **Do** use valid hostnames and if you haven't already, set up [forward and reverse DNS](https://en.wikipedia.org/wiki/Forward-confirmed_reverse_DNS) correctly!

```sh
sh mail-toaster.sh
```

You can edit mail-toaster.conf and customize these other settings as well:

Setting | Default |
--------|---------|
JAIL_NET_PREFIX | 172.16.15
JAIL_NET_INTERFACE | lo1
JAIL_NET6 | fd7a:e5cd:1fc1:HHHH:dead:beef:cafe |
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

Each install step will perform a bunch of actions and either end with an error or a proclamation of success. Do not continue until that step succeeds. If you get an error, open an [Issue](https://github.com/msimerson/Mail-Toaster-6/issues/new) and be sure to include the console session output in the issue.

## create jail 'base'

*Base* is an up-to-date FreeBSD jail that will be the template used to create all subsequent jails.

```sh
provision base
```

[Sample output](https://gist.github.com/msimerson/d4ae6be9e15241283f07). It may take a couple minutes to download the FreeBSD archive and extract it.

If there customizations you want applied in every subsequent jail, perform them in the base jail.

#### install CA $igned certificate

If you have a SSL certificate purchased from a Certificate Authority, install it:

```sh
cp /path/to/private.key /etc/ssl/private/server.key
cp /path/to/certificate.crt /etc/ssl/certs/server.crt
cat ca-bundle >> /etc/ssl/certs/server.crt
```

Most installs can skip this step and use Let's Encrypt certificates instead.

# Continue to [Jails](Jails)