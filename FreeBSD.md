# Install FreeBSD 10

If you haven't already, see the [Introduction](https://github.com/msimerson/Mail-Toaster-6/wiki).

On the host, install the latest version of FreeBSD 10 from
[FreeBSD-10.N-RELEASE-amd64-disk1.iso](ftp://ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-amd64/),
where N is the latest available version. During the install, select the
appropriate keyboard map (usually default), and hostname. Disable all
the optional installs and use an automatic ZFS-on-root file system. If
you only have one disk, use the default stripe method. A mirrored pair of SSD disks are highly recommended. Enable boot time services ssh, ntpd, and powerd.

## Set REQUIRED env variables

Do use valid setting here.

```sh
sudo sh
export TOASTER_HOSTNAME=mail.example.com
export TOASTER_MAIL_DOMAIN=example.com
export TOASTER_SCRIPTS=https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master
```

## Prepare the Host

```sh
pkg install -y ca_root_nss
fetch $TOASTER_SCRIPTS/mail-toaster.sh
fetch -o - $TOASTER_SCRIPTS/configure-host.sh | sh
```

See [an example](https://gist.github.com/msimerson/ec7fb081203e89e9970e).

### Local customizations

Add a user account, install sudo, and log in via SSH to continue.

```sh
adduser
pkg install -y sudo
echo 'matt ALL=(ALL) NOPASSWD: ALL' >> /usr/local/etc/sudoers
```

## create jail 'base'

```sh
fetch $TOASTER_SCRIPTS/provision-base.sh
sh provision-base.sh
```

[Sample output](https://gist.github.com/msimerson/d4ae6be9e15241283f07). It may take a couple minutes to download the FreeBSD archive and extract it.

#### install CA $igned certificate

If you have a SSL certificate purchased from a Certificate Authority, install it:

```sh
cp /path/to/private.key $BASE_MNT/etc/ssl/private/server.key
cp /path/to/certificate.crt $BASE_MNT/etc/ssl/certs/server.crt
```

Don't forget to append any CA chain files to the cert:

```sh
cat ca-bundle >> $BASE_MNT/etc/ssl/certs/server.crt
```


# Continue to [DNS](DNS)

Using the install steps in the right side navigation bar.