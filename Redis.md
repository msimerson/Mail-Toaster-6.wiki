Redis is an extremely fast key-value store.

## create jail 'redis'

```sh
. mail-toaster.sh && provision redis
```

### Used by

DB ID  |  service  | detail
------:|-----------|--------
0 | rspamd | dmarc report data
1 | haraka | result_store, several plugins including karma, dnsbl (stats), greylist, rate_limit, rcpt_to.routes, and tls.
2 | spamassassin | bayes db