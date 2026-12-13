# fetchconfig-web -- README / Documentation

A Perl CGI front-end for `fetchconfig`: all program logic in one script,
`fetchconfig-web.cgi`, with the stylesheet, fonts, images and help tree
deployed alongside it and served statically. It shows a "fetchconfig-web"
title bar and logo on every page, and a Devices / Status / User / Help
menu (plus a Setup item for accounts with the edit or admin right) in the
title bar's nav row:

> **Requires fetchconfig 9.80 or newer.** fetchconfig-web reads the installed
> version from `<FETCHCONFIG_PATH>/fetchconfig/Constants.pm` and shows a
> warning banner (on every page, after login) if it is older than 9.80 or
> cannot be determined. The minimum is set by the `MIN_FETCHCONFIG_VERSION`
> constant in `fetchconfig-web.cgi`.

> [!CAUTION]
> **Long backups and web server timeouts.** While *Backup Now* or the *Empty
> Backup Cleanup* scan runs, fetchconfig-web sends a keepalive (an HTML
> comment) every 10 s, so the web server's inactivity timeout (Apache
> `Timeout`, default 300 s) only needs to be longer than 10 s, and
> `BACKUP_TIMEOUT` may exceed it. `BACKUP_TIMEOUT` (default 120 s) must be
> higher than the longest backup run of any device in the device table
> (bounded by its `timeout`, `fetch_timeout` and `banner_timeout` options).
> A reverse proxy or load balancer in front of the web server must not buffer
> the response, otherwise its own timeout applies. Under **mod_fcgid**,
> `FcgidBusyTimeout` (default 300 s) caps the total request time and so must
> also exceed `BACKUP_TIMEOUT`; `FcgidIOTimeout` is covered by the keepalive.
> Closing the browser tab during a run terminates it (audited as `ABORTED`).

1. Login against the PostgreSQL user database (see "Configuration" and the
   `fetchconfig-web-dbsetup.pl` setup script below).
2. List all Device-IDs (parsed from the fetchconfig device table) with their
   Model, Hostname and Site, plus a model dropdown, a site dropdown,
   Device-ID / Hostname filter boxes and -- when the SNMP inventory is present --
   an **HW Model** dropdown (all remembered in a cookie across navigation),
   sortable columns, and a **Statistics** panel (total device
   count, a live "devices filtered" count, and a per-model breakdown) that folds
   into a slim tab on the right browser edge -- folded by default, click to open,
   the choice remembered per browser. The Hostname column sorts IPv4 addresses in
   numeric IP order first (so `10.1.1.1` follows `2.5.7.8`, not lexically before
   it), then hostnames/FQDNs alphabetically (IPv6 literals sort with the names).
   When the 2.15 inventory schema is present and readable, read-only columns from
   the engine's SNMP `device_inventory` data appear (sortable): **Vendor** and
   **HW Model** between Hostname and Site, and **sysLocation** after Site; a device
   with no inventory row shows a dash. The Vendor and HW Model columns also appear
   in the device-table editor's Devices tab.
3. A **Status** page (menu, between Devices and Setup) tabulating every
   device's last-run status from its `.status` file: Device-ID (clickable),
   start/end date and time, duration, state (success/failed/skipped, colour
   coded) and changed (unchanged/changed/forced). State and Changed have
   drop-down filters (including N/A for devices with no status file), with the
   same sorting/paging as the device list and a load-time line below.
4. Click a Device-ID -> list its backups, each row showing its index, the
   backup's date (ISO `YYYY-MM-DD`) and time, size, and full path. The
   date and time are extracted from the backup file's own name. The list also
   offers per-device actions: Backup now, Compare selected, Side by side
   selected, Inventory, and Download (the backup picked in the DL column; that
   column and button appear only for a user holding the download/copy-unmasked
   right). **Inventory** (always shown, between Side by side selected and
   Download) opens a read-only **Inventory data** page for that device -- the
   SNMP-collected summary (status, vendor/model/serial/OS, stack members,
   `hw_set`, the SNMP system group -- schema 2.17 -- sysName/sysLocation/sysContact,
   last attempt/success/change), the component list (class, position,
   model, serial, SW and -- schema 2.16 -- firmware/ROMMON version, HW rev) and
   the change history, from the `device_inventory*` tables (SELECT-only, same per-site
   access check as the backups page); when no inventory has been collected it
   shows an info screen on enabling SNMP, and when the schema is absent it points
   to `--upgrade`. The empty-backup and suffix checks are not per-device buttons
   -- they are repository-wide scans under Tools.
5. Click a backup -> view its content in a monospaced `<pre>` block, with a
   copy-to-clipboard button and syntax highlighting for the recognised model
   families (see "Config syntax highlighting").
6. Tick two backups of a device and press Compare selected (unified diff)
   or Side by side selected (two-column view) -> see the differences, colored
   in both cases. To compare two *different* devices instead (any models or
   extractors), use Devices -> Compare devices: pick a device and backup version
   on each side (latest by default) and get the same side-by-side view, with
   Only-differences / Ignore-whitespace toggles, Swap, and Download diff.
7. Press "Backup now" on a device's backup list -> runs a live backup for
   that device immediately, shows the full run transcript, and returns you
   to the (now refreshed) backup list.
8. **User** menu -> change your own password; admins can also add users,
   delete users, reset another user's password without the old one, and grant
   or revoke the edit-table and admin rights (see "User management" below).
9. **Setup** menu (admins and users with the edit right) -> view and edit the
   fetchconfig device table through a form-based editor, or view it raw.
10. **Tools** menu (admins) -> orphaned-backup cleanup, empty-directory and
    empty-backup cleanup, device-table backup restore/delete, the "devices
    without backups" and "consistent backup suffixes" scans, the audit log,
    login failures, disk space, the fetchconfig log viewer, templates, the
    report-logo upload, orphaned-notes cleanup, the site-assignment check, and
    the e-mail setup check.
11. **Help** menu -> a description of the application, editable without
    touching the script (see "Help page" below).

It does not re-implement repository scanning. It shells out to your
already-extended `fetchconfig.pl` (`-l` and `-g` modes), via safe list-form
`exec()` (no shell interpolation), so results always match the CLI tool
exactly and command injection isn't possible via the web parameters.
User accounts (and the per-user device-table edit right) live in a
PostgreSQL database; no `htpasswd` binary or password file is used.

## Contents

