# ERPNext v16 + Frappe HR — Production Install Guide
**Target:** Ubuntu 24.04+ on EC2 · Domain: `erpnext.jakir.online`
**Stack:** Frappe/ERPNext v16, Python 3.14, MariaDB 11.8, Node 24, Redis, nginx, supervisor
**Last validated:** August 2026

> This guide reflects a real deploy end-to-end, including every gotcha hit along the way
> (Python version pinning, missing compiler, MariaDB auth plugin, `uv tool install` PATH
> quirks, an ansible-core/bench compatibility bug, redis port conflicts, and a missing
> supervisor symlink). Following it top-to-bottom on a clean box should not reproduce any
> of those — each fix is already baked into the relevant step.

---

## 0. Prerequisites

| Component | Version required (v16) |
|---|---|
| OS | Ubuntu 24.04+ or Debian 13+ |
| Python | **3.14.x exactly** (`>=3.14,<3.15` — hard pin, not a range) |
| MariaDB | 11.8+ |
| Node.js | 24+ |
| Redis | 6+ |
| Yarn | 1.22+ |

Minimum server size: 2 vCPU / 4 GB RAM for testing; 4 vCPU / 8 GB RAM+ for production with real usage.

---

## 1. Update the System
**[Ubuntu Server]**
```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Create a Dedicated User
**[Ubuntu Server]**
```bash
sudo adduser frappe
sudo usermod -aG sudo frappe
su - frappe
cd ~
```
All remaining steps run as this `frappe` user unless marked otherwise.

## 3. Install System Dependencies
**[Ubuntu Server]**
```bash
sudo apt install certbot python3-certbot-nginx git redis-server libmariadb-dev mariadb-server mariadb-client pkg-config build-essential -y
```
> `build-essential` is required — without it, `mysqlclient` (a Python dependency of Frappe) fails to compile with `error: [Errno 2] No such file or directory: 'cc'`. Don't skip it even though older guides omit it.

### wkhtmltopdf (PDF generation)
The `.deb` package depends on `fontconfig`, `libjpeg-turbo8`, and `xfonts-75dpi` — none of
which Ubuntu 24.04 installs by default, so install them explicitly first or `dpkg -i` will
fail with unresolved dependencies.

**[Ubuntu Server]**
```bash
sudo apt install xvfb libfontconfig fontconfig libjpeg-turbo8 xfonts-75dpi -y
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_amd64.deb
sudo dpkg -i wkhtmltox_0.12.6.1-3.jammy_amd64.deb
sudo apt -f install -y
wkhtmltopdf --version
```

## 4. Configure MariaDB (Insecure-Login Fix Included)

Run the standard hardening wizard first:
**[Ubuntu Server]**
```bash
sudo mariadb-secure-installation
```
Set a root password when prompted, and accept the secure defaults (remove anonymous users, disallow remote root login, remove test database, reload privileges).

### Fix `root`@`localhost` authentication (required)
By default, Ubuntu's MariaDB sets `root`@`localhost` to authenticate via the **`unix_socket`** plugin — it ignores passwords entirely and only works when the connecting OS user is literally `root`. Since bench runs as the `frappe` OS user, this must be switched to real password authentication or every `bench new-site` will fail with `Access denied for user 'root'@'localhost'`.

**[Ubuntu Server]**
```bash
sudo mysql
```
Inside the MariaDB prompt:
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourStrongPasswordHere';
FLUSH PRIVILEGES;
EXIT;
```
Replace `YourStrongPasswordHere` with a real password — **you will need this exact password for every `bench new-site` command.**

Verify it worked:
```bash
mysql -u root -p
```
You should land on the `MariaDB [(none)]>` prompt without error. Type `EXIT;` to leave.

### Character set config
**[Ubuntu Server]**
```bash
sudo nano /etc/mysql/my.cnf
```
Add:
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

## 5. Install Node.js (via nvm) and Yarn
**[Ubuntu Server, `frappe` user]**
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 24
node -v   # should print v24.x
npm install -g yarn
```

## 6. Install Python 3.14 via `uv`
Frappe v16 hard-pins `Python>=3.14,<3.15` — not a range you can substitute. Installing an "up to date enough" version like 3.12 will fail during `bench init` with a dependency resolution error.

**[Ubuntu Server, `frappe` user]**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv python install 3.14 --default
python3 --version   # must show Python 3.14.x
```

