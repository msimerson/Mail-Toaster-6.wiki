Haproxy provides http routing & TLS termination.

## create jail 'haproxy'

```sh
. mail-toaster.sh && provision haproxy
```

## Upgrading

During re-provisions/upgrades, your haproxy.conf file is left intact. This means that your haproxy.conf file remains the same dating back to when you first installed haproxy. If you have no local customizations to haproxy.conf, delete or rename it prior to reprovisioning haproxy. If you have local customizations, compare the default haproxy.conf embedded in provision/haproxy.sh with yours and merge in the updates. The CLI utility `sdiff` can be helpful there.

### More Info

- [Haproxy 1.8 docs](http://cbonte.github.io/haproxy-dconv/1.8/intro.html)
- [HTTPS for multiple domains](https://github.com/msimerson/Mail-Toaster-6/wiki/How-to-for-Multiple-Domain-SSL-Certificates-with-HaProxy)

### Alternatives

nginx is commonly used for this same purpose.