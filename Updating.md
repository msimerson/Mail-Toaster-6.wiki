The procedure to update a service jail is to provision a new one. The procedures for how to do so are:

### FreeBSD security updates

```sh
sudo sh
export TOASTER_HOSTNAME=mail.example.com
export TOASTER_MAIL_DOMAIN=example.com
. mail-toaster.sh
provision host
provision base
```

These steps will update the FreeBSD host with the latest security patches as well as an updated `base` ZFS snapshot. 