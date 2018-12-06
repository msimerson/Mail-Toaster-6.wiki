MySQL is useful for large installs but is not required. It can be disabled by exporting TOASTER_MYSQL with any value other than `1`.

## decide for MariaDB

If you want a high performance replacement for MySQL, you can also install MariaDB. Google to see the differences.
Set the export TOASTER_MARIADB to `1` and MariaDB will be installed instead of MySQL.

## create jail 'mysql'

```sh
. mail-toaster.sh && provision mysql
```

[Sample output](https://gist.github.com/msimerson/2ea2e5a986bb7f9e5b97)

### MySQL Data filesystem

Notice that mysql has a separate data volume. When a new MySQL jail gets provisioned, the data volume persists.

```sh
# zfs list | grep mysql
zroot/data/mysql                111M  14.1G   111M  /data/mysql
zroot/jails/mysql               196M  14.1G   653M  /jails/mysql
```

### Mail-Toaster components that *can* use MySQL

Component | Used for | Justification
----------|----------|--------------
[Vpopmail](https://github.com/msimerson/Mail-Toaster-6/wiki/Vpopmail)  | User Database | Systems with many thousands of users (small sites should use CDB)
[SpamAssassin](https://github.com/msimerson/Mail-Toaster-6/wiki/SpamAssassin) | per-user prefs | Allows users to edit SA prefs from webmail
[Rainloop](https://github.com/msimerson/Mail-Toaster-6/wiki/Rainloop)  | Address book | Can use Sqlite instead
[Roundcube](/msimerson/Mail-Toaster-6/wiki/Roundcube)    | User prefs & Address book | Can use Sqlite instead
[Squirrelmail](/msimerson/Mail-Toaster-6/wiki/MySQL) | User prefs & Address book | Can use files instead

### Tuning MySQL

If you use MySQL heavily (say, user DB for thousands of users, or with dspam, then be sure to tune MySQL for higher performance as it can make a profound difference. Install mytop and mysqltuner and get familiar with them.

`pkg install -y mytop mysqltuner`