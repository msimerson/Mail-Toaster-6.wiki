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

When MT6 is built, DCC is configured for all 3 but is only enabled for rspamd. Rspamd permits plugin/module results to be passed in the scan request. At some point in the future, I intend to write a LUA script that permits DCC to be run by Haraka and share the results to rspamd.