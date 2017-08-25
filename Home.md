Welcome to Mail Toaster 6

# What is Mail Toaster 6?

Mail Toaster 6 is a modern take on a [mature](https://www.tnpi.net/wiki/MT_History) design. In version 6, each component is thinly provisioned in a FreeBSD jail. This is referred to as a *microservices architecture* and is the basis behind container formats like Docker and orchestrated services using tools like kubernetes. FreeBSD 11 has some [Docker support](https://wiki.freebsd.org/Docker).

# Who is Mail Toaster for?

System Administrators who desire a turnkey virtualized email solution. Mail Toaster is frequently used by service providers who need delegated administration for their clients, each of who have their own domain. Mail Toaster permits each domain owner to manage their domains users, aliases, forwards, and email lists.

Mail Toaster owners need to be competent system administrators as [support](https://www.tnpi.net/wiki/Help:Contents) is available on a best-effort basis.

# Why microservices?

See the [FAQ entry](FAQ#why-microservices)

# Why Jails?

* ZFS filesystems
* jails are extremely cheap.
    * jails are far less resource intensive than a hypervisor (Xen, VMware, HyperV, Virtual Box)
    * thousands of jails can be added to a single physical machine.
    * jails are only a tiny bit more expensive than dockers
* jails are more secure
    * jails provide sufficient isolation / multi-tenancy support
    * but not as much as a hypervisor
* jails are simpler and faster to administer than full VMs
* [composability](https://en.wikipedia.org/wiki/Composability): jails can be created, destroyed and re-created in seconds, lending themselves to light weight thinly provisioned services
* a single ports tree can be updated once (daily) and shared by all jails

Jails (and Solaris Containers) are between the high expense but excellent isolation of a hypervisor and the low expense but poor isolation of a docker / linux container. All great tools, with each serving their niches very, very well.


# Install [Host OS](FreeBSD)

Continue with the Install steps in the right navigation bar.