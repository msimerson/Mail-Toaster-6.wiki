Every jail installs its software (dovecot, mysql, perl, …) as FreeBSD packages. This page explains where those packages come from, the settings that change that, and how to add your own package server without breaking things.

## The short version

- Out of the box, packages come from FreeBSD's official servers. You don't need to change anything.
- To download packages once and share them between jails, provision the `bsd_cache` jail.
- To use packages you build yourself (with [poudriere](https://github.com/freebsd/poudriere/wiki)), set `TOASTER_PKG_EXTRA`. Read [The one rule](#the-one-rule-dont-mix-two-package-sets) first.

## How it works

A **repository** (repo) is a web server holding a collection of ready-to-install packages, plus a catalog listing what's in it. FreeBSD runs the official one, `pkg.FreeBSD.org`.

Each jail has a folder of small files, `/usr/local/etc/pkg/repos/*.conf`, that tell `pkg` which repos to use. The rules that matter:

- `pkg` reads every file ending in `.conf` in that folder, in **alphabetical order**.
- If two files mention the same repo name, the later file wins for each setting it mentions. That's how a file containing `FreeBSD-ports: { enabled: no }` switches off a repo that an earlier file set up.
- New jails start as a copy of the **base** jail, and the provision step then adjusts these files for the current settings.

### The files Mail Toaster writes

| File | When | What it says |
|------|------|--------------|
| `FreeBSD.conf` | always | Use `pkg.FreeBSD.org`, branch `TOASTER_PKG_BRANCH`. When `bsd_cache` is running, this changes to "disabled". |
| `MT6.conf` | `bsd_cache` running | Use the cache jail (`http://pkg/…`) instead. |
| `FreeBSD-base.conf` | FreeBSD 15+ | Where FreeBSD *itself* is installed from (pkgbase). This is separate from the software packages, so leave it alone. |
| `MT6_extra.conf` | `TOASTER_PKG_EXTRA` is set | Exactly what you put in the setting. |

The official repo is named `FreeBSD` on FreeBSD 14 and `FreeBSD-ports` on FreeBSD 15 and later. You need the right name to switch it off.

## Settings

All of these go in `mail-toaster.conf`.

| Setting | Default | What it does |
|---------|---------|--------------|
| `TOASTER_PKG_BRANCH` | `latest` | `latest` gets new versions within days. `quarterly` changes only every three months, apart from security fixes. |
| `TOASTER_PKG_EXTRA` | *(empty)* | Extra repo settings, written as-is to `MT6_extra.conf`. Empty means "none", and removes the file. |
| `TOASTER_PKG_AUDIT` | `0` | `1` downloads FreeBSD's vulnerability list into each new jail, so `pkg audit` works right away. |
| `TOASTER_BASE_PKGS` | `pkg ca_root_nss` | Packages installed in the base jail, so every jail has them. |
| `TOASTER_BASE_PKG_BRANCH` | *(empty)* | FreeBSD 15+ only. Where FreeBSD itself comes from: `base_release_N` (the default), `base_latest`, or `base_weekly`. |

### When changes take effect

| Run | Updates |
|-----|---------|
| `provision host` | the host |
| `provision base` | the base jail |
| `provision <jail>` | that jail, as it is rebuilt |

Jails that are already running keep their old settings until you provision them again.

## The one rule: don't mix two package sets

Programs are built to fit the exact versions of the libraries they use, like a key cut for one lock. All the packages in one repo were built together, from the same snapshot of the ports tree, so they fit each other.

A second repo built at a different time, from a different snapshot, may have different library versions. If `pkg` can pick from both, it can install a program from one repo and a library it needs from the other. The program then fails to start, or `pkg` keeps wanting to reinstall or remove things.

So each jail should get its software from **one** package set. "Your own repo instead of FreeBSD's" is safe. "Your own repo for a few packages, FreeBSD's for the rest" can work, but only if you follow the rules in [Example 5](#5-your-own-repo-for-just-a-few-packages-advanced).

## Working examples

### 1. Default

Set nothing. Packages come from `pkg.FreeBSD.org/<ABI>/latest`.

### 2. Slower, steadier updates

```sh
export TOASTER_PKG_BRANCH="quarterly"
```

### 3. Shared download cache

```sh
provision bsd_cache
```

This also switches existing jails over. Each package downloads once, and every jail after that gets it from the cache. It works with either branch.

### 4. Your own complete repo, replacing FreeBSD's

This suits you if poudriere builds **every** package your jails install, including the `TOASTER_BASE_PKGS`.

```sh
export TOASTER_PKG_EXTRA='
FreeBSD-ports: { enabled: no }
MT6: { enabled: no }
mybuilds: {
  url: "https://pkg.example.com/${ABI}",
  enabled: yes
}'
```

- On FreeBSD 14, write `FreeBSD:` instead of `FreeBSD-ports:`.
- `MT6: { enabled: no }` turns off the `bsd_cache` copy of FreeBSD's repo. If you don't run `bsd_cache`, it does nothing.
- Leave `${ABI}` exactly as written: `pkg` replaces it with the jail's FreeBSD version and CPU type, such as `FreeBSD:15:amd64`.
- Serve the repo over `https`. Every jail already trusts the usual certificate authorities (`ca_root_nss`), so packages can't be swapped on the way. Signing the repo would protect them too, but each jail needs the public key before its first `pkg install`, and Mail Toaster has no step to put it there yet.

### 5. Your own repo for just a few packages (advanced)

Use this when FreeBSD's repo is slow to publish a fix for one or two programs and you want to build just those yourself.

```sh
export TOASTER_PKG_EXTRA='
mybuilds: {
  url: "https://pkg.example.com/${ABI}",
  priority: 10,
  enabled: yes
}'
```

Here `priority: 10` means "prefer mine when both repos have the package" (FreeBSD's repo is priority 0). Once a package is installed, `pkg` keeps upgrading it from the repo it came from.

For this to keep working:

1. **Build from the matching ports branch.** For `TOASTER_PKG_BRANCH="latest"`, use the ports `main` branch. For `quarterly`, use the current quarterly branch (for example `2026Q4`).
2. **Rebuild often**, ideally each time you update your ports tree. An overlay you stop rebuilding goes stale while FreeBSD's repo moves on. It works today and breaks on a provision months from now.
3. **If you build a library, build everything that uses it.** For example, building your own `openssl` or `icu` means also building every package that links to it.

If you can't commit to these, use example 4 instead, or don't use your own repo at all.

## What will break it

| Mistake | What you'll see | Fix |
|---------|-----------------|-----|
| Partial repo built from a different ports branch than `TOASTER_PKG_BRANCH` | A service won't start, with `Shared object "libsomething.so.N" not found`. Or `pkg upgrade` wants to reinstall or downgrade lots of packages. | Build from the matching branch (example 5, rule 1), or switch to example 4. |
| Partial repo that hasn't been rebuilt in a while | Same as above, but it shows up weeks later on a fresh provision | Rebuild, or remove `TOASTER_PKG_EXTRA` |
| Wrong repo name when disabling FreeBSD's (`FreeBSD` vs `FreeBSD-ports`) | No error. FreeBSD's repo silently stays on, and you're mixing package sets. | Check with the commands below. |
| `url` without `${ABI}`, when host and jails run different FreeBSD versions | `pkg update` complains of a wrong ABI or architecture, or can't find the catalog | Use `${ABI}` in the url and lay out the poudriere repo per ABI |
| Repo hostname that only your LAN knows | `pkg update` in a jail can't resolve the name. Jails look up names through the `dns` jail, not your LAN's DNS server. | Use an IP address, or add the name to the `dns` jail |
| Plain `http` url | Nothing visible: `pkg` accepts unsigned repos by default, so anyone in the path could swap a package | Serve the repo over `https` |
| Single quotes inside the value | `mail-toaster.conf` fails to load, or the value is cut short | Use double quotes inside the value. The outer quotes are single. |
| Changing the setting and expecting running jails to follow | Nothing changes | Provision the jail again (see [When changes take effect](#when-changes-take-effect)) |

## Checking what a jail is using

Show the repos a jail has turned on:

```sh
pkg -j dovecot -vv | sed -n '/^Repositories:/,$p'
```

Count installed packages by the repo they came from (`query '%R %n'` lists them one by one):

```sh
pkg -j dovecot query '%R' | sort | uniq -c
```

Check for missing dependencies:

```sh
pkg -j dovecot check -d
```

In a healthy jail using example 4, every package shows `mybuilds`. Seeing both `mybuilds` and `FreeBSD-ports` or `MT6` means the jail is mixing package sets.
