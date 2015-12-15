Redis is an extremely fast key-value store.

## create jail 'redis'

```sh
. mail-toaster.sh && provision redis
```

### Used by

DB ID  |  service  | detail
------:|-----------|--------
0 | rspamd | dmarc report data
1 | haraka | result_store, greylisting & karma plugins
2 | spamassassin | bayes db