## letsencrypt

Uses the [acme.sh]() utility to validate and install TLS certificates from [Let's Encrypt]().

```sh
. mail-toaster.sh && provision letsencrypt
```

[Sample output]()

***

### Limitations

- Firewalls: if a network device is blocking port 80 requests to your server, this step will not work.

### Testing TLS configuration

* [High Tech Bridge SSL Server Test](https://www.htbridge.com/ssl/)
* [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) (https only)
* [Cipherli.st](https://cipherli.st)
* [openssl](https://www.openssl.org/)
    * `openssl s_client -connect mail.example.com:587 -starttls smtp -tlsextdebug -status`
    * `openssl s_client -connect mail.example.com:993 -servername mail.another-example.com`