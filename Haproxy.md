Haproxy provides http routing & TLS termination.

## create jail 'haproxy'

```sh
. mail-toaster.sh && provision haproxy
```

### More Info

- [Haproxy 1.8 docs](http://cbonte.github.io/haproxy-dconv/1.8/intro.html)
- [HTTPS for multiple domains](https://github.com/msimerson/Mail-Toaster-6/wiki/How-to-for-Multiple-Domain-SSL-Certificates-with-HaProxy)

### Alternatives

nginx is commonly used for this same purpose.