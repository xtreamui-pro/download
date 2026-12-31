# Xtream UI Pro — Installation guide (Ubuntu 22.04 / 24.04 / 26.04, Debian 13)

This guide is published at <https://download.xtream-ui.pro> and ships inside every
release package as `README.md`. It explains how to install, upgrade and remove
Xtream UI Pro on a bare Ubuntu or Debian server (VM or bare metal, systemd) with the
scripts in the package, and lists every option they take. Corrections are
welcome at <https://github.com/xtreamui-pro/download>.

**Supported systems.** Ubuntu 22.04, 24.04 and 26.04, and Debian 13. Every release is installed, upgraded and
removed on Ubuntu 24.04 and 26.04 before it is published; on Debian 13 the install, the upgrade, the removal and the
node role were checked by hand. On any other system `install.sh` prints one warning and goes on with the steps of
the closest of the two.

**What the package holds**

| File | Purpose |
| --- | --- |
| `dashboard` | admin panel (port 8083) |
| `api` | subscriber API: Xtream Codes, MAG / Stalker portal, Enigma2, playlists, playback links, web player, Swagger (port 8082) |
| `worker` | background jobs: EPG, catalogue sync, backups, GeoIP, node installs over SSH |
| `seed` | creates / migrates the database schema and the first admin account |
| `serve` | media server: origin on the main server, cache + live fan-out on an edge node (port 8080) |
| `cluster` | edge node agent (enrol, heartbeat, commands); also inside the node package |
| `recording` | ffmpeg recorder with its own web UI (port 8084, optional) |
| `phpimport` | one-shot import of an existing PHP panel (categories, bouquets, groups, packages, users, lines) through its Admin API |
| `install.sh`, `upgrade.sh`, `uninstall.sh`, `reset.sh` | the scripts described below |
| `os/ubuntu.sh`, `os/debian.sh` | the package steps of each system; `install.sh` reads the one of the system it runs on, so keep the `os/` folder beside it |
| `.env.example`, `examples/` | reference environment file and `serve` configurations (main / node) |
| `xtreampro-node-<version>-linux-<arch>.tar.gz` | the node package; `install.sh` copies it to `/opt/xtream/packages`, where the dashboard takes it from to install nodes over SSH |
| `deploy/monitoring/` | Prometheus / Grafana examples for the metrics endpoints |
| `VERSION`, `README.md`, `LICENSE` | the version stamp, this guide and the license of the software |

**What the package does not hold**

- The billing / shop connectors (WHMCS, WooCommerce, Odoo, …). They are published on their own at <https://plugins.xtream-ui.pro> and can be downloaded from the dashboard (Connectors page).

---

## 1. Get the package onto the server

Download **directly on the server** (uploading by hand often corrupts the file).
The current version and its packages are listed at <https://download.xtream-ui.pro>;
every version is kept at <https://github.com/xtreamui-pro/download/releases>.

```sh
TAG=v1.7.0; ARCH=amd64        # TAG = the version to install, as the website shows it; ARCH=arm64 on an ARM machine (uname -m: x86_64 → amd64, aarch64 → arm64)
curl -fLO https://github.com/xtreamui-pro/download/releases/download/$TAG/xtreampro-$TAG-linux-$ARCH.tar.gz
curl -fLO https://github.com/xtreamui-pro/download/releases/download/$TAG/SHA256SUMS
```

Verify and extract:

```sh
sha256sum -c SHA256SUMS --ignore-missing          # must print ": OK"
mkdir -p xtream && tar -xzf xtreampro-$TAG-linux-$ARCH.tar.gz -C xtream
cd xtream && ls
#  api  cluster  dashboard  phpimport  recording  seed  serve  worker  install.sh  upgrade.sh  uninstall.sh  reset.sh  os/
#  .env.example  examples/  deploy/  README.md  LICENSE  VERSION  xtreampro-node-<version>-linux-<arch>.tar.gz
```

Extract **on the server**. Files copied one by one through SFTP from Windows may lose the executable bit; the scripts still install (they `chmod 755` what they need), but run them with `bash ./install.sh` if the shell refuses to start them.

---

## 2. Scenario A — main server (panel + API + origin media)

The machine that runs the dashboard, the subscriber API, the worker and the origin media server. Run every command as root (`sudo`).

### A1. Simplest: reached by IP

```sh
sudo ./install.sh
```

A few minutes later:

| Component | Address |
| --- | --- |
| Dashboard | `http://<ip>:8083` |
| API + Swagger | `http://<ip>:8082/docs/` |
| Web player | `http://<ip>:8082/player/` |
| Media (serve) | `http://<ip>:8080` |

The database password, `JWT_SECRET`, `XTREAM_SECRET`, `CLUSTER_SYNC_TOKEN` and the admin password (`ADMIN_PASSWORD`) are generated randomly and stored in `/etc/xtream/xtream.env`. The admin password is printed **once** at the end of the run.

### A2. Domains, nginx in front, firewall

```sh
sudo ./install.sh --with-nginx \
  --dashboard-domain dash.example.com \
  --api-domain api.example.com \
  --media-domain media.example.com \
  --with-ufw
```

The script writes one nginx site for the three names and sets `DASHBOARD_URL=http://dash.example.com`, `API_PUBLIC_URL=http://api.example.com` (the host of the `get.php` links the dashboard builds for subscribers), `PLAYBACK_BASE_URL=http://media.example.com` and `CLUSTER_API_URL=http://api.example.com`. Add HTTPS afterwards:

```sh
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d dash.example.com -d api.example.com -d media.example.com
# re-run the installer with the same domain options: it keeps the certificates in the
# nginx site and switches the four public URLs in /etc/xtream/xtream.env to https://
sudo ./install.sh --with-nginx --dashboard-domain dash.example.com --api-domain api.example.com --media-domain media.example.com
```

