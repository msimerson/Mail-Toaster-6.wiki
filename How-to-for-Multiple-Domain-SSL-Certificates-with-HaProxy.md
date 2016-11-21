In a MT6 environment one can have multiple domains and HaProxy will provide the right SSL certificate for each of your domain names.

You'll need your ca-bundle or intermediate certificate(s) and your private key and of course your crt file from the place you purchased the signed certificate from. 

You'll want to mount your haproxy jail because you're going to need to restart haproxy

```````````````````````# jailmanage haproxy```````````````````````
```````````````````````# cat server.key intermediate.crt signed_crt.crt > mydomain.pem```````````````````````
place mydomain.pem in /etc/ssl/private/

```````````````````````# cat server.key.crt ca-bundle.crt other-signed_crt.crt > myotherdomain.pem```````````````````````
place myotherdomain.pem in /etc/ssl/private

create a file for haproxy to find the certs:
```````````````````````# vim /etc/ssl/private/crt-list.txt``````````````````````` and insert the lines as they are below changing the name to your .pem file names.
/etc/ssl/private/mydomain.pem
/etc/ssl/private/myotherdomain.pem

save the file ```````````````````````:wq```````````````````````

```````````````````````# vim /usr/local/etc/haproxy.conf```````````````````````
comment out '#' the line in the heading ```````````````````````frontend https-in:```````````````````````
bind *:443 ssl crt /etc/ssl/private
and insert:
```````````````````````bind *:443 ssl crt-list /etc/ssl/private/crt-list.txt```````````````````````

Save the file: ```````````````````````:wq```````````````````````

```````````````````````# /usr/local/etc/rc.d/haproxy restart```````````````````````
Your done.

Umount the HaProxy Jail

```````````````````````# exit```````````````````````