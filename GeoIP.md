GeoIP is used to determine the geographic location of email senders.

This jail downloads the GeoIP databases upon deployment and has a weekly periodic task that checks for and downloads updates.

## create jail 'geoip'

```sh
. mail-toaster.sh && provision geoip
```

### settings

MaxMind credentials are required; provisioning stops without them. Get them
from a free [MaxMind account](https://www.maxmind.com/en/geolite2/signup) and
put them in `conf.d/geoip.conf`:

```sh
export MAXMIND_ACCOUNT_ID="123456"
export MAXMIND_LICENSE_KEY="your_license_key"
```

Setting | Default | Notes |
--------|---------| ------- |
MAXMIND_LICENSE_KEY | | always required |
MAXMIND_ACCOUNT_ID | | required when GEOIP_UPDATER is geoipupdate |
GEOIP_UPDATER | geoipupdate | any other value uses maxmind-geolite-mirror |

### Used by

* spamassassin
* haraka (geoip & karma plugins)

SpamAssassin enables its RelayCountry plugin when the geoip jail's data set is
present, so provision geoip before spamassassin if you want it.
