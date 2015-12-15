Welcome to Mail Toaster 6

# What is Mail Toaster 6?

Mail Toaster 6 is a modern take on an [old](https://www.tnpi.net/wiki/MT_History) design. In version 6, each component is thinly provisioned in a FreeBSD jail. This is referred to as a *microservices architecture* and is the basis behind container formats such as Docker. FreeBSD 11 will have baked-in [Docker support](https://wiki.freebsd.org/Docker).

# The services

IP   |  Name  | Purpose
-----|---------|---------
3  | DNS       | Fast local caching + local settings
4  | MySQL     | Database, see [MySQL](MySQL)
5  | ClamAV    | anti-virus
6  | SpamAssassin | anti-spam
7  | dspam     | anti-spam
8  | vpopmail | virtual domain manager, web admin
9  | Haraka  | high performance MTA with powerful filtering abilities
10 | webmail | web access for users to send/receive email
11 | monitor | munin / nagios / etc.
12 | haproxy | http routing & TLS termination
13 | rspamd  | anti-spam
14 | AVG    | anti-virus
15 | Dovecot | IMAP & POP3
16 | Redis  | high speed key-value store
17 | GeoIP  | determine geographic location of email senders

# Why microservices?

* Each service (aka. deployment unit) is now tiny and easy to deploy.
* No more upgrades! Deployments are fast and easy, so deploy newer jails and tear down old ones.
    * data persists on a dedicated *data* volume
    * just in case, the most recent service file system persists as $service.last (ex: dns.last, redis.last)
* Easier administration:
    * Each VM has only the software it needs, reducing dependency chains.
    * the webmail apps and PHP are deployed in their own jail.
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


# Install [Host OS](FreeBSD)

Continue with the Install steps in the right navigation bar.