A new install writes `TRUSTED_PROXIES=127.0.0.1,::1`: only the reverse proxy on this machine (the nginx above) may name the viewer in `X-Forwarded-For`, and it must connect to `127.0.0.1`. When viewers come through a proxy or load balancer on **another machine, or in a container**, name its address, otherwise all its viewers share that one address: repeated wrong passwords of one can then block all of them, and `--with-fail2ban` can ban the proxy itself.

```sh
sudo ./install.sh --trusted-proxies 10.0.0.5      # 127.0.0.1 and ::1 are always kept in the list
```

A name behind Cloudflare is detected and `cloudflare` is added to that default, so the API and the media server see the viewer's real address. Any other list is never edited: the installer only says when `cloudflare` is missing.

Servers installed before this default keep their value. An empty `TRUSTED_PROXIES` believes every private address, so a device on your local network can pass for another viewer; upgrades print a notice and change nothing. To close it, set `TRUSTED_PROXIES=127.0.0.1,::1` (plus the address of each proxy elsewhere) in `/etc/xtream/xtream.env`, do the same for `SERVE_TRUSTED_PROXIES` if the file has it, and restart the `xtream-*` services.

### A3. Edge nodes on other machines later

An enrolled node signs its cache-fill requests with its own key and the origin asks `cmd/api` for the list of valid nodes every minute, so **no** node IP has to be whitelisted. The whitelist only remains for legacy nodes that do not run the `cluster` agent:

```sh
sudo ./install.sh --with-nginx --dashboard-domain … --api-domain … --media-domain … \
  --node-whitelist 203.0.113.10,203.0.113.11
```

To add one after the install, edit the `node_whitelist` array in `/etc/xtream/serve.json` and `sudo systemctl restart xtream-serve`.

### A4. ffmpeg recorder

```sh
sudo ./install.sh --with-recording
```

The `xtream-recording` unit listens on `127.0.0.1:8084`, reachable from this machine only. Add `--recording-public` to let it listen on every interface; with `--with-ufw` that also opens port 8084. On its first start it prints its web account and API token to the journal: `journalctl -u xtream-recording | grep Generated`.

### After the install (required)

1. Sign in to the dashboard as `admin` with the password the installer printed (or `sudo grep ADMIN_PASSWORD /etc/xtream/xtream.env`). The first sign-in opens the **`/setup` wizard** (below), where you set a new password at once. A later seed run (re-install, `upgrade.sh --seed`) never changes an existing account.
2. Dashboard → Settings → `cluster.origin_sync_token` = the value of `CLUSTER_SYNC_TOKEN` in `/etc/xtream/xtream.env` (`sudo grep CLUSTER_SYNC_TOKEN /etc/xtream/xtream.env`).
3. If you ticked the sample lines in the wizard, they are for testing only (their passwords are generated; delete them before going public).
4. Optional: the worker downloads `GeoLite2-ASN.mmdb` and `GeoLite2-Country.mmdb` into `/var/lib/xtream/geoip/` within a minute or two (`journalctl -u xtream-worker | grep geoip`). For MaxMind's own files set `MAXMIND_ACCOUNT_ID` / `MAXMIND_LICENSE_KEY` in the env file, or copy the files there and `sudo systemctl restart xtream-api`.
5. Playback end to end: Dashboard → Tools → Playback check (pick a line and a channel).

### First sign-in: the `/setup` wizard

The installer does not create any channels, movies or packages: a fresh panel starts empty and the first administrator chooses the starting catalogue. The first sign-in as `admin` opens the **`/setup` wizard** (it is shown once; **Skip** is refused while the generated password is still in place). It asks for:

- the server name and time zone, an optional TMDB key and an optional licence key (below);
- a new password for `admin` (required; you are signed out afterwards and sign in again with it);
- the **starting catalogue**, only while the database holds no package, category, stream, movie or bouquet: the generic IPTV catalogue (the default), a starter pack for one of the industries listed on the website, or nothing at all. Ticking *sample lines* also creates a few test lines with generated passwords.

The catalogue is imported in one step together with the other answers. There is no installer option for it: `--no-sample-data` no longer exists. A catalogue you chose in the wizard and have not used yet can be removed from the same page.

### Licence key (optional)

Without a key the panel runs as the **free tier**: 50 active lines and no cluster node, everything else unchanged. Playback is never stopped by a licence. To install with a key (main server only; a node holds no key and is covered by the key of its main server):

```sh
sudo ./install.sh --license-key /root/your.key          # a file holding the XUP1.… key, or the key itself
```

The installer checks the key with the new build first, then writes it to `/etc/xtream/license.key` (`root:xtream`, mode `0640`) and sets `LICENSE_KEY_FILE` in `/etc/xtream/xtream.env`. If this build was made after the key's maintenance ended, the installer stops before writing anything; add `--ignore-license` to install anyway and run as the free tier. You can also paste the key later in Dashboard → Settings → License, or in the `/setup` wizard.

- **Check a key** at any time, offline: `/opt/xtream/bin/dashboard license --check --key /etc/xtream/license.key`. The panel never contacts the project to activate a key or to keep running.
- **A key belongs to one server.** Settings → License shows this machine's fingerprint (`XFP1.…`); `/opt/xtream/bin/dashboard license fingerprint` prints the same. Send it when you order. **A new server needs a new key**: send the new machine's fingerprint and you receive a key for it.
- **Renewal.** The key carries an "updates until" date. Renew from the order page of the website; paste the new key in Settings → License (it replaces the old one) or overwrite `/etc/xtream/license.key` and restart `xtream-dashboard`.

---

## 3. Scenario B — edge node (media server close to the viewers)

