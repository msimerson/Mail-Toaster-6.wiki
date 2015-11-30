## create jail 'mysql'

MySQL is useful but not strictly required. The table below lists Mail-Toaster components that *can* use MySQL.

```sh
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/provision-mysql.sh
sh provision-mysql.sh
```

### mysql usage

Component | Used for | Justification
----------|----------|--------------
Vpopmail  | User Database | Systems with many thousands of users (small sites should use CDB)
SpamAssassin | per-user prefs | Allows users to edit SA prefs from webmail
Roundcube    | User prefs & Address book | Can use Sqlite instead
Squirrelmail | User prefs & Address book | Can use files instead
Dspam        | Bayes Storage | Anyone using dspam (not well supported)
