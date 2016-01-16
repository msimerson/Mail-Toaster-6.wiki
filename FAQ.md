### How much RAM is needed?

* A lightly used server: 2GB. Use only one virus and spam scanner, reduce zfs.arc_max, set node to aggressively garbage collect.
* A small server with a few hundred users: 4GB would be just right.
* Everyone else: 8GB min, 16GB is great, more than 32 is future-proofing.

Large RAM consumers:

* ZFS: 1+ GB  (see vfs.zfs.arc_max)
* haraka (node.js): 1GB (see --max_old_space_size)
* clamd: 712MB
* mysql: 600MB
* AVG: 300MB
* rspamd: 263MB
* spamassassin: 200MB

A good cloud based server (VPS/VM/jail) that satisfies these requirements should run about $40/mo. A server which greatly exceeds these requirements (48GB RAM, 8 Xeon cores, 3-4 disks) runs about $400 on eBay.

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

See the [Roadmap](https://github.com/msimerson/Mail-Toaster-6/wiki/ROADMAP)

### Where did my old jail go?

When you provision a new jail the old filesystem gets renamed to $name.last. It remains until you provision that jail again (or manually destroy it). If you provision a new jail and it doesn't work properly, you can always restore the last working version.