A node runs `serve` in node mode (VOD cache + live fan-out) and the `cluster` agent only. No PostgreSQL or Redis.

### B1. What to collect from the main server

| Option | Where it comes from |
| --- | --- |
| `--main-url` | public URL of the origin media server, e.g. `https://media.example.com` |
| `--api-url` | public URL of `cmd/api`, e.g. `https://api.example.com` |
| `--public-url` | URL viewers use to reach this node, e.g. `https://edge1.example.com` (or `http://<node-ip>:8080`) |
| `--enroll-code` | Dashboard → Servers → add a server for the node → Cluster Nodes → **Create enrol code** (`XCE-…`, valid 30 minutes) |

### B2. Install and enrol in one command

```sh
sudo ./install.sh --role node \
  --main-url https://media.example.com \
  --api-url https://api.example.com \
  --public-url https://edge1.example.com \
  --enroll-code XCE-XXXX-XXXX-XXXX-XXXX \
  --with-ufw
```

A node **never receives** `XTREAM_SECRET`: it gets its own secret and private key when it enrols. `--api-url` must be `https://`; add `--allow-insecure` only on a test stack or a private network. A node installed from an old release: run `upgrade.sh` once, it removes `XTREAM_SECRET` from `/etc/xtream/xtream.env` and `secret` from `serve.json`.

### B2b. Install a node or a proxy from the dashboard over SSH

1. The main server needs the node package in `/opt/xtream/packages` (`xtreampro-node-<version>-linux-<arch>.tar.gz`). Every release package carries the one of its own architecture and `install.sh` copies it there; for another CPU run `make package-node GOARCH=arm64` from a source checkout and copy the file over.
2. Dashboard → Servers → **Add Server**: the IP (and **Server URL** when viewers reach the node by another name), and on the SSH tab an account that is root or has password-less `sudo` (for example `ubuntu` on a fresh Ubuntu machine, `debian` on a Debian one). SSH passwords and keys are encrypted at rest; the worker checks the SSH access right after saving.
3. Dashboard → Servers → **Install Load Balancer**: pick the server → **Check SSH** (OS, CPU architecture, sudo, disk, clock drift, port 8080, reachability of `CLUSTER_API_URL`) → **Install**. Each step appears on the page as it runs. A main server installed by IP (plain-http API) has `CLUSTER_ALLOW_INSECURE=1` set for the worker; set it back to `0` once the API has an https name.
4. The same page offers **Upgrade**, **Restart services**, **Enroll again** and **Uninstall**; Servers → **Jobs** lists every job with its steps, commands and output (secrets filtered).
5. **Proxy** (Servers → Proxies → Add Proxy, pick the proxied server): installs nginx on the proxy machine with one site that forwards everything to the hidden server, checks `/healthz` through it and restarts the hidden node so it trusts the proxy's address.

The first SSH connection pins the machine's host key; after an OS re-install use Edit Server → SSH tab → **Reset host key**.

Check: `journalctl -u xtream-cluster-agent -f` must show `config applied`, and Dashboard → Cluster Nodes shows the node as **ok**.

### B3. Install first, enrol later

Leave `--enroll-code` out: the script installs, enables the units but does not start the agent, and prints the enrol command. When you have a code:

```sh
sudo -u xtream /opt/xtream/bin/cluster enroll --state /var/lib/xtream/cluster/cluster.json \
  --main https://api.example.com --code XCE-… --public-url https://edge1.example.com
sudo systemctl start xtream-cluster-agent
```

### When a node is revoked from the dashboard

The agent exits with code 3 and systemd does **not** restart it (`RestartPreventExitStatus=3`). To join again: create a new code, delete `/var/lib/xtream/cluster/cluster.json`, run the enrol command of B3 (or Dashboard → Install Load Balancer → **Enroll again**).

---

## 4. All options

### `install.sh`

