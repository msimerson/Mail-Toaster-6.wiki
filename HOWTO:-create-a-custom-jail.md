### Manually

1. Assuring working DNS for the jail name. IE, `host $NAME` must resolve.
2. Create a provision script in `./provision/`
3. Run `provision $NAME` to provision the jail

### `provision skel`

To provision a custom jail, use the `provision skel` option:

`provision skel $NAME IPv4 IPv6`

The script will:

- add A, AAAA, and PTR entries to the local DNS resolver and restart it
- generate a provision script matching the $NAME argument
- create the jail filesystems and /etc/jail.conf.d/ config file
- start up the jail

Then modify the jail config files as needed so that re-provisions will work in the future.