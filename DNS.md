## create jail 'dns'

To include additional local-data, save it in the file ~/unbound.conf.local. When provisioning a new DNS jail, and it will get included in the unbound installation.


```sh
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/provision-dns.sh
sh provision-dns.sh
```

[Sample output](https://gist.github.com/msimerson/81013613e1d4ba20913d)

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