| Option | Default | Meaning |
| --- | --- | --- |
| `--role main\|node` | `main` (or the role of an existing install) | Main server or edge node |
| `--bin-dir DIR` | `./build`, or `.` when the binaries sit next to the script | Where the binaries are taken from. Missing binaries on a machine with Go + pnpm trigger `make build` |
| `--with-nginx` | off | Install nginx, write `/etc/nginx/sites-available/xtream.conf`, disable the `default` site |
| `--dashboard-domain HOST`, `--api-domain HOST`, `--media-domain HOST` | empty | One name per service (with `--with-nginx`; any subset) |
| `--playback-base-url URL` | `http://<media-domain>` or `http://<ip>:8080` | URL viewers use for the origin media server, written to the env file |
| `--cluster-api-url URL` | `http://<api-domain>` or `http://<ip>:8082` | URL nodes use for `cmd/api`, written to the env file |
| `--public-ip ADDR` | detected | Public IPv4 address of this machine, used in the default `http://<ip>:…` URLs and for the main server entry. Detection asks `https://ifconfig.me`, then takes the first local address |
| `--node-whitelist LIST` | `127.0.0.1/32` | Comma-separated IPs / CIDRs of legacy nodes allowed on the origin's `/api/sync/*` |
| `--trusted-proxies LIST` | `127.0.0.1,::1` on a new install | Comma-separated IPs / CIDRs (or `private`, `cloudflare`) of reverse proxies on other machines whose `X-Forwarded-For` names the viewer; `127.0.0.1` and `::1` are always added. On an existing install it replaces the list, so repeat `cloudflare` when the server is behind it; without the option the list is kept. On a node it sets `SERVE_TRUSTED_PROXIES`, which the dashboard's SSH jobs rewrite from the main server's list |
| `--with-recording` | off | Enable the `xtream-recording` unit (port 8084, on `127.0.0.1` only) |
| `--recording-public` | off | Let the recorder listen on every interface; with `--with-ufw`, open port 8084 |
| `--with-ufw` | off | Install ufw and open the sshd port(s) in use (read from `sshd -T`, default 22) plus 80/443 (with nginx) or 8080–8083 (without); a node opens 8080 |
| `--with-fail2ban` | off | Install fail2ban with exactly two jails (`/etc/fail2ban/jail.d/xtream.local`): `sshd` (5 failures in 10 minutes, 30-day ban) and `xtream-dashboard` (20 `401` answers from the dashboard in 10 minutes, 1-hour ban). To lift an SSH ban early, run `sudo fail2ban-client set sshd unbanip ADDRESS` from another address or the provider's console. A node gets the `sshd` jail only. `cmd/api` is never blocked |
| `--license-key FILE\|KEY` | none | **Main server**: licence key (an `XUP1.…` key or a file holding one); checked with the new build, then written to `/etc/xtream/license.key`. Without it the panel is the free tier (50 lines, 0 nodes); add a key later in Settings → License. A node refuses it |
| `--ignore-license` | off | Install although this build refuses the checked key (maintenance over, bad signature); the panel runs as the free tier |
| `--skip-seed` | seed runs | Do not run `seed` (binary upgrade without touching the schema) |
| `--with-demo` | off | Also create the public showcase accounts, the demo line and the sample catalogue. The showcase passwords and API keys are public: never use it on a public server |
| `--no-tuning` | tuning on | Skip `sysctl.d/90-xtream.conf`, `limits.d/90-xtream.conf` and the PostgreSQL / Redis tuning |
| `--pg-version N` | `18` | PostgreSQL major version installed from apt.postgresql.org |
| `--main-url URL` | — | **Node**: origin media server to cache-fill from (required) |
| `--api-url URL` | — | **Node**: control plane `cmd/api` (required) |
| `--public-url URL` | — | **Node**: URL viewers use to reach this node (required to enrol) |
| `--enroll-code CODE` | — | **Node**: one-time code from Dashboard → Cluster Nodes; without it, enrol later |
| `--enroll-code-file FILE` | — | **Node**: read the code from FILE and delete the file (keeps the code out of the process list) |
| `--pin sha256/BASE64` | none | **Node**: public-key pin of a certificate in the `--api-url` chain (repeatable); the node enrols, and stays connected, only over a chain that holds one |
| `--allow-insecure` | off | **Node**: enrol although `--api-url` is plain `http://` (test stacks, private networks) |
| `-h`, `--help` | | Print the usage |

`PLAYBACK_BASE_URL`, `CLUSTER_API_URL` and `node_whitelist` are written on the **first** install only; later changes go straight into the files. Secrets are never overwritten. The four public URLs of the env file follow the domain options of each run; a run without domain options leaves them alone.

### `upgrade.sh`

| Option | Meaning |
| --- | --- |
| `--tag vX.Y.Z` | Download this GitHub release (the asset for `uname -m`), `SHA256SUMS` and `SHA256SUMS.sig`; default repository `xtreamui-pro/download` (public, no login), change with `--repo owner/repo` or the env `XTREAM_REPO`; a private repository needs `gh auth login` |
| `--file PKG` | Use a downloaded `.tar.gz` (verified when `SHA256SUMS` sits next to it; a `SHA256SUMS.sig` next to that is checked too) |
| `--dir DIR` | Use an already extracted package folder (default: the folder `upgrade.sh` runs from). Nothing is verified: the package's own script runs |
| `--seed` | Also run `seed` (schema migration + missing defaults; existing accounts are never changed). Default: binaries only |
| `--with-demo` | With `--seed`, on a showcase panel only: keep the public showcase data up to date. Never on a public server |
| `--ignore-license` | Upgrade although there is no key, or the new build refuses it: the new build runs as the free tier. Never installs a modified package |
| `--ignore-signature` | Go on when the signature of the release is missing or cannot be checked. Never overrides a signature that is present and wrong. Not implied by `--yes` or `--ignore-license` |
| `--no-tuning` | Pass `--no-tuning` to `install.sh` |
| `--rollback` | Restore the newest binaries backup from `/opt/xtream/backup` and restart. The database is **not** touched; the newest pre-upgrade dump and the `pg_restore` command are printed |
| `--no-backup` | Upgrade **without** the pre-upgrade database dump. By default the dump is required: when it cannot be taken (no `pg_dump`, a failed dump, too little free space) the upgrade stops before anything is installed. Take a snapshot at your database provider first. A node has no database and takes no dump |
| `--require-backup` | Kept for compatibility: the dump is required by default |
| `--yes`, `-y` | No confirmation prompt |
| `--` | Everything after it is passed to `install.sh` (for example `--with-recording`) |

### `uninstall.sh`

| Option | Meaning |
| --- | --- |
| (none) | Stop and remove the units (and the metrics `metrics.conf` drop-ins of a main server; an override you made with `systemctl edit` stays), binaries, `/usr/local/sbin/xtream-upgrade`, tuning files and the nginx site; `/etc/xtream` is archived to `/root/xtream-config-<timestamp>.tgz` and removed |
| `--purge-data` | Also delete `/var/lib/xtream` and `/var/cache/xtream` (media, recordings, GeoIP, node cache) and the `xtream` user |
| `--drop-db` | Also drop the database `xtreamprodb` and the role `xtream` |
| `--all` | `--purge-data --drop-db` |
| `--yes`, `-y` | No confirmation prompt |

### `reset.sh`

| Option | Meaning |
| --- | --- |
| (none) | Detects the mode: `/etc/xtream/xtream.env` → systemd install; a running `xtream-dashboard` / `xtream-api` container → docker; else development |
| `--mode install\|docker\|dev` | Force the mode |
| `--yes` | Skip the confirmation (typing the database name) |
| `--backup` | Take a `pg_dump` before the reset (already the default except in `dev` mode) |
| `--no-backup` | Skip the `pg_dump` taken before the reset |
| `--keep-redis` | Keep Redis database 0 instead of flushing it |
| `--with-demo` | The seed also creates the public showcase accounts and the demo line |

