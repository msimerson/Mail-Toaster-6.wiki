# What is Mail Toaster 6?

Mail Toaster 6 is a modern take on a [mature](https://www.tnpi.net/wiki/MT_History) design for fully virtualized, full featured email servers. In version 6 components are thinly provisioned in [FreeBSD](https://www.freebsd.org/) jails. This is a [microservices architecture](https://en.wikipedia.org/wiki/Microservices) and is shared by container formats like Docker and are building blocks for orchestration tools like [kubernetes](https://kubernetes.io).

# Who is Mail Toaster for?

Mail Toaster was originally build and management tools for email servers. With version 6, it has become less specific and is often used for provisioning other services. MT6 is typically used by service providers who need delegated administration for their clients with owned email domains. MT6 permits each domain to manage its users, aliases, forwards, and lists.

Mail Toaster [support](https://www.tnpi.net/wiki/Help:Contents) is available on a best-effort basis. A [Mail Toaster install service is available](https://www.tnpi.net/cart/store.php/products/mail-toaster-installation).

There are FAQ entries for why [microservices](FAQ#why-microservices) and [jails](FAQ#why-jails).

## Begin by configuring the [Host OS](FreeBSD).