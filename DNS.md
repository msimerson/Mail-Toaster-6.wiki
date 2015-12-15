## create jail 'dns'

Having fast reliable DNS is critical for reliable email. In addition, this local server has settings for the service jails installed.

To include additional local-data, save it in the file ~/unbound.conf.local. When provisioning a new DNS jail, and it will get included in the unbound installation.


```sh
. mail-toaster.sh && provision dns
```

### What happens:

- a new `stage-dns` jail is created
- unbound is:
    - installed
    - configured
    - tested
- staging jail is shut down
- staging filesystem is renamed (with a wait + retry if needed)
- existing `dns` jail is shut down
- existing `dns` filesystem is renamed to dns.last
- staging filesystem is renamed to `dns`
- new `dns` jail is started