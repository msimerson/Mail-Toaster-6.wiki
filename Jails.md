### The Services

In the order they should be built. The links in the service column are to pages with more information and details.

Service | Command | RAM (MB) | Sample Output
--------|---------|----:| -----------------
[DNS](DNS)   | `provision dns`    | 30 | [dns](https://gist.github.com/msimerson/81013613e1d4ba20913d)
[MySQL](MySQL) | `provision mysql`  | 1800 | [mysql](https://gist.github.com/msimerson/2ea2e5a986bb7f9e5b97)
[Redis](Redis) | `provision redis`  | 40-2000 | [redis](https://gist.github.com/msimerson/102d5c1fc4c520799535)
[ClamAV](ClamAV) | `provision clamav` | 1400 | [clamav](https://gist.github.com/msimerson/e4db121839ca537615d8)
[DCC](DCC) | `provision dcc` | 30 | [dcc](https://gist.github.com/msimerson/1f7927acea49528c9893868233f46dd5)
[GeoIP](GeoIP) | `provision geoip`  | 13 | [geoip](https://gist.github.com/msimerson/7ac977d17d33dad474fb)
[Vpopmail](vpopmail) | `provision vpopmail` | 60 | [vpopmail](https://gist.github.com/msimerson/84450475bfed45ff1c59)
[Rspamd](Rspamd) | `provision rspamd`  | 900 | [rspamd](https://gist.github.com/msimerson/3d41a5627476abd2e079)
[SpamAssassin](SpamAssassin) |`provision spamassassin` | 128 | [spamassassin](https://gist.github.com/msimerson/2a3c8b7a01fa3b5aa64c)
[Dovecot](Dovecot) | `provision dovecot` | 30 | [dovecot](https://gist.github.com/msimerson/0fcd0900cb92c3e8fc7a)
[Haraka](Haraka) | `provision haraka`  | 400 | [haraka](https://gist.github.com/msimerson/d0756f0151afd9e29649)
[webmail](webmail) | `provision webmail` | 20 | [webmail](https://gist.github.com/msimerson/af4b4511d45cf87ed5be)
[Let's Encrypt](letsencrypt) | `provision letsencrypt` | 0 | [letsencrypt](https://gist.github.com/msimerson/)

---

### Webmail Apps

The webmail jail is an index page with links to the various HTTP services available on your server. With it you likely want to install at least one webmail service. Either haproxy or nginx (in the webmail jail) can serve as the reverse proxy, exposing the HTTP endpoints to the internet.

Service | Command | RAM | Sample Output
--------|---------|----:| -------------
[roundcube](roundcube) | `provision roundcube` | 85 | [roundcube](https://gist.github.com/msimerson/41710e81130a3d5cf2955dd5fe8aadd3)
[tachyon](tachyon) | `provision tachyon` | 110 | tachyon
[Haproxy](Haproxy) | `provision haproxy` | 30 | [haproxy](https://gist.github.com/msimerson/2ef1012e2d6337876e92)

--- 

### Optional Services

See service pages for additional notes. 

Service | Command | Sample Output
--------|---------|-----------------
elasticsearch | `provision elasticsearch` | [elasticsearch]()
[mailtest](testing) | `provision mailtest` | [mailtest](https://gist.github.com/msimerson/928679a8702994c39ab5f6ff6a39ad82)
nagios  | `provision nagios` | [nagios](https://gist.github.com/msimerson/07f6d93be66e5d72437c4963088ff9c8)
munin   | `provision munin` |
[sqwebmail](sqwebmail) | `provision sqwebmail ` | [sqwebmail](https://gist.github.com/msimerson/680b58321273b144b38e7b834960c47b)

There's a variety of [additional services](https://github.com/msimerson/Mail-Toaster-6/tree/master/provision) with recipes pre-baked.

---

### Deprecated

No longer supported / actively maintained or developed upstream.

Service | Command | Latest Release | Sample Output
--------|---------|-----------|-----------
[snappymail](snappymail) | `provision snappymail` | 2024 | [snappymail](https://gist.github.com/msimerson/4f5187af137e21a26de767902903fa4b)
[squirrelmail](squirrelmail) | `provision squirrelmail ` | 2025 | [squirrelmail](https://gist.github.com/msimerson/858d154a7c8e5ea2b28c6d8196da3f07)
[rainloop](rainloop) | `provision rainloop ` | 2022 | [rainloop](https://gist.github.com/msimerson/f81e52f449a147cb764d838cb1da9280)
horde | `provision horde ` | 2017 | [horde](https://gist.github.com/msimerson/262f360df680c7c545392cb12e02acb9)
[AVG](AVG)     | `provision avg`    | | [avg](https://gist.github.com/msimerson/096c06329535e6746fcd)
dspam | `provision dspam`  | 2012 |
