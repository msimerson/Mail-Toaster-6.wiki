## create jail 'webmail'

The webmail jail is the index page for the host. It contains links to the webmail apps, admin apps, and also serves HTTP responses to TLS certificate verification requests.

```sh
. mail-toaster.sh && provision webmail
```

[Sample output](https://gist.github.com/msimerson/af4b4511d45cf87ed5be)