## Install FreeBSD

If you haven't already, see the [Introduction](https://github.com/msimerson/Mail-Toaster-6/wiki). System requirements are in the [FAQ](https://github.com/msimerson/Mail-Toaster-6/wiki/FAQ).

On the target host, install the latest version of FreeBSD from the image 
[FreeBSD-13.N-RELEASE-amd64-disk1.iso](ftp://ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-amd64/), where N is the latest available version. During the install, select the appropriate keyboard map (usually default), and hostname. Disable all the optional installs and use an automatic ZFS-on-root file system. If you only have one disk, use the default stripe method. A mirrored pair of SSD disks are highly recommended. Enable boot time services ssh, ntpd, and powerd.

## Set REQUIRED settings

Install the root TLS certificates (so HTTPS works) and download the mail-toaster.sh script, that bootstraps the installation.

```sh
sudo sh
pkg install -y ca_root_nss
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/mail-toaster.sh
```

Run the script the first time. You will be prompted to set `TOASTER_HOSTNAME` and `TOASTER_MAIL_DOMAIN`. The settings will be saved to `conf.d/mail-toaster.conf`. **Do** use valid hostnames and assure that [forward and reverse DNS](https://en.wikipedia.org/wiki/Forward-confirmed_reverse_DNS) are set up correctly!

```sh
sh mail-toaster.sh
```

If you are upgrading from a version that kept `mail-toaster.conf` in the top level directory, it is moved into `conf.d/` for you the next time the script runs.

You can edit `conf.d/mail-toaster.conf` and customize these other settings as well:

Setting | Default | Alternatives |
--------|---------| ------- |
JAIL_NET_PREFIX | 172.16.15 |
JAIL_NET_INTERFACE | lo1 |
JAIL_NET6 | fd7a:e5cd:1fc1:HHHH:dead:beef:cafe | |
ZFS_VOL | zroot | |
ZFS_JAIL_MNT | /jails | |
ZFS_DATA_MNT | /data  | |
FBSD_MIRROR  | ftp://ftp.freebsd.org | |
TOASTER_MYSQL | 1 | |
TOASTER_NTP | chrony | ntpd, openntpd, ntimed |
TOASTER_NRPE | | 1 |
TOASTER_WEBMAIL_PROXY | haproxy | nginx |

### Per-jail settings

Settings that only one jail reads live in `conf.d/<jail>.conf` instead, so
`conf.d/mail-toaster.conf` stays limited to settings that apply toaster-wide.
These files are optional; create one only to override a default. For example,
to enable the ClamAV unofficial signatures:

```sh
echo 'export CLAMAV_UNOFFICIAL="1"' >> conf.d/clamav.conf
```

Every setting is read before its default is applied, so anything you leave out
keeps the default shipped with the provision script, including defaults added
in later releases.

To list every available setting and its default:

```sh
grep -rn "export [A-Z_]*=..[A-Z_]*:-" ./include/config.sh ./provision/
```

Both `conf.d/mail-toaster.conf` and the per-jail files may hold passwords and
API keys, so mail-toaster keeps them mode 600.

## Prepare the Host

```sh
. mail-toaster.sh && provision host
```

[Sample output](https://gist.github.com/msimerson/ec7fb081203e89e9970e).

Each install step will perform a bunch of actions and either end with an error or a proclamation of success. Do not continue until that step succeeds. If you get an error, open an [Issue](https://github.com/msimerson/Mail-Toaster-6/issues/new) and be sure to include the console session output in the issue.

# Continue to [Base](Base)