GeoIP is used to determine the geographic location of email senders. It downloads and maintains databases that contain the IP to geographic lookups. Updating the databases once a month is sufficient.

## create jail 'geoip'

```sh
. mail-toaster.sh && provision geoip
```

### Used by

* spamassassin
* haraka (geoip & karma plugins)