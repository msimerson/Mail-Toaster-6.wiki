## create jail 'base'

*Base* is an up-to-date FreeBSD jail that is the template from which all subsequent jails are derived. Each jail is derived from a ZFS snapshot of base. Since ZFS is a [Copy on Write filesystem](https://en.wikipedia.org/wiki/Copy-on-write) it is very disk efficient.

```sh
provision base
```

[Sample output](https://gist.github.com/msimerson/d4ae6be9e15241283f07). It may take a couple minutes to download the FreeBSD archive and extract it.

If there are customizations you want applied in every subsequent jail, perform them in the base jail.

#### install CA $igned certificate

If you have a SSL certificate purchased from a Certificate Authority, install it:

```sh
cp /path/to/private.key /etc/ssl/private/server.key
cp /path/to/certificate.crt /etc/ssl/certs/server.crt
cat ca-bundle >> /etc/ssl/certs/server.crt
```

Most installs can skip this and use Let's Encrypt certificates instead.

## Continue to [Jails](Jails)