---

## 5. What the installer creates

| Path | Content |
| --- | --- |
| `/opt/xtream/bin/` | `dashboard api worker seed serve recording` (main) or `serve cluster` (node) |
| `/opt/xtream/packages/` | the node package the dashboard installs nodes from over SSH |
| `/opt/xtream/VERSION` | version stamp (shown at the foot of the dashboard sidebar) |
| `/usr/local/bin/xtream-serve` | symlink to `serve`, for `xtream-serve sign "Film (2024)"` |
| `/etc/xtream/xtream.env` | environment variables and secrets, mode `root:xtream 640` |
| `/etc/xtream/serve.json` | `serve` configuration (main or node) |
| `/etc/xtream/build-pubkey` | the publisher's build public key, root-owned, readable by everyone; `upgrade.sh` checks the signature of a release against it |
| `/usr/local/sbin/xtream-upgrade` | main server: root-owned copy of `upgrade.sh`, the command you upgrade with (section 7) |
| `/var/lib/xtream/cluster/` | node: `cluster.json` (identity) and `node_runtime.json`, written by the agent |
| `/var/lib/xtream/media/` | the media folder (`VOD_MEDIA_ROOT`): `vod/` (films and episodes, section 6), `enigma2/` (screenshots), `archive/` (live catch-up) |
| `/var/lib/xtream/geoip/` | `.mmdb` files |
| `/var/lib/xtream/backups/` | database dumps of the worker schedule, mode 700; the pre-upgrade dumps are in its root-only `preupgrade/` subfolder (the newest 3 are kept) |
| `/var/lib/xtream/recording/` | recorder `config.json` and recordings |
| `/var/cache/xtream/` | node VOD cache |
| `/etc/systemd/system/xtream-*.service` | `xtream-dashboard`, `xtream-api`, `xtream-worker`, `xtream-serve`, `xtream-recording` (main); `xtream-serve`, `xtream-cluster-agent` (node) |
| `/etc/systemd/system/xtream-<unit>.service.d/metrics.conf` | main server, fresh install only: the metrics listener (`/metrics`, `/healthz`, `/readyz`) of each service on `127.0.0.1` only: api 9101, dashboard 9102, worker 9103, serve 9104. A port that is already in use is skipped with a note. An upgrade never creates, changes or removes these files |
| `/etc/nginx/sites-available/xtream.conf` | with `--with-nginx` |
| `/etc/sysctl.d/90-xtream.conf`, `/etc/security/limits.d/90-xtream.conf` | kernel and file-descriptor tuning |
| `/etc/postgresql/<ver>/main/conf.d/90-xtream.conf`, `/etc/redis/xtream.conf` | database and cache tuning sized from the machine's CPU and RAM |
| system user `xtream` | every service runs as this user, never as root |
| database | role `xtream`, database `xtreamprodb`, extensions `uuid-ossp` + `citext` |

The tuning files are rewritten on every run from `nproc` and `MemTotal` (re-run the installer after resizing the VM; `--no-tuning` skips it). PostgreSQL is restarted only when its tuning file changed. On a spinning disk, set `random_page_cost` back to `4` in the conf.d file if queries are slow.

---

## 6. Day-to-day operations

```sh
sudo systemctl status xtream-dashboard xtream-api xtream-worker xtream-serve
sudo journalctl -u xtream-api -f                       # one service
sudo journalctl -u 'xtream-*' --since -1h              # every service, last hour
sudo nano /etc/xtream/xtream.env                       # change the configuration …
sudo systemctl restart xtream-dashboard xtream-api xtream-worker xtream-serve   # … then restart
sudo -u xtream bash -c 'set -a; . /etc/xtream/xtream.env; /opt/xtream/bin/seed'  # migrate / seed again
xtream-serve sign "Film (2024)"                        # a signed /watch link for a test
```

Backups: the worker writes a verified `pg_dump` into `/var/lib/xtream/backups` every 24 hours (`DB_BACKUP_*` in the env file; `DB_BACKUP_ENCRYPTION_KEY` encrypts them, Settings → Backup copies them off-site to S3-compatible storage). By hand: `sudo -u postgres pg_dump -Fc xtreamprodb > xtream-$(date +%F).dump`, plus a tar of `/var/lib/xtream/media` and `/etc/xtream`.

### Films and episodes

A film or an episode plays from a file on the main server or from a web address. The `xtream-worker` service prepares it, with the `ffmpeg` and `ffprobe` that `install.sh` installs, and puts the result in the media folder (`VOD_MEDIA_ROOT`, default `/var/lib/xtream/media`).

**Add files that are on the server.** The services run as the `xtream` user, which must be able to read your folders, and they cannot see `/home` or `/root`. Keep your library outside the media folder. Then add films one by one, or let the **Watch Folders** page scan a folder.

- With **Create symlink** ticked (the default on a new film or episode), the file is linked: nothing is copied, and it keeps its format, subtitles and audio. MP4, M4V, MOV, MKV, TS, AVI, FLV and MPG are played this way.
- A WebM, WMV or Ogg file cannot be linked and shows an error. Untick **Create symlink** and choose a transcode profile that re-encodes.
- With **Create symlink** unticked, the file is copied, or converted by the transcode profile. Web addresses are downloaded, or played directly when **Direct source** is on.
- Your own files are never changed or deleted.

**Choose how a linked file is delivered** in Dashboard → Settings → **VOD delivery**, field **New Films and Episodes**. A watch folder can follow this (**Use default**) or choose for itself.

