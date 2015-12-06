Welcome to the Mail-Toaster-6 wiki!


# Mail Toaster 6 Install

The principal difference between Mail::Toaster 5 and MT6 is splitting components into microservices and deploying each within a FreeBSD jail.

IP   |  Jail
-----|---------
127.0.0.3 | DNS
127.0.0.4 | MySQL (database)
127.0.0.5 | ClamAV (anti-virus)
127.0.0.6 | SpamAssassin (anti-spam)
127.0.0.7 | dspam (anti-spam)
127.0.0.8 | vpopmail (virtual domain manager, imap, pop3, web admin)
127.0.0.9 | Haraka (a high performance MTA with power filtering abilities)
127.0.0.10 | webmail
127.0.0.11 | monitor (munin for statistics & nagios for service monitoring and alerts)
127.0.0.12 | haproxy (http HA proxy)
127.0.0.13 | rspamd (anti-spam)
127.0.0.14 | AVG (anti-virus)
127.0.0.15 | Dovecot (IMAP & POP3)

# Why microservices?

* Each service (aka. deployment unit) is now tiny and easy to deploy.
* No more upgrades! Deployments are fast and easy, so deploy newer jails and tear down old ones.
* Easier administration:
    * Each VM has only the software it needs, reducing dependency chains.
    * the webmail apps and PHP are deployed have their own jail.
    * SpamAssassin and its many perl modules are in their own.
* **Consistent environments**: replacing upgrades with new deployments keeps environments consistent and up-to-date. See [Snowflake Server](http://martinfowler.com/bliki/SnowflakeServer.html).
* **Flexibility**:
    * skip / ignore services you don't want/need.
    * use nginx for PHP web services, lighttpd for CGI, and Apache for ... uh...legacy stuff.
* **Scalability**: scale just the components that need it.
    * need greater SpamAssassin throughput? Spin up another instance and load balance the requests.
    * move the mail store onto your SAN
    * put HAproxy on a pair of load balanced servers
* **Security**: services are isolated into VMs and are now network services. Service isolation helps limit the ability of attackers to escalate vulnerabilities.

# Why Jails?

* ZFS filesystems
* jails are extremely cheap.
    * jails are far less resource intensive than a hypervisor (Xen, VMware, HyperV, Virtual Box)
    * thousands of jails can be added to a single physical machine.
    * jails are only a tiny bit more expensive than dockers
* jails are more secure
    * jails provide sufficient isolation / multi-tenancy support
    * but not as much as a hypervisor

Jails (and Solaris Containers) fall in between the high expense but excellent isolation of a hypervisor and the low expensive but poor isolation of a docker / linux container. All great tools, with each serving their niches very, very well.


# Install Host OS

Continue with the Install steps in the right navigation bar.