## 7. Install Bench CLI
**[Ubuntu Server, `frappe` user]**
```bash
uv tool install frappe-bench
bench --version
```

> **Important, applies to all `sudo bench ...` commands later in this guide:**
> `uv tool install` puts `bench` in `~/.local/bin`, which is on the `frappe` user's `PATH`
> but **not** on root's `PATH` under `sudo`. Every `sudo bench ...` command in this guide
> uses `sudo env "PATH=$PATH" bench ...` to forward the current PATH through — without
> this, you'll hit `sudo: 'bench' command not found`.

## 8. Initialize Frappe Bench
**[Ubuntu Server, `frappe` user]**
```bash
mkdir ~/frappe
cd ~/frappe
bench init --frappe-branch version-16 --python python3.14 frappe-bench
cd frappe-bench
```
`--python python3.14` is explicit and required — without it, `bench init` may silently pick up whatever Python version was your `uv` default at some earlier point, not necessarily 3.14.

Confirm the venv is on the right version:
```bash
source env/bin/activate
python --version   # Python 3.14.x
deactivate
```

## 9. Create the Site
**[Ubuntu Server]**
Make sure Redis is running first:
```bash
sudo systemctl start redis-server
sudo systemctl enable redis-server
```
**[Ubuntu Server, inside `~/frappe/frappe-bench`]**
```bash
bench new-site erpnext.jakir.online
```
- **MySQL root password**: the one you set in Step 4
- **Administrator password**: set a strong one — this is your ERPNext login

## 10. Install ERPNext and Frappe HR
Bench's own dev-mode Redis instances (queue + cache) must be running before app install, otherwise `install-app` fails on the `after_install` hook with a redis connection error.

**[Ubuntu Server, inside `~/frappe/frappe-bench`]**
```bash
redis-server config/redis_queue.conf --daemonize yes
redis-server config/redis_cache.conf --daemonize yes
```
> There's no separate `redis_socketio.conf` in this bench version — `redis_socketio` shares the same instance as `redis_cache`. Don't try to start a third one; it doesn't exist.

```bash
bench get-app --branch version-16 erpnext
bench --site erpnext.jakir.online install-app erpnext

bench get-app --branch version-16 hrms
bench --site erpnext.jakir.online install-app hrms
```

Once both are installed, kill these manually-started Redis instances — production will run its own via supervisor (Step 12), and leaving these running causes a port conflict later:
```bash
sudo pkill -f "redis-server config/redis_queue.conf"
sudo pkill -f "redis-server config/redis_cache.conf"
```

## 11. Enable Scheduler, Disable Maintenance Mode
**[Ubuntu Server, inside `~/frappe/frappe-bench`]**
```bash
bench --site erpnext.jakir.online enable-scheduler
bench --site erpnext.jakir.online set-maintenance-mode off
```

## 12. Production Setup (nginx + supervisor)

### 12a. Put the bench-tool's own Python venv on PATH
`bench setup production` needs the `ansible` command-line binary. Because `bench` was installed via `uv tool install`, only its `bin/bench` entrypoint is exposed to your shell — the rest of that same venv's `bin/` folder (where `ansible`, `pip`, etc. live once installed) is not automatically on PATH.

**[Ubuntu Server, `frappe` user]**
```bash
export PATH="/home/frappe/.local/share/uv/tools/frappe-bench/bin:$PATH"
echo 'export PATH="/home/frappe/.local/share/uv/tools/frappe-bench/bin:$PATH"' >> ~/.bashrc
```

### 12b. Bootstrap pip and install ansible into bench's own venv
`uv tool install` environments ship without `pip` by default.

**[Ubuntu Server]**
```bash
sudo /home/frappe/.local/share/uv/tools/frappe-bench/bin/python -m ensurepip --upgrade
sudo /home/frappe/.local/share/uv/tools/frappe-bench/bin/python -m pip install ansible
```

