Welcome to Mail Toaster 6

# What is Mail Toaster 6?

Mail Toaster 6 is a modern take on a [mature](https://www.tnpi.net/wiki/MT_History) design. In version 6, each component is thinly provisioned in a FreeBSD jail. This is referred to as a *microservices architecture* and is the basis behind container formats such as Docker. FreeBSD 11 will have baked-in [Docker support](https://wiki.freebsd.org/Docker).

# Who is Mail Toaster for?

System Administrators who desire a turnkey virtualized email solution. Mail Toaster is frequently used by service providers who need delegated administration for their clients, each of who have their own domain. Mail Toaster permits each domain owner to manage their domains users, aliases, forwards, and email lists.

Mail Toaster owners need to be competent system administrators as [support](https://www.tnpi.net/wiki/Help:Contents) is available on a best-effort basis.

# Why microservices?

* Each service (aka. deployment unit) is now tiny and easy to deploy.
* No more upgrades! Deployments are fast and easy, so deploy newer jails and tear down old ones.
    * data persists on a dedicated *data* volume
    * just in case, the most recent service file system persists as $service.last (ex: dns.last, redis.last)
* Easier administration:
    * Each VM has only the software it needs, reducing dependency chains.
    * the webmail apps and PHP are deployed in their own jail.
    * SpamAssassin and its many perl modules are in their own.
* **Consistent environments**: fresh deployments (vs upgrades) keeps environments consistent and up-to-date. See [Snowflake Server](http://martinfowler.com/bliki/SnowflakeServer.html).
* **Flexibility**:
    * skip / ignore services you don't want/need.
    * use nginx for PHP web services, lighttpd for CGI, and Apache for ... uh...legacy stuff.
* **Scalability**: scale just the components that need it.
    * need greater SpamAssassin throughput? Tune it! Need more? Spin up another instance and load balance the requests.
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