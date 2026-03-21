Redis is an extremely fast key-value store.

## create jail 'redis'

```sh
. mail-toaster.sh && provision redis
```

### Used by

DB ID  |  service  | detail
------:|-----------|--------
0 | rspamd | dmarc report data
1 | haraka | (general): result_store, tls
2 | spamassassin | bayes db
3 | haraka | [karma](https://github.com/haraka/haraka-plugin-karma)
4 | haraka | [limit](https://github.com/haraka/haraka-plugin-limit)
5 | Rspamd | Lua Modules like dmarc
6 | Rspamd | BAYES tokens
7 | zonemta | [ZoneMTA](https://github.com/zone-eu/zone-mta)
8 | wildduck | [WildDuck](https://github.com/nodemailer/wildduck)

## Memory Use

Redis' memory use scales based on what's being used. The largest DB on a mail server is likely to be Rspamd BAYES, which can grow to be a couple GB.