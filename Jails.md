### The services

In the order they should be built. The links in the service column are to pages with more information and details.

IP | Service | Command | Required | Sample Output
--:| --------|---------|--------|-----------------
3  | [DNS](DNS)   | `provision dns`    | x | [dns](https://gist.github.com/msimerson/81013613e1d4ba20913d)
4  | [MySQL](MySQL) | `provision mysql`  |   | [mysql](https://gist.github.com/msimerson/2ea2e5a986bb7f9e5b97)
16 | [Redis](Redis) | `provision redis`  | x | [redis](https://gist.github.com/msimerson/102d5c1fc4c520799535)
5  | [ClamAV](ClamAV) | `provision clamav` | x | [clamav](https://gist.github.com/msimerson/e4db121839ca537615d8)
14 | [AVG](AVG)     | `provision avg`    |   | [avg](https://gist.github.com/msimerson/096c06329535e6746fcd)
17 | [GeoIP](GeoIP) | `provision geoip`  | x | [geoip](https://gist.github.com/msimerson/7ac977d17d33dad474fb)
6  | [SpamAssassin](SpamAssassin) | `provision spamassassin` | x | [spamassassin](https://gist.github.com/msimerson/2a3c8b7a01fa3b5aa64c)
13  | [Rspamd](Rspamd) | `provision rspamd`  |   | [rspamd](https://gist.github.com/msimerson/3d41a5627476abd2e079)
7  | ~~[dspam](dspam)~~ | todo |    | [dspam](https://gist.github.com/msimerson/df6710f2f4fcecb33a44)
8  | [Vpopmail](vpopmail) | `provision vpopmail` | x | [vpopmail](https://gist.github.com/msimerson/84450475bfed45ff1c59)
15 | [Dovecot](Dovecot) | `provision dovecot` | x | [dovecot](https://gist.github.com/msimerson/0fcd0900cb92c3e8fc7a)
9  | [Haraka](Haraka) | `provision haraka`  | x | [haraka](https://gist.github.com/msimerson/d0756f0151afd9e29649)
12 | [Haproxy](Haproxy) | `provision haproxy` | x | [haproxy](https://gist.github.com/msimerson/2ef1012e2d6337876e92)
10 | [webmail](webmail) | `provision webmail` |   | [webmail](https://gist.github.com/msimerson/af4b4511d45cf87ed5be)
11 | [monitor](testing) | `provision monitor` |   | 