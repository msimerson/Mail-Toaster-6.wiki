# What is Mail Toaster 6?

Mail Toaster 6 is a modern take on a [mature](https://www.tnpi.net/wiki/MT_History.html) design for fully virtualized, full featured email servers. In version 6 components are thinly provisioned in [FreeBSD](https://www.freebsd.org/) jails. This [microservices architecture](https://en.wikipedia.org/wiki/Microservices) is shared by container formats like Docker and are building blocks for orchestration tools like [kubernetes](https://kubernetes.io).

<div align="center">
<img src="https://github.com/msimerson/Mail-Toaster-6/wiki/img/MT6%20Big%20Picture.png" alt="Big Picture" width=700></div>

# Who is Mail Toaster for?

Mail Toaster was originally a build and management tools for email servers. Version 6 is less specific than [v5](https://www.tnpi.net/wiki/Mail_Toaster.html) and is often used for provisioning other services. MT6 is typically used by service providers who need delegated email administration for their clients with owned email domains. MT6 permits each domain to manage its users, aliases, forwards, and lists.

Mail Toaster [support](https://www.tnpi.net/wiki/Help:Contents) is available on a best-effort basis. A [Mail Toaster install service is available](https://www.tnpi.net/cart/store.php/products/mail-toaster-installation).

There are FAQ entries for why [microservices](FAQ#why-microservices) and [jails](FAQ#why-jails).

## Begin by configuring the [Host OS](FreeBSD).