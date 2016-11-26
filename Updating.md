The procedure to update a service jail is to provision a new one. The procedures for how to do so are:

### FreeBSD OS security updates

After a FreeBSD security release, the base jail needs to get updated and a new snapshot with the patches applied is created. After this step, all future provision operations will be based off the newly updated base snapshot.

```sh
sudo sh
fetch https://raw.githubusercontent.com/msimerson/Mail-Toaster-6/master/mail-toaster.sh
. mail-toaster.sh
provision host
provision base
```

Then provision anew any jails affected by the security updates. 

# Notes

- `provision host` needs the jails to be stopped (`service jail stop`)
- it's often safe to skip `provision host`, see Changes 

### Port/package security updates

Provision anew any jails affected by the security updates. 

# Changes

### Haraka

* config directory moved from /usr/local/haraka to /data

### Dovecot

* config directory moved to /data/dovecot/etc

### ClamAV unofficial

* older versions (pre 5.4.1 MT6 update) preserved clamav-unofficial-sigs.conf. That file no longer exists.
* newer versions instead have a user.conf file which **is** preserved now.
* so, manually copy local changes from clamav-unofficial-sigs.conf to user.conf