# ERPNext v16 + Frappe HR — Installation Guide for RHEL-based Linux (Rocky Linux / CentOS Stream)

**Target stack:** Frappe/ERPNext v16, Python 3.14, MariaDB 11.8, Node.js 24, Valkey (Redis-compatible), nginx, supervisor
**Tested on:** Rocky Linux 10 (Google Cloud)
**Also applies to:** Rocky Linux 8/9, CentOS Stream 9/10, AlmaLinux — see the callout boxes for version-specific differences

> This guide reflects a real deploy end-to-end, including every mistake and fix hit along the way — package-name conflicts, modularity differences between Rocky 8 and 10, Redis/Valkey binary naming, SELinux, and a real upstream bug in bench's own automation. Following it top-to-bottom on a clean box should not reproduce any of those.

---

## 0. Prerequisites

| Component | Version required (v16) |
|---|---|
| OS | Rocky Linux 8/9/10, CentOS Stream 9/10, or AlmaLinux equivalent |
| Python | **3.14.x** (installed via `uv`, not the OS package manager) |
| MariaDB | 11.8+ (official MariaDB repo, not the OS's bundled version) |
| Node.js | 24+ (via `nvm`) |
| Redis-compatible | Valkey (Rocky's native Redis replacement) |
| Yarn | 1.22+ |

Minimum server size: 2 vCPU / 4 GB RAM for testing; 4 vCPU / 8 GB RAM+ for production.

> **Version note:** Rocky Linux 10 dropped DNF's old "modularity" system almost entirely — Valkey installs as a plain AppStream package with no module commands needed. On Rocky 8/9, Valkey may only be available via the Remi repository as a module stream (`dnf module enable valkey:remi-8.1` or similar) — if `dnf install valkey` fails with "no package available," check `dnf search valkey` and enable the Remi repo (`dnf install https://rpms.remirepo.net/enterprise/remi-release-<ver>.rpm`) first.

---

## 1. Update the System
```bash
sudo dnf update -y
```

## 2. Create a Dedicated User
```bash
sudo useradd -m -s /bin/bash frappe
sudo passwd frappe
sudo usermod -aG wheel frappe
su - frappe
cd ~
```
RHEL-family uses the `wheel` group for sudo access, not Debian/Ubuntu's `sudo` group. All remaining steps run as this `frappe` user unless marked otherwise.

## 3. Install System Dependencies

Rocky's own AppStream repo ships an older MariaDB (10.3–10.11 depending on release) — too old for Frappe v16, which needs 11.8+. The official MariaDB repo must be added **before** installing any MariaDB package, and EPEL is needed for `certbot`.

```bash
sudo dnf install -y epel-release

curl -LsSO https://downloads.mariadb.com/MariaDB/mariadb_repo_setup
chmod +x mariadb_repo_setup
sudo ./mariadb_repo_setup --mariadb-server-version="mariadb-11.8"

sudo dnf makecache

sudo dnf install -y \
    certbot \
    python3-certbot-nginx \
    nginx \
    git \
    wget \
    valkey \
    MariaDB-server \
    MariaDB-devel \
    MariaDB-client \
    pkgconf-pkg-config \
    gcc \
    gcc-c++ \
    make

sudo systemctl enable --now mariadb
sudo systemctl enable --now valkey
sudo systemctl enable --now nginx
```

> **Critical — package name case matters.** The official MariaDB repo's packages are `MariaDB-server`/`MariaDB-devel`/`MariaDB-client` (capitalized). Rocky's own AppStream packages are `mariadb-server`/`mariadb-devel` (lowercase). **Never install both** — if Rocky's lowercase packages are already present (e.g. from an earlier attempt or a stray `dnf install mariadb-server`), remove them first or the two will conflict on shared files:
> ```bash
> sudo dnf remove -y mariadb-server mariadb-gssapi-server mariadb-client-utils mariadb mariadb-devel
> ```

> **Why `nginx` needs `enable --now` here:** unlike Debian/Ubuntu, Rocky's `nginx` package does not auto-start or auto-enable itself on install. Skipping this causes a failure much later in Step 12 (`systemctl reload nginx` → "not active, cannot reload").

### Redis/Valkey compatibility symlinks — **required before Step 8**

`bench` (the Frappe CLI) shells out to the literal binary name `redis-server` internally — it does not just need Redis-protocol compatibility, it needs that exact binary name on `PATH`. Since Rocky provides Valkey (not Redis) and there is no `valkey-compat-redis` package available on most Rocky releases, symlink manually:

```bash
sudo ln -s $(which valkey-server) /usr/local/bin/redis-server
sudo ln -s $(which valkey-cli) /usr/local/bin/redis-cli
sudo ln -s $(which valkey-benchmark) /usr/local/bin/redis-benchmark
sudo ln -s $(which valkey-check-rdb) /usr/local/bin/redis-check-rdb
sudo ln -s $(which valkey-check-aof) /usr/local/bin/redis-check-aof

redis-server --version
```
Expect output like `Valkey server v=8.0.9 ...`. `/usr/local/bin` sits ahead of `/usr/bin` on `PATH`, so every later reference to `redis-server`/`redis-cli` — inside `bench`, the Procfile, and the supervisor config in Step 12 — resolves correctly with no further changes.

> **Do this now, not after `bench init` fails.** Doing it upfront avoids a rollback-and-retry cycle: `bench init` calls `redis-server --version` as part of its own setup, and without this symlink it crashes with `redis-server: command not found` partway through, forcing you to roll back and re-run.

### wkhtmltopdf (PDF generation)

No RHEL10/Rocky10-specific `.rpm` build exists upstream — the newest available EL build is for **AlmaLinux 9**, which runs fine on any newer RHEL-family release since it only requires an equal-or-older glibc.

```bash
sudo dnf install -y fontconfig libjpeg-turbo xorg-x11-fonts-75dpi xorg-x11-fonts-Type1 libXext libXrender

wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox-0.12.6.1-3.almalinux9.x86_64.rpm
sudo dnf install -y ./wkhtmltox-0.12.6.1-3.almalinux9.x86_64.rpm
wkhtmltopdf --version
```
Expected: `wkhtmltopdf 0.12.6.1 (with patched qt)`. `dnf install ./<file>.rpm` resolves dependencies directly from Rocky's own repos in one step — no separate `dpkg -i` + `apt -f install` two-step like Debian/Ubuntu.

---

## 4. Configure MariaDB

```bash
sudo mariadb-secure-installation
```
Set a root password when prompted, and accept the secure defaults (remove anonymous users, disallow remote root login, remove test database, reload privileges).

### Fix `root`@`localhost` authentication (required)
MariaDB's `unix_socket` auth plugin only works when the connecting OS user is literally `root`. Since bench runs as `frappe`, switch to real password authentication:

```bash
sudo mysql
```
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourStrongPasswordHere';
FLUSH PRIVILEGES;
EXIT;
```
> Note: `mysql` prints a deprecation notice on newer MariaDB (`use '/usr/bin/mariadb' instead`) — it still works, but consider using `mariadb` directly going forward.

Verify:
```bash
mysql -u root -p
```

### Character set config
> **Path differs from Debian/Ubuntu.** The official MariaDB repo package's config lives at `/etc/my.cnf.d/50-server.cnf`, not `/etc/mysql/my.cnf`. Also, `nano` isn't installed by default — use `vim`, or `sudo dnf install -y nano` first.

```bash
sudo vim /etc/my.cnf.d/50-server.cnf
```
Add under `[mysqld]` (or append a new section):
```ini
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```
Restart:
```bash
sudo systemctl restart mariadb
```

---

## 5. Install Node.js (via nvm) and Yarn
No RHEL-specific changes — `nvm` is a portable shell script.
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 24
node -v   # should print v24.x
npm install -g yarn
```

## 6. Install Python 3.14 via `uv`
Frappe v16 hard-pins `Python>=3.14,<3.15`. `uv` ships prebuilt, self-contained Python builds — **no compiler or `-devel` packages needed**, unlike older guidance that assumed building Python from source.
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv python install 3.14 --default
python3 --version   # must show Python 3.14.x
```

## 7. Install Bench CLI
```bash
uv tool install frappe-bench
bench --version
```
> **Important, applies to all `sudo bench ...` commands later:** `uv tool install` puts `bench` in `~/.local/bin`, on the `frappe` user's `PATH` but **not** on root's `PATH` under `sudo`. Every `sudo bench ...` command uses `sudo env "PATH=$PATH" bench ...` — without this you'll hit `sudo: 'bench' command not found`.

## 8. Initialize Frappe Bench
Only proceed here once the Redis/Valkey symlinks from Step 3 are in place.
```bash
mkdir ~/frappe
cd ~/frappe
bench init --frappe-branch version-16 --python python3.14 frappe-bench
cd frappe-bench
```
Confirm the venv is on the right version:
```bash
source env/bin/activate
python --version   # Python 3.14.x
deactivate
```
> During `bench build` you may see a `Connection to github.com timed out` warning while it tries fetching prebuilt assets, followed by `Cannot connect to redis_cache` warnings. Both are benign here — it falls back to building assets locally, and Redis isn't started yet at this stage (that's Step 10).

---

## 9. Create the Site
```bash
sudo systemctl start valkey
sudo systemctl enable valkey
```
(Already done via `enable --now` in Step 3 — this just confirms it's active.)
```bash
bench new-site erpnext.<yourdomain>
```
- **MySQL root password**: the one set in Step 4
- **Administrator password**: your ERPNext login

## 10. Install ERPNext and Frappe HR
```bash
redis-server config/redis_queue.conf --daemonize yes
redis-server config/redis_cache.conf --daemonize yes
```
`redis-server` here resolves to the `valkey-server` symlink from Step 3 — no changes needed to this command. There's no separate `redis_socketio.conf` in this bench version; `redis_socketio` shares the `redis_cache` instance.

```bash
bench get-app --branch version-16 erpnext
bench --site erpnext.<yourdomain> install-app erpnext

bench get-app --branch version-16 hrms
bench --site erpnext.<yourdomain> install-app hrms
```

Kill the manually-started instances once both apps are installed — production runs its own via supervisor (Step 12):
```bash
sudo pkill -f "redis-server config/redis_queue.conf"
sudo pkill -f "redis-server config/redis_cache.conf"
```

## 11. Enable Scheduler, Disable Maintenance Mode
```bash
bench --site erpnext.<yourdomain> enable-scheduler
bench --site erpnext.<yourdomain> set-maintenance-mode off
```

---

## 12. Production Setup (nginx + supervisor)

### 12a. Put bench's own Python venv on PATH
```bash
export PATH="/home/frappe/.local/share/uv/tools/frappe-bench/bin:$PATH"
echo 'export PATH="/home/frappe/.local/share/uv/tools/frappe-bench/bin:$PATH"' >> ~/.bashrc
```

### 12b. Bootstrap pip and install ansible into bench's own venv
```bash
sudo /home/frappe/.local/share/uv/tools/frappe-bench/bin/python -m ensurepip --upgrade
sudo /home/frappe/.local/share/uv/tools/frappe-bench/bin/python -m pip install ansible
```

### 12c. Patch a known bench/ansible-core incompatibility
Bench 5.31's nginx playbook sets `nginx_vhosts: []` and uses it in a `when:` condition; recent `ansible-core` (2.21.3+) no longer coerces an empty list to boolean and throws `Conditionals must have a boolean result`. This is an upstream bug, not misconfiguration.

```bash
NGINX_DEFAULTS=$(find /home/frappe/.local/share/uv/tools/frappe-bench/lib -name main.yml -path "*nginx/defaults*")
echo "$NGINX_DEFAULTS"
grep -n nginx_vhosts "$NGINX_DEFAULTS"
sudo sed -i 's/^nginx_vhosts: \[\]/nginx_vhosts: false/' "$NGINX_DEFAULTS"
grep -n nginx_vhosts "$NGINX_DEFAULTS"   # confirm it now shows nginx_vhosts: false
```

### 12d. Grant nginx traversal permission + SELinux (RHEL-specific)
On Rocky, nginx runs as the `nginx` user. The `chmod` fix is the same idea as Debian, but SELinux — enforcing by default on RHEL-family — adds a real extra requirement with no Ubuntu equivalent.

```bash
chmod o+x /home/frappe
chmod o+x /home/frappe/frappe
chmod o+x /home/frappe/frappe/frappe-bench

sudo setsebool -P httpd_enable_homedirs 1
sudo setsebool -P httpd_can_network_connect 1
sudo semanage fcontext -a -t httpd_sys_content_t "/home/frappe/frappe/frappe-bench(/.*)?"
sudo restorecon -Rv /home/frappe
```
Without `httpd_enable_homedirs`, you'll get a `403 Forbidden` in Step 12i even with all Unix permissions correct.

### 12e. Pre-install fail2ban (RHEL-specific fix)
Bench's fail2ban role only has install logic for `CentOS` (via `yum`) or `Debian`/`Ubuntu` (via `apt`) — it has **no condition matching `Rocky`**, so on Rocky the install task silently skips, and a later unconditional "Enable fail2ban" task then fails because the service was never installed. Pre-install it manually:
```bash
sudo dnf install -y fail2ban
sudo systemctl enable --now fail2ban
```

### 12f. Run production setup
```bash
sudo env "PATH=$PATH" bench setup production frappe
```
Answer `y` to any overwrite prompts. This installs/configures fail2ban (now pre-installed), nginx, and supervisor in one pass.

> **If `supervisord` was never running before**, the first attempt may fail on `supervisorctl reread`/`reload` with a `FileNotFoundError` against a nonexistent socket. Fix and retry:
> ```bash
> sudo systemctl enable --now supervisord
> sudo env "PATH=$PATH" bench setup production frappe
> ```

A clean run ends with `nginx -t` passing and `systemctl reload nginx` completing without error.

### 12g. Confirm the supervisor symlink landed
> **Path and extension differ from Debian.** Rocky's `supervisor` package (via EPEL) uses `/etc/supervisord.d/` with a `.ini` extension — not Debian's `/etc/supervisor/conf.d/*.conf`. The systemd service is named `supervisord`, not `supervisor`.

```bash
ls -la /etc/supervisord.d/
```
If `frappe-bench.ini` isn't there pointing at `~/frappe/frappe-bench/config/supervisor.conf`:
```bash
sudo ln -sf /home/frappe/frappe/frappe-bench/config/supervisor.conf /etc/supervisord.d/frappe-bench.ini
sudo supervisorctl reread
sudo supervisorctl update
```

### 12h. Verify everything is running
```bash
sudo supervisorctl status
```
Expected — all `RUNNING`:
```
frappe-bench-redis:frappe-bench-redis-cache
frappe-bench-redis:frappe-bench-redis-queue
frappe-bench-web:frappe-bench-frappe-web
frappe-bench-web:frappe-bench-node-socketio
frappe-bench-workers:frappe-bench-frappe-long-worker-0
frappe-bench-workers:frappe-bench-frappe-schedule
frappe-bench-workers:frappe-bench-frappe-short-worker-0
```
If `frappe-bench-redis-*` shows `FATAL`/`BACKOFF` (leftover manual process holding the port from Step 10):
```bash
ps aux | grep redis-server
sudo fuser -k 11000/tcp
sudo fuser -k 13000/tcp
sudo supervisorctl restart frappe-bench-redis:*
sudo supervisorctl restart frappe-bench-web:frappe-bench-node-socketio
```

### 12i. Local smoke test
```bash
curl http://127.0.0.1/
```
Expect the ERPNext login page HTML. A `403 Forbidden` most likely means the SELinux booleans in 12d didn't take.

---

## 13. DNS
At your domain registrar, add an **A record** pointing your subdomain (e.g. `erpnext`) at the server's public IP. Confirm from **your local machine**, not the server:
```bash
curl -I http://erpnext.<yourdomain>/
```
Don't proceed to Step 14 until this returns `200 OK`.

> **Cloud firewall note (GCP/AWS/Azure/etc.):** the server's own firewall (`firewalld`) accepting traffic is not the same as your cloud provider's network firewall allowing it in the first place. On GCP specifically, the default VPC only auto-allows SSH/RDP — you must explicitly enable "Allow HTTP traffic" / "Allow HTTPS traffic" on the instance (or add a firewall rule for TCP 80/443 from `0.0.0.0/0`), or the site will be reachable from the server itself but time out from every external browser. Check `sudo firewall-cmd --list-all` too — if the active zone's `target` is already `ACCEPT` (e.g. the `trusted` zone), `firewalld` was never the actual blocker.

## 14. HTTPS via Let's Encrypt
```bash
cd ~/frappe/frappe-bench
bench config dns_multitenant on
sudo env "PATH=$PATH" bench setup nginx
sudo nginx -t
sudo systemctl reload nginx
sudo env "PATH=$PATH" bench setup lets-encrypt erpnext.<yourdomain>
```
No RHEL-specific differences — this is `certbot`/`python3-certbot-nginx` under the hood, both installed in Step 3.

## 15. Final Verification
```bash
curl -I https://erpnext.<yourdomain>/
```
Or visit the domain in a browser and log in with `Administrator` and the password set in Step 9.

---

## Quick Reference — RHEL-Specific Fixes at a Glance

| Symptom | Cause | Fix |
|---|---|---|
| `dnf install mariadb-server` conflicts with official repo package | Rocky's lowercase `mariadb-*` already installed | Remove lowercase packages first; always install `MariaDB-*` (capitalized) from the official repo |
| `redis-server: command not found` during `bench init` | Rocky ships Valkey, not Redis | Symlink `valkey-*` binaries to `redis-*` names in `/usr/local/bin` **before** `bench init` |
| `ModuleNotFoundError: No module named 'erpnext.hr'` from the biometric sync tool (or similar third-party tools) | Tool defaults to old `erpnext.hr...` API path | Set `ERPNEXT_VERSION` to `14`+ in the tool's config if it uses that as a routing switch |
| `nginx.service is not active, cannot reload` | Rocky's `nginx` package doesn't auto-start on install | `sudo systemctl enable --now nginx` right after installing it |
| `Could not find the requested service fail2ban: host` during `bench setup production` | Bench's fail2ban role has no install path for `Rocky` distribution fact | `sudo dnf install -y fail2ban && sudo systemctl enable --now fail2ban` before running `bench setup production` |
| `supervisorctl reread`/`reload` → `FileNotFoundError` | `supervisord` was never started | `sudo systemctl enable --now supervisord`, then retry |
| `403 Forbidden` from nginx despite correct file permissions | SELinux blocking access to home directory content | `setsebool -P httpd_enable_homedirs 1` + `semanage fcontext` + `restorecon` |
| Site works via `curl` from the server but times out from every external browser | Cloud provider's network firewall (not `firewalld`) blocking inbound 80/443 | Enable HTTP/HTTPS traffic in your cloud console's firewall/security-group settings |
| `Conditionals must have a boolean result` (nginx_vhosts) | ansible-core/bench version mismatch | `sed` patch to `nginx_vhosts: false` in bench's nginx role defaults |
| `sudo: 'bench' command not found` | root's PATH doesn't include `~/.local/bin` | Use `sudo env "PATH=$PATH" bench ...` |

---

## Notes for Ongoing Operations
- **Restart everything after a reboot or config change:**
  ```bash
  sudo supervisorctl restart all
  sudo systemctl reload nginx
  ```
- **View logs:**
  ```bash
  tail -f ~/frappe/frappe-bench/logs/web.error.log
  tail -f ~/frappe/frappe-bench/logs/worker.error.log
  ```
- **Update the site later:**
  ```bash
  cd ~/frappe/frappe-bench
  bench update
  ```
- Frappe HR's app name is `hrms` — there is no separate "frapphr" package.