- **Original file** (default): the file plays as it is. Some browsers, iPhones and TVs cannot play MKV, AVI, FLV or MPG.
- **Optimized MP4**: the item plays from the original at once, and the worker converts it to MP4 (H.264 + AAC) in the background. Viewers move to the MP4 when it is complete, and their links stay the same. A file that is already H.264 and AAC in MP4 is used as it is.

The choice applies to files added from then on. What is already in the library stays as it is.

**Plan for time, CPU and disk.** Converting a two-hour film can take hours, and the MP4 needs space beside the original. By default one file is converted at a time, on a quarter of the processor cores and at low priority. No conversion starts while the media disk has less than 10 % free, and a running one stops when half of that is left. A conversion that cannot end within `VOD_INGEST_TIMEOUT_MINUTES` (default 360) fails; the original keeps playing. Copies and downloads keep 1 GB or 5 % of the disk free, whichever is more.

The same tab sets the encoder, quality, **Max Resolution**, **Parallel Conversions**, **CPU Usage**, **Minimum Free Disk (%)** and **Schedule**, and has a button to pause conversions. What you save there wins over the environment file:

- `VOD_HW_ENCODER` counts only while **Encoder** is **As set on this server**;
- `VOD_INGEST_PARALLEL` (default 2) limits downloads and copies only, never conversions.

When a conversion fails, the original keeps playing, and the film or episode form shows the reason and a **Retry** button.

**What is in the media folder.** New items are written as `vod/movies/<id>.<code>.<ext>` and `vod/episodes/<id>.<code>.<ext>` (a link, a copy or the converted MP4, with its `.srt` subtitle files). Do not rename or add files in `vod/`. To give an item your own subtitle, save it in the media folder as `movies/<id>_0.srt` or `episodes/id/<id>_0.srt`.

**The worker cleans up after itself.** About a day after an item is deleted or its file is replaced, the worker removes the files the panel made for it. This includes an older copy named by the item's id, such as `movies/12.mp4`: do not keep a file of your own under such a name. It removes nothing when the database has no film and no episode, when more than half of the files in `vod/` belong to items the database does not know (alert **Media Clean-up Stopped**), when another panel filled the folder, or when `vod` is a link to another disk (mount the disk at that place instead). Never give a test copy of your panel write access to the production media folder.

**Edge nodes** fetch a film from the main server on first request. A node that does not run v1.7 plays MP4 and MKV only: viewers of a TS, AVI, FLV, MPG or MOV file are sent to the main server until you upgrade it.

### Channel sources on a private network

A media server refuses live channel sources on private addresses (`192.168.x.x`, `10.x.x.x`, …) until you allow them. For a modulator or an encoder on your own network, open Dashboard → Settings → **Private sources** as an administrator:

- the tab lists the network addresses of the main server and of every node. Tick one, and that server may read live channel sources inside its subnet;
- for a device on another network, type its IP address or a range (at most `/16` for IPv4 and `/48` for IPv6);
- the change reaches every media server within about 30 seconds, without a restart. A node must run v1.7 or later to report its addresses and to receive its list.

Loopback, link-local (cloud metadata included) and multicast addresses, and the servers' own addresses, always stay blocked. The list covers live channels only: films, provider and EPG downloads and webhooks keep their own rules.

---

## 7. Upgrading with `upgrade.sh`

`upgrade.sh` is in every release package. It downloads (or takes) the new package, verifies the checksum and the signature, **backs up** the binaries and `/etc/xtream` into `/opt/xtream/backup/<timestamp>/` (the last 3 are kept) and takes a **required** pre-upgrade `pg_dump` (see below), refuses to go on when the env file holds sample or too short secrets, calls `install.sh` with the role read from `/etc/xtream/serve.json` (env, secrets and configuration are kept), then runs a **health check** (dashboard `/healthz`, api `/readyz`, serve `/healthz`). A failure at any step **rolls back** to the previous binaries.

On a main server, upgrade with `xtream-upgrade`: the root-owned copy of `upgrade.sh` that `install.sh` keeps at `/usr/local/sbin/xtream-upgrade`, outside every package. A package's own `upgrade.sh` cannot vouch for itself, so the copy checks the release before any code of the new package runs. A server installed before this copy existed does not have it yet: run `sudo ./upgrade.sh` once from the extracted package, and `install.sh` creates it for the next upgrade. An edge node has no copy (see below).

```sh
sudo xtream-upgrade --tag v1.7.0          # download the package for this CPU from GitHub Releases + SHA256SUMS + SHA256SUMS.sig
sudo xtream-upgrade --file xtreampro-v1.7.0-linux-amd64.tar.gz   # a downloaded package (checked when SHA256SUMS and SHA256SUMS.sig are next to it)
sudo xtream-upgrade --tag v1.7.0 --seed   # with the schema migration (when the release notes say so)
sudo xtream-upgrade --rollback            # back to the newest backup
sudo xtream-upgrade --tag v1.7.0 -- --with-recording   # options after "--" go to install.sh
sudo ./upgrade.sh                         # from the extracted folder of the new package: nothing is verified
```

`sudo ./upgrade.sh` from an extracted package prints that the package's authenticity was not checked. Use it for the first upgrade that creates `xtream-upgrade`, or when you have checked the package yourself.

An edge node has no `xtream-upgrade` and no key to check: run `sudo ./upgrade.sh` from the extracted node package. It detects the `node` role, and no URL or secret has to be given again. Nodes can also be upgraded from the dashboard (Servers → Install Load Balancer → **Upgrade**).

### Upgrading from v1.6 to v1.7

Read the release notes of v1.7, then:

**Before you upgrade**

