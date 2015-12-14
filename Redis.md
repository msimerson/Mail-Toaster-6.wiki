## create jail 'redis'

```sh
. mail-toaster.sh && provision redis
```

[Sample output](https://gist.github.com/msimerson/102d5c1fc4c520799535)


### Used by

DB ID  |  service  | detail
------:|-----------|--------
0 | rspamd | dmarc report data
1 | haraka | karma plugin
2 | spamassassin | bayes db
