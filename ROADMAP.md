# Build support

- [x] clamav unofficial
- [ ] set rspamd password (to what? prompt?, postmaster passwd?)
- [x] IPv6 support
- [x] when MYSQL=1, configure
    - [x] spamassassin mysql user prefs
    - [x] squirrelmail SASQL plugin
    - [x] roundcube [sauserprefs](https://plugins.roundcube.net/packages/johndoh/sauserprefs)
- [x] dovecot sieve
    - [x] [roundcube plugin sieverules](https://plugins.roundcube.net/packages/johndoh/sieverules)

# jail tests

- [x] add "required processes" function
- [x] add "required port listeners" function
- [ ] check for log errors
- [x] pretty success / error reporting
- [ ] a "test all jails" wrapper
- [ ] test SPF in DNS has our IP
- [ ] test DKIM public key is published

# index page login

* [ ] After successful login with postmaster@`local_domain`
* when logged in as postmaster, enable additional privileges such as:
    * rspamd
    * Haraka/watch

# Logs

* [ ] Smarter log handling ideas:
    * [x] centralized logging via syslog on host
    * [ ] feed logs into elasticsearch / splunk / etc.
* [ ] Dovecot stats graphing for munin and/or telegraf/grafana

# Reduced footprint

- [x] disable cron in jails? (only cron tasks in jails are periodic)
    - run periodic tasks in each jail from the host?
- [ ] ~~disable syslog in jails where not beneficial~~

# simpler mail routing

- [x] LMTP delivery directly to dovecot
    - [ ] deprecate qmail
    - [ ] sieverules instead of maildrop + filter

# add firewall rules with the jails they serve

This would make it conceptually simpler to replace an entire jail with an alternative (dovecot -> courier-imap, unbound -> BIND, haraka -> ASSP, etc). Each jail would still have a dedicated IP and the presence of port mappings would determine traffic routing.

- [x] host adds NAT for all jails
- [x] haraka jail adds ports 25, 465, & 587
- [x] webmail jail adds ports 80, 443
- [x] dovecot jail adds ports 110, 143, 993, 995

# Upgrade handling
 
- [ ] run mysql_upgrade as new jails are deployed