- If scripts create or edit accounts with the Admin API (`create_user`, `edit_user`): these now apply **Min Password Length** (Settings → Application). A shorter password is refused with `INVALID_REQUEST`. A value above 72 counts as 72.
- On every node, `media_root` in `/etc/xtream/serve.json` is a cache, and files in it are deleted when the disk fills. If you made it a link to your film library, point it at an empty folder first.

**Upgrade**

1. Upgrade the main server: `sudo xtream-upgrade --tag v1.7.0` (use the version the website shows).
2. Upgrade every node: Dashboard → Servers → **Install Load Balancer** → **Upgrade**, or `sudo ./upgrade.sh` from the extracted node package. An edge server without the cluster agent cannot report its version: upgrade it before you add films in the formats listed under *Films and episodes* (section 6).

The upgrade rewrites the service files, and `xtream-worker` now gives way to live channels when the server is busy. Keep your own changes to a service in a `systemctl edit` override, not in the file itself.

**After you upgrade**

- If you use the shipped Prometheus rules, copy the new `deploy/monitoring/alerts.yml` from the package to your Prometheus server.
- If you ever removed a node and set one up again for the same server, renew it at a quiet hour: **Cluster Nodes** → **Revoke**, then enrol it again. Playback on that node stops and has to be started again.
- If people you do not trust could write to a film library the panel links to, follow the steps under *Security* in the release notes.

**Going back to v1.6** (`sudo xtream-upgrade --rollback`): films and episodes ingested with v1.7 do not play there. They play again after the next upgrade to v1.7.

### The signature of a release

Every release carries `SHA256SUMS.sig`, a signature of its checksum file made with the publisher's build key. `install.sh` saves the matching public key in `/etc/xtream/build-pubkey`. With `--tag` or `--file`, the upgrade checks the signature against that key, with `openssl` 3.0 or later (Ubuntu 22.04, 24.04 and 26.04 and Debian 13 have it), **before** the package is extracted, on a private copy of the package. You see "SHA256SUMS is authentic" when it verifies.

| What the upgrade finds | What it does |
| --- | --- |
| A signature that is present and wrong | Refuses, changes nothing, whatever the options. Download the package again from <https://download.xtream-ui.pro> and run `sudo xtream-upgrade --tag <version>` |
| No `SHA256SUMS.sig`, a key this install does not know, or no `openssl` 3.0 | Refuses, changes nothing, unless you add `--ignore-signature`. The `xtream-upgrade` of a server that still runs v1.6 only warns: the installed version decides, not the new one |
| A signature, but no key saved yet in `/etc/xtream/build-pubkey` (an older install) | Warns and goes on; `install.sh` saves the key of this release for the next upgrade |
| A key file that others can write, or that is not a regular file owned by root ("pin not trusted") | Refuses, changes nothing. Find out who changed `/etc/xtream/build-pubkey`, or run `install.sh` again to write it |

### The database dump before an upgrade

On a main server the upgrade writes `xtream-<database>-preupgrade-<UTC time>.dump` into `preupgrade/` under the backup folder (`DB_BACKUP_DIR`, default `/var/lib/xtream/backups`), readable by root only, and checks that the database fits in the free space first. When the dump cannot be taken, the upgrade stops before anything is installed. To upgrade without it, take a snapshot at your database provider and add `--no-backup`.

### Updates and your licence key

Updates are for installs with a valid licence key. On a main server `upgrade.sh` reads the key on the machine (Dashboard → Settings → License; or `LICENSE_KEY`; or `/etc/xtream/license.key`) and checks it offline against the new package before it touches anything. It stops, and changes nothing, when:

- the key does not cover the new release: its "updates until" date is before the day the release was made. Patch releases of the minor version you already run (for example v1.4.x on v1.4) are always accepted;
- there is no key at all.

Nothing is sent to anyone: the download site is a static site, the project runs no licence server, and the panel's own update check sends only its version number. A panel without a valid key keeps running as the free tier (50 active lines, no cluster node); it just does not update by itself. To install a release anyway as the free tier, add `--ignore-license`; to update with full limits again, load a valid key and run `upgrade.sh` again. A package whose binaries were modified is never installed, and `--ignore-license` does not change that: download the package again from <https://download.xtream-ui.pro>. Nodes hold no key and upgrade without this check.

---

## 8. Removing with `uninstall.sh`

```sh
sudo ./uninstall.sh                 # stop + remove the units, metrics drop-ins, binaries, xtream-upgrade, tuning, nginx site; /etc/xtream archived to /root/xtream-config-<timestamp>.tgz
sudo ./uninstall.sh --purge-data    # also /var/lib/xtream, /var/cache/xtream and the xtream user
sudo ./uninstall.sh --drop-db       # also the database xtreamprodb and the role xtream
sudo ./uninstall.sh --all --yes     # everything, no questions
```

By default the media, recordings and the database are **kept**, so a re-install loses nothing, **provided you put the configuration back first**:

```sh
sudo tar -xzpf /root/xtream-config-<timestamp>.tgz -C /    # restores /etc/xtream, then run install.sh
```

Without it, `install.sh` writes a new `/etc/xtream/xtream.env` with new secrets: the admin password it prints does not open the account kept in the database (the old password still does), and the SSH logins, mail and other passwords the panel stored can no longer be read, because they are encrypted with the old `JWT_SECRET`. PostgreSQL, Redis, nginx, ufw and ffmpeg are never removed; certbot certificates stay in `/etc/letsencrypt`; the ufw rules for the 808x ports are removed, 22/80/443 stay.

---

## 9. Secrets and the database reset

### Sample secrets are refused

