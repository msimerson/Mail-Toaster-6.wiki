# from Mail Toaster 5

### vpopmail

When building the vpopmail jail in MT6, you will be prompted to set the vpopmail options. The most important choice will be where the user databases are stored. If you had `vpopmail_mysql=0`, then be sure to `export TOASTER_MYSQL=0`, which will cause the vpopmail database to be CDB. If you had `vpopmail_mysql=1` in your legacy toaster-watcher.conf file, then you'll be fine with the default of MySQL being enabled. Be sure to synchronize the other vpopmail options you had selected previously, especially valias and qmail extensions.

```sh
rsync -av old-mail.example.com:/usr/local/vpopmail/ /data/vpopmail/
```

If using MySQL for the vpopmail database, copy over the database from old to new mysql:

```sh
ssh old-mail.example.com mysqldump vpopmail | jexec mysql mysql vpopmail
```

### qmail

Rsync over the qmail control files:

```sh
export OLDTOASTER="old-mail.example.com"
export RSYNCARGS="-av --delete"

rsync $RSYNCARGS $OLDTOASTER:/usr/local/vpopmail/domains/ /data/vpopmail/domains/
rsync $RSYNCARGS $OLDTOASTER:/var/qmail/control/ /data/vpopmail/qmail-control/
rsync $RSYNCARGS $OLDTOASTER:/var/qmail/users/ /data/vpopmail/qmail-users/
```

### Roundcube Users

In previous versions of Mail-Toaster, the connections from roundcube to dovecot were on localhost. In MT6, roundcube connects to dovecot on (by default) 172.16.15.15. It is necessary to run a query to update the old roundcube users to match their future logins.

```sh
jexec mysql mysql -e "UPDATE roundcubemail.users SET mail_host='172.16.15.15' WHERE mail_host='localhost'"
```

### Ezmlm Lists

When migrating moderated email lists, it may be necessary to unsub all the existing subscribers and resubscribe them, as well as the moderators. All subscribers can be listed with `ezmlm-list dir` and all moderators can be listed with `ezmlm-list dir mod`. Then manually remove existing subscribers with `rm dir/subscribers/*` and add them back with `ezmlm-sub`.