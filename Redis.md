## create jail 'redis'


```sh
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/provision-redis.sh
sh provision-redis.sh
```

[Sample output](https://gist.github.com/msimerson/102d5c1fc4c520799535)


### Used by

0. rspamd (dmarc report data)
1. haraka (karma plugin)
2. spamassassin (bayes db)