### 12c. Patch a known bench/ansible-core incompatibility
Bench 5.31's nginx playbook sets `nginx_vhosts: []` (an empty list) and later uses it directly in a `when:` condition. Recent `ansible-core` (2.21.3+) no longer coerces an empty list to boolean and throws a hard error instead — `A 'when' expression failed... Conditionals must have a boolean result`. This is a genuine upstream bug, not a misconfiguration on your end.

> **Don't hardcode the Python version in this path.** Bench's own tool-venv Python version
> depends on whichever `uv` default was active *at the moment you ran* `uv tool install
> frappe-bench` in Step 7 — it can land on `python3.12`, `python3.14`, or something else
> entirely depending on install order, even though the venv itself always works correctly.
> Locate the file dynamically instead of assuming a version:

**[Ubuntu Server]**
```bash
NGINX_DEFAULTS=$(find /home/frappe/.local/share/uv/tools/frappe-bench/lib -name main.yml -path "*nginx/defaults*")
echo "$NGINX_DEFAULTS"
grep -n nginx_vhosts "$NGINX_DEFAULTS"
sudo sed -i 's/^nginx_vhosts: \[\]/nginx_vhosts: false/' "$NGINX_DEFAULTS"
grep -n nginx_vhosts "$NGINX_DEFAULTS"   # confirm it now shows nginx_vhosts: false
```

### 12d. Grant nginx traversal permission into your home directory
nginx runs as `www-data`, which needs execute (`x`) permission on every directory in the path to your site's socket/static files — not just the final folder. Ubuntu home directories default to `750` (owner-only), which blocks this.

**[Ubuntu Server]**
```bash
chmod o+x /home/frappe
chmod o+x /home/frappe/frappe
chmod o+x /home/frappe/frappe/frappe-bench
```

### 12e. Run production setup
**[Ubuntu Server, inside `~/frappe/frappe-bench`]**
```bash
sudo env "PATH=$PATH" bench setup production frappe
```
This installs and configures fail2ban, nginx, and supervisor in one pass. Answer `y` if asked to overwrite an existing `nginx.conf`. As its last step it runs its own `nginx -t` and `systemctl reload nginx` — this reload already succeeds as part of the command; you don't need to repeat it.

> **Don't manually re-run `nginx -t` / `systemctl reload nginx` immediately afterward.**
> nginx briefly rewrites its PID file during a reload. Firing a second reload command in
> that same window can catch the file mid-write and fail with `invalid PID number ""` —
> this is a harmless race, not a real problem, and `systemctl status nginx` will still
> show `active (running)` throughout. If you do need to force nginx to pick up a config
> change later, use `sudo systemctl restart nginx` instead of `reload` — a restart fully
> stops and starts the process, so there's no PID-file race to hit.

### 12f. Symlink supervisor's config (always required — do not skip)
In practice, `bench setup production` reliably generates `config/supervisor.conf` but does
**not** symlink it into `/etc/supervisor/conf.d/` on this bench version — confirmed on
multiple separate deploys, not a one-off fluke. Treat this as a mandatory step every time,
not something to check for after the fact.

**[Ubuntu Server]**
```bash
sudo ln -sf /home/frappe/frappe/frappe-bench/config/supervisor.conf /etc/supervisor/conf.d/frappe-bench.conf
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status
```
`-sf` (not just `-s`) so this is safe to re-run even if a broken symlink is already there
from an earlier attempt. If `supervisorctl status` comes back completely empty (not an
error, just no output) after this, also check that `supervisor` itself is running:
```bash
sudo systemctl status supervisor
```

### 12g. Verify everything is running
**[Ubuntu Server]**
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
If `frappe-bench-redis-*` shows `FATAL`/`BACKOFF`, something is already bound to ports `11000`/`13000` (commonly leftover manual redis processes from Step 10):
```bash
ps aux | grep redis-server
sudo fuser -k 11000/tcp
sudo fuser -k 13000/tcp
sudo supervisorctl restart frappe-bench-redis:*
sudo supervisorctl restart frappe-bench-web:frappe-bench-node-socketio
```

