Haraka is a high performance MTA with powerful filtering abilities.

## create jail 'haraka'

```sh
. mail-toaster.sh && provision haraka
```

See also the [provisioning script](https://github.com/msimerson/Mail-Toaster-6/blob/master/provision-haraka.sh).

--------

# FAQ

### Karma plugin: why not rspamd, spamassassin, and clamd deny?

When used with karma, I don't want those plugins to reject because they, on occasion, throw false positives. Especially an untrained rspamd being the worse. If you've trained your rspamd and/or spamassassin and you're comfortable that their rejections are sound, then update accordingly.

When clamd has the Extras enabled, it too has a "too high" false positive rate. A virus hit will nearly always cause karma to reject anyway. Again, peruse your logs/stats and decide if that's the right choice for you.