`dashboard`, `api` and `worker` exit at start when `JWT_SECRET` is unset, a sample value, or shorter than 32 bytes, or when `XTREAM_SECRET`, `CLUSTER_SYNC_TOKEN`, `SYSTEM_API_PASSWORD` or `ADMIN_API_KEY` is set to a sample value (`change-me…`, `mySecret`, `admin`, `password`, …). `upgrade.sh` checks `/etc/xtream/xtream.env` and `serve.json` before touching anything and stops naming the variable. Generate a value with `openssl rand -hex 32` (`CLUSTER_SYNC_TOKEN` must also match `sync_token` in `serve.json` and the setting `cluster.origin_sync_token`). `ALLOW_INSECURE_SECRETS=1` is for local development only.

### Reset the database to its freshly installed state: `reset.sh`

Deletes **all** panel data (users, lines, streams, films, settings, logs) and runs `seed` again (schema, default settings, the `admin` account). Media files on disk are not touched.

```sh
sudo ./reset.sh                  # systemd install: stop the services → pg_dump into /root → drop + recreate the database → seed → start the services
sudo ./reset.sh --yes --no-backup
```

After a reset **every dashboard password is gone**. The seed creates one `admin` account whose password is `ADMIN_PASSWORD` from `/etc/xtream/xtream.env`; when that is empty or a sample value, a random one is generated and printed **once** at the end (and must be changed at the first sign-in). The showcase accounts come back only with `--with-demo`. The script asks you to type the database name to confirm (`--yes` skips it) and flushes Redis database 0 (`--keep-redis` keeps it). To restore a dump: `pg_restore --clean --if-exists -d xtreamprodb <file>.dump`. An edge node has no database, so the script does not apply there.

---

## 10. Common errors

| Message / symptom | Cause | Fix |
| --- | --- | --- |
| `tar: Skipping to next header` / `Exiting with failure status` | corrupt `.tar.gz`: interrupted upload, or an HTML page downloaded instead of the file (link without `-L`, the release page instead of the asset) | `file xtreampro-*.tar.gz` must say `gzip compressed data` and `sha256sum -c SHA256SUMS --ignore-missing` must be `OK`; download again directly on the server (section 1) |
| `run as root` | `sudo` missing | `sudo ./install.sh …` |
| `binaries not found: missing …` | run from a folder without the binaries | `cd` into the extracted folder or pass `--bin-dir DIR` |
| `--main-url is required for --role node` | node options missing | see table B1 |
| `enroll: control plane answered 401 invalid_code` | wrong code, or older than 30 minutes | create a new code in the dashboard |
| `enroll: the control plane URL must be https://` | `--api-url` is `http://` | use `https://`, or `--allow-insecure` on a private network |
| Node answers `502 upstream unavailable` on VOD | the origin refuses the node (not in the enrolled list, or the origin has no `api_url`) | `sudo xtream-cluster doctor --origin https://media.example.com` on the node; check `api_url` in the origin's `serve.json` |
| Cluster Nodes shows **clock drift** / agent logs `clock is … off` | the node's clock is wrong | enable NTP (`timedatectl set-ntp true`); more than 60 s and requests are refused |
| Cluster Nodes shows **not reachable from outside** | the agent heartbeats, but `public_url` does not open from the main server | DNS, firewall, the node's certificate |
| The playback link from Lines → "Play link" returns 404 on the dashboard host | `get.php` is served by `api` (port 8082), not by the dashboard | set `API_PUBLIC_URL` to the API's public URL (the installer does this with `--api-domain`) and restart `xtream-dashboard` |
| `player_api.php` answers `Username or password is invalid` | the account is a panel **user**, not a **line** | create a line (Lines → Add Line) and take the play link from that row |
| `GeoIP … unavailable` in the API log | no `.mmdb` file yet | normal; the worker downloads one, or copy the files into `/var/lib/xtream/geoip` |
| The dashboard logs the proxy's address instead of the client's | nginx on another machine or in a container (the API and dashboard log `proxy headers ignored` with its address) | add the proxy's address to `TRUSTED_PROXIES` in the env file, keep `127.0.0.1,::1` in it, and restart the services |
| `upgrade.sh` stops with `… holds sample, empty or too short secrets` | the env file still carries sample values from an old install | generate new values (section 9) and re-run |

## 11. Reporting a bug

Bugs are reported in public at <https://github.com/xtreamui-pro/download/issues>. You need a GitHub account.

1. Look at the table in section 10 and search the [open and closed issues](https://github.com/xtreamui-pro/download/issues?q=is%3Aissue) first: the answer may already be there.
2. Collect the facts on the server concerned:

   ```sh
   cat /opt/xtream/VERSION                                   # the version you run
   lsb_release -ds; uname -m                                 # operating system and CPU
   sudo journalctl -u xtream-dashboard -n 100 --no-pager     # the log of the service that fails
   ```

   Replace `xtream-dashboard` with `xtream-api`, `xtream-worker`, `xtream-serve`, `xtream-recording`, or `xtream-cluster-agent` on a node. `sudo journalctl -u 'xtream-*' --since -1h --no-pager` shows every service when you do not know which one.
3. **Remove what must stay private** before you paste anything: passwords, the values of `/etc/xtream/xtream.env`, your licence key, line usernames and passwords, playlist links, and any IP address or domain you do not want published. Everything in an issue is public and stays in its history.
4. Open [New issue](https://github.com/xtreamui-pro/download/issues/new/choose) and choose **Bug report**. The form asks for the version, the system, where the problem is, what happened, the exact steps and the output. One problem per issue.

| You want to | Use |
| --- | --- |
| Report something that does not work | [New issue](https://github.com/xtreamui-pro/download/issues/new/choose) → **Bug report** |
| Suggest a feature or a change | [New issue](https://github.com/xtreamui-pro/download/issues/new/choose) → **Feature request** |
| Report a security problem, or ask about your own server, licence or order | the support portal, <https://support.xtream-ui.pro/portal>: never a public issue |
| Fix a step of this guide | a pull request against `INSTALL.md` in the same repository |
