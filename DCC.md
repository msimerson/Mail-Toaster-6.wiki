## [Distributed Checksum Clearinghouses](https://www.dcc-servers.net/dcc/)

DCC takes checksums of email messages and compares them with other mail servers to detect bulk email messages.

## create jail 'dcc'

```sh
. mail-toaster.sh && provision dcc
```

## In Mail Toaster 6, DCC can be run by:

- Haraka's [DCC plugin](https://github.com/haraka/haraka-plugin-dcc)
- rspamd's [DCC module](https://rspamd.com/doc/modules/dcc.html)
- SpamAssassin's [DCC plugin](https://spamassassin.apache.org/full/3.1.x/doc/Mail_SpamAssassin_Plugin_DCC.html)

When MT6 is built, DCC is configured for all 3 but is only enabled for rspamd. 

### future plans

Rspamd permits plugin/module results to be passed in the scan request. I intend to write a LUA script that permits Haraka to share the results of DCC with rspamd. Then have Haraka do the DCC check. The results would be available for Rspamd, SpamAssassin, and [karma](/haraka/haraka-plugin-karma/).

### More Info

* [DCC Home page](https://www.rhyolite.com/dcc/)