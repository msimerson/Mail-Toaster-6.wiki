### What has changed since [the tnpi wiki](https://www.tnpi.net/wiki/MT6_Virtual) instructions?

* GitHub! (issue tracking & PRs)
* jail lifecycle has shortened
    * jails are now ephemeral
    * instead of build-and-[upgrade/maintain]-each-jail, now it's build-then-rebuild
* data filesystems
    * data that persists beyond the lifecycle of a jail lives in a data filesystem
    * examples: user mailboxes (/data/vpopmail), webmail prefs (/data/webmail).
* build improvements
    * a lot less copy/paste!
    * more automation (plenty of "do ..." tasks scripted away)
    * fewer file downloads (replaced by here docs and build-as-we-go provisioning)
    * pkg caching (avoids redundant pkg downloads when provisioning)
* dns
    * create an unbound.conf.local file in the provisioning directory for local customizations
* networking
    * default jail network now 172.16.15 (was 127.0.0). (Configurable, see [JAIL_NET_PREFIX](https://github.com/msimerson/Mail-Toaster-6/wiki/FreeBSD))
    * default jail NIC now lo1 (was lo0)
* dovecot
    * moved into it's own jail (possible thanks to shared data filesystem)

### What features are coming?

See the [Roadmap](https://github.com/msimerson/Mail-Toaster-6/blob/master/ROADMAP.md)

