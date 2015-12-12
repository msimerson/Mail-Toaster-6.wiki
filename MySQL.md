MySQL is useful but not strictly required. It can be disabled entirely by exporting TOASTER_MYSQL with any value other than `1`.

## create jail 'mysql'

```sh
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/provision-mysql.sh
sh provision-mysql.sh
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
Vpopmail  | User Database | Systems with many thousands of users (small sites should use CDB)
SpamAssassin | per-user prefs | Allows users to edit SA prefs from webmail
Roundcube    | User prefs & Address book | Can use Sqlite instead
Squirrelmail | User prefs & Address book | Can use files instead
Dspam        | Bayes Storage | Anyone using dspam (not well supported)