
Service | Command | Sample Output| Comments
--------|---------|--------------|-----------
DNS     | fetch $TOASTER_SCRIPTS/provision-dns.sh | [dns](https://gist.github.com/msimerson/81013613e1d4ba20913d) | To include additional local-data, save it in the file ~/unbound.conf.local. When provisioning a new DNS jail, and it will get included in the unbound installation.
MySQL   | fetch $TOASTER_SCRIPTS/provision-mysql.sh | [mysql](https://gist.github.com/msimerson/2ea2e5a986bb7f9e5b97) |

- [MySQL](MySQL)
- [Redis](Redis)
- [ClamAV](ClamAV)
- [AVG](AVG)
- [GeoIP](GeoIP)
- [SpamAssassin](SpamAssassin)
- [Rspamd](Rspamd)
- ~~[dspam](dspam)~~
- [Vpopmail](vpopmail)
- [Dovecot](Dovecot)
- [Haraka](Haraka)
- [Haproxy](Haproxy)
- [webmail](webmail)