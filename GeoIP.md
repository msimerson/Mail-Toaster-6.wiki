GeoIP is used to determine the geographic location of email senders.

## create jail 'geoip'

```sh
. mail-toaster.sh && provision geoip
```

### Used by

* spamassassin
* haraka (geoip & karma plugins)