**Part 1 -- Overview**
- [What fetchconfig-web is](#what-fetchconfig-web-is)
- [How it works](#how-it-works)
- [Files](#files)

**Part 2 -- Installation and configuration**
- [Quick start](#quick-start)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [The user database](#the-user-database)
- [Deploying](#deploying)
- [Backup Now and repository write permissions](#backup-now-and-repository-write-permissions)
- [User/secret (password) alias conventions](#usersecret-password-alias-conventions)

**Part 3 -- Using fetchconfig-web**
- [Devices and backups](#devices-and-backups)
- [Viewing and comparing backups](#viewing-and-comparing-backups)
- [Backup Dashboard](#backup-dashboard)
- [Inventory dashboard](#inventory-dashboard)
- [Setup devices and the device-table editor](#setup-devices-and-the-device-table-editor)
- [Tools](#tools-admins-only)
- [User management](#user-management-via-the-web-ui)
- [The Help page](#help-menu)
- [User-interface conveniences](#user-interface-conveniences)

**Part 4 -- Reference**
- [How fetchconfig.pl is invoked](#how-fetchconfigpl-is-invoked)
- [Supported password hash formats](#supported-hash-formats)

**Part 5 -- [Security model](#security-model)**

**Part 6 -- [Development](#development)**

[License](#license)

## Part 1 -- Overview

Clicking the **program icon** in the title bar opens an **About** dialog showing the internal (shipped) version `APP_VERSION_INTERNAL`, the configured/effective version (`APP_VERSION`, overridable in the config), the copyright (the config `COPYRIGHT`, or the built-in default `Copyright (c) 2026, Rainer Tammer`), the installed `fetchconfig.pl` version, the applied DB schema version, the run mode, and the GPLv3 notice.


### What fetchconfig-web is

fetchconfig-web is a web front-end for
[fetchconfig](https://github.com/udhos/fetchconfig), the network-device
configuration-backup tool. It lets operators browse devices, view and compare
saved configurations, trigger an on-demand backup, edit the device table, and
run housekeeping tools -- all from a browser, without shell access to the
backup host.

### How it works

fetchconfig-web is a **single stateless Perl script**
(`fetchconfig-web.cgi`). It holds no long-running state of its own: every
operation either shells out to `fetchconfig.pl` (to list templates, list or
fetch backups, run a backup, check directories) or reads the repository and
device table directly on disk. User accounts and login sessions are stored in a
small **PostgreSQL** database. The same script runs either way: under
**FastCGI** (`mod_fcgid` with the optional `FCGI` module, markedly faster and
the recommended deployment) it serves requests from a persistent accept loop,
and without `FCGI` it falls back to **plain CGI** under any standard web server
(Apache `mod_cgi` and comparable setups). Neither mode needs an application
server or daemon to manage.

The same script also runs under **FastCGI / mod_fcgid** with no code change
and no extra configuration file: at start-up it loads the `FCGI` module if
present and, when started by a FastCGI process manager, runs a persistent
accept loop (one iteration per request) instead of exiting after one request.
This avoids recompiling the script and reopening the database on every
request. `CGI::Fast` is not used; only the `FCGI` module is needed. If `FCGI`
is absent, or the script is reached through plain `mod_cgi`, it behaves exactly
as a one-shot CGI. Each request re-reads `/etc/fetchconfig-web.cfg`, so config
edits take effect without restarting Apache. See *Running under mod_fcgid* in
INSTALL.md.

A running instance is made up of: the CGI script, a configuration file
(`/etc/fetchconfig-web.cfg`), the PostgreSQL `users` table (created by the
bundled setup script), an installed copy of fetchconfig, and -- optionally -- a
sudo helper for privileged template writes. The rest of this document covers
each of these in turn.

### Files

- `fetchconfig-web.cgi` -- the entire application logic in one file (Perl, HTML
  generation and client-side JavaScript alike). Two small images, the title-bar
  logo and the login-box icon, are embedded in it as base64 so they arrive with
  the first response and cost no extra request; the larger static assets
  (stylesheet, fonts, `back.jpg`, favicon, help tree) are deployed separately
  under `WEB_DIR` and served by the web server.
- `help.html` -- optional HTML *fragment* (no `<html>`/`<body>` tags) shown
  on the Help page; see "Help page" below. The app works fine without it
  (a built-in description is shown instead), so this file is only needed
  if you want to customise that text.
- `fetchconfig-web-dbsetup.pl` -- one-off setup helper for the PostgreSQL
  user database (see "User database" below).
- `README.html` -- this README rendered as a styled,
  self-contained HTML manual (linked from the Help page).
- `INSTALL.md` + `INSTALL.html` -- the step-by-step
  installation and upgrade guide (Markdown, and the same rendered to HTML).
  Start there for a new deployment; this README is the full reference.
- `fetchconfig-web-dbupdate-1.51.sql` -- standalone, idempotent SQL to add the audit
  log tables to an existing database (PostgreSQL 8.2+). Not needed at runtime.
- `fetchconfig-web-clean-audit.pl` -- standalone maintenance script that prunes
  old audit-log rows (run by a privileged DB role; see its `-h`/`-s`). Not
  needed at runtime.
- `LICENSE-ADDITIONS.md` + `.html` -- additional terms under GPLv3 Section 7
  (liability/warranty adaptation for EU/German law, severability, governing law).
- `LICENSE.md` + `.html` -- the GNU GPL v3 rendered from the `LICENSE` file by
  render-doc.py (verbatim).
- `PRIVACY.md` + `.html` -- GDPR data-privacy notes (the software runs on the
  operator's own system; the operator is the data controller).
- `cpanfile` -- Perl dependency manifest (mirrors `Makefile.PL`); install the
  dependencies with `cpanm --installdeps .`. (Note: GitHub's dependency graph
  and Dependabot do not support CPAN, so this file is for humans/cpanm, not for
  automated GitHub tracking.)
- `CHANGES` -- the changelog.
- `LICENSE` -- the GNU General Public License, version 3 (see "License"
  below).
- `render-doc.py` + `render-doc.md` -- a build helper (Python 3, standard
  library only) that renders the Markdown documents to HTML:
  `README.md` -> `README.html` and
  `INSTALL.md` -> `INSTALL.html`. Not needed at runtime.

## Part 2 -- Installation and configuration

> **Note:** The authoritative, step-by-step installation and upgrade procedure --
> requirements with per-distribution package names, database setup, web-server
> configuration, the `sudo` rules, and version-to-version upgrades -- lives in
> **INSTALL.md**. This part is a quick-start overview plus the configuration-key
> reference; for a production install, follow INSTALL.md so the two never diverge.

### Quick start

For a condensed, one-page checklist of just the commands, see **QUICK-INSTALL**
(it points back to the matching INSTALL step for each item).

For an experienced operator, the shortest path to a running instance:

1. **Install the prerequisites** -- Perl with DBI/DBD::Pg, CGI and
   Algorithm::Diff; PostgreSQL; and fetchconfig 9.80+ (see
   [Requirements](#requirements)).
2. **Create the user database** -- run `perl fetchconfig-web-dbsetup.pl`
   (see [The user database](#the-user-database)).
3. **Write the configuration** -- copy the sample in
   [Configuration](#configuration) to `/etc/fetchconfig-web.cfg` and adjust the
   paths for your fetchconfig install.
4. **Install the CGI** -- copy `fetchconfig-web.cgi` into your web server's
   `cgi-bin` and make it executable (see [Deploying](#deploying)).
5. **Log in** -- browse to the script and sign in as the default admin, then
   change the password immediately.

Each step is detailed below.

### Requirements

- Perl 5 (5.10 or newer) with these core modules: `CGI`, `CGI::Cookie`,
  `Digest::MD5`, `Time::HiRes`, `MIME::Base64`, `Fcntl`, `File::Path`, `File::Temp`,
  `File::Copy`, `IPC::Open3`, `IO::Select`, `Symbol`, `Errno`,
  `Text::ParseWords`. `CGI.pm` was removed from Perl core in 5.22+, so on
  newer systems install it separately, e.g. `apt install libcgi-pm-perl`
  (Debian/Ubuntu), `dnf install perl-CGI` (RHEL), `zypper install perl-CGI`
  (SLES) or `cpan CGI`. The rest are standard core modules on every Perl
  install (Linux and AIX).
  **Note:** `Digest::SHA` is deliberately *not* required. Password hashes use
  pure-Perl Apache MD5 (`$apr1$`) via `Digest::MD5`; SHA-256/512 (`$5$`/`$6$`)
  hashes are verified through the system `crypt()`. The device-table
  staleness digest also uses `Digest::MD5` (as a change detector, not a
  security primitive) precisely to avoid a `Digest::SHA` dependency on older
  Perls such as the one shipped with AIX.
- `Algorithm::Diff`, `DBI`, and `DBD::Pg` (non-core) -- see "Non-core Perl
  modules" below.
- A **PostgreSQL** server (9.2 or newer) reachable from the web server, and
  the user database created by `fetchconfig-web-dbsetup.pl` (see "User
  database setup" below).
- A web server configured to run `.cgi` scripts (Apache `mod_cgi`/`ScriptAlias`,
  or equivalent).
- Read access to your fetchconfig device table and execute access to
  `fetchconfig.pl`.

#### Non-core Perl modules

Every module the two scripts use *except* the following ships with Perl 5
(core) on both Linux and AIX. These are the only ones that may need
installing; if any is missing the app won't start, so install them before
deploying:

| Module            | Minimum version | Used by                          | Purpose                                              | Install (Debian/Ubuntu)   | Install (RHEL)          | Install (SLES)          | Install (CPAN)          |
|-------------------|-----------------|----------------------------------|------------------------------------------------------|---------------------------|-------------------------|-------------------------|-------------------------|
| `DBI`             | **1.614**       | `fetchconfig-web.cgi`, setup script | Database access layer for the PostgreSQL user store | `libdbi-perl`             | `perl-DBI`              | `perl-DBI`              | `cpan DBI`              |
| `DBD::Pg`         | **3.0.0**       | `fetchconfig-web.cgi`, setup script | PostgreSQL driver for `DBI` (used via the `dbi:Pg:` DSN -- no explicit `use`, but required at runtime) | `libdbd-pg-perl` | `perl-DBD-Pg` | `perl-DBD-Pg` | `cpan DBD::Pg` |
| `Algorithm::Diff` | any (1.201 ok)  | `fetchconfig-web.cgi`            | Side-by-side and Tools config diffs (`sdiff`); 1.201 is known-good | `libalgorithm-diff-perl` | `perl-Algorithm-Diff` | `perl-Algorithm-Diff` | `cpan Algorithm::Diff` |
| `CGI` (`CGI.pm`)  | **4.31**        | `fetchconfig-web.cgi`            | CGI request/response handling. Core until Perl 5.22, then removed -- treat as non-core on modern Perl | `libcgi-pm-perl` | `perl-CGI` | `perl-CGI` | `cpan CGI` |
| `Filesys::Df`     | any (optional)  | `fetchconfig-web.cgi`            | **Optional** -- only the *Tools -> Disk space* page (free-space figures). Loaded lazily; without it the app runs and that tool shows an install hint | `libfilesys-df-perl` | `perl-Filesys-Df` (EPEL) | `perl-Filesys-Df` (PackageHub) | `cpan Filesys::Df` |
| `Crypt::Bcrypt`   | any             | `fetchconfig-web.cgi`            | **Required by default** (`REQUIRE_BCRYPT=1`): bcrypt (`$2b$`) password hashing at cost 12. If it is missing, login is disabled with a notice. Set `REQUIRE_BCRYPT=0` to allow the legacy `$apr1$` fallback on a stack without it | `libcrypt-bcrypt-perl` | (CPAN) | (CPAN) | `cpan Crypt::Bcrypt` |
| `IO::Socket::SSL` | any (optional)  | `fetchconfig-web.cgi`            | **Optional** -- STARTTLS/SSL for the password-reset mail (`EMAIL = 1`) **and** the TLS layer for LDAPS/STARTTLS logins (`ENABLE_LDAP > 0`); `Net::SMTP` itself is core. `Net::SMTP::SSL` is **not** used | `libio-socket-ssl-perl` | `perl-IO-Socket-SSL` | `perl-IO-Socket-SSL` | `cpan IO::Socket::SSL` |
| `Net::LDAP` (`perl-ldap`) | any (optional) | `fetchconfig-web.cgi` | **Optional** -- required only when `ENABLE_LDAP > 0` (LDAP authentication): provides `Net::LDAP`/`Net::LDAPS` for the directory bind and the *Test connection* tool. Loaded lazily; with LDAP off it is never touched | `libnet-ldap-perl` | `perl-LDAP` | `perl-ldap` | `cpan Net::LDAP` |
| `Crypt::OpenSSL::X509` | any (optional) | `fetchconfig-web.cgi` | **Optional** -- only decodes an uploaded LDAP root CA for display (subject/issuer/validity/SHA-256) under *User -> LDAP*. Without it the CA is still stored and used for TLS; only the human-readable details are unavailable | `libcrypt-openssl-x509-perl` | `perl-Crypt-OpenSSL-X509` | (CPAN) | `cpan Crypt::OpenSSL::X509` |
| `FCGI`            | 0.67 (optional) | `fetchconfig-web.cgi`            | **Optional** -- the persistent FastCGI accept loop (mod_fcgid). Without it the script runs as plain CGI. `CGI::Fast` is **not** used | `libfcgi-perl` | `perl-FCGI` | (CPAN -- not packaged) | `cpan FCGI` |

`perl Makefile.PL` checks `DBI`, `DBD::Pg`, `Algorithm::Diff` and `CGI` and
refuses to continue (with a clear message) if one is missing or older than the
minimum above. The optional modules are not checked -- they are loaded lazily at
run time and each degrades gracefully, as described in the table. The minimums
are deliberately set to what the code actually uses, so the stock packages of
RHEL 9, SLES 15, Ubuntu LTS and Debian all satisfy them; see INSTALL.md for
per-distribution package names and for installing newer builds from CPAN.

One-line install of all four:

```sh
# Debian / Ubuntu
apt install libdbi-perl libdbd-pg-perl libalgorithm-diff-perl libcgi-pm-perl

# RHEL / Rocky / AlmaLinux (dnf or yum)
dnf install perl-DBI perl-DBD-Pg perl-Algorithm-Diff perl-CGI

# SUSE / SLES / openSUSE
zypper install perl-DBI perl-DBD-Pg perl-Algorithm-Diff perl-CGI
```

The standalone `fetchconfig-web-dbsetup.pl` needs only `DBI` + `DBD::Pg`
(plus core `Digest::MD5`).

#### A note on the CGI 4.53 `start_html()` warning

Older releases of this guide carried a patch for a `CGI::Util` warning (*"Odd
number of elements in hash assignment"*) triggered by `start_html()` under CGI
4.53. **That patch is no longer relevant here:** fetchconfig-web does not call
`start_html()` at all -- it emits its own `<head>` from `page_head()` -- so the
warning cannot arise from this application. If you applied the patch to a shared
`CGI/Util.pm` for an earlier version, it is harmless to leave in place, and
equally safe to revert when that file is next updated by your package manager.

### Configuration

All site-specific settings live in an external config file,
**`/etc/fetchconfig-web.cfg`** (`key = value`), so credentials and paths are not
baked into the script. Only a few things stay in the script
itself: `$APP_TITLE`, `$COOKIE_NAME`, the true shipped version
`APP_VERSION_INTERNAL`, the built-in defaults for `APP_VERSION` and the
copyright (both overridable by the config keys of the same name) -- and the
path to the config file, `$CONFIG_FILE = '/etc/fetchconfig-web.cfg'`.

`fetchconfig-web-dbsetup.pl` offers to write this file for you at the end of
its run (mode 0600, with the database values filled in and the rest at
defaults). You can also create it by hand:

```
# /etc/fetchconfig-web.cfg -- fetchconfig-web configuration (key = value)
DEVICE_TABLE            = /usr/local/fetchconfig/device_table
FETCHCONFIG_LOG         = /usr/local/fetchconfig/fetchconfig.log
LOG_MAX_DEVICES         = 1000
MAX_PARALLEL_SCAN       = 1
WEB_DIR                 = /www/virtual/fetchconfig/htdocs
BASE_URL                = /
CSS_BASE_URL            = /css
FONT_BASE_URL           = /fonts
IMAGE_BASE_URL          = /images
JS_BASE_URL             = /js
HELP_BASE_URL           = /help
FETCHCONFIG_PATH        = /usr/local/fetchconfig
FETCHCONFIG_BIN         = fetchconfig.pl
BACKUP_DEVICE_TABLE     = /usr/local/fetchconfig/backup
USE_SUDO_FOR_BACKUP_NOW = 1
SUDO_BIN                = /usr/bin/sudo
BACKUP_TIMEOUT          = 120
CAPTURE_MAX_BYTES       = 52428800
SESSION_DIR             = /www/fetchconfig-web/sessions
BACKUP_TMP_DIR          = /www/fetchconfig-web/sessions
SESSION_TTL             = 28800
SESSION_MAX_LIFETIME    = 86400
DBinst                  = fetchconfig
DBuser                  = fcweb
DBpass                  = changeme
DBhost                  = localhost
PROTECTED_USER          = admin
MIN_PASSWORD_LENGTH     = 8
MAX_PASSWORD_LENGTH     = 64
PASSWORD_MIN_UPPER      = 0
PASSWORD_MIN_LOWER      = 0
PASSWORD_MIN_DIGIT      = 0
PASSWORD_MIN_SPECIAL    = 0
PASSWORD_MIN_CLASSES    = 0
DEFAULT_PASSWORD        = fetchconfig
EMAIL                   = 0
SMTP_HOST               = mail.example.com
SMTP_PORT               = 587
SMTP_SECURITY           = starttls
EMAIL_AUTH              = 0
#SMTP_USER              = fetchconfig-web
#SMTP_PASS              = secret
EMAIL_FROM              = fetchconfig-web@example.com
SITE_URL                = https://fetchconfig.example.com
HTTPS_ENABLED           = 1
TRUST_FORWARDED_PROTO   = 0
REQUIRE_BCRYPT          = 1
SHOW_RENDER_TIME        = 0
ENABLE_DASHBOARD        = 0
ENABLE_LDAP             = 0
ALIAS_REPLACE_ON_SAVE   = off
GENERIC_SYNTAX          = auto
TEMPLATE_HELPER         = /usr/local/fetchconfig/fetchconfig-web-install-template.pl
#CRON_USER              = fetchconfig
APP_VERSION             = 2.19
COPYRIGHT               = 2026 (c) Rainer Tammer
```

Format and loading:

- One `key = value` per line; the first `=` splits key from value, and both
  sides are trimmed. A matching pair of surrounding quotes on the value is
  stripped, so `COPYRIGHT = "2026 (c) ..."` and the bare form are equivalent.
- Whole-line `#` comments and blank lines are ignored. A `#` *inside* a value
  is kept (e.g. `COPYRIGHT = 2026 #1 vendor` works).
- `DEVICE_TABLE`, `FETCHCONFIG_PATH`, `FETCHCONFIG_BIN`, `SESSION_DIR`, `DBinst`,
  `DBuser`, and `DBhost` are **required**; the rest fall back to built-in
  defaults if absent (`BACKUP_TMP_DIR` defaults to `SESSION_DIR`;
  `BACKUP_DEVICE_TABLE`, where the device-table editor writes its
  timestamped `.bak` copies, defaults to `/usr/local/fetchconfig/backup`
  and is created automatically on first save). If the
  file is missing or a required key is absent, the app serves a clear
  configuration-error page instead of failing obscurely.
- The config is read once per request, before anything else runs.
- **`HTTPS_ENABLED`** (`0`|`1`, default `1`) controls the `Secure` flag on the
  session cookie and the HSTS header. **Secure by default:** `1` asserts the site
  is served over HTTPS (directly or via a TLS-terminating reverse proxy). The app
  also auto-detects a TLS request from the web-server environment (`HTTPS=on` or
  `REQUEST_SCHEME=https`), and -- when `TRUST_FORWARDED_PROTO=1` -- from a reverse
  proxy's `X-Forwarded-Proto`. **For an HTTP-only deployment you must set
  `HTTPS_ENABLED=0`**, otherwise `Secure` is set on plain HTTP, the browser
  withholds the cookie, and login appears to fail.
- **`TRUST_FORWARDED_PROTO`** (`0`|`1`, default `0`): trust the
  `X-Forwarded-Proto` request header when deciding whether the request is HTTPS.
  Off by default because a client can forge that header on a direct connection;
  enable it only behind a reverse proxy you control. With `HTTPS_ENABLED=1` it is
  not needed (Secure is already forced); it matters when you run `HTTPS_ENABLED=0`
  behind an HTTPS-terminating proxy.
- **`REQUIRE_BCRYPT`** (`0`|`1`, default `1`): require `Crypt::Bcrypt`. With `1`,
  passwords are never written as the weaker Apache MD5 (`$apr1$`), and if the
  module cannot be loaded the login screen shows a notice and **login is
  disabled** (rather than silently using a weak hash). Set `0` only on a stack
  without `Crypt::Bcrypt` (e.g. an AIX dev box), which re-enables the `$apr1$`
  fallback. Legacy `$apr1$` hashes still verify and upgrade to bcrypt on the
  owner's next login regardless.
- **`CAPTURE_MAX_BYTES`** (bytes, default `52428800` = 50 MiB, `0` = no limit):
  upper bound on the combined stdout+stderr captured from a single subprocess
  (fetchconfig runs, *Backup Now*, privileged helper), so a runaway child cannot
  exhaust worker memory. On overflow the child is terminated and a controlled
  error is returned (*Backup Now* keeps the partial transcript).
- Reset links use `SITE_URL`. An `http://` `SITE_URL` is accepted so the app can
  run HTTP-only, but it sends the (hashed, single-use, short-lived) reset token
  over cleartext -- use an `https://` `SITE_URL` in production.
- **`CRON_USER`** (optional, unset by default): the system user whose crontab
  holds the scheduled `fetchconfig.pl` backup run. Set it to enable **Tools ->
  Show schedule**, which lists that crontab (read-only) and offers a builder for
  a new entry; it never writes the crontab. Reading another user's crontab is
  done through the privileged helper (`TEMPLATE_HELPER` + sudo, the same grant as
  the debug-log reader), because the cron spool directory is root-owned. The user
  must exist (checked with `getpwnam`), and the fetchconfig cron entry belongs in
  *this* user's crontab, not root's.
- **`SHOW_RENDER_TIME`** (`0`|`1`, default `0`): the universal switch for the
  load/render-time displays. When `1`, the device list, status, log and
  template-list pages show their "... load time" line, and the device-table
  editor shows its render time in gray at the bottom-right. A diagnostic aid;
  off by default, so none of these appear unless enabled.
- **`ENABLE_DASHBOARD`** (`0`|`1`, default `0`): show the **Backup Dashboard**
  (see [Backup Dashboard](#backup-dashboard) under Part 3). The dashboard reads the
  backup-history tables (`backup_current`, `backup_runs`, `backup_versions`) written
  by the fetchconfig engine's optional DB writer (**fetchconfig 9.75+**), so it
  needs: (1) the history schema created -- run `fetchconfig-web-dbsetup.pl
  --upgrade`; and (2) the engine's `db:` option set on the `device_table`
  `default:` line. With `ENABLE_DASHBOARD = 1` but the schema missing, empty, or
  the web DB user lacking `SELECT`, the dashboard shows guidance instead of data
  (including, while the tables are empty, the exact `db:` string to paste into the
  engine). Off by default, so nothing changes for installs that don't use it.
- **`ENABLE_LDAP`** (`0`|`1`|`2`, default `0`): enable LDAP(S) authentication
  against an external directory (for example Active Directory). `0` off; `1`
  allow only encrypted connections (LDAPS or STARTTLS, always CA-verified); `2`
  additionally permit plain, unencrypted LDAP (test/lab only -- credentials
  travel in clear). Admins define the directory servers under **User -> LDAP**
  and mark individual accounts as LDAP-authenticated on the user edit page; those
  users then log in with their directory password. The Perl `Net::LDAP` stack is
  loaded only when this is `> 0` and a connection is tested or a login binds. Off
  by default, so nothing changes for installs that don't use it. The full feature
  is described under [LDAP(S) authentication](#ldaps-authentication).
- **`ALIAS_REPLACE_ON_SAVE`** (`off`|`secrets`|`users`|`all`, default `off`):
  when saving the device table, fold a *verbatim* credential value that matches a
  defined `pw:` alias's value back into the `$Alias` reference. `off` leaves what
  the user typed untouched; `secrets` folds pass-kind fields only
  (`pass`/`enable`/`snmp_community`/`snmp_write_community`/`snmp_authpass`/
  `snmp_privpass`); `users` folds user-kind fields only (`user`/`snmp_user`);
  `all` folds both. The web compares the alias value in memory only -- it is never
  displayed or written to the audit log. (A credential typed as a `$Alias`, or
  chosen from the field's alias dropdown, is always stored as the alias regardless
  of this setting; this only controls folding a *literal* that happens to equal an
  alias's value.) See [Credential allow-list (`pw:`)](#credential-allow-list-pw).
- **`FETCHCONFIG_PATH` and `FETCHCONFIG_BIN`** together locate the
  fetchconfig executable: it is run as `<FETCHCONFIG_PATH>/<FETCHCONFIG_BIN>`
  (e.g. `/usr/local/fetchconfig/fetchconfig.pl`). `FETCHCONFIG_PATH` is also
  where the version check looks for `fetchconfig/Constants.pm`. (Earlier
  releases used a single `FETCHCONFIG_BIN` holding the full path -- update
  old config files to the two-key form; the old single-key form is no longer
  accepted.)
- **`BACKUP_TIMEOUT`** (seconds, default `120`, `0` = no limit) is the
  wall-clock limit for one *Backup Now* run and for the *Empty backup cleanup*
  scan. On expiry the `fetchconfig.pl` child is terminated and the output
  captured so far is shown. It must be higher than the longest backup run of
  any device; thanks to the 10 s keepalive it may exceed the web server
  timeout (Apache `Timeout`) -- see the warning at the top of this document.
- **`MAX_PARALLEL_SCAN`** (default `1`) sets how many device checks the Tools
  scan tools ("devices without backups" and "consistent backup suffixes") run
  concurrently in the browser. (The empty-backup tool is no longer a per-device
  scan -- it uses the all-device `fetchconfig.pl -Z` instead.) `1` is fully serial (the
  original behaviour). It must be an integer **1..5**; a value outside that
  range is a configuration error and the app refuses to start. Each concurrent
  check spawns its own `fetchconfig.pl`, so raise this only as far as the
  server hosting fetchconfig can comfortably handle -- and note that browsers
  also cap connections per host (about 6), which bounds the effective
  parallelism.
- **Password rules** (all default `0` = off, except length). `MIN_PASSWORD_LENGTH`
  (default `8`) and `MAX_PASSWORD_LENGTH` (default `64`) bound the length;
  `PASSWORD_MIN_UPPER`, `PASSWORD_MIN_LOWER`, `PASSWORD_MIN_DIGIT` and
  `PASSWORD_MIN_SPECIAL` are minimum counts of each character class (special =
  any non-alphanumeric); `PASSWORD_MIN_CLASSES` (`0..4`) is how many of those
  four classes must be present. A new password must also differ from
  `DEFAULT_PASSWORD` and from the username. The rules apply at every
  password-set point (add user, admin reset, self-service change, email
  reset) and the active requirements are shown on the change-password and
  reset forms.
- **Email / password reset.** `EMAIL` (`0`|`1`, default `0`) enables the
  self-service *Forgot password?* flow; with `0` the page only tells users to
  contact an administrator. The form has **two fields -- username and email
  address** -- and the requester supplies whichever they know (both is also
  accepted, in which case they must name the same account); the field type is
  explicit, so a UPN login name that contains `@` is never mistaken for an email
  address. An **LDAP-authenticated account never receives a reset link** (its
  password lives in the directory): it is emailed a short notice to contact the
  user help desk instead. Email addresses are unique across accounts, so the
  address resolves to one user. When `EMAIL = 1`, `SMTP_HOST`, `EMAIL_FROM` and
  **`SITE_URL`** are required: `SITE_URL` (scheme + host\[:port], no path) is the
  public base URL used to build the reset link. The link is **never** derived
  from the request's `Host` header -- that is attacker-controlled -- so without
  `SITE_URL` no reset email is sent. `SMTP_PORT` (default `587`),
  `SMTP_SECURITY` (`starttls`|`ssl`|`none`, default `starttls`), and
  `EMAIL_AUTH` (`0`|`1`) with `SMTP_USER`/`SMTP_PASS` (used only when
  `EMAIL_AUTH = 1`) control delivery. `SMTP_PASS` is masked in the config
  viewer.
- **`GENERIC_SYNTAX`** (default `auto`) selects syntax highlighting for
  template-backed (`generic`) devices whose template does not declare a
  `syntax_style`: `auto` detects from content, `none` disables it, or a scheme
  name (`cisco-ios`, `procurve`, `comware`, `zyxel`, `aruba-cx`, `nexus`,
  `mediant`, `json`, `xml`, `generic`) forces one. See *Config syntax
  highlighting*.

The configuration file holds `DBpass` and `SMTP_PASS` in cleartext, so it must
be mode `0600` and owned by the web-server user; the application shows a red
warning on every page until it is.

**Repository.** There is no `REPOSITORY` setting (removed in 1.60). The
repository of a device is taken from the device table exactly as
`fetchconfig.pl` resolves it: the device's own `repository=` option, else its
model's `default:` line(s) (all `default:` lines of a model merge; the last
one wins). `repository` is mandatory for every fetchconfig model and fetchconfig
has no global fallback, so a device without one fails in cron runs and in
*Backup Now* alike. An old config file that still contains `REPOSITORY` keeps
working; the key is ignored and shown as `invalid` (obsolete) in *Tools ->
Show fetchconfig-web.cfg*.

**FATAL ERROR banner.** A solid red banner directly below the title bar, on
every page after login, reports a device table that cannot be used at all:

- `FATAL ERROR: Device table not found: <path> (<reason>)` -- `DEVICE_TABLE`
  cannot be read;
- `FATAL ERROR: No repository found in <path> ...` -- no device line and no
  `default:` line sets `repository=`.

**Permissions:** the file holds the database password in clear text, so it
must be readable by the web-server user but no one else. With the web server
running as `nobody`, `chown nobody /etc/fetchconfig-web.cfg` + `chmod 600` is the
intended setup (which is what the setup script writes).

The four `DB*` values must match the application login the setup script
used. A fresh database connection is opened per request and closed at the
end.

Every page's footer prints `$APP_TITLE v$APP_VERSION using fetchconfig
v<version> -- $COPYRIGHT` (the "using fetchconfig v..." part is added only
when the installed fetchconfig version can be read from `Constants.pm`, using
the same cached lookup as the version-check banner; it is omitted otherwise).
`APP_VERSION` is built in: the script carries the version it ships as in the
`APP_VERSION` constant near the top of `fetchconfig-web.cgi`, and that is
what the footer shows unless the config file's `APP_VERSION` key **overrides**
it. So the key is optional -- leave it out to use the built-in version, or set
it to display something else. `COPYRIGHT` is read from the config file.

- `$SESSION_DIR` must be writable by the web server user; the script creates
  it automatically (mode 0700) on first run if it doesn't exist.
- `$DEVICE_TABLE` **assumption**: whitespace-separated columns, e.g.
  `model  device_id  host`. `#` comments, blank lines, and directive lines
  are skipped. A directive line is any whose first token is a keyword
  ending in a colon (e.g. `default:`, `email:`) -- those configure
  fetchconfig rather than declaring a device, so they never appear in the
  device list. The Device-ID is always the second column (the model is
  the first), matching the `model  device_id  host` layout. If your table uses
  a different delimiter entirely, adjust `read_device_ids()` -- it's a small,
  self-contained
  function.
- Backup listing/index numbering is taken verbatim from whatever
  `fetchconfig.pl -l dev_id` prints (tab-separated: index, size, path), and
  that same index is passed straight through to `fetchconfig.pl -g dev_id -n
  idx` -- so it stays correct even if the indexing scheme changes later.
- Every `fetchconfig.pl` call passes a `-devices=` table -- the read-only
  calls (`-l`/`-g`/`-m`) use `-devices=$DEVICE_TABLE`, while Backup Now uses
  `-devices=<tempfile>` (its own single-device table, see below). The CLI
  requires either `-devices=` or `-line=` on every invocation and has no
  implicit default table path.
- All `fetchconfig.pl` calls go through a shared `run_fetchconfig()` helper
  that captures stdout and stderr **separately** (via `IPC::Open3`, read
  concurrently with `IO::Select` to avoid the classic open3 pipe-buffer
  deadlock). This matters because `fetchconfig.pl` writes its own
  `info:`/`debug:` startup diagnostics to stderr -- only stdout is parsed as
  data (backup listings, config content, diff output); stderr is used
  solely to build an error message when the exit code is non-zero.
- **Compare Selected** (unified diff) calls `fetchconfig.pl`'s own native
  compare mode (`-g dev_id -n N -m M`) directly and renders its output --
  it does not fetch two configs and diff them itself, and it never writes
  anything to disk on the web server. `N` is always the newer
  (lower-numbered) of the two selected backups and `M` the older, since
  the CLI requires `M > N`. Exit code `0` means identical, `1` means the
  output is a diff, anything else is treated as an error and shown as one.
  The diff text is now colored per line by its leading marker (`+`/`>`
  green, `-`/`<` red, `@@`/`***`/`---` blue), keying only on the first
  character(s) so it works for both unified and traditional `diff` output;
  the lines themselves are still individually HTML-escaped. Its legend reads
  **red = old, green = new** (the unified view only distinguishes old vs.
  new lines -- there is no separate "changed" colour, unlike Side by Side).
- **Side by Side Selected** is an additional view (not a replacement) that
  *does* diff in the app, using `Algorithm::Diff::sdiff()` on the two
  fetched configs (retrieved with the same `-g dev_id -n idx` the
  single-backup view uses). It renders a two-column table -- older on the
  left, newer on the right -- with per-side line-number gutters and rows
  tinted green (added), red (removed), or amber (changed). Because it uses
  a different diff engine than `fetchconfig.pl -m`, the two views always
  agree on *what* changed but may occasionally group hunks slightly
  differently; the unified view remains the CLI-exact one. Requires the
  `Algorithm::Diff` CPAN module (1.201 is known-good); it is the only
  non-core Perl dependency the app adds, and only the Side by Side view
  needs it.
- "Backup Now" runs a live backup immediately. It builds a **temporary,
  single-device device table** and hands it to `fetchconfig.pl` via
  `-devices=<tempfile>` -- exactly the way the tool is run from the command
  line -- rather than reconstructing the config from `-line=` arguments. The
  temp table contains, in this order: every **global directive line** from
  `$DEVICE_TABLE` (`find_directive_lines()` -- any line whose first token
  ends in a colon: the model `default:` lines, the `email:` notification
  line, the `directory:` allow-list, and any other such directive), then
  the **verbatim** target device line (`find_device_table_line()`). No
  repository is added: the device's repository comes from its own line or
  its model's `default:` line(s), resolved by `fetchconfig.pl` exactly as for
  a cron run. (Before 1.60 a `default: <model> repository=$REPOSITORY` line
  was appended after the real directives; it overrode the model's own
  `repository=` and sent the backup to the wrong directory.) Two things matter here, both learned the
  hard way against fetchconfig 9.28-ACME:
    - The device line is written **verbatim** -- `repository=` is *not*
      appended to it. fetchconfig treats everything after the host column
      as the device's comma-separated option list, so a space-appended
      `repository=...` was being folded into the preceding `pass=` value,
      corrupting the password. That broke authentication for exactly the
      devices that set their own `user=`/`pass=` on the device line, while
      default-credential devices were unaffected. Repository is instead set
      the normal way, as a model `default:` line.
    - **All** directive lines are carried through, not just `default:`s. In
      particular the `email:` line must be present or fetchconfig has no
      recipient and sends no backup-summary notification. (An earlier
      version passed only `default:` lines, which silently suppressed the
      e-mail on WEB-UI backups.)
  `find_directive_lines()` does no per-model filtering or deduplication --
  it passes every directive through in file order and lets `fetchconfig.pl`'s
  own matching apply the right ones, exactly as loading the full table on
  the CLI does. Only the one target device line is included, so just that
  device is backed up. The temp file holds cleartext credentials, so it is
  created mode 0600 in `$BACKUP_TMP_DIR` (a web-writable, non-web-served
  directory, defaulting to `$SESSION_DIR`) and unlinked the moment the run
  finishes, success or failure. Leftovers from a run that was killed before
  it could unlink its file (SIGKILL) are removed by the next Backup Now once
  they are older than `BACKUP_TIMEOUT` + 300 s (24 h with
  `BACKUP_TIMEOUT = 0`). Unlike every other call in this app, stdout
  and stderr are **merged** here on purpose -- for a live run,
  `fetchconfig.pl`'s `info:`/`debug:` transcript (connecting, retrieving,
  saved-to, or any error) is exactly what you want to see. The button is a
  POST form with a JS `confirm()` prompt (real side effect: it opens a live
  connection to the device and writes a new file), and the follow-up
  "Return to backups" link is a plain GET back to the device's backup list,
  which shows the new backup once `fetchconfig.pl` has written it.
- **Keepalive and abort.** While `fetchconfig.pl` runs, the page start is
  flushed and an HTML comment (`<!-- keepalive -->`) is written every 10 s
  (`$KEEPALIVE_INTERVAL`), so the web server's inactivity timeout cannot end
  a long run; only `BACKUP_TIMEOUT` limits it. The same applies to the *Empty
  Backup Cleanup* data requests, which now send their header before the scan.
  If the request ends during the run -- the browser tab is closed (the
  keepalive write fails) or the web server sends SIGTERM (httpd 2.2 mod_cgi
  does so on client disconnect or its own timeout, followed by SIGKILL ~3 s
  later) -- the `fetchconfig.pl` child is terminated, the temp table removed
  and the run audited as `ABORTED`. SIGPIPE is ignored during the run and
  reset to default in the child, so `fetchconfig.pl` and its ssh/telnet
  children see normal signal behaviour.
- On the backup list page, "Backup Now", "Compare Selected", and "Side by
  Side Selected" sit together at the top, above the table. Backup Now is
  its own POST form; the two compare buttons drive a single GET form
  (`id="compare-form"`) that wraps the table and its checkboxes. The two
  buttons live outside that form's markup, up in the top row, tied to it
  via the HTML5 `form="compare-form"` attribute, so the browser submits
  them as if nested inside (checked checkboxes included). Each button
  carries the action as its own `name="action"` value (`compare` vs
  `sidebyside`) rather than the form holding a hidden `action` field --
  that way exactly one `action` is submitted, whichever button was
  clicked, with no ambiguity from two `action` params in the query string.
  The form keeps only the hidden `dev` field.
- The copy-to-clipboard button on the backup content page uses
  `navigator.clipboard.writeText()`, which most browsers restrict to
  secure contexts (HTTPS or localhost). It falls back automatically to the
  older `document.execCommand('copy')` trick when the Clipboard API isn't
  available, so it should still work over plain HTTP -- but this is one
  more reason to move to HTTPS when you can (see the note near the top of
  this file). It copies the DOM's decoded text content, not the
  HTML-escaped markup, so the exact original config bytes end up on the
  clipboard. The same button/script is reused on the Backup Now result
  page to copy the run transcript.
- Two images are embedded as base64 constants near the top of the file: the
  title-bar logo (`$LOGO_BASE64`, between the `<<'B64'` / `B64` heredoc
  markers) and the login-box icon (`$LOGIN_ICON_BASE64`, between
  `<<'ICONB64'` / `ICONB64`). To swap either one: `base64 -w100 new.png` and
  replace the contents between the corresponding markers. Any line wrapping and
  whitespace inside is stripped before use, so the 100-column wrapping is
  cosmetic.

### The user database

The bundled `fetchconfig-web-dbsetup.pl` handles both cases: an **interactive
first-time setup** (creates the PostgreSQL role, database and `users` table), and
`--upgrade`, which brings an **existing** database up to the current schema. Both
are idempotent and safe to re-run.

#### First-time setup

Run it once before first use:

```sh
perl fetchconfig-web-dbsetup.pl
```

Every step is a Y/N prompt. It will, in order:

1. Ask for the application **database name** (default `fetchconfig`) and
   **host**.
2. Offer to **create the database**: it connects to the `postgres`
   maintenance database with a maintenance login (typically the `postgres`
   superuser, which needs `CREATEDB`/`CREATEROLE` rights), creates the
   application role if missing, and `CREATE DATABASE ... OWNER <app-user>`.
   Skip this if the database already exists.
3. Reconnect as the **application login** and create the `users` table
   (PostgreSQL 8.2-compatible DDL).
4. Offer to **import** accounts from `/www/passwd/fetchconfig` if that old
   htpasswd file is present -- hashes are copied verbatim, so everyone's
   current password keeps working, all with `edit_device_table = false` and
   `admin_function = false` (except `admin`, which gets both true).
5. **Bootstrap admin**: if no `admin` account exists after import (or you
   skipped import), create `admin` with the password `fetchconfig`. If
   `admin` was imported, it is left untouched (and imported `admin` is given
   both the edit and admin-function rights, since `admin` always has them
   anyway).
6. **Write `/etc/fetchconfig-web.cfg`** (optional): writes the config file the
   CGI reads, mode 0600, with the database values filled in from the answers
   above and the other settings at their defaults for you to review. Skip
   this to create the file by hand (see "Configuration").

Migrating from an earlier (htpasswd) version means everyone re-logs in once,
since sessions are new.

#### Upgrading an existing database

To bring an existing database up to the current release, run:

```sh
perl fetchconfig-web-dbsetup.pl --upgrade
```

It reads the connection details from `/etc/fetchconfig-web.cfg` (so you do not
retype them) and prompts only for a **DB superuser** (to run DDL / `CREATE ROLE` /
`GRANT`). It then applies every pending schema update in order, oldest first --
per-site access (1.50), the audit log (1.51), the login-attempt throttle (1.60),
device notes (1.62), the LDAP server table and per-user LDAP columns (2.19), and
every later per-release change through the current version -- recording each in a
`schema_migrations` ledger. It is idempotent and
PostgreSQL 8.2-compatible, applies the updates through DBI (no external `psql`
needed), and a change you applied by hand earlier is simply recorded rather than
re-run. The same pass also provisions the Backup Dashboard history schema together
with its dedicated writer role and grants, so one `--upgrade` covers both the user
database and the dashboard; you are asked for the writer role name only the first
time, after which it is remembered.

The individual `fetchconfig-web-dbupdate-*.sql` files ship alongside the script if
you prefer to review and apply a single step by hand, for example:

```
psql -U <DBuser> -d <DBinst> -f fetchconfig-web-dbupdate-1.50.sql
```

One pre-ledger change is not part of the `--upgrade` chain: a `users` table created
before the `admin_function` column existed needs it added once:

```sql
ALTER TABLE users ADD COLUMN admin_function BOOLEAN NOT NULL DEFAULT FALSE;
UPDATE users SET admin_function = TRUE WHERE username = 'admin';
```

Set it `TRUE` for any other accounts that should have full admin rights (or
do that from the User page afterward).

### LDAP(S) authentication

fetchconfig-web can authenticate selected accounts against an external LDAP
directory (typically Active Directory) instead of a local password, while other
accounts keep using local passwords. It is **off by default** and controlled by
the `ENABLE_LDAP` config key (`0` off, `1` encrypted connections only, `2` also
permit plain LDAP). The Perl `Net::LDAP` / `Net::LDAPS` / `IO::Socket::SSL`
modules are required only when the feature is on (see Requirements).

**Design in one line:** a *verbatim bind*. The username stored on the account is
sent to the directory exactly as-is as the bind identity, so it must be the
value the directory accepts -- normally a UPN such as `jdoe@example.com`. There
is no bind DN, service account or directory search; the user's own credentials
are what bind, and nothing else is read from the directory.

**Transport is always verified.** For LDAPS and STARTTLS the TLS peer is checked
against the root CA stored with the server (`verify => require`, TLS 1.2
minimum); there is no "ignore certificate" path. A blank or whitespace-only
password is refused *before* any bind, because Active Directory treats a bind
with a name and an empty password as an anonymous "unauthenticated bind" that
returns success -- which must never be read as a valid login. Plain, unencrypted
LDAP is permitted only when `ENABLE_LDAP = 2` (intended for a lab).

**Managing directory servers (`User -> LDAP`, admins only).** Each server record
has a name, an **Enable** flag, a primary host\[:port] and an optional secondary,
an encryption mode (`ldaps` implicit-TLS 636 / `starttls` 389 / `ldap` plain),
a bind timeout, and -- for the encrypted modes -- an uploaded **root CA
certificate** (PEM). The CA is stored in the database and decoded for display
(subject, issuer, validity, SHA-256) via `Crypt::OpenSSL::X509` when available.
A **Test connection** button binds a username/password you type and reports each
step (TLS version, cipher, peer CN/SAN, issuer, and the bind result in green/red)
without saving anything -- use it to confirm a server before wiring users to it.
A server that any account is still linked to cannot be deleted.

**Marking an account as LDAP (`User -> <user>` edit page).** The Authentication
section offers *local password* or *LDAP*, with the server to bind against.
LDAP can be enabled only for a username that is a full UPN (contains `@`), since
the bind is verbatim; a short name must be renamed first (see *User rename*
below). The built-in `admin` account is **always local** and can never be
switched to LDAP, so a directory outage can never lock out the one guaranteed
administrator. When a new user is created as LDAP, or an existing one is switched
to it, the local password column is set to a random throwaway value that no one
holds -- the row is never usable for a local login, and the real secret stays in
the directory. An LDAP user cannot use *Change your password* (the form shows a
notice pointing at the directory), and the admin *Reset password* button is
greyed out for them.

**Logging in.** At the login page an LDAP user enters their directory username
(the UPN) and directory password; `do_login` binds them against the account's
server (primary, then the secondary only if the primary cannot be reached).
A rejected bind is reported exactly like a wrong local password
("Invalid username or password"). If **no configured server can be reached or
verified** (down, TLS/CA failure, misconfiguration, modules missing), the login
cannot be decided: the user is told **"Login is currently not possible: the
authentication directory cannot be reached."** and -- because an outage is not
the user's fault -- the attempt is **not** counted against the login throttle.
Local accounts and the `admin` account are unaffected and keep working whether or
not the directory is up.

**User rename (short name -> UPN).** Because LDAP needs a UPN, `User -> Users`
offers a **Rename** action that moves an account to a new username inside one
transaction, repointing every child row (site assignments, password-reset
tokens, the audit log, and the login-throttle key) so history follows the new
name. The built-in `admin` cannot be renamed, and a name already in use is
refused.

**Reset for LDAP users.** The *Forgot password?* flow detects an LDAP account and
emails a help-desk notice instead of a reset link (see the password-reset
configuration above); it never exposes the directory password or a reset token.

### Deploying

```sh
cp fetchconfig-web.cgi /www/cgi-bin/
chmod 755 /www/cgi-bin/fetchconfig-web.cgi
```

Point your browser at `https://yourhost/cgi-bin/fetchconfig-web.cgi`.

**Web paths and static assets.** The application serves its static assets --
the stylesheet (`fetchconfig-web.css`), the login backdrop and fonts, and the
help/documentation pages -- from one web-served directory. `WEB_DIR` is the
**filesystem** path of that directory (used only for on-disk presence checks);
`BASE_URL` is the **URL** base under which the web server serves it (the browser
merges it with the site's host name). `CSS_BASE_URL` (default `/css`),
`FONT_BASE_URL` (default `/fonts`), `IMAGE_BASE_URL` (default `/images`) and
`JS_BASE_URL` (default `/js`) are the sub-paths -- both the URL sub-path and the
on-disk sub-directory under `WEB_DIR`. `HELP_BASE_URL` (default `/help`) is the
sub-path of the help tree: `help.html` lives directly in it, and the two
"additional help" menus are scanned from its `fetchconfig-web/` and
`fetchconfig/` sub-directories (see *Help menu* below). `JS_BASE_URL` holds
`mermaid.min.js`, used by the Template viewer to draw each template's
login/collect state machine; that diagram also needs the IBM Plex Sans webfont
under `FONT_BASE_URL` (both ship in this package's `js/` and `fonts/`
directories -- see INSTALL). `BASE_URL`, `CSS_BASE_URL`, `FONT_BASE_URL`,
`IMAGE_BASE_URL`, `JS_BASE_URL` and `HELP_BASE_URL` are validated at startup: they must be
absolute URL paths made only of letters, digits and `. _ ~ - /` -- no scheme,
quotes, spaces or parentheses -- because they are emitted into links; an
invalid value is reported as a configuration error on the login page.

The stylesheet is **required**: it must exist at
`<WEB_DIR><CSS_BASE_URL>/fetchconfig-web.css`. If it is missing, every page is
unstyled and a red banner "Your fetchconfig-web directories are not configured
correctly, check your /etc/fetchconfig-web.cfg" is shown. Copy
`fetchconfig-web.css` (shipped in this package) into `<WEB_DIR>/css/`, and copy
the other assets similarly, e.g.:

```sh
mkdir -p /www/virtual/fetchconfig/htdocs/css /www/virtual/fetchconfig/htdocs/images
cp fetchconfig-web.css /www/virtual/fetchconfig/htdocs/css/
cp images/back.jpg      /www/virtual/fetchconfig/htdocs/images/
```

The login page shows a full-page backdrop image loaded from
`<BASE_URL><IMAGE_BASE_URL>/back.jpg`; if the file is absent the login page
simply shows a plain background. Only the login page uses the backdrop; the
logged-in pages do not.

**Create the device-table backup directory at install time.** If you use the
device-table editor, the app needs `$BACKUP_DEVICE_TABLE` (default
`/usr/local/fetchconfig/backup`) to exist and be writable by the web-server
user. The app can create it automatically, but only if the base directory it
sits in is web-writable -- which it usually should **not** be. Create it by
hand instead, leaving the base `fetchconfig` directory at `755
fetchconfig_user:fetchconfig_group` and making just the backup directory
writable by the web user (see "Setup devices and the device-table editor" for the
exact commands).

**Serve over HTTPS.** Login posts a plaintext password and the session
cookie is a bearer token; both should travel encrypted. Once HTTPS is in
place, set `HTTPS_ENABLED = 1` in the configuration so the session cookie
carries the `Secure` flag (no source edit needed).

### Backup Now and repository write permissions

Your existing backups are written by a privileged process (typically a
root cron job) and end up owned `root:system`, mode `0744` on files and
`2755` on directories. Viewing, listing, and comparing backups all only
*read* those files -- and `0744`/`2755` are world-readable, so the CGI
script can do all of that as whatever unprivileged user your web server
runs as. But Backup Now *writes* a new file into that same root-owned
tree, which an unprivileged user has no permission to do on its own,
producing:

```
fetchconfig.pl: error: ...: unable to write to repository=...
```

**This deployment's script is already configured for this**: Apache runs
as `nobody`, a matching sudoers rule is in place (below), and
`$USE_SUDO_FOR_BACKUP_NOW = 1` is set accordingly. If you ever redeploy to
a host where the web server runs as a different user, or move the
sudoers rule, this is the section to revisit.

Two ways to solve the underlying permission gap (the first is what's
configured):

**Option A -- narrow `sudo` rule (recommended, smallest blast radius).**
Add a sudoers rule allowing only the web server's user to run only this
one binary as root, no password prompt (find your web server's user via
e.g. the `User` directive in Apache's config, or `ps -ef` while a request
is in flight -- on this deployment it's Apache's default `nobody`):

```
# /etc/sudoers.d/fetchconfig-web
nobody ALL=(root) NOPASSWD: /usr/local/fetchconfig/fetchconfig.pl
```

`$USE_SUDO_FOR_BACKUP_NOW` is already set to `1` in the delivered script
to match. Backup Now runs
`sudo -n /usr/local/fetchconfig/fetchconfig.pl -devices=<tempfile>`; `-n`
means it never blocks waiting for a password it can't answer -- if the
sudoers rule isn't matching yet, you'll see sudo's own error ("a password
is required" or similar) right there in the output box instead of a hang.
The `<tempfile>` is the short-lived, mode-0600 single-device table written
under `$BACKUP_TMP_DIR`; root reads it via this rule and it's removed as
soon as the run finishes. This keeps newly-created backups owned
`root:system`, consistent with your existing files, and doesn't touch the
repository's permissions or your other tools
at all. Two things worth knowing about this specific setup:
- It grants passwordless root execution of that one binary to whatever
  runs as `nobody`, with whatever arguments the caller passes -- in
  practice only this script calls it that way, but it's still a privilege
  grant worth your usual security sign-off.
- `nobody` is often a shared, generic low-privilege account used by more
  than just Apache (other daemons or cron jobs may also run as `nobody`)
  -- this sudo rule applies to *any* process running as that user, not
  just this CGI script. If that's broader than you'd like, consider
  running this CGI under a dedicated user instead (e.g. via Apache's
  `SuexecUserGroup`/`mod_ruid2`/a separate vhost) and scoping the sudoers
  rule to that user instead of `nobody`.

**Option B -- group-writable repository (no code change, but a bigger
permission change).** Add the web server's user to the `system` group (or
create a dedicated group, e.g. `fetchconfig`, and put both root's cron
user and the web server's user in it), then change the repository
directories from `2755` to `2775` (adds group-write; the setgid bit
already there means new files/dirs keep inheriting the right group). This
needs no code change and no sudoers entry, but it does mean *any* process
running as a member of that group can write into the repository, not just
this one narrowly-scoped script -- a larger, more permanent change to your
existing permission model.

Either way, no change is needed for viewing, listing, or comparing
backups -- those already work under the web server's own unprivileged
user, since the existing files are world-readable.

### User/secret (password) alias conventions

A credential field on a `default:` or device line -- `user`, `pass`, `enable`,
`snmp_user`, `snmp_community`, `snmp_write_community`, `snmp_authpass`,
`snmp_privpass` -- holds **either** a verbatim value **or** a reference to a
`pw:` alias (see [Credential allow-list (`pw:`)](#credential-allow-list-pw)). The
engine decides which by the **first character** of the value, so a literal value
that happens to start with `$` or `\` has to be written so it is not mistaken for
an alias. These are the rules; the structured device editor writes them for you
(you type the real value), but they also apply when the table is hand-edited on
the server.

**How a value is interpreted (first character wins):**

- `"` -> a **quoted literal** -- fully verbatim, never an alias, and the
  backslash rules below do **not** apply inside it. Use quotes for any value that
  contains a comma or whitespace (required on `default:`/device lines, which are
  split on both), and as the simplest way to write a literal that starts with `$`.
- `$` -> an **alias reference** -- it must match `$Name`
  (`^\$[A-Za-z_][A-Za-z0-9_]*$`) and resolve to a **defined** `pw:` alias of the
  right kind (user-kind for `user`/`snmp_user`; pass-kind for the rest). An
  undefined or wrong-kind alias is a hard **error** (the save is rejected), never
  a silent literal.
- anything else -> an **unquoted literal**, with a **first-character-only**
  de-escape: a leading `\$` becomes `$`, a leading `\\` becomes `\`, and any other
  first character is taken as-is. **Interior `\` and `$` are never touched**, so
  ordinary values like `DOMAIN\user` or `pa$$w0rd` need no escaping at all.

To force a literal that starts with `$` or `\`, either **quote it** (`"$ecret"`)
or **escape the first character** (`\$ecret`). You never need both -- a value that
needs quoting is simply quoted.

| Entered (after `pass=`) | Interpreted as | Rule |
|---|---|---|
| `$NetPass` *(defined)* | the alias's value | unquoted `$`, valid name, defined |
| `$nope` *(undefined)* | **error** | undefined alias rejected |
| `\$abc` | `$abc` | unquoted, leading `\$`->`$` |
| `\\$xyz` | `\$xyz` | unquoted, leading `\\`->`\`, rest verbatim |
| `ab$cd` | `ab$cd` | `$` not the first character |
| `C:\tools` | `C:\tools` | verbatim |
| `C:\\tools` | `C:\\tools` | interior untouched |
| `DOMAIN\user` | `DOMAIN\user` | verbatim |
| `pa\$\$` | `pa\$\$` | interior untouched |
| `"$abc"` | `$abc` | quoted => fully literal |
| `"$ab,cd"` | `$ab,cd` | quoted => literal (handles the comma and the `$`) |
| `"my,pass"` | `my,pass` | quoted => literal (comma) |
| `"$NetPass"` | `$NetPass` *(the literal, not the alias)* | quoted => literal |

**In the device editor** each credential field is a dropdown of the matching-kind
aliases plus a verbatim field. Pick an alias to store the bare `$Name` (shown in
clear, never masked -- it is a name, not a secret); type a value to keep it
verbatim (a secret stays masked, a user name is shown in clear). The editor writes
the value in the correct form above automatically -- it quotes a value with a
comma/space, or escapes a leading `$`/`\`, so you only ever type the real value.
The [`ALIAS_REPLACE_ON_SAVE`](#configuration) setting can additionally fold a
verbatim value that equals a defined alias's value back into the `$Name` on save.

> The leading-character escaping (`\$`/`\\`) round-trips only through a fetchconfig
> engine that implements this grammar; the alias **reference** form (`pass=$NetPass`)
> works on engine 9.79+.

## Part 3 -- Using fetchconfig-web

### Devices and backups

#### Web-UI (binary) backups

Some switches have no CLI at all -- TP-Link Easy Smart (`tplink-web-sg105e`,
e.g. TL-SG105E) and the HP ProCurve 1700 series (`procurve-web-1700`).
fetchconfig retrieves their config by scraping the switch's web GUI over
plain HTTP. The downloaded config is an **opaque binary file**, which
fetchconfig stores **uuencoded** (`begin 644 <name>.cfg` ... `end`) so it
fits the text repository. `procurve-web-1700` has only a manager password,
so its `user` option is optional (ignored). The web UI treats both models
the same way:

- On a device's backup list, the **Compare Selected** / **Side by Side
  Selected** actions and the per-row checkboxes are **hidden** -- a
  line-by-line diff of a binary blob isn't meaningful (only that it changed,
  not what changed).
- Selecting a backup does **not** show the raw text. Instead the config view
  offers a **Download** button that serves the backup transparently
  **uudecoded** to the real binary file. The name is per-model, matching what
  each switch's restore page expects: `<Device-ID>-switch.cfg` for
  `procurve-web-1700` (e.g. `PCW_1700_1-switch.cfg`) and
  `<Device-ID>-config.cfg` for `tplink-web-sg105e` (e.g.
  `TPL_Montage_1-config.cfg`). Decoding is done in-app (`uudecode_content`,
  via Perl `unpack "u"`) by the read-only
  `?action=download_config&dev=<id>&idx=<n>` endpoint; the file is sent as
  `application/octet-stream`. Models are recognised by
  `is_web_binary_model()`, and the filename by `web_config_filename()`.

#### Backup list: date & time columns

Each row of a device's backup list shows, in order: a compare checkbox,
the backup **index** (`#`), the **date**, the **time**, the **size**, and
the full **path**. The date and time are parsed out of the backup file's
own name rather than from its filesystem mtime, so they reflect when
`fetchconfig.pl` actually captured that backup. When the Backup Dashboard
history holds an integrity checksum for a backup, a small **SHA1** button is
shown next to its path; clicking it copies the checksum (a change/corruption
check, not a cryptographic signature).

fetchconfig names each saved config in the repository as
`<dev_id>.<tag>.YYYYMMDD.HHMMSS<TZ>`, e.g.

```
/usr/local/fetchconfig/config/202608/20260825/V1-SW1/V1-SW1.run.20260825.143556CEST
```

`parse_backup_timestamp()` takes only the basename and anchors to the
trailing `.YYYYMMDD.HHMMSS` plus an optional alphabetic timezone suffix.
That means:

- The `202608/20260825/` year-month / date directories earlier in the path
  are ignored -- only the filename's own timestamp is used.
- A `dev_id` that contains dots or digits (e.g. an FQDN like
  `switch01.acme.com`) doesn't throw the match off, because the
  pattern is anchored to the end of the name.
- The date is shown ISO-formatted as `YYYY-MM-DD`; the time as `HH:MM:SS`
  with the timezone appended when present (e.g. `14:35:56 CEST`), so CET
  and CEST backups are distinguishable.
- The timezone suffix is assumed to be a short **alphabetic** abbreviation
  (`CEST`, `CET`, `MET`, `GMT`, `UTC`, ...). This holds for fetchconfig running
  on **AIX, Linux and Solaris**, whose C library returns such abbreviations
  from `strftime`'s `%Z`. On **Windows**, `%Z` instead returns a long
  descriptive name (e.g. `W. Europe Daylight Time`), so only its leading
  letters would be shown as the timezone label -- the **date and time
  themselves are still parsed correctly** (they precede the timezone), and
  `timezone=hide` avoids the label entirely. Running fetchconfig on
  AIX/Linux/Solaris needs no special handling.
- If a filename ever doesn't match this pattern, that row simply shows
  blank date/time cells rather than a wrong or misleading value.

If your fetchconfig build names backup files differently, that one
`parse_backup_timestamp()` sub is the only thing to adjust -- the regex is
isolated there. Table cells use `white-space: nowrap`, so the date, time,
and path columns stay on a single line each instead of wrapping.

### Viewing and comparing backups

#### Config syntax highlighting (backup content view)

When you view a single backup, the config is syntax-highlighted if a
highlighter is registered for the device's model. This is **extensible**:
`%SYNTAX_HIGHLIGHTERS` maps a model name to a highlighter coderef, and
`highlight_config()` uses it if present, otherwise falls back to the plain
escaped `<pre>`. To add another model, write a `highlight_<model>()` sub and
add one line to the registry.

**Template-backed (`generic`) devices.** A device whose model is `generic` is
backed up via a template, so its config can be in any syntax. For these,
`highlight_config()` resolves a scheme by priority: (1) the template's own
declared **`syntax_style`**, read from `fetchconfig.pl --template-syntax
<template>` (cached per template file); (2) the **`GENERIC_SYNTAX`** config
setting -- a scheme name, `none`, or `auto`; (3) when `GENERIC_SYNTAX = auto`
(the default), a lightweight **content sniff** (`{`/`[` -> `json`, `<` ->
`xml`, `!`-comments + IOS keywords -> `cisco-ios`, else `generic`). Scheme
names are: `cisco-ios`, `procurve`, `comware`, `zyxel`, `aruba-cx`, `nexus`,
`mediant`, `json`, `xml`, `generic`. So a template can declare its output
syntax once (via `syntax_style`) and every `generic` device using it is
highlighted correctly, with the `GENERIC_SYNTAX` config and content detection
as fallbacks. With `SHOW_RENDER_TIME = 1`, a gray line below the config shows the highlighting scheme that was actually chosen and, for a template-backed device, the template file it resolved from -- useful for verifying which scheme a device ends up with.

A Cisco IOS highlighter is registered for `cisco-ios` and `cisco-ios-ssh`.
It's a lightweight, line-oriented colouriser (not a full grammar): comment/
`!` lines, a leading command keyword, interface identifiers
(`GigabitEthernet0/1`), IPv4 addresses/masks, numbers, and quoted strings.
Free-form blocks whose bodies shouldn't be tokenised are detected and left
uncoloured: **certificate/key hex dumps** (`certificate ...` up to `quit`)
and **banners** (`banner <type> ^C` up to the closing `^C`).

Separate, independently-tunable highlighters are registered for other model
families, each tailored to that platform's syntax: `procurve`/`procurve-ssh`
(ProCurve/Aruba -- `;` comments, quoted names, `1/A2`/`Trk10` ports),
`comware-ssh` (Comware/H3C -- `#` comments, `undo` negation,
`GigabitEthernet1/0/1` interfaces, `cipher`/`hash` credential lines left
plain), and `zyxel` (Zyxel -- IOS-like, but with a space before the unit as
in `GigabitEthernet 1/1`, and `username ... password encrypted <blob>` lines
whose blob is left un-tokenised). `planet-ssh` (PLANET switches) reuses the
Cisco IOS highlighter, since its running-config is plain IOS-like.
`aruba-cx-ssh` (Aruba AOS-CX) has its own highlighter: `!` comments, a
banner whose delimiter is `!`, `password/key ciphertext <blob>` lines left
plain, `1/1/1`/`lag`/`vlan` interfaces, IPv4 with an optional `/CIDR`
suffix, and single-quoted descriptions. `nexus-ssh` (Cisco Nexus / NX-OS)
reuses the IOS per-token rules -- NX-OS running-config is IOS-family syntax
(`!` comments, `interface Ethernet1/1`, `feature`, `vlan`, `no ...`) -- but
adds NX-OS-specific handling: banners use an **operator-chosen delimiter**
(e.g. `banner motd ^` ... `^`, `banner exec #` ... `#`) rather than IOS's
`^C`, so the banner body (often ASCII art) is detected by that delimiter and
left un-tokenised; and inline secret material (`password 5 <hash>`,
`key 7 "<hex>"`) is emitted as a plain string rather than mis-coloured.
`mediant-sbc` (AudioCodes Mediant SBC) has its own highlighter because its
"show running-config" is **not** IOS syntax but AudioCodes' own
`parameter-value` style: `#`/`##` comments (including `##` section banners),
object blocks that open with a header line and close with `activate`/`exit`,
hyphenated parameter names, `"quoted strings"`, IPv4 addresses and integers,
`no <param>` negation, and `enabled`/`disabled` values. The obscured
`password <blob> obscured` lines are highlighted but not masked: the value is
already an obscured blob, not a cleartext secret, and this particular form is
not one of the patterns `mask_secrets` recognises (see "Secret masking" below).

Highlighting is applied **only** to the single-backup content view -- the
compare and side-by-side views keep their add/remove/change colouring.
Safety invariant: highlighters escape every character they emit through the
same `esc()` (which HTML-escapes and masks `pass=`/`enable=` secrets), so
stripping the `<span>`s from the output yields byte-for-byte the plain view
-- highlighting is purely cosmetic and can't leak a secret or inject markup.
The copy button copies the DOM's text content, so it copies the plain
config, not the highlight markup.

#### Secret masking

Secret values are never shown in the web UI. The config content and compare
views, the device-table view and editor, and the per-device option values all
pass device text through `mask_secrets`, which replaces credential values --
`pass`/`enable`/`password`, the SNMP communities (`snmp-server community`, `set
snmp community`, PLANET's bare `snmp community`, the Hirschmann `community ...
"secret"` form, and the `community=` / `snmp_community=` option keys),
RADIUS/TACACS `key` secrets, `db_pass=`, `wpa-passphrase`, and the `pw: pass`
device-table secrets -- with a fixed placeholder, while leaving the surrounding
syntax (access level, address, key type) visible.

Two placeholder forms are used, chosen by whether the original value was quoted:

- a **quoted** value keeps its quotes and masks only the contents, giving
  `"***"` -- e.g. `snmp community "public" ro` becomes `snmp community "***"
  ro`;
- a **bare** (unquoted) value is replaced whole by the sentinel `?***?`, whose
  `?...?` stand in for the quotes that were absent -- e.g. `snmp community public
  ro` becomes `snmp community ?***? ro`, and `snmp_community=public` becomes
  `snmp_community=?***?`.

The two forms are equivalent; nothing in the code keys on the placeholder text,
so the choice is purely cosmetic. Masking is applied server-side before the
value reaches the browser (and the highlighter escapes through the same `esc()`),
so a masked value cannot be recovered from the page, the copy button, or the
highlight markup. The unmasked config is available only through **Download**, to
a user holding the download/copy-unmasked right.

### Navigation menus

The title bar uses drop-down menus: **Devices** (Devices, Device backup status,
Compare devices, Backup reports, Device notes), **Setup devices** (Device table, Edit device
table, Bulk edit devices, and Rename device-id -- shown only to users who may edit the table; a
site-limited user sees only Edit device table, and Rename device-id appears only to
all-sites editors when the installed engine is fetchconfig 9.78+), **Tools** (admin only, each tool
on its own page), **User** (Change your password and Change your
email for everyone; Users, Add user and Sites for admins), **Dashboard**
(Overview, Changes, All devices -- shown only when `ENABLE_DASHBOARD` is on), and
**Help**. The post-login page is the device list (the Overview when the dashboard
is enabled).

### Device notes

Every device can carry one free-text **note**. A paper-note icon
(appearing filled when a note exists) sits in a **Note** column on the device
list and after the device-id on the **Backups for &lt;device&gt;** page; clicking
it opens a small modal that loads the note (AJAX), lets you edit it and a
**Keep** flag, and saves it. Notes are available to **all logged-in users**, but
**honour site access** -- a site-limited user can only see and edit notes for
devices in their sites.

**Device -> Notes** lists all notes the user may see (device-id, the first 60
characters, the icon to open the full note, the Keep flag and the last-updated
time), with the usual filters (device-id, Keep, date range), paging and a
per-row delete. The note body is never written to the audit log (only
"note set/cleared/deleted").

**Tools -> Orphaned notes cleanup** (admin) removes notes whose device-id is no
longer in the device table, **unless** the note's **Keep** flag is set -- so a
note you want to preserve across a device's removal survives the cleanup.

The notes live in the `device_notes` table (one row per device-id); run
`fetchconfig-web-dbupdate-1.62.sql` on an existing install to create it.

### Reports

The **Reports** page (Devices menu -> Backup reports; all logged-in users)
lists the HTML change-reports fetchconfig writes into the report directory --
the `report_dir` set on the `email:` line, resolved through the `directory:`
allow-list. The reports are listed newest first, with **View**, **Download**
and **Delete** per report, and a **"Delete reports older than N days"** control
(always keeps the newest), mirroring the device-table backup cleanup.

Because the web server has no direct access to the report directory, every
operation is handled by the CGI behind the fetchconfig-web login:

* **View** opens a page (like *View last fetchconfig schedule log*) that parses the report's
  `device-diff` blocks and shows each device as a collapsible section
  (collapsed initially, with *Expand all* / *Collapse all*), re-rendering the
  diff with escaped text -- the report's own markup/styles are never injected.
  A report with no device sections shows a short note instead.
* **Download** streams the original self-contained `.html` file as an
  attachment (it is not rendered in the fetchconfig-web origin).
* **Delete** / prune remove `report-*.html` files from the report directory
  (strict `report-*.html` basename validation, no traversal).

Only files named `report-*.html` are listed or touched; the directory is
expected to be group-writable with the set-group-id bit so fetchconfig and the
web user share it.

### Backup Dashboard

Optional; shown only when `ENABLE_DASHBOARD = 1`. It reads backup history the
fetchconfig engine (9.75+) writes to the database, so it is read-only and does not
touch the device backups themselves. For how to enable it, see the Backup
Dashboard section of INSTALL.md.

Every tile and panel on the Overview and Changes pages carries a small **scope
pill** -- **global** (the whole fleet, for administrators / unrestricted users) or
**restricted** (limited to the sites you may see) -- so a site-limited user can tell
at a glance whether a number is their slice or the whole fleet.

The **Dashboard** menu has these backup-health entries (plus **Inventory**, the
separate SNMP-inventory roll-up described in [Inventory dashboard](#inventory-dashboard) below):

* **Overview** ("Backup health") -- a fleet health page: tiles (total / fresh /
  stale / failed / never), a freshness bar, a status donut, a backup-age
  histogram, a 14-day success-rate trend, and a **By site** breakdown (per-site
  success-rate bars, labelled `code / description`). Every logged-in user may open
  it; a site-limited user sees only their own sites, an administrator the whole
  fleet. It is a read-only summary and is not interactively filtered. When the
  dashboard is enabled, users land here after login. A compact **Recently changed
  -- last 24 h** card links through to the Changes view.
* **Changes** (configuration churn) -- how often devices actually change, separate
  from backup freshness. Tiles (changes in 7 / 30 days, changed in 24 h,
  most-changed device, stable > 1 year), a 16-week fleet churn chart (pre-cut-over
  weeks marked, mass-change spikes highlighted), a 30-day **most-changed**
  leaderboard, **time-since-last-change** buckets, and a **Top N recently changed
  -- last D days** feed (with **N** / **days** inputs) showing `+added / -removed`
  line counts and a per-row **View diff** that opens exactly that version against
  its predecessor. Open to every user and site-scoped like the Overview. The line
  counts need the engine's per-version deltas (**fetchconfig 9.77+**); a version
  with none shows `--`. All read-only, no file reads on page load.
* **All devices** (administrators only) -- a table of every device: **Device**,
  **Site** (`code / description`), **Model** (the device type; generic devices show
  `generic · <template>`), **Last backup**, **Status**, **Size**, and a **View**
  button to that device's backups. Filter by device, site (by code) or status,
  clear the filter, choose rows per page, and sort by **Last backup** (newest
  first by default) or **Status** across the whole set. **Export CSV** downloads
  the current data. A device in the table that has no history row yet shows
  **No data** (distinct from **Never**, which has a row but no successful backup).
  A device-id with history/inventory rows but no device-table entry (decommissioned
  or removed) shows a red **Orphan DB** pill (not **Stale**) and an **Orphan
  dashboard cleanup** button instead of **View**.

**Tools -> Orphan dashboard cleanup** (administrators only) lists *orphaned* statistics --
history for device-ids that are no longer in the device table (e.g. renamed or
removed devices) -- and offers a single all-or-nothing **Delete orphaned
statistics** (with a confirmation). It removes the orphan's rows from the
`backup_*` tables and the inventory tables (`device_inventory`,
`device_inventory_component`, `device_inventory_history`). The device backups on
disk are never touched; the action is recorded in the audit log. (Orphaned backup
*files* are cleaned separately under **Tools -> Orphaned backup cleanup**.)

On the per-device **Backups** page, each backup whose integrity checksum is on
file shows a small **SHA1** button that copies the checksum (a change/corruption
check, not a cryptographic signature).

### Inventory dashboard

Optional; shown in the **Dashboard** menu as **Inventory**, only when
`ENABLE_DASHBOARD = 1`. Like
the Backup Dashboard it is read-only and reads only what the fetchconfig engine
(9.80+) writes to the `device_inventory` table during normal runs; if that schema
is absent or the web DB user cannot read it, the page shows a short notice
instead. It aggregates the **same** SNMP inventory that a device's per-device
*Inventory data* page shows, across the whole visible fleet.

Every tile and panel carries the same **scope pill** as the Backup Dashboard --
**global** for administrators / unrestricted users, **restricted** for a
site-limited user, whose roll-up then covers only the devices in their sites (the
same visibility as the Devices list).

The page has:

* **KPI tiles** -- total devices (in the device table), devices **with inventory**
  data, **Pending** (SNMP inventory is configured but not collected yet),
  **Not configured** (no SNMP inventory), failed last collection, stacked units
  (`member_count > 1`), and firmware recorded (devices with a real
  `device_inventory_component.fw_version`; needs schema 2.16, shows `n/a` otherwise).
* **Collection coverage** -- a three-way split of the fleet: **with data** (has an
  inventory row), **pending**, and **not configured**. *Pending* vs *not configured*
  is read from the **device table**, not the DB: a device counts as configured when
  `snmp_inventory` is not `0` **and** it has a community (v1/v2c) or a v3 user --
  inherited from a `default:` line or set on the device line -- so a freshly-added
  device that will be collected on the next run shows as *pending*, not as *not
  configured*.
* **Collection status** -- the `status` field (`successful` / `failed` /
  `disabled`) shown as Successful / Failed / (Disabled, when any) / Not collected,
  where *Not collected* is the devices with no row.
* **By vendor / Top models / OS versions** -- ranked bars on the `vendor`,
  `model` and `os_version` fields, for reading fleet composition and spotting
  upgrade gaps. The model and OS bars carry the vendor in front (`vendor / value`);
  labels longer than 50 characters wrap to a second line. Each panel has a
  **Show N** select in its top-right corner (5 / 10 / 25 / 50 / 100 / All, default
  10) that limits how many rows are shown.
* **Data freshness** -- age of the last successful collection
  (`last_success_at`): today / this week / this month / > 30 days.
* **Needs attention** -- the working list: every visible device that was **not
  successfully collected** (`failed` or `disabled`), each linking to its
  *Inventory data* page. Successful devices (even with older data) and
  never-collected devices are not listed. It has the same **Show N** select
  (default 25).

Each **Show N** choice is remembered per panel in the `fcweb_invshow` cookie (read
server-side, so the page renders the saved count with no flash).

It is a read-only summary and is not interactively filtered.

### Setup devices and the device-table editor

The **Setup devices -> Device table** view -- shown in the title bar for the `admin` account
(`$PROTECTED_USER`) or any user granted the device-table edit right --
displays the contents of `$DEVICE_TABLE` as `fetchconfig.pl` reads it (no
parsing or re-ordering), but with **credentials masked** (`pass=`, `enable=`,
the SNMP communities, `db_pass=` and the `pw: pass` secrets), using the same
monospaced block and copy-to-clipboard button as the backup content view. It has an **Edit
device table** button that opens the structured editor, and (for admins
only) a **Bulk Edit** button -- see "Bulk edit" below.

Because the device table can carry device login credentials on its
`default:` lines (the same class of secret the credential-masking on
Backup Now exists to protect), both the view and the editor are treated as
sensitive: the menu link and the actions are available only to `admin` or a
user with the edit right, re-checked server-side (`user_may_edit_table()`),
since `?action=setup`/`?action=edit_table` are reachable directly by URL.

#### The structured editor

The editor (`action=edit_table`, gated as above, POST + CSRF on save) works
on the table as three tabs -- **Devices**, **Defaults (per model)**, and
**General parameters** -- rather than as raw text:

- Each device / default / email line is a card; its options are typed
  fields driven by a per-model **option catalog** (transcribed from the
  fetchconfig README): masked secret fields (`pass`/`enable`/`password`)
  with a show toggle, on/off toggles (`changes_only`, `on_fetch_cat`,
  and the universal `debug` toggle), numeric fields, a `;`-separated recipients field
  for email `to`, a `timezone` selector, and text/path fields. Mandatory
  options are marked; an option not recognized for the model is kept and
  flagged "(unrecognized)" rather than dropped.
- **+ add option** on each card lists only the options valid for that
  model (or the email keys) that aren't already present; **+ Add device** /
  **+ Add model defaults** add new rows; each option and each row can be
  removed. A newly-added device is placed at the **top** of the Devices
  list (as the first entry), not the bottom.
- The **General parameters** tab (shown only to admin / unrestricted users)
  edits the `email:` line -- `from`, `to`
  (`;`-separated recipients) and `smtp` are mandatory; `port`, `user`,
  `password` (SMTP AUTH), `footer` and `tls` are optional -- and the admin-only
  dashboard `db:` fields. The SMTP server's
  port can be given three ways -- `smtp=host`, `smtp=host:port`, or
  `smtp=host` plus a separate `port=<n>` -- and an explicit `port=` wins over
  a port in the host, which wins over the default (25 for `tls=off`/`starttls`,
  465 for `tls=ssl`). `footer` is the copyright /
  attribution text shown in the summary e-mail's footer (the trailing
  " - Version <n>" is appended automatically; the value must not contain a
  comma, since commas separate options). `tls` is a drop-down selecting the
  SMTP transport security: `off` (default, plain SMTP), `starttls` (upgrade an
  initially-clear connection, typically port 25/587) or `ssl` (TLS from the
  start, typically port 465).
- A device whose fields you have changed (not merely expanded) shows a small
  **red dot** after its Device-ID, so unsaved edits are easy to spot in the
  list. The marker survives a Preview -> Back to editor round-trip.
- The **Devices** tab lists devices as lightweight **collapsed rows**
  (Device-ID / Model / Site / Comment + an **Edit** button; when the 2.15
  inventory schema is present and readable, read-only **Vendor** and **HW Model**
  columns from `device_inventory` appear between Model and Site). Clicking **Edit**
  expands that one device: its full editable card is fetched on demand
  (`?action=edit_card`) and shown inline; Edit toggles to **Collapse**. This
  keeps the page small and fast even for thousands of devices -- only the
  cards you open are built. Un-expanded devices round-trip unchanged on save.
- The **Devices** tab has **Device-ID** (text), **Site** (searchable
  drop-down) and **comment** (text) filters, plus a Clear button; they narrow
  the visible rows by substring/exact-site, combined with AND, reading each
  row's current value (live fields once expanded, otherwise the row's data).
  The choices persist in a cookie (`fcweb_editfilter`). Filtering only hides
  rows -- every device is still submitted on save -- and adding a device
  clears the filter so the new card is visible.
- The **Devices** tab paginates at 100 rows per page over the *filtered* set,
  with First/Prev/Next/Last navigation shown **both above and below** the list
  (all devices are still submitted regardless of the visible page). Adding a
  device jumps to page 1.
- The **Defaults (per model)** tab lists the per-model `default:` cards **sorted
  by model name** and has a **model-name filter** box (like the Device-ID filter
  on the Devices tab). Both are display-only -- the on-disk `default:` order is
  preserved on save.
- On an **existing** `default:` card the **model is locked** (shown as a label,
  not a dropdown): it is the entry's key, so changing it would silently re-point
  every device that inherits that model's defaults. To change a model's defaults,
  delete the entry and add a new one. A brand-new (not-yet-saved) `default:` card
  still has an editable model dropdown.
- Clearing an option's value (or picking an "(unset)" entry) **removes** the
  option rather than writing an empty `key=`, so the device inherits the model's
  `default:` value; no option is ever saved with an empty value.
- **Device-ID** and **Host** get wider fields; on save the host is
  validated as an IPv4/IPv6 address or a hostname/FQDN, and Device-IDs must
  be present, valid, and unique.
- **Option values are re-checked on the server**, against the same type the
  editor used to pick the widget: a numeric option must be a whole number, and
  an on/off or selector option must be one of its listed values (compared
  case-insensitively). The browser-side widget is a convenience, not the
  control. Only options the model actually declares are typed this way -- one
  flagged "(unrecognized)" has no type to check and is preserved as-is. A table
  hand-edited on the server to carry a value outside the documented set is
  therefore refused on save, with an error naming the record, the option and
  the accepted values.
- **Save changes** (green) writes the table. It stays greyed out until you make
  a change, so a save never rewrites the table with no edits; it enables on the
  first edit in any tab (devices, defaults, email, general). **Preview raw
  table** shows the exact text Save would write (passwords masked) without
  touching the file; it is **view-only** -- use **Back to editor** to return and
  save (your edits are carried forward; only the devices you had expanded come
  back expanded). **Reject all changes** (red) reloads the editor from disk,
  discarding edits.
- **Request size.** The save POSTs every field of every row you expanded, so a
  very large table can approach the request limit (`$CGI::POST_MAX`, 2 MB; and
  under mod_fcgid `FcgidMaxRequestLen`, which must not be lower -- see
  INSTALL.md *Step 7.3*). The form is url-encoded, which keeps it roughly 4-6x
  smaller than the multipart encoding used before 2.07: about 34 KB for 1000
  collapsed devices, 286 KB for 1000 expanded. Expanding a row is what costs --
  clicking **Edit** makes that row submit in full for the rest of the session,
  even after you collapse it again (reload the page to reset). If a save would
  exceed the limit the editor refuses it up front and says so, rather than
  letting the request be discarded and your edits lost.

**Masked-secret write-back:** secret fields show a fixed placeholder
(`\__unchanged__/`) for an existing value, never the real password. On save,
a field still holding that placeholder keeps the stored value (recovered by
re-reading the current table); any other value -- including empty --
replaces it. New devices/defaults must have their password typed in.

**Concurrency guard:** the editor records a staleness token for the device
table when it opens and sends it back on save. The token is
`<mtime>:<size>:<md5>` -- the modification time via `Time::HiRes::stat`
(sub-second on AIX JFS2 and Linux XFS/ext4) plus the file size and an MD5 of
the content, so a change is detected even when two writes land within the same
clock tick or on a filesystem that only stores whole seconds. On save (and in
Bulk edit, and the site-code rename that rewrites `site=` across the table) the
writer first takes an **exclusive `flock`** on a sidecar lock file
(`device_table.lock` in `BACKUP_TMP_DIR`, falling back to `SESSION_DIR`), then
re-checks the token *under the lock*, then writes, then releases. This closes
the check-then-write window: two near-simultaneous saves can no longer both
pass the check and overwrite each other -- the second is refused with a
message and nothing is written. The lock is held only for the duration of the
save itself, never while the editor is merely open, so an abandoned editor
session cannot block anyone.

**On save**, the editor writes the table in a fixed layout, regrouping the
records by kind (original relative order preserved within each group) and
discarding the original free-form comments in favour of fixed section
headers:

```
# DEFAULT OPTIONS SECTION

# eMail

email: ...

#              model           options

default: ...

# Unknown

<unknown directive lines, if any>

# DEVICES SECTION

# model        dev-unique-id  hostname  device-specific-options

<device lines>
```

The `# eMail` and `# Unknown` blocks appear only when there's content for
them; any directive line the editor doesn't model (not `email:`/`default:`/
a device line) is preserved under `# Unknown` at the end of the defaults
section. A timestamped backup of the previous table is saved **first** to
`$BACKUP_DEVICE_TABLE` (default `/usr/local/fetchconfig/backup`, created
automatically if its base directory is writable by the web-server user --
otherwise create it by hand at install time, see the note below) as
`<device_table_name>.<YYYY-MM-DD_HHMMSS>.bak`, and then
`$DEVICE_TABLE` is overwritten **in place**.

The in-place write (rather than the usual atomic temp-file-plus-rename) is
deliberate: it matches a common permission setup where the web-server user
can write the existing `device_table` file and the `backup` directory, but
**not** create new files in `/usr/local/fetchconfig/` itself. So the two
things the save needs write access to are the `device_table` file and
`$BACKUP_DEVICE_TABLE`; the containing directory does not need to be
writable. The trade-off is that a crash midway through the write could leave
a truncated table -- the just-written timestamped backup is the recovery
point, and the save reports its path in that case.

> **`$BACKUP_DEVICE_TABLE` directory creation.** The app will try to create
> `$BACKUP_DEVICE_TABLE` on first use, but that only succeeds if the base
> directory it lives in (e.g. `/usr/local/fetchconfig/`) is itself writable
> by the web-server user -- which, in the recommended setup, it is **not**.
> It is therefore better to create the backup directory **manually during
> installation** and give it (only) to the web-server user. If you create it
> by hand, the base `fetchconfig` directory can keep its normal ownership and
> permissions -- `755 fetchconfig_user:fetchconfig_group` -- while just the
> backup directory is made writable by the web server. For example:
>
> ```sh
> # base fetchconfig dir stays owned by the fetchconfig user, mode 755
> chown fetchconfig_user:fetchconfig_group /usr/local/fetchconfig
> chmod 755 /usr/local/fetchconfig
>
> # create the device-table backup dir and make it writable by the web user
> mkdir -p /usr/local/fetchconfig/backup
> chown www-data:www-data /usr/local/fetchconfig/backup   # web-server user/group
> chmod 755 /usr/local/fetchconfig/backup
> ```

The editor's option catalog is easy to extend: each model maps to a set of
`{option => {type, mandatory}}` entries in `%MODEL_CATALOG`, built from a
shared common set (`timeout` is optional everywhere -- fetchconfig defaults it
to 30 seconds -- and `debug=on|off`, the session-log toggle, is available on
every model as of fetchconfig 9.71). `procurve` and `procurve-ssh` use the common set plus an
optional `enable` (manager/enable password); `cisco-sg300` adds optional `enable` and
`show_cmd`; `dell` adds optional `show_cmd`; `mikrotik` is user/pass only (no
`enable`). The catalog covers all
registered models, including `hirschmann` and `zyxel`
(user/pass/repository/keep mandatory; `enable` and `show_cmd`
optional), `planet-ssh` (PLANET
managed switches, Cisco-IOS-like over SSH -- user/pass mandatory; `enable`,
`show_cmd`, `banner_timeout` and `type_delay` optional), `aruba-cx-ssh` (Aruba CX / AOS-CX over SSH -- user/pass mandatory,
no `enable`; `show_cmd`, `banner_timeout` and `prompt_settle_ms`
optional), `nexus-ssh` (Cisco Nexus / NX-OS over SSH -- same option set as
`aruba-cx-ssh`: user/pass mandatory, no `enable`; `show_cmd`,
`banner_timeout` and `prompt_settle_ms` optional), `mediant-sbc` (AudioCodes
Mediant SBC / gateway, current Cisco-style CLI -- user/pass/`enable`
mandatory; optional `transport`=`ssh`|`telnet`|`auto` (default `ssh`;
`auto` falls back to telnet only when no SSH service answers), plus
`pager_cmd`, `show_cmd`, `banner_timeout` and `prompt_settle_ms`), the
template-driven `generic` model (see "The generic (template-driven) model"
above), and the
web-managed binary-backup models `tplink-web-sg105e` and `procurve-web-1700`
(common set, no `enable`/`show_cmd` since they have no CLI;
`procurve-web-1700` also makes `user` optional, as the switch has only a
manager password -- see "Web-UI (binary) backups" below).

`procurve-snmp` (HP ProCurve ProVision, incl. 4000M/8000M, backed up over
SNMP+TFTP) is the odd one out: it has **no** `user`/`pass`. Its SNMP read-write
community is `snmp_community` (a masked secret; renamed from `community` in 2.15.1
and now optional -- it may be inherited from the model's `default:` line), with an
optional `snmp_write_community` (procurve-snmp only). `repository`/`keep` stay
mandatory; otherwise it now carries the **full common option set except the
interactive-login options** (`user`/`pass`/`fetch_timeout`) -- so `changes_only`,
`on_fetch_run`, `on_fetch_cat`, `timezone`, `filename_append_suffix`, `debug`,
device locking (`lock`/`lock_dir`/`lock_retry`/`lock_retry_time`), `site`,
`comment` and the common SNMP inventory options (below) are all available -- plus
the procurve-snmp-only `oid` and `remote_file`. The legacy `timeout` option is
kept for now (use `snmp_timeout` for the SNMP timeout). Its backup is an ordinary
text config, so it uses the
normal content view and the Compare / Side by Side diffs (no syntax highlighter).
The `snmp_community=` / `community=` option values are masked (as `?***?`)
wherever config text is shown, like `pass=`/`enable=`.

**SNMP inventory options (2.15.1; read by fetchconfig engine 9.80+).** Every model
may carry an optional set of `snmp_*` options on its `default:` line or on a device
line, feeding the engine's SNMP device-inventory collection (the 2.15
`device_inventory*` tables): `snmp_community`, `snmp_version`, `snmp_port`,
`snmp_timeout`, `snmp_retries`, `snmp_max_repetitions`, the SNMPv3 `snmp_user` /
`snmp_level` / `snmp_authproto` / `snmp_authpass` / `snmp_privproto` /
`snmp_privpass`, and the controls `snmp_inventory`, `snmp_inventory_level`,
`snmp_inventory_interval`, `snmp_inventory_history`, `snmp_fatal`;
`snmp_profile_file` is accepted on a `default:` line only.
`snmp_inventory_interval` (seconds, default `0` = collect every run) throttles the
SNMP inventory read: when set, a run skips the read if the device's last
successful inventory is younger than the interval and reuses it (DB and `.status`
unchanged), so config backups stay fast on a slow-SNMP device; a failed or
missing prior forces a fresh read. Give it as a plain integer (e.g. `86400` =
once a day). `snmp_max_repetitions` (default `25`) is the GET-BULK
max-repetitions for the ENTITY-MIB walk on v2c/v3 -- higher means fewer
round-trips on a large stack; lower it only if an agent rejects a big bulk
response; it is ignored for v1 (no GET-BULK). All are
optional and are offered in the editor's **+ add option** menu (never added to a new
device or model automatically). The credential options -- `snmp_community`,
`snmp_write_community`, `snmp_authpass`, `snmp_privpass` -- are masked secrets. The
engine ignores these options until it is upgraded to 9.80.

#### The generic (template-driven) model

`generic` is fetchconfig's template-driven model: its device interaction is
described by a template file rather than built into the module. In the device
table it is selected with the model name `generic` and a `model=<template>`
option that names the template (e.g. `model=cisco-ios` loads
`templates/cisco-ios.tmpl`). Mandatory options are `user`, `pass`,
`repository`, `keep` and `model`; optional ones include `transport`
(`ssh`/`telnet`), `enable`, `changes_only`, `timeout`, `fetch_timeout`,
`banner_timeout`, `fetch_delay`, `max_visits`, `strip_ansi`,
`prompt_head`, `prompt_tail`, `ssh_extra_opts`, `template_dir`, `debug`,
`show_cmd`, `on_fetch_run`, `on_fetch_cat`, `timezone` and
`filename_append_suffix` (most of the timing/prompt options may also be set in
the template file).

In the editor the `model=` option is rendered as a **drop-down of the
available templates** rather than a free-text field, scoped to the directory in
effect for that row. The list comes from `fetchconfig.pl -devices=<table> -t`,
whose tab-separated output gives, for every template, its section
(`default`/`device`), full path, model and directory:

* on the **Defaults (per model)** tab the dropdown offers the models in the
  `default` section (that single default directory);
* on the **Devices** tab it offers the models in the `device` section for the
  device's own `template_dir`, or -- when the device sets none -- for the
  directory the `default: generic` line uses.

When you set or change a row's `template_dir` and leave the field, the model
list is re-evaluated. For a directory fetchconfig already lists it comes from
the snapshot taken at page load; for a directory you just typed that `-t` does
not yet list -- the common case, since `-t` only reports *configured*
directories -- the editor asks the server to scan that directory for `*.tmpl`
files (the read-only `?action=template_models` endpoint), so its templates are
immediately selectable without having to save a device that uses the directory
first. A red warning appears when no templates match the directory, and a
stored model that is not present in the current directory is shown disabled
(not selectable) so you notice it. An information icon notes that templates
*added on disk* to an already-listed directory appear after a page reload.

If `-t` cannot run, reports a missing template directory (exit 2) or finds no
templates at all (exit 1), the whole device-table editor shows the fetchconfig
output instead (the same error as the Templates tool).

`model=` may be set on a `default: generic` line so all generic devices
sharing one template need not repeat it; a device line can still override it.
Accordingly the editor requires `model=` on a generic **device** line only
when no `default: generic` line supplies it -- otherwise the device inherits
the default. The dropdown appears on both the `default:` and device forms.

#### Directory allow-list (`directory:`)

The device table may carry an optional **allow-list** that restricts which
repository and template directories a device or `default:` line may use. It is
a set of `directory:` lines in the DEFAULT OPTIONS SECTION:

```
# DEFAULT OPTIONS SECTION

# directory

# directory allow list - must be directly edited on the server
directory: repository $REPO1     /usr/local/fetchconfig/config
directory: template   $TEMPLATE1 /usr/local/fetchconfig/templates
directory: template   $TEMPLATE2 /usr/local/fetchconfig/templates_alt
# directory allow list - must be directly edited on the server

# eMail
...
```

Each line is `directory: <kind> <$ALIAS> <path>`, where `kind` is
`repository`, `template`, `fetch_run`, `report` or `lock`. fetchconfig expands the `$ALIAS` at run
time, so a device or default line may write either the full path or the alias
(`repository=$REPO1`, `template_dir=$TEMPLATE2`).

The allow-list is read via **`fetchconfig.pl --list-allowed-dirs`**, which also
verifies the directories exist on disk: exit 0 = all present, exit 2 = one is
missing (named in an error line). On exit 2 the Templates tool and the
device-table editor show the fetchconfig output and refuse to proceed, exactly
like a missing template directory.

`fetch_run` controls the `on_fetch_run` device option (a command line run after
a fetch). `directory: fetch_run none` **disables** `on_fetch_run` entirely
(it cannot be added, and an existing one blocks saving); otherwise
`directory: fetch_run $CMD1 /path` allows commands under that directory. Because
`on_fetch_run` is `<directory>/<command with options>`, the editor shows it as
**two fields** -- a directory drop-down (the `$ALIAS`, with the expanded path in
gray) and a command-plus-options text field -- combined into
`$CMD1/command -options` on save. A full path in the command is reduced to its
alias on save, like the other directories. If no `fetch_run` line exists at all,
`on_fetch_run` is unrestricted (free text).

`lock` (fetchconfig 9.69+) restricts the `lock_dir=` device option to allowed
directories, exactly as `template` restricts `template_dir=`. A
`directory: lock $LOCKS /abs/path` line lets `lock_dir=$LOCKS` resolve; without
a `lock` line, `lock_dir=` is unrestricted (apart from fetchconfig's
system-directory rule).

#### Device locking (`lock`, fetchconfig 9.69+)

fetchconfig 9.69 can take an exclusive lock on a device before backing it up, so
two runs never back up the same device at once (overlapping cron runs, or a
**Backup Now** firing during a scheduled run). The following options are set on a
device line or a `default:` line (type them as ordinary `key=value` options in
the editor):

- **`lock=on|off`** (default `off`) -- enable per-device locking. When `off`,
  the other `lock_*` options have no effect.
- **`lock_dir=<$ALIAS|/abs/path>`** (default: `<dir of fetchconfig.pl>/.lock`) --
  directory holding the per-device lock files; an allow-list `$ALIAS` (see the
  `lock` kind above) or an absolute path. It must be on a **local** filesystem
  (`flock` over NFS is unreliable on AIX), and a system directory is refused.
- **`lock_retry=<N>`** (default `5`) -- how many times to retry a locked device
  before skipping it; `0` skips on the first contention.
- **`lock_retry_time=<seconds>`** (default `10`, minimum `1`) -- wait between
  retries. The most a device waits before being skipped is
  `lock_retry * lock_retry_time` seconds (default 5 x 10 = 50 s).

On contention fetchconfig records the device as **`skipped`** -- a normal,
benign outcome meaning "already being backed up," **not** a failure. The backup
status page and reports show it as `skipped`; the process exit code is not
changed by a lock-skip. (If `lock=on` is requested but the lock directory cannot
be created or used, fetchconfig exits 10.)

Clean up stale lock files with **`fetchconfig.pl --clean-lock-dir [N]`** (remove
lock files older than N days, default 30; a currently-held lock is never
removed). Pass `-devices=` if a custom `lock_dir=` applies.

`report` controls the HTML-report feature (fetchconfig writes a report into an
allow-listed report directory). `directory: report none` disables reporting
(the `report_dir` email option cannot be used); otherwise
`directory: report $REP /path` allows a report directory. The Email-notification
tab exposes the report options: `report_dir` (a drop-down of the allowed report
aliases), `write_report` (on/off), `email_max_diff` (device-count threshold for
including diffs in the e-mail; 0 = none), `web_report_url` (the URL of the
fetchconfig-web Report page, e.g. `http(s)://host/.../fetchconfig-web.cgi?action=report`),
`report_logo` (a logo file name inside the report directory, embedded at
250x50 px -- in the editor this is a **drop-down** of the image files
(`.png`/`.jpg`/`.gif`, up to 25, case-sensitive names) found in the report
directory; upload and delete logos via **Tools -> Upload report logo**; the
stored value is the bare filename), and `report_days` (prune reports older than
N days; 0/unset = no prune). `report_dir` stores its `$ALIAS` and is enforced against the allow-list
exactly like `repository`/`template_dir`. A further option, `report_hide`, is a
regex applied to mask matching text in the report; it may be given more than
once (one per `email:` line), is edited as repeatable ~40-character fields, and
is parsed rest-of-line verbatim (no quoting; e.g.
`report_hide=(?<=wpa-passphrase )\S+`). Each pattern is checked on save for valid regex
syntax and balanced brackets; two `report_hide=` on one line is a parse error and that line is
ignored.

**Security.** fetchconfig-web reads the `directory:` block **directly from the
device table on the server** -- never from the browser -- so it cannot be
forged. The block is intentionally **not editable in the web UI**: it is
wrapped in the `# directory allow list - must be directly edited on the server`
armor comments (shown in **red** in the Setup config view), and on save it is
written back verbatim from disk. When the allow-list is present:

* On the device-table editor, `repository=`, `template_dir=` (and
  `on_fetch_run`'s directory part) become **drop-downs of the allowed entries**.
  Each option shows both its `$ALIAS` **and** the directory it expands to
  (e.g. `$TEMPLATE1 -- /usr/local/fetchconfig/templates`), with the selected
  directory also shown in gray beside the field. A stored value that is not on
  the list is shown as a disabled *"(current, not allowed)"* option.
* When a device option's value equals the value from its model's `default:`
  line (`repository`, `on_fetch_run`'s directory, or `template_dir` on a
  `generic` device), a blue **default** flag is shown beside the drop-down and
  the matching option is coloured blue, so it is clear the device is using the
  model default rather than an override.
* Saved lines always store the **`$ALIAS`** (a literal path that matches an
  allowed path is rewritten to its alias), so changing a directory only means
  editing the `directory:` section -- every device follows automatically.
* A table that references a directory not on the list can still be opened in
  the editor (so it can be fixed), with a red banner naming each violation, but
  **the save is blocked** until the violations are resolved.
* Generic-model template lookups use the alias's **expanded path**. A `generic`
  device with no `template_dir=` of its own inherits the `default:` line's
  template directory (fetchconfig's `default`-section templates).

When no `directory:` lines exist, the allow-list is inactive and the path
fields stay free-text, exactly as before.

#### Credential allow-list (`pw:`)

The device table may also carry a **`pw:` credential allow-list** (fetchconfig
engine 9.79+) that names reusable login/secret aliases, in the same DEFAULT
OPTIONS SECTION and with the same "edit on the server only" model as
`directory:`:

```
# credentials

# credential allow list - must be directly edited on the server
pw: user $NetUser backup
pw: pass $NetPass "s3cr,et=1"
pw: pass $RoCommunity public
# credential allow list - must be directly edited on the server
```

Each line is `pw: <kind> <$ALIAS> <value>`, where `kind` is `user` or `pass`.
The `$ALIAS` can be referenced on `default:` and device lines in place of a
literal credential (`user=$NetUser`, `pass=$NetPass`, `snmp_community=$RoCommunity`);
it is **not** mandatory for a credential to be in the list.

**Security / handling.** fetchconfig-web treats the `pw:` block exactly like the
`directory:` one: it is parsed as a verbatim record, **never editable in the web
UI**, and on save it is **re-emitted unchanged straight from the on-disk table**
(never from the submitted form), wrapped in the
`# credential allow list - must be directly edited on the server` armor comments
(shown in **red** in the Setup config view). The secret on each **`pw: pass`**
line is **masked** (`?***?`) wherever config text is shown -- the raw *Device
table* view and the editor's masked previews -- while the `$ALIAS` stays visible;
`pw: user` lines (a username only) are shown as-is.

**Using aliases in the device editor (2.16.3).** Each credential field in the
structured editor is a **combined control**: a dropdown of the `pw:` aliases of
the matching kind (user-kind for `user`/`snmp_user`; pass-kind for `pass`,
`enable` and the SNMP secrets) plus a verbatim value field. Pick an alias to store
the bare `$Name` -- it is shown in clear (an alias is a name, not a secret) with a
note that the field holds an alias, and it is never masked in the device-table
view nor redacted in the audit log. Type a value instead to keep it verbatim: a
secret is masked with the keep-placeholder, a user name is shown in clear. A
verbatim value is written back through the engine's grammar -- an alias emits
`$Name`; a literal is **either** quoted (if it contains a comma or whitespace)
**or** leading-escaped (`\$`/`\\`, so a real value that starts with `$` or `\` is
not mistaken for an alias), never both; interior `\`/`$` are left untouched. The
`ALIAS_REPLACE_ON_SAVE` config key (see [Configuration](#configuration)) can fold
a verbatim value that matches a defined alias's value back into the `$Alias` on
save. The `pw:` block itself stays **server-only** (re-emitted from disk, never
written from the form).

User accounts live in a PostgreSQL table, `users`:

| Column              | Type    | Notes |
|---------------------|---------|-------|
| `username`          | TEXT    | primary key |
| `pass_hash`         | TEXT    | Apache MD5 (`$apr1$`) or any format `verify_password()` accepts |
| `edit_device_table` | BOOLEAN | per-user right to view and edit the device table |
| `admin_function`    | BOOLEAN | per-user "full admin" right (behaves like the built-in `admin`) |

Point `fetchconfig-web.cgi` at it with the four `$DB*` config values, which
must match the application login created during setup. A fresh connection
is opened per request. Password hashes are generated in **pure Perl**
(`apr1_hash()`, byte-for-byte identical to `openssl passwd -apr1`), so no
`htpasswd` binary -- and no sudo rule for one -- is needed anymore.

#### Bulk edit

The **Bulk edit** item in the Setup devices menu (`?action=bulk_edit`, **admin
only** -- stricter than the edit-device-table right) opens a plain-text
editor for the device lines only. The textarea is preloaded with the
**complete device list**, one device per line as
`model` `device-id` `host` `[options]` (tab-separated), with **passwords in
plain text** -- so they can be edited and are saved verbatim rather than
masked.

Saving **replaces the entire `DEVICES SECTION`**: whatever is in the
textarea becomes the new complete device list. Removing a line deletes that
device; an empty box removes every device. The `default:`, `email:`, and
any unknown-directive lines are left untouched. A confirm dialog summarises
the resulting device count (and warns when it would remove all devices).

Validation is **all-or-nothing** and uses the same checks as the structured
editor (known model; Device-ID present, valid, and unique; valid
IPv4/IPv6/FQDN host; no control characters). If any line fails, nothing is
saved and the page is redrawn with your text intact and the error list.
Saving goes through the same safe path as the editor -- mtime concurrency
guard, timestamped backup to `$BACKUP_DEVICE_TABLE`, in-place overwrite,
POST + CSRF.

#### Rename device-id

The **Rename device-id** item in the Setup devices menu
(`?action=rename_device_id`, **all-sites editors only**, and shown only when the
installed engine is **fetchconfig 9.78+**) renames a device's id *everywhere*: the
device-table line, the on-disk backup tree (`<repo>/YYYYMM/YYYYMMDD/<id>/` and the
`<id>.run.*` / `<id>.status` / `<id>.debug` files), and -- if a `db:` history
database is configured -- the `dev_id` in `backup_current`, `backup_runs` and
`backup_versions`.

The rename is done by the fetchconfig engine (`fetchconfig.pl --rename-device-id
--old=X --new=Y`), which serializes it under a device-table lock, is crash-safe via
a journal, and carries the database change on its statistics outbox. fetchconfig-web
runs it through the **sudo helper** (the same privileged path as Backup Now, gated on
`USE_SUDO_FOR_BACKUP_NOW`), so it has the permissions to create the lock and move the
backup tree -- the existing script-path sudoers rule covers it, no new rule needed.
The web page only drives it: pick the current id and type a new one (letters, digits, dot, dash,
underscore; not starting with a dash, not all dots, not already in use), **Preview
changes** (a dry run, `-T`, that writes nothing) and then **Perform rename**. The
engine's transcript is shown. The fetchconfig-web-owned **device note** (keyed by
device-id) is moved to the new id by the web app afterwards, and the rename is
recorded in the audit log.

If the rename finishes while the history database is unreachable, the engine queues
the database update and reports exit 1; the page says so and offers **Replay DB
change** (`?action=replay_db_change`, runs `fetchconfig.pl --replay-db-change`) to
flush the queue once the database is back. Both actions are POST + CSRF.

### Tools (admins only)

The **Tools** menu item -- shown in the title bar between Setup and User to
any **admin** (the built-in `admin` account or a user with `admin_function`)
-- groups admin utilities, each in its own titled box. All actions re-check
the admin requirement server-side (not just menu hiding), since they're
reachable directly by URL.

The full set of entries, in the order they appear in the menu, is: *Audit log*,
*Login failures*, *Consistent backup suffixes*, *Check site assignment*, (when
the dashboard is enabled) *Orphan dashboard cleanup*, *Device debug logs*, *Devices
without backups*, *Disk space*, *Empty backup cleanup*, *Empty directory
cleanup*, *Orphaned backup cleanup*, *Orphaned notes cleanup*, *Restore device
table*, *Show fetchconfig-web.cfg*, *Show schedule*, *Verify email setup*,
*Templates*, *Upload report logo*, and *View last fetchconfig schedule log*. The
sections below describe the main ones in turn.

#### Orphaned Backup Cleanup

Orphaned backups are backed-up configurations on disk whose device is no
longer in the device table (a decommissioned or renamed device leaving its
old backups behind).

- **Check for orphaned backups** runs `fetchconfig.pl -devices=<table> -o`
  (read-only) and shows the transcript in the same layout as Backup Now: the
  scan log followed by the tab-separated listing
  (`dev_id`, file count, total bytes, path) of each orphaned backup
  directory found. `-o` exits 0 when nothing is orphaned and 1 when
  something is -- so a "1" here is reported as *found*, not an error.
- **Delete orphaned backups** runs `fetchconfig.pl -devices=<table> -o -D`,
  which deletes the orphaned directories fetchconfig finds (it uses its own
  `unlink`/`rmdir` per file -- no shell, no wildcards -- and logs each
  `rm`/`rmdir`). A JavaScript confirm dialog guards it, and the transcript is
  shown the same way; here exit 1 means at least one deletion failed.

The check is a read-only GET; the delete is a POST + CSRF state-changing
action and, like Backup Now, runs `fetchconfig.pl` through `sudo` when
`USE_SUDO_FOR_BACKUP_NOW` is set (it writes into the repository).

#### Empty directory cleanup

Empty directories are the date (`YYYYMM`/`YYYYMMDD`) or per-device directories
left in the repository with no files in them. A normal aged-config delete run
or the orphaned-configuration cleanup should remove these on their own; this
tool is for the occasional directory left behind by something else, such as
manual file operations. It mirrors the orphaned-configuration cleanup in both
design and behaviour.

- **Check for empty directories** runs `fetchconfig.pl -devices=<table> -e`
  (read-only) and shows the transcript: the scan log followed by a
  tab-separated listing (`device`/`day`/`month`, path) of each empty directory
  found. `-e` exits 0 when nothing is empty and 1 when something is -- a "1"
  here is reported as *found*, not an error.
- **Delete empty directories** runs `fetchconfig.pl -devices=<table> -e -D`,
  which removes the empty directories fetchconfig finds (appending `deleted`
  to each listed line) and reports a `removed N of M empty directories
  (X device, Y day, Z month)` summary. `-e -D` exits 0 on success. A
  JavaScript confirm dialog guards it, and the transcript is shown the same
  way.

The check is a read-only GET; the delete is a POST + CSRF state-changing
action and, like the orphaned-configuration delete, runs through `sudo` when
`USE_SUDO_FOR_BACKUP_NOW` is set.

#### Restore device table

Lists the timestamped device-table backups kept in `$BACKUP_DEVICE_TABLE`
(the `.bak` files written before every editor/bulk-edit/restore/site-rename
write), newest first. A synthetic **current** row (the live `$DEVICE_TABLE`)
appears at the top -- selectable for comparison, but with no View/Restore/Delete
actions. Each backup row has a checkbox and **View / Restore / Delete**. These
backups are **not pruned automatically** and accumulate over time; use the
**delete old backups** control here, or a server-side cron (e.g.
`find $BACKUP_DEVICE_TABLE -name '*.bak' -mtime +90 -delete`), to keep the
directory in check:

- **View** (read-only GET) shows the backup's contents in a `pre.config`
  block with a copy button. Passwords are **masked by default**; unticking
  the **Mask passwords** checkbox (see below) shows them in plain text so a
  backup can be inspected fully before restoring.
- **Restore** (POST + CSRF, confirm dialog) writes the chosen backup over
  `$DEVICE_TABLE`. The **current** table is backed up first (into the same
  `$BACKUP_DEVICE_TABLE`, so a restore is itself undoable), then the backup is
  written in place via the shared safe-writer. The confirm dialog shows how
  fresh the live table is (its last-modified time and age), and Restore
  participates in the same concurrency guard as Save: it takes the writer lock
  and re-checks the staleness token under it, so a restore started against a
  table that has since changed is refused rather than silently discarding the
  newer change. Reload the Restore page to see the current state and try again.
- **Delete** (POST + CSRF, confirm dialog) permanently removes the `.bak`
  file.

Two compare buttons -- **Compare Selected** (unified diff) and **Side by
Side Selected** (two-column view) -- let you compare exactly two ticked rows
(any mix of `current` and backups). The **older** configuration is always the
red/left side and the **newer** the green/right side: `current` (the live
table) is always treated as newest, otherwise the backup with the later
timestamp is newer -- independent of the order you ticked them. Both views
are **whitespace-normalized, quote-aware**: each line's runs of spaces/tabs
are collapsed and trimmed *outside* double quotes, so two tables that differ
only in tab-vs-space alignment compare as identical, while a real change
inside a quoted value (e.g. a comment) still shows. The unified view lists
**only the changed lines** (removed in red, added in green; unchanged lines
are omitted); the side-by-side view shows the full configs with rows tinted
green/red/amber for added/removed/changed. The diff is computed in-app
(`Algorithm::Diff`), not via `fetchconfig.pl`.

A **Mask passwords** checkbox (checked by default) controls whether View and
Compare mask `pass=`/`enable=` values. It's honoured server-side -- masked
unless the checkbox is unticked -- so passwords are never shown in plain
text unless an admin explicitly asks for it.

Only the backup **basename** is ever accepted from the browser, and it must
match the exact backup pattern
(`<device_table_name>.YYYY-MM-DD_HHMMSS.bak`) -- no slashes, no `..` -- so
these actions can only ever touch a real backup inside `$BACKUP_DEVICE_TABLE`
(no path traversal).

**Delete backups older than N days.** Below the backup table, a small form
lets you bulk-remove old backups: enter a number of days (default 30, must be
a whole number >= 1) and press **Delete backups older than days** (POST +
CSRF, confirm dialog). Every backup whose timestamp is older than that many
days is deleted -- **except the single newest backup, which is never deleted
by this function**, even if it is itself older than the threshold, so you
always keep at least one restore point. A backup's age is taken from the
timestamp in its **filename**, not the file's mtime, so a restore or copy that
touches the file doesn't change how old it counts as. The form is only shown
when there are at least two backups (with one or none there is nothing this
could remove). The result -- how many were deleted and which backup was kept
-- is reported as a flash message on the tool page.

#### Devices without backups

Scans every Device-ID in the device table and lists those that have no
stored backups yet (never backed up). Press **Start scan** (which becomes
**Cancel scan** while running); a progress bar advances as each device is
checked, and the devices without backups are listed at the end (or "all
devices have at least one backup").

Because a CGI produces a single response, the live progress bar is driven
**client-side**: JavaScript walks the device list one at a time, calling a
small read-only JSON endpoint (`?action=check_backups_one&dev=<id>`,
admin-only) per device. Each call runs `fetchconfig.pl -l <dev>` and returns
just a status word -- `has` (at least one backup), `none` ("no backed up
config files found"), or `error`. The device IDs to scan are emitted into
the page from `read_device_ids()`, and the endpoint validates `dev` with
`valid_id()` (`^[\w.][\w.\-]*$` -- no leading dash, so an id can never be taken
for a command-line option).

#### Empty backup cleanup

Finds and removes **empty** (zero-byte) backup files -- a fetch that connected
but saved nothing -- for devices still in the device table. Modelled on the
Empty directory cleanup tool, it has two actions that scan every device at once:

- **Check for empty backups** (`?action=empty_bk_check`, read-only) runs
  `fetchconfig.pl -Z` and lists the zero-byte backups.
- **Delete empty backups** (POST + CSRF, confirm) runs `fetchconfig.pl -Z -D`
  and removes them; it is audited (`empty_bk_delete`).

`fetchconfig.pl` exits **1** when zero-byte backups are found and **0** when
none -- that is not an error, so the count is taken from the summary line
(`... found N zero-byte backup(s)`), not the exit status. A spinner is shown
while the scan runs, and (like Backup Now) the run is bounded by
`BACKUP_TIMEOUT`. There is no per-device `-z` button: the empty-backup check is
only this repository-wide scan.

#### Check devices for consistent backup suffixes

Flags devices whose stored backups have a filename-suffix problem. Each device
is checked with `fetchconfig.pl -s <dev>` via the
`?action=check_suffix_one&dev=<id>` endpoint. `-s` returns three codes:

- **0** -- the backups' suffixes are consistent *and* match the configured
  `filename_append_suffix`.
- **1** -- the backups have **inconsistent** suffixes (they differ from each
  other), e.g. one plain backup (`...CEST`) and one ending in `.bak`
  (`...CEST.bak`).
- **2** -- the backups are consistent with each other but their suffix does
  **not** match the currently configured `filename_append_suffix`.

The endpoint maps exit 0 to `consistent` and both exit 1 and exit 2 to a
single `issue` status (any other failure to `error`), so the Tools box lists
every Device-ID with a suffix problem under one list. The per-device detail is
fetched by the scanner itself: each row is checked through the JSON endpoint
`?action=check_suffix_one&dev=<id>`, which runs `fetchconfig.pl -s` for that
device and reports which of the three cases applies, the same way the
empty-backup scan does. There is no per-device suffix button on a device's
backup list.

#### View last fetchconfig schedule log

The Tools menu has a **View last fetchconfig schedule log** tool with a **Display log**
button that opens the log on its own page (`?action=view_log`, admin only).
It shows the output written by the scheduled (cron) `fetchconfig.pl` run. The
log file is set with the optional `FETCHCONFIG_LOG` key in
`/etc/fetchconfig-web.cfg` (full path); if it's unset the section says so, and if
the file can't be read an error is shown on the log page.

The log is split into collapsible sections at each
`fetchconfig.pl: info: -----[NAME]-----` header. Each section shows a `+`/`-`
toggle and its `[NAME]` in bold -- **green** for a successful section, **red**
for a failed one (its body contains `error:` or `failed`). Failed sections
start **expanded**; successful ones start collapsed. **Expand all** /
**Collapse all** buttons toggle every section at once, and a **Log table load
time** line is shown below the output. At most `LOG_MAX_DEVICES` sections are
rendered (default **1000**); if the log has more, a warning is shown above the
output and only the first `LOG_MAX_DEVICES` are displayed.

#### Audit log

The Tools menu has an **Audit log** tool (`?action=tool_audit`, admin only). It
records state-changing actions in an append-only `audit_log` table: device-table
saves (one row per changed option, old -> new), restores, backup runs, delete
and cleanup operations, user add/change/delete, password changes/resets (never
the password), site add/edit/delete, logo upload/delete, template save/revert,
and authentication events (login, failed login, logout) and denied attempts
(CSRF rejections, out-of-site access). Secret option values (`pass`, `enable`,
SNMP community) are stored as `***`, never in clear.

**Immutability (Level B):** the application's database user is granted only
`INSERT` and `SELECT` on `audit_log` -- no `UPDATE`/`DELETE` -- so the app (or a
compromised web process) can append and read the log but cannot alter or erase
it. Only a database superuser/DBA can; retention/pruning is therefore a DBA
task by design. If an audit write ever fails, the action still completes
(fail-open) and a yellow warning is shown in the page footer.

**External-change tripwire:** the app records the device table's content token
after each of its own writes; on login and when the editor opens it compares the
file and logs an `external_change` entry if the table was modified outside the
application (a hand edit on the server, a script, a restore done outside the UI).

The viewer shows 100 rows per page, newest first, fetched by AJAX (the table can
grow large, so it is never sent whole), with First/Prev/Next/Last navigation,
filters (user, action, object, free text, date range) and a CSV export of the
current filter.

The tables are created by `fetchconfig-web-dbsetup.pl` on a fresh install, or
added to an existing database with the idempotent, PostgreSQL 8.2-compatible
`fetchconfig-web-dbupdate-1.51.sql` (also folded into `fetchconfig-web-dbupdate-1.50.sql`).

#### Show fetchconfig-web.cfg

Read-only view of `/etc/fetchconfig-web.cfg` (`?action=tool_show_cfg`, admin
only) as a table with the columns **Status | Option | Value | Default |
Range**. The keys are listed in file order, grouped by the file's
`# --- <title> ---` comment lines (a lighter header-coloured row per group;
other comments and blank lines are skipped). The file is parsed exactly like
the application reads it: the first `=` splits key and value, both are
trimmed, one pair of surrounding quotes is stripped, and the last occurrence
of a key wins. After the file's keys, a final group *Not in config file*
lists every known key that is absent, in gray, with its default.

Status:

- `valid` -- a known key whose value matches the range shown;
- `invalid` (red) -- an unknown key (ignored by the application), an obsolete
  key (`REPOSITORY`), a value outside the range (e.g. `HTTPS_ENABLED = yes`,
  where the application silently uses the default), or an earlier duplicate
  ("overridden by line N"); the reason is shown under the status;
- `nonexistent` (gray) -- not in the file; the default applies.

The Default column is always gray. `DBpass`, and any unknown key that looks
like a password (e.g. a mistyped `DBpasswd`), is shown as `****`; a malformed
line containing "pass" is not shown at all. A config file with an invalid
integer, an invalid URL path or a missing required key never gets this far --
the application then shows the configuration error on the login page instead.
The key list, defaults and ranges come from one registry in the script
(`@CFG_KEYS`); a test keeps it in sync with what `read_config()` reads.

#### Disk space

The Tools menu has a **Disk space** tool (`?action=tool_diskspace`, admin only,
read-only) showing free space for the repository directories (every distinct
per-device/default `repository=`, resolved through the allow-list) and the `report_dir`, **grouped by filesystem** -- one table per
filesystem, titled "Filesystem 1", "Filesystem 2", and so on. Because every
directory in a table is on the same filesystem, the free/total/use% figures are
read once and shown on the first directory (in black) and repeated in gray on the
rest; "unknown" is shown if a filesystem's figures cannot be read, and
directories that do not exist are listed under an "Unavailable" table.
A **Source** column marks each directory as `configured` (in use: a
device/default `repository=`, or the `report_dir`), `allowed`
(in the `directory:` allow-list -- repository and report kinds -- but not in
use), or `allowed and configured` (both). All `$aliases` are expanded to their
real path, so an aliased value and its allow-list entry are the same directory.
Grouping is by device id (`st_dev`); no device/LV name is shown, since it is not
portable or useful across AIX/Linux. Free space comes from the optional
`Filesys::Df` module, loaded lazily; if it is not installed the tool shows an
install hint instead (the rest of the application is unaffected).

#### Device debug logs

When a device carries `debug=on`, fetchconfig writes a full session transcript
to `<repository>/<device-id>.debug` (mode 0600, rewritten on every run).
fetchconfig-web can show, download and delete those files.

**Permissions.** Viewing needs the per-user **`read_debug`** right (*View
device debug logs* in the user editor); administrators have it implicitly.
**Downloading and deleting are administrator-only.** Unlike the other
per-user rights, `read_debug` is **not** implied by being site-unrestricted:
a debug log can contain the device password in clear text, so it has to be
granted explicitly. A holder sees only the devices their site access already
allows.

**Where the buttons are.** The *Device backup status* page grows a **Debug**
column -- header `Debug [admin] [view debug]` -- shown to administrators and
`read_debug` holders, with a **View** button per device, greyed out when the
device has no debug log. Tools -> **Device debug logs** (administrators only)
lists every device that currently has a log, with its size and timestamp, and
offers **View | Download | Delete** per device plus **Delete all debug logs**.
The viewer itself carries **Download** and **Delete** for administrators, and
returns to whichever page it was opened from.

The buttons key on the file being there, not on the `debug` option: a device
switched back to `debug=off` keeps the log written while it was on, and that
stale file is exactly the one worth looking at and removing.

**What the viewer shows.** A `.debug` file holds ssh client stderr
(`debug1: ...`) and a `Net::Telnet` `dump_log` hex dump:

```
< 0x00000: 0d 0d 0a 00  2a 2a 2a 2a  2a 2a 2a 2a  2a 2a 2a 2a  ....************
> 0x00000: ff fc 18                                            ÿü.
```

`<` is read **from** the device, `>` is written **to** it. Since that single
character is the thing you are actually looking for, the viewer carries it
three ways: a **SEND** / **RECV** badge at the start of the line, a background
tint across the whole line, and a rule where the direction turns, so a
request/response exchange reads as blocks rather than as a wall of hex. The
offset is muted and the hex bytes are de-emphasised in favour of the ASCII
gutter, which is what an operator reads; telnet IAC (`ff`) and CR/LF/NUL
padding are tinted so protocol noise is separable from payload.

Three view buttons:

- **Hex** -- the dump as above, highlighted.
- **Hex, no highlighting** -- the file as it is on disk.
- **Transcript** -- the bytes reassembled per direction into a readable
  conversation, with telnet negotiation dropped. This is usually the view you
  want: some models type the login one character per write, and the dump log
  records every write separately, so a five-character username becomes five
  full-width hex lines carrying one byte each.

**SSH log hidden** / **SSH log shown** controls the ssh client's own output
(`debug1: ...` and the rest of its stderr, which fetchconfig points at the same
file). It is **hidden by default**: on an ssh device it is the bulk of the
file and none of it is device traffic.

This is safe by construction rather than by pattern-matching ssh's wording. A
`.debug` file can only contain three things: fetchconfig's `#` markers, the
`Net::Telnet` `dump_log` hex lines, and the ssh client's stderr. Device bytes
reach the file *only* as hex dump lines -- `input_log` is never attached --
so "ssh output" is defined as **everything that is neither a hex line nor a
`#` marker**. Hiding it therefore cannot hide a byte of the session, whatever
the OpenSSH version, log level or locale prints: `Warning:`, `Authenticated
to`, `Transferred:` and `Bytes per second:` need no patterns of their own. The
`#` markers always stay visible, so the structure of the session still reads
with the ssh log off -- and `# [secret sent - not logged]` can never be hidden
by a display control.

**Sent only** / **Received only** filter the hex and transcript views in the
browser, with no round trip. **Copy** returns the file as shown, with the
original `<` and `>` intact -- the SEND/RECV badges are CSS generated content
and are not part of the copied text. (Line endings are normalised to LF; a
real `.debug` file is CRLF, because fetchconfig's ssh client writes its stderr
through a pty.)

**Size limits.** A log under 2 MB is displayed in full. Between 2 MB and
16 MB only the first 1 MB and the last 1 MB are shown, with

```
----- content cut because of a 2 MB viewing size limit -----
```

between them -- in bold red, and never hidden by any of the filters, so the
fact that content is missing cannot be filtered away. Chunks are cut on line
boundaries, so a half hex-dump line is never rendered (the parser is
positional and would slice it at the wrong column). Over 16 MB the log is
neither displayed nor downloaded; it can still be deleted. The viewer
therefore never renders more than 2 MB of source whatever the file size.

##### File permissions

fetchconfig runs as `root` from cron and creates `<device-id>.debug` mode
`0600`, owned by `root` -- correctly, since the file can contain device
credentials. The web-server user therefore **cannot open it**, and cannot
delete it either: `unlink` needs write permission on the root-owned
*repository directory*, not on the file. `stat` still succeeds (it only needs
`+x` on the directory), so without help the file is visible but unusable.

Set **`TEMPLATE_HELPER`** in `fetchconfig-web.cfg` and the viewer reads and
deletes through that helper instead. It is the same privileged helper the
template editor already uses, so **no new sudoers rule is required** -- an
existing installation only needs the helper itself redeployed (v1.4 or newer):

```
<webuser> ALL=(root) NOPASSWD: /usr/local/fetchconfig/fetchconfig-web-install-template.pl
```

The helper hardens the two new subcommands exactly like the template ones: the
path must be absolute, must not contain `..`, must end in `.debug`, and must be
a plain regular file -- never a symbolic or hard link. `read-debug` writes
nothing but the file to stdout (errors go to stderr) and takes an optional byte
offset, so a huge log is not pulled through the pipe in full just to show its
tail.

Without `TEMPLATE_HELPER` the buttons still appear -- the file is there -- but
say what is wrong instead of failing generically. The alternative is to make
the repository readable, and writable for deletion, by the web-server user.

> **These files can contain device credentials.** A debug log is a complete
> session transcript. fetchconfig keeps passwords out of it by suspending the
> session log around password sends (`Abstract::print_secret()`), leaving
> `# [secret sent - not logged]` behind; a model that does not do this writes
> the password in clear text. fetchconfig-web **cannot** mask it: secret
> masking matches `key=value` shapes, while a password in a hex dump exists
> both as hex bytes and in the ASCII gutter, split across 16-byte boundaries.
> The controls are the admin-only gate and fetchconfig doing the right thing
> in the model -- and a fetchconfig-web admin is not necessarily someone
> entitled to device credentials. Every view and every delete is audited.
>
> **Delete all debug logs** is the remediation tool for this: a leaked log is
> only overwritten on that device's next run, which for a decommissioned or
> failing device may never come. After rotating a password that may appear in
> a log, purge the logs.

#### Upload report logo

The Tools menu has an **Upload report logo** tool (`?action=tool_logo`, admin
only) for managing the logo images used by `report_logo`. It lists the images
already in the report directory (the `email:` line's `report_dir`) with a
**Delete** button, and an upload form. Because the report directory is not
web-served, each preview is embedded inline (base64 data: URI), so it renders
without the web server accessing that directory. An upload is accepted only if it is
<=100 KB and its content is really a PNG, JPEG or GIF (the magic bytes are
checked, independent of the extension); the file is saved into the report
directory under its given name (kept verbatim -- filenames are case-sensitive
on Unix/Linux). The suggested logo size is 250x50 px; dimensions are not
enforced. The report directory must be writable by the web-server user (it is
where reports are written, so normally it already is). In the device-table
editor the `report_logo` option then offers these files as a drop-down (the
first 25, with a warning if there are more).

#### Templates

The menu has a **Templates** tool with a **Show templates**
button that opens a list of the generic-model templates on its own page
(`?action=view_templates`, admin only). The list comes from
`fetchconfig.pl -devices=<table> -t`, whose tab-separated output gives the full
path, model and directory of every template (in both the `default` and `device`
sections). If `-t` reports a missing directory (exit 2) or finds no templates
(exit 1) the page shows the fetchconfig output instead of a list. Every template
is listed once, de-duplicated by full path only:
the same template name may legitimately exist in more than one directory (in
the device table a generic model is the combination of `template_dir` and the
template name), so same-named files in different directories appear as separate
rows, each with its full template name (path including the file), size and modification time. The list is sorted
by template name.

Clicking **View** opens a template read-only (`?action=view_template`) in the
same output window as a configuration view, with **template syntax
highlighting** (directives, state keywords, `/regex/` patterns, quoted strings,
and the `->` arrow; `expect` is green, `send`/`done` red, `goto` purple). The `path` parameter is validated against the discovered
template list -- it must contain no `..` and must exactly match a scanned
template path -- so the viewer can never read files outside the template
directories.

Below the template, the viewer draws its **state-machine diagram** -- the same
`stateDiagram-v2` the shipped template HTML docs use. The server parses the
template with fetchconfig's own `fetchconfig::model::GenericTemplateParser`
(loaded by absolute path from `FETCHCONFIG_PATH`, never copied) and emits the
diagram source; the browser renders it with the self-hosted
`<JS_BASE_URL>/mermaid.min.js`, loaded only on this page. The renderer and the
IBM Plex Sans webfont (under `FONT_BASE_URL`, needed so labels fit) ship in the
package's `js/` and `fonts/` directories. If the parser, the renderer, or the
font is missing -- or the template does not parse -- a short note is shown
instead of a diagram (never a stale one).

The **Orig** column classifies each template by its SHA-1 against the manifest
fetchconfig ships. **fetchconfig owns the templates** and delivers an
`integrity.sha1` manifest (a SHA-1 per shipped `*.tmpl`, computed over
LF-normalised content) in the template directory; fetchconfig-web only *reads* it
and never writes it. Each row is one of:

- **Original** -- the hash is listed and matches: a pristine shipped template.
- **Edited** -- the hash is listed but differs: a shipped template modified
  locally. **It will be overwritten on the next fetchconfig update**, so it is
  shown as a warning; copy it (below) to preserve your changes.
- **Custom** -- no hash is available: either the name is not in the manifest, or
  the directory has no `integrity.sha1` at all (for example an additional
  template directory you set up). These are your own templates.

(A row shows **&mdash;** only when the file isn't a plain readable template, e.g.
a symlink or a binary, which the viewer refuses anyway.)

Because a shipped template is replaced on every fetchconfig update, Original and
Edited rows are protected from in-place changes: **Edit** and **Delete** are
disabled and **Rename** is replaced by a green **Copy** button
(`?action=copy_template_form`). Copy creates an editable *custom* template -- the
target name is pre-filled `<name>-cust` (editable; the `.tmpl` extension is always
added) and written into a chosen configured template directory, or the source
template's own directory when none are configured. An existing name, or a shipped
manifest name, is never overwritten; the new file then shows as **Custom** and has
the full Edit/Rename/Delete actions. Custom templates are unaffected and keep
those actions as before.

#### Template editor

Each row in the template list also has an **Edit** link
(`?action=edit_template`, admin only). The editor is a vertical split: the left
**Editor** pane is a plain textarea; the right **Checked version** pane shows
the template with syntax highlighting, refreshed whenever you press **Check
syntax** (so the right pane always reflects the last checked buffer). The
buttons are:

- **Check syntax** -- writes the current buffer to a temporary file and runs
  `fetchconfig.pl --check-template <tmpfile>` (a structural check; no device
  table, no device contact). The result (`ok`, or `NOT ok` with the per-line
  errors) is shown and the right pane is re-highlighted.
- **Save** -- runs the same check first and **refuses to save if it fails**
  (a broken template would break the next scheduled backup). On success the
  file is written and the previous version is kept as `<template>.tmpl.bak`
  (a single backup, overwritten on each save).
- **Revert to last version** -- shown only when a `<template>.tmpl.bak` exists;
  restores that backup over the template. Not itself undoable.
- **Cancel** -- returns to the template list.

**Writing the files.** Template directories are usually owned by the account
fetchconfig runs as and not writable by the web-server user, so saving goes
through a small privileged helper, **`fetchconfig-web-install-template.pl`**
(shipped with this package), run via `sudo -n`. Point the config at it:

```
TEMPLATE_HELPER = /usr/local/fetchconfig/fetchconfig-web-install-template.pl
```

> **Note on write access.** If `TEMPLATE_HELPER` is set, saves and reverts
> go through that sudo helper; if it is empty, the web user must be able to
> write the template directories directly. The helper path is independent of
> `USE_SUDO_FOR_BACKUP_NOW` (which only governs Backup Now), so a template
> write can use sudo even when Backup Now does not, and vice-versa.


and grant the web-server user permission to run just that helper, e.g. via
`visudo`:

```
www ALL=(root) NOPASSWD: /usr/local/fetchconfig/fetchconfig-web-install-template.pl
```

(replace `www` with your web-server user). The helper (v1.7) is invoked as
`install <tmpfile> <target.tmpl>` (back up, then write), `install-new <tmpfile>
<target.tmpl>` (create only if absent -- used by Upload), `revert <target.tmpl>`,
or `delete <target.tmpl>`, and independently enforces that the target is an
**absolute** path, contains **no `..`**, and ends in **`.tmpl`** -- so even a
compromised caller cannot make it touch anything else. The single sudoers entry
(the script path) covers every subcommand. Writing through the helper requires
`USE_SUDO_FOR_BACKUP_NOW = 1`.

If `TEMPLATE_HELPER` is empty (or sudo is disabled), the editor writes the file
**directly**, which only works if the template directory is writable by the
web-server user; otherwise Save reports a clear error. In all cases the web
application also validates the target against the live template list (from `-t`)
and rejects any path containing `..` before doing anything. Only **plain
regular files** are accepted: a `.tmpl` entry that is a symbolic link or a
hard link (link count > 1) is still listed, with a warning, but cannot be
viewed or edited -- a symlink could point outside the template directories,
and a hard link would make a write reach a second name. The helper enforces
the same rule independently.

The check is **structural only** -- fetchconfig verifies the template's grammar,
not that it actually drives your device; always test a changed template against
the real hardware.

The editor toolbar also has a **Help templates** button that opens
`<BASE_URL>/README.template_engine.html` (the template-engine manual) in a
new browser tab. **`BASE_URL`** (default `/`) is the URL base under which the
web-served directory (and the Help-menu documents) is served; put
`README.template_engine.html` in `WEB_DIR`. If the file is not installed the
button simply leads to a 404. A trailing slash (and the bare `/`) is normalised
away so links resolve to `/<file>` rather than a broken `//<file>`.

#### Uploading, renaming and deleting templates

The Templates page also lets an admin add, rename and remove templates (2.05).

- **Upload template** (the button above the list) takes a `.tmpl` file and a
  target directory chosen from the configured template directories (the
  `directory: template` allow-list). The upload is **text only and capped at
  100 KB**; the name must be a safe `<model>.tmpl` (letters, digits, `._-`) --
  the stem is the generic `model=` value. The file is **syntax-checked
  (`--check-template`) before it is installed**, so a template that fails the
  check is never placed live, and an **existing name is never overwritten**
  (the write is atomic: the helper's `install-new`, or a `link()`-based create
  when writing directly). The target directory must be one of the configured
  template directories -- an arbitrary path is refused.
- **Upload HEX capture** (the second button above the list) generates a template
  from a `record-session.pl` `.hex` capture. It asks for the capture file (text
  only, **capped at 1 MB** -- captures can carry large configs), a **template
  name**, a target directory, and a **syntax-highlighting scheme** (`auto`,
  `none`, or a scheme such as `cisco-ios`). The file must be a real capture --
  it has to begin with the `# record-session` banner line, so an unrelated file
  is rejected up front. The capture is handed to
  `<FETCHCONFIG_PATH>/tools/generate_template.pl` (run with `-f <hex> -o <out>`,
  so the template text is read from the output file and never mixed with the
  generator's diagnostics), which emits a **draft** generic-model template. The
  chosen scheme is stamped into the header as `# syntax_style: <scheme>` (`auto`
  adds no line and leaves the scheme to content detection / `GENERIC_SYNTAX`;
  any previous declaration is replaced). From there it is treated exactly like an
  upload: the **generated** template faces the 100 KB budget, is syntax-checked
  before install, an existing name is never overwritten, and the install is the
  same atomic privileged step. **The output is a draft** -- review it (look for
  `# TODO` markers) and test it against the device with the `generic` model.
  The block also offers a **session-recorder download** (`record_session.exe`
  for Windows and the `record_session.py` source) when those files are present in
  `WEB_DIR`; they are served statically and each is shown only when installed (see
  INSTALL). Each download lists its size, date and a **SHA-256**, which the app
  computes and caches in `SESSION_DIR` (keyed by file mtime+size, so it is
  re-hashed only when the file changes).
- **Rename** (per row, between Edit and Download) renames an **unused** template
  within its own directory. The button opens the shared styled popup to ask for
  the new name (prefilled with the current stem); the new name must be a safe
  `<model>.tmpl` (the generic `model=` value), must differ from the current one,
  and **never overwrites** an existing template. A **used** template cannot be
  renamed -- its stem is the `model=` value a device resolves on -- so the button
  is greyed out and the "unused" status is re-checked server-side at rename time.
  The move is atomic (the helper's `rename`, or a direct `rename()` when the dir
  is web-writable) and carries the `.bak` across.
- **Download** (per row, after Rename) sends the template file as a download
  (`?action=download_template`); read-only, so no CSRF. The `path` is validated
  against the discovered template list, so only a known template file is served.
- **Delete** (per row) removes an **unused** template and its `.bak`. A
  **Used** column shows `Yes`/`No`; a template that is the resolved template of
  any generic device (`model=` + `template_dir=`, honouring default-section
  inheritance and `$alias` expansion) is *in use*, its Delete button is greyed
  out, and the delete is re-checked server-side at the moment of deletion. The
  "used" set is computed from the device table once per request and refreshed
  whenever the device-table editor, the bulk editor or a restore rewrites the
  table.

These actions are admin-only, CSRF-protected, audited, and -- like Save/Revert --
use the privileged helper when `TEMPLATE_HELPER` is set, or write directly when
the template directory is web-writable.

### Per-site device access

Users can be limited to **see and edit only the devices for their site(s)**.

**How it works.** A device carries an optional `site=<code>` option in the
device table. Each site code is defined in the database (`sites` table: id,
code, description) and users are assigned one or more codes (`user_sites`). A
device is visible to a user only if its `site=` is one of their codes.

* **Site 0** (code `*`, shown as **"any site" / All sites"**) is the reserved
  sentinel: a user who holds site 0 is **unrestricted** (sees and edits
  everything, the default). The built-in **admin** always has site 0 and cannot
  be limited. A user with `admin_function` is likewise unrestricted.
* A device with **no `site=`** belongs to "any site" (site 0), so it is visible
  **only to unrestricted users**. In the editor an untagged device shows a red
  **"any site"** marker.

**What a site-limited user sees.**

* The **Devices** and **Status** pages list only their devices; **direct URLs**
  to another site's device (view/compare/download a backup, Backup Now) are
  refused.
* **Setup** opens the graphical device editor directly, showing only their
  devices. The **Defaults** tab is **view-only**; there is **no Email/Reporting
  tab**, **no Bulk edit** and **no raw-config view**. **Tools** is
  administrator-only.
* On a device, `site=` is a drop-down of **only the codes the user may assign**;
  a new or copied device must be given one of their codes, and the device-id is
  read-only.
* **Reports**: the report is parsed and only the sections for the user's devices
  are shown. Downloading the full (unfiltered) HTML file requires the per-user
  **"download full report"** right.
* **Unmasked config**: the on-screen config view is **always masked** (secrets
  like `pass=`/`enable=`/`community=` are shown as `***`), for every user and
  model, and carries a header banner so the masked text is never mistaken for a
  working config. Downloading a device config, and the **"Copy unmasked"**
  button, require the per-user **`download_full_config`** right (unrestricted
  users always have it); the unmasked content is fetched server-side and never
  placed in the page DOM. Without the right, the view and its **"Copy"** button
  are masked and there is no Download button. Unmasked copy and download are
  audited. The **Download** button requires selecting which backup to download.

**Saving (merge).** When a site-limited user saves, their edits are **merged
into the full device table on the server**: every device and section they
cannot see is preserved verbatim; only their own device lines are replaced. The
save is refused if it would touch a device outside their sites, assign a site
they do not hold, or create a duplicate device-id.

**Validation.** On load and save, a `site=` value that is not a known code is
reported as a clearly visible error, and device-ids must be unique table-wide.
`fetchconfig.pl` ignores `site=`, so the CLI tool is unaffected.

**Managing sites (admin).** The **User** page has a **Manage sites** link to a
page that adds, edits and deletes site codes. A code can be deleted only if it
is **not assigned to any user**. Editing a code is **atomic**: the `sites` row
is updated and every `site=<old>` in the device table is rewritten to the new
code, so no device is orphaned. Per user, the **Edit sites** button opens a
searchable checklist (scales to ~1000 sites) to assign codes and toggle the
"download full report" right; the User listing shows each user's first 10 codes
with a tooltip listing all.

**Enabling it on an existing install.** Run the bundled
`fetchconfig-web-dbupdate-1.50.sql` once (see
[The user database](#the-user-database)); it creates the `sites` and
`user_sites` tables, adds the `download_full_report` column, seeds site 0, and
**starts every existing user as unrestricted** so nobody is locked out. Then
assign sites per user and tag devices with `site=` as needed.

### User management via the web UI

The **User** menu item (every page's title bar) lets any logged-in user
change their own password, and lets any **admin** (the built-in `admin`
account or any user with `admin_function`) manage other accounts -- all
against the database, no shell access required.

- **Change your password** -- available to everyone. Requires your current
  password (re-checked via `verify_password()` against the stored hash)
  plus a new password typed twice; the new hash is written with `UPDATE`.
- **Add user** / **Delete user** -- shown only to admins, and enforced in
  the request handler itself, not just hidden in the page. Add user asks only
  for username, password and an optional email; the new account is created
  with no special permissions and you are taken straight to its edit page to
  set permissions and site access.
- **User list** -- a slim table: username (a link), email, an Admin yes/no
  indicator, an **Auth** column (`local` or `LDAP`), a **Password** column with
  a **Reset password** button, and a **Tools** column with **Edit**, **Rename**
  and **Delete**. All of a user's settings and permissions are edited on a
  dedicated page reached by clicking the username or **Edit**, rather than
  through a row of inline toggles. Reset password is greyed out for the built-in
  `admin` and for LDAP accounts (whose password lives in the directory); a
  server still linked to a user cannot be deleted.
- **Edit user page** (`?action=user_edit`) -- one grouped form with
  **Return** / **Cancel** / **Save changes**: Identity (email), an
  **Authentication** choice of *local password* or *LDAP* with the server to
  bind against (shown only when `ENABLE_LDAP > 0`; LDAP needs a UPN username and
  is never offered for `admin`), Permissions (Administrator, which supersedes and
  greys out the individual rights -- Edit device table, Download full report,
  Download/copy unmasked config, View device debug logs),
  a read-only **Site access** summary (wrapped to a bounded width) with a
  button to the separate sites editor, and a Reset-password button (greyed for an
  LDAP account). Cancel and Return warn if there are unsaved changes.
- **Rename user** -- moves an account to a new username in one transaction,
  repointing its site assignments, reset tokens, audit history and throttle key.
  Used mainly to turn a short local name into the full UPN an LDAP bind needs.
  `admin` cannot be renamed, and an existing name is refused. Email addresses are
  unique across accounts, so saving an address already held by another user is
  rejected.
- **Saving** -- one `user_save` writes email and all permission fields in a
  single `UPDATE`, and records **one audit line per changed field** (reusing
  the `set_email` / `set_admin_right` / `set_edit_right` /
  `set_download_full_report` / `set_download_full_config` / `set_read_debug`
  action names); an
  unchanged field produces no audit entry. The built-in `admin` account's
  permissions are fixed (only its email is editable there).
- **Reset another user's password** -- the **Reset password** button next to
  each user. Sets a new password *without* the current one; refuses to target
  `admin` itself (admin's own password only changes through "Change your
  password").
- The built-in **`admin`** account can never be deleted and is always a full
  administrator. A user who merely *has* `admin_function` is a full admin but
  an ordinary account: it can be deleted and edited by any admin.
- New/changed passwords must be at least `$MIN_PASSWORD_LENGTH` (8)
  characters -- a web-UI-side check.
- All of these actions redirect back to the User page with a short flash
  message (`?msg=`/`?err=`), so refreshing never resubmits the form.

#### Default-password warning

An account still using the literal password `$DEFAULT_PASSWORD`
(`fetchconfig`) gets a persistent banner after login until it changes to
something else: **"Change the default admin password."** for `admin`, and
**"Do NOT use the application name as password."** for anyone else. The
flag is set at login (recorded as a 4th line in the session file, never in
the cookie) and cleared automatically when the password is changed away
from the default.

### Help menu

The **Help** menu has a fixed shape:

```
Help                                 <- help.html
----------------------------------
fetchconfig-web - additional help    <- section header (scanned)
  <documents from help/fetchconfig-web/>
fetchconfig - additional help        <- section header (scanned)
  <documents from help/fetchconfig/>
----------------------------------
About                                <- same dialog as the title-bar icon
```

**The Help page.** The top **Help** entry reads `help.html` from the help tree
(`<WEB_DIR><HELP_BASE_URL>/help.html`) as an HTML *fragment* -- no
`<html>`/`<head>`/`<body>` tags, just the content -- and drops it straight into
the page's own title bar/nav/footer chrome. A ready-to-use `help.html` is
included. If the file is missing (e.g. before you've deployed it), Help still
works: `fetchconfig-web.cgi` falls back to a built-in description covering the
same features, and names the expected filesystem path so it's obvious where to
put it. Since this content is operator-authored, not user input, it is included
verbatim (not run through `esc()`) -- treat it the same as any other file you
place on the server, i.e. don't let untrusted parties write to it.

**The two "additional help" sections.** Each is built by scanning a
sub-directory of the help tree -- `help/fetchconfig-web/` and `help/fetchconfig/`
-- at render time for `*.html` documents. You curate each menu simply by copying
whichever documents you want exposed into the directory; nothing in the config
lists them individually. Each document's menu label is taken from its
`<title>` element (the first 1 KB of the file is read to find it; a file with no
`<title>` falls back to its file name). Entries are sorted by label and open in
a new browser tab. A section with no `*.html` files (or a missing directory)
shows a muted *"No additional helpfiles available - see INSTALL.md"*; a
directory with more than fifteen `*.html` files is treated as a misconfiguration and
shows a single *"too many help documents in &lt;dir&gt;"* placeholder instead of
a huge menu.

Deploy the help tree alongside the stylesheet, e.g.:

```sh
mkdir -p /www/virtual/fetchconfig/htdocs/css \
         /www/virtual/fetchconfig/htdocs/help/fetchconfig-web \
         /www/virtual/fetchconfig/htdocs/help/fetchconfig
cp fetchconfig-web.css /www/virtual/fetchconfig/htdocs/css/
cp help.html           /www/virtual/fetchconfig/htdocs/help/
# copy whichever documents you want in each menu:
cp README.html INSTALL.html CHANGES.html \
   LICENSE.html LICENSE-ADDITIONS.html PRIVACY.html \
   /www/virtual/fetchconfig/htdocs/help/fetchconfig-web/
cp fetchconfig-documentation.html How-To-add-a-model.html \
   README.generic-model.html README.record-session.html \
   README.template_engine.html \
   /www/virtual/fetchconfig/htdocs/help/fetchconfig/
```

The directories are read-only to the application -- it only lists and links the
files, never writes them -- so they need no special web-server write access.
`WEB_DIR` is read directly from disk with Perl's `open()`/`readdir()`; it is
distinct from the HTTP-visible location, which is `<BASE_URL><HELP_BASE_URL>/...`,
merged by the browser with the site's host name.

**About.** The bottom **About** entry opens the same dialog as the program icon
in the title bar (internal and configured version, copyright, the detected
`fetchconfig.pl` version, the applied DB schema version, and the run mode).

### User-interface conveniences

#### Floating Top / Bottom navigation

Long-scrolling pages -- the device list, Setup, the device-table editor, the
backup content view, and the side-by-side diff -- carry a small pair of
floating **&#9650; Top** / **&#9660; Bottom** buttons (`top_bottom_nav()`),
`position: fixed` in the **bottom-right** corner so they never overlap the
title bar's Log out link. They smooth-scroll to either end of the page (with
a plain-jump fallback for older browsers) and are hidden when printing.

## Part 4 -- Reference

### How `fetchconfig.pl` is invoked

Every interaction with fetchconfig goes through its command-line interface;
the application never reads the repository or the device table's backups
directly. The executable is `<FETCHCONFIG_PATH>/<FETCHCONFIG_BIN>` and is
always invoked in **list form** (`open3()` or, for the two privileged writes,
`exec()` after `fork`) -- never through a shell -- so no argument is subject to
shell interpretation.

Two execution paths exist:

- **Read paths** run as the web-server user through `run_fetchconfig()`, which
  captures stdout and stderr separately via `IO::Select` (no deadlock on large
  output) and returns `(stdout, stderr, exit_status, fork_error)`.
- **Write paths** (Backup now, orphaned-backup delete) run through
  `sudo -n` when `USE_SUDO_FOR_BACKUP_NOW` is set, because the web-server user
  typically cannot write the repository. These use `run_command_capture()`,
  which merges stdout and stderr into one transcript.

`T` below is the configured device table (`-devices=$DEVICE_TABLE`), `DEV` a
validated Device-ID, and `N`/`M` validated backup indices.

| Caller | Command | stdout consumed | Exit codes |
|--------|---------|-----------------|------------|
| `list_backups` | `-devices=T -l DEV` | `index<TAB>size<TAB>path` per backup | `0` = listed; `1` with `no backed up config files found` = treated as "no backups yet" (empty list, not an error); other non-zero = error |
| `get_backup_content` | `-devices=T -g DEV -n N` | raw config bytes of backup `N` (served through unchanged) | `0` = ok; non-zero = error |
| `compare_backups` | `-devices=T -g DEV -n N -m M` | unified diff of backup `N` against older backup `M` (`M > N`) | `0` = identical; `1` = differs; `>1` = error (the underlying diff's code) |
| `device_backup_status` | `-devices=T -z DEV` | `index<TAB>0<TAB>path` for each zero-byte backup | `0` = clean (all non-empty, or none exist); `1` = at least one zero-byte backup found (an expected result, not an error); other = error |
| `device_suffix_status` | `-devices=T -s DEV` | per-file suffix breakdown when inconsistent | `0` = suffixes consistent and match the configured `filename_append_suffix`; `1` = suffixes inconsistent between backups; `2` = consistent but do not match the configured suffix; other = error |
| `run_scan_check('-o')` | `-devices=T -o` | listing of orphaned repository entries | passed through to the transcript |
| `run_scan_delete('-o')` | `[sudo -n] BIN -devices=T -o -D` | listing; stderr logs `rm`/`rmdir` per removed item | passed through to the transcript |
| `run_scan_check('-e')` | `-devices=T -e` | `device`/`day`/`month`<TAB>path per empty directory | `0` = none found; `1` = empty directories found (an expected result, not an error); other = error |
| `run_scan_delete('-e')` | `[sudo -n] BIN -devices=T -e -D` | each listed directory with `deleted` appended, plus a `removed N of M` summary | `0` = success; non-zero = at least one removal failed |
| `run_backup_now` | `[sudo -n] BIN -devices=<tmp>` | full run transcript (stdout+stderr merged) | reported to the user as-is; result state is read from the device's `.status` file |

Notes on specific paths:

- **`-z` and `-s` return `1` for a found condition, not an error.** The
  wrappers classify on the exit code first and cross-check the log text, so a
  found-empties (`-z` = 1) or inconsistent-suffix (`-s` = 1/2) result is
  reported as a normal outcome, while any other non-zero exit becomes an error.
- **Backup now does not use `-devices=T`.** It writes a temporary,
  single-device table (mode 0600) containing all directive lines and that
  device's own line verbatim (no repository is injected), and runs
  `-devices=<tmp>`. The device line is copied verbatim -- `repository=` is
  never appended to it -- because appending onto a line whose last field is
  `pass=...` folded the repository path into the password. The temp table is
  created with `File::Temp` and `UNLINK => 1` so it is removed even if the
  process dies.
- **Compare uses fetchconfig's own diff.** `-g DEV -n N -m M` retrieves and
  diffs entirely inside fetchconfig; the application creates no temp files and
  never touches the repository for a compare.
- **Version detection** does not invoke the CLI. It reads
  `<FETCHCONFIG_PATH>/fetchconfig/Constants.pm` and calls
  `fetchconfig::Constants::version()`, caching the result against that file's
  mtime (see the version banner and footer).

### Supported hash formats

New passwords are written as **bcrypt** (`$2b$`) at `BCRYPT_COST` (12). With
`REQUIRE_BCRYPT=1` (the default) `Crypt::Bcrypt` is **mandatory**: if it cannot be
loaded, the login screen says so and **login is disabled**, rather than writing a
weaker hash. Setting `REQUIRE_BCRYPT=0` re-enables the legacy `$apr1$` (Apache
MD5) fallback for a stack without the module (see `REQUIRE_BCRYPT` under
*Configuration* and the module table under *Requirements*).

Existing `$apr1$` hashes are **upgraded transparently**: when a user with a
legacy hash logs in successfully, the password is re-hashed to bcrypt and stored,
so an installation migrates itself as users sign in. Imported hashes are read back
by `verify_password()`, which accepts:

| Format               | Example prefix | Supported |
|-----------------------|-----------------|-----------|
| bcrypt                | `$2b$` (also `$2a$`/`$2y$`) | Yes -- **what the app writes** when `Crypt::Bcrypt` is present, at cost 12 |
| Apache MD5 (apr1)     | `$apr1$...`      | Yes (pure-Perl, verified against `openssl passwd -apr1`) -- the fallback only when `REQUIRE_BCRYPT=0` and `Crypt::Bcrypt` is absent, and upgraded to bcrypt on next login |
| glibc MD5 crypt       | `$1$...`         | Yes (pure-Perl, same algorithm as apr1) |
| glibc SHA-256/512     | `$5$...` / `$6$...` | Only if the *web server's* system `crypt()` supports it (true on most Linux; not guaranteed on AIX) |
| Traditional DES crypt | 2-char salt      | Yes, via system `crypt()` |
| `{SHA}` (SHA1)         | `{SHA}...`       | **No** -- unsalted, trivially brute-forced; removed in 1.12. Reset such users' passwords via the User page. |

## Security model

The application is a single Perl CGI behind a web server; it holds no
privileges of its own beyond the web-server user's, plus an optional narrow
`sudo` grant for two write operations (see Deployment hardening). The controls
below are grouped by concern.

### Authentication and sessions

- Passwords are verified with a constant-time `secure_compare()` in
  `verify_password()` (not Perl's `eq`), so response timing does not leak how
  many leading hash characters matched. New hashes are **bcrypt** (`$2b$`, cost
  12); with `REQUIRE_BCRYPT=1` (the default) a missing `Crypt::Bcrypt` disables
  login rather than falling back, while `REQUIRE_BCRYPT=0` allows the `$apr1$`
  fallback. Legacy `$apr1$` hashes are re-hashed to bcrypt on the owner's next
  successful login. Also accepted on read: `$1$`, `$5$`/`$6$` and traditional DES `crypt`.
  The unsalted `{SHA}` format is rejected.
- **LDAP accounts** (when `ENABLE_LDAP > 0` and the account is marked LDAP) are
  authenticated by a *verbatim bind* to the account's configured directory server
  instead of the local hash: the stored username is the bind identity (a UPN) and
  the entered password is bound against the server (primary, then secondary on a
  connection failure only). TLS is always CA-verified (`verify => require`, TLS
  1.2+); a blank password is refused before binding (the AD unauthenticated-bind
  trap); plain LDAP is allowed only with `ENABLE_LDAP = 2`. A rejected bind looks
  exactly like a wrong password; a directory that cannot be reached yields a
  distinct "login currently not possible" notice and is **not** counted against
  the throttle. The local `pass_hash` of an LDAP account is a random throwaway and
  is never consulted, never upgraded, and never exposed; the protected `admin`
  account is always local so it cannot be locked out by a directory outage. See
  [LDAP(S) authentication](#ldaps-authentication).
- Sessions are opaque 192-bit tokens from `/dev/urandom`, stored server-side
  in `$SESSION_DIR` (files mode 0600 in a 0700 directory). The session id is
  validated against `^[0-9a-f]{48}$` before use as a filename, so a crafted
  cookie cannot traverse out of `$SESSION_DIR`.
- The session cookie is `HttpOnly` and `SameSite=Lax`, and gains the `Secure`
  flag (with an HSTS response header) when the request is treated as TLS by
  `effective_https()`: `HTTPS_ENABLED` (default **1**), the web server's TLS
  environment (`HTTPS=on` / `REQUEST_SCHEME=https`), or -- only with
  `TRUST_FORWARDED_PROTO=1` -- a reverse proxy's `X-Forwarded-Proto` (see
  Configuration). **Serving fetchconfig-web over HTTPS is strongly recommended:**
  without TLS the session cookie, the login password, and all device
  configuration (including `pass=`/`enable=` secrets shown in Bulk edit and
  backups) travel in clear text on the network. HTTPS itself is terminated by the
  web server (Apache/nginx) or a proxy in front of the CGI, not by this script;
  an HTTP-only deployment must set `HTTPS_ENABLED=0`, or the `Secure` cookie is
  withheld over plain HTTP and login appears to fail.
- `SESSION_TTL` (default 28800 s) is an **idle timeout**: the stored expiry is
  slid forward on every authenticated request, so a session ends `SESSION_TTL`
  after the last activity, not a fixed time after login.
- `SESSION_MAX_LIFETIME` (default 86400 s; `0` disables) is an **absolute cap**:
  a session is force-expired this long after **login** regardless of activity,
  so a captured cookie cannot be kept alive indefinitely by use. The idle slide
  never resets it (login time is stored separately in the session file and left
  unchanged on each request).
- Expired session files are cleaned up **automatically**: expiry is enforced
  lazily on access, but a login also runs a throttled sweep (at most once per
  `SESSION_TTL`) that removes any session file past its idle expiry or its
  absolute cap -- so files left by abandoned cookies (browser closed, machine
  changed) no longer accumulate in `SESSION_DIR`.
- Changing a password **rotates the session**: a user who changes their own
  password gets a fresh session id (and keeps working seamlessly), and **all
  their other sessions are invalidated** -- a captured cookie or a login left
  open elsewhere stops working at once. When an admin **resets another user's**
  password, that user is **signed out everywhere** and must log in with the new
  password (the admin's own session is unaffected; an admin resetting their own
  non-protected account is rotated like a self-change).
- A request whose session has ended (idle timeout, absolute cap, or a password
  change/reset) but still carries a session cookie lands on the login page with
  a clear **"Your session has ended. Please log in again."** notice, rather than
  a blank form.
- Failed logins are **throttled in the database**, not by sleeping. Failures are
  counted per source IP **and** per account (`login_attempts`): once
  `LOGIN_MAX_FAILURES` (5) failures occur inside `LOGIN_WINDOW_SECS` (15 min),
  that key is locked out for `LOGIN_COOLDOWN_SECS` (15 min). Counting both keys
  means a distributed guess against one account and a single host guessing many
  accounts are both caught. A successful login clears the account's counter.
  Admins can review and reset counters under *Tools -> Login failures*.
- The response carries only a small random jitter (50--100 ms), deliberately
  **not** a multi-second sleep: a fixed long delay ties up a web-server worker
  per guess and is itself a denial-of-service lever. The form returns a single
  generic "Invalid username or password" message for an unknown user and a wrong
  password alike, to avoid username enumeration.
- The throttle is application-level and keyed on the IP the web server reports.
  If the app is exposed beyond a trusted network, `fail2ban` on the access log is
  still a reasonable extra layer, and a reverse proxy must pass the real client
  address or every request will share one throttle key.

### Authorization

- Every privileged handler re-checks rights from the database on each request;
  hiding a menu link or form is never the only gate, because the underlying
  `?action=` URLs are directly reachable.
- Admin gates use `user_is_admin()` (the built-in `admin` account, or any user
  whose `admin_function` flag is set). `add_user`, `delete_user`,
  `reset_password`, `set_admin_right`, and `set_edit_right` are admin-only in
  the handler itself. The built-in `admin` account cannot be deleted, cannot
  have its rights toggled, and cannot be targeted by `reset_password`.
- `change_password` only ever targets the current session's own username (never
  a form field), so it cannot be used to change another user's password.
- The "Device table" view and the device-table editor are gated on
  `user_may_edit_table()` (any admin, or a user with the edit-table right).
  Setup exposes the raw device table, which may contain credentials on
  `default:` lines, so it is restricted by design.
- The Tools functions and all their endpoints are gated on `user_may_use_tools()`
  (admins). A valid CSRF token does not bypass any authorization check: the two
  are independent layers.

### Request integrity (CSRF)

- Every state-changing action requires **POST** and a valid per-session CSRF
  token; a GET is refused with `405 Method Not Allowed`, and a missing or
  wrong token with `403 Forbidden`. Read-only actions (device list, backup
  view, compare, Status, User, Help) remain GET-friendly.
- The CSRF token is a second 192-bit random value generated at login and held
  **server-side** as a line in the session file, never in the cookie. It is
  emitted as a hidden `csrf` field in every state-changing form and checked
  with the constant-time `secure_compare()`. Because it lives only in the
  session file and is only ever written into this app's own pages, a
  cross-site attacker can neither read nor guess it.
- "Log out" is a POST form with a token, not a GET link, so it cannot be
  force-triggered cross-site.

### Input validation and injection

- Device ids and usernames are validated with `valid_id()`
  (`^[\w.][\w.\-]*$`: word characters, dots, and dashes, with **no leading
  dash**). Ids are passed to `fetchconfig.pl` as positional arguments, so a
  leading `-` could otherwise be read as an option (e.g. `-D`). Backup
  indices are validated `^\d+$`.
- All external commands are invoked in **list form** via `open3()`/`exec()` --
  never through a shell -- so shell metacharacters in any argument are inert.
  See "How `fetchconfig.pl` is invoked" for the exact argument vectors.
- All database access uses placeholders (`?`), never string interpolation.
- Device-table backup filenames accepted from the browser must match the exact
  `<device_table_name>.YYYY-MM-DD_HHMMSS.bak` pattern (no slashes, no `..`), so
  restore/delete can only ever touch a real backup inside
  `$BACKUP_DEVICE_TABLE`.

### Output and data exposure

- All dynamic output passes through a single `esc()` helper
  (`CGI::escapeHTML` after secret masking), including backup file content, so a
  config containing `<`, `>`, `&`, or `"` cannot break out of the page.
- `esc()` masks credentials before escaping (`mask_secrets()`): any
  `pass...=`, `enable...=`, or `community=` token (case-insensitive key prefix)
  has its value replaced with `?***?` throughout the app's output. The value is
  read up to the next whitespace, **comma, or semicolon**, because
  device-table fields pack several `key=value` pairs into one comma-separated
  field (e.g. `user=admin,pass=X,enable=Y`).
- Masking matters most for **Backup Now**: `fetchconfig.pl`'s debug log echoes
  the device table it loads, including `default:` lines, which would otherwise
  place plaintext passwords on the page. Because masking runs on all output,
  it also covers backup content and diffs. Real device configurations rarely
  use `key=value` credential syntax (Cisco's `enable secret 5 ...` is
  untouched), but a config that legitimately contained a `pass=`/`enable=`
  token would have that value masked there too, and two different masked values
  would look identical in a diff. Restricting masking to the Backup Now
  transcript is a small follow-up change if that ever matters.
- **Masking cannot reach a hex dump.** The device debug log viewer renders
  `Net::Telnet` `dump_log` output, where a password exists as hex bytes *and*
  in the ASCII gutter, split across 16-byte boundaries -- no `key=value`
  pattern matches it. That viewer is therefore gated on admin instead of
  masked, is audited on every view, and relies on fetchconfig suspending its
  session log around password sends. See *Device debug logs*.
- The config file holds the database password in clear text; it must be
  readable only by the web-server user (see Configuration).

### Deployment hardening

- Serve over HTTPS. `HTTPS_ENABLED` is `1` by default (Secure cookie + HSTS);
  an HTTP-only deployment must set `HTTPS_ENABLED=0`. Login posts a plaintext
  password and the session cookie authenticates every request.
- Keep `REQUIRE_BCRYPT=1` (default) and install `Crypt::Bcrypt`, so passwords are
  always bcrypt; a missing module disables login rather than weakening hashes.
- Run the CGI as the web-server user, never root. `chown` the config file to that
  user and `chmod 640` it -- it holds `DBpass` (and possibly `SMTP_PASS`).
- Two operations write where the web-server user typically cannot -- **Backup
  Now** and **orphaned-backup delete** -- and the template editor / debug-log
  reader use a second helper. Both go through `sudo -n`; scope the sudoers entries
  to exactly `fetchconfig.pl` and `fetchconfig-web-install-template.pl`, and keep
  the repository owned by the account fetchconfig runs as.
- `CAPTURE_MAX_BYTES` (default 50 MiB) bounds subprocess output capture.
- See the full **Security hardening checklist** in INSTALL for the complete list.

## Development

The project ships a `Makefile.PL` and a `t/` unit-test suite (using the core
`Test::More`). Generate the Makefile and run the tests the usual way:

```sh
perl Makefile.PL
make test
```

or run the suite directly without generating a Makefile:

```sh
prove -I t/lib t/
```

To regenerate the HTML manual (`README.html`) from this
README, run:

```sh
make doc
```

`make doc` runs `render-doc.py` with the first available Python interpreter
(`python3`, else `python`) and fails with a clear error if neither is
installed.

The suite loads the pure functions out of `fetchconfig-web.cgi` (via the
`t/lib/FCWebTest.pm` helper, which stubs CGI/DBI/DBD::Pg/Algorithm::Diff so the
tests run even where those modules aren't installed) and checks: the scripts
compile; `version_cmp` and the minimum-fetchconfig-version gate; the backup
filename parsers (`parse_backup_timestamp`, `backup_compact_stamp`,
`backup_name_suffix`); secret masking and HTML/JSON escaping (`mask_secrets`,
`esc`, `json_string`); `valid_id`; the whole model-option catalog (mandatory
vs. optional per model, the generic template model, the audited options); the
template listing and the generic-model validation rule; and the
syntax-highlighter safety invariant (highlighting only adds markup).

**`make install` intentionally does nothing** -- fetchconfig-web is not a
CPAN-style module; it is deployed by copying files into your web server as
described under "Deploying" above (and the fonts/images and database-setup
steps in the surrounding sections). Running `make install` just prints a
reminder to that effect.

## License

fetchconfig-web -- Web interface for the fetchconfig network configuration tool.
Copyright (C) 2026 Rainer Tammer.

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT
ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full license text is in the `LICENSE` file shipped with this project, and
at <https://www.gnu.org/licenses/gpl-3.0.html>.