### 12h. Local smoke test
**[Ubuntu Server]**
```bash
curl http://127.0.0.1/
```
Expect the ERPNext login page HTML. A `403 Forbidden` means the permissions in 12d weren't applied; a "Sorry! We will be back soon" page means supervisor processes in 12g aren't actually running yet.

## 13. DNS
In your domain registrar's DNS panel (e.g. GoDaddy), add:
- Type: `A`
- Name: `erp` (or your chosen subdomain)
- Value: your server's public IP
- TTL: default

Confirm propagation from **your local machine**, not the server:
```bash
dig erpnext.jakir.online +short
```
Don't proceed to Step 14 until this returns your server's IP.

## 14. HTTPS via Let's Encrypt
Bench's Let's Encrypt command requires DNS multitenancy mode enabled, even for a single site.

**[Ubuntu Server, inside `~/frappe/frappe-bench`]**
```bash
cd ~/frappe/frappe-bench
bench config dns_multitenant on
sudo env "PATH=$PATH" bench setup nginx
sudo nginx -t
sudo systemctl reload nginx
sudo env "PATH=$PATH" bench setup lets-encrypt erpnext.jakir.online
curl http://13.229.122.139
curl -I -H "Host: erpnext.jakir.online" http://127.0.0.1
curl -H "Host: erpnext.jakir.online" http://127.0.0.1/
curl -H "Host: erpnext.jakir.online" http://127.0.0.1/ | head -30
curl https://erpnext.jakir.online/
getent hosts erpnext.jakir.online
curl -v --connect-timeout 10 https://erpnext.jakir.online/
```
## 15. Final Verification
```bash
curl https://erpnext.jakir.online/
```
Or visit `https://erpnext.jakir.online` in a browser and log in with:
- Username: `Administrator`
- Password: the one set during `bench new-site` in Step 9

---

## Quick Reference — Common Fixes

| Symptom | Cause | Fix |
|---|---|---|
| `Access denied for user 'root'@'localhost'` | MariaDB root uses `unix_socket` auth | Step 4: `ALTER USER` to password auth |
| `error: ... No such file or directory: 'cc'` | No compiler for `mysqlclient` build | `sudo apt install build-essential` |
| `dependency problems prevent configuration of wkhtmltox` | `.deb` needs `fontconfig`, `libjpeg-turbo8`, `xfonts-75dpi` — not installed by default | `sudo apt install fontconfig libjpeg-turbo8 xfonts-75dpi -y` then `sudo apt -f install -y` |
| `frappe==16.x depends on Python>=3.14,<3.15` | Wrong Python version in venv | Use `uv python install 3.14 --default` + `bench init --python python3.14` |
| `sudo: 'bench' command not found` | root's PATH doesn't include `~/.local/bin` | Use `sudo env "PATH=$PATH" bench ...` |
| `No module named pip` in bench's tool venv | `uv tool install` ships without pip | `python -m ensurepip --upgrade` on that interpreter |
| `Ansible is needed ... please install it` (after pip install succeeded) | `ansible` binary not on PATH | Add `.../frappe-bench/bin` to PATH |
| `Conditionals must have a boolean result` (nginx_vhosts) | ansible-core/bench version mismatch | `sed` patch in Step 12c |
| `403 Forbidden` from nginx | `www-data` can't traverse `/home/frappe` | `chmod o+x` up the directory chain (Step 12d) |
| "Sorry! We will be back soon" page | supervisor programs not actually running | Check `supervisorctl status`, symlink config if `conf.d/` is empty |
| Redis `FATAL`/`BACKOFF` under supervisor | Leftover manual redis process holding the port | `fuser -k` the port, then `supervisorctl restart` |
| `You cannot setup SSL without DNS Multitenancy` | Let's Encrypt requires this mode | `bench config dns_multitenant on` before retrying |
| `invalid PID number ""` on `systemctl reload nginx` | Reload fired twice in quick succession, caught mid PID-file-rewrite | Harmless race — use `sudo systemctl restart nginx` instead of a second `reload` |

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
- Frappe HR's app name is `hrms` — there is no separate "frapphr" package; `hrms` is the correct one.