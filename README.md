<div align="center">

# 🖥️ VPS + PM2 + CI/CD
### Production Deployment Guide — General (Non-Dockerized) Setup

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![PM2](https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white)](https://pm2.keymetrics.io/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white)](https://letsencrypt.org/)

<p>A battle-tested, A to Z deployment guide for teams who don't want to Dockerize.<br/>
Straight VPS deploy with PM2 + Nginx + SSL + automated CI/CD via GitHub Actions.</p>

</div>

---

## Table of Contents

- [Project Overview](#-project-overview)
- [The 3-Phase Procedure](#-the-3-phase-procedure)
- [Phase 1 — VPS One-Time Setup](#-phase-1--vps-one-time-setup)
- [Phase 2 — First-Time Manual Deploy](#-phase-2--first-time-manual-deploy)
- [Phase 3 — GitHub Actions CI/CD](#-phase-3--github-actions-cicd)
- [Nginx Domain Convention](#-nginx-domain-convention)
- [Real Issues and Fixes](#-real-issues-and-fixes)
- [Quick Reference](#-quick-reference)
- [Additional Setup](#-additional-setup)

---

## Project Overview

This is the **no-Docker** path — used when the team is comfortable with plain Node.js + PM2 and doesn't want the overhead of Docker images. Same 3-repo shape as the Dockerized guide, just deployed straight onto the VPS filesystem and managed by PM2 instead of containers.

| Repo | Tech | Port | PM2 Process Name |
|---|---|---|---|
| `project-api` | Node.js / Express / NestJS | 5000 | `api` |
| `project-admin` | Next.js Admin Dashboard | 3001 | `admin` |
| `project-client` | Next.js Client Website | 3000 | `client` |

### How Everything Connects

```
Push to main branch
        │
        ▼
GitHub Actions (appleboy/ssh-action)
  └── SSHs into VPS and runs a deploy script
              │
              ▼
            VPS
  ├── git fetch + reset --hard origin/main
  ├── npm install / npm ci
  ├── npm run build (if applicable)
  ├── pm2 restart <app> || pm2 start <app>
  └── Nginx reverse proxies to the app's port
```

### VPS File Structure

```
/root/  (or ~)
├── deploy-server.sh   ← CI/CD deploy script for the API — called by GitHub Actions
├── deploy-client.sh   ← CI/CD deploy script for the client — called by GitHub Actions
└── deploy-admin.sh    ← CI/CD deploy script for admin — called by GitHub Actions

/var/www/
├── api/       ← live API code (git repo, pulled in place)
├── admin/     ← live admin code (git repo, pulled in place)
└── client/    ← live client code (git repo, pulled in place)
```

> **Key Rule:** Unlike the Docker setup, the actual application code *does* live on the VPS here — each folder under `/var/www/` is a real git checkout that gets `git reset --hard origin/main` on every deploy.

---

## The 3-Phase Procedure

```
PHASE 1                    PHASE 2                       PHASE 3
───────────────            ───────────────                ───────────────
VPS One-Time Setup   →     First-Time Manual Deploy  →    GitHub Actions CI/CD

• SSH login                • Clone each repo               • SSH key setup
• apt update/upgrade       • Install deps + build           • GitHub secrets
• Install NVM + Node       • Move into /var/www             • Deploy scripts (VPS)
• Install PM2 + git        • pm2 start + save               • Workflow files (repo)
• Global git config        • Nginx + SSL + Cron             • Auto deploy on push
```

---

## Phase 1 — VPS One-Time Setup

> All commands run **on the VPS**, logged in as `root` (or your deploy user).

### Step 1 — Connect
```bash
ssh username@your_vps_ip
```
> First connection asks you to confirm the fingerprint — type `yes`.

### Step 2 — Update the system
```bash
sudo apt update && sudo apt upgrade -y
```

### Step 3 — Install curl & git
```bash
sudo apt install curl git -y
```

### Step 4 — Install NVM + Node.js
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install --lts
nvm alias default node
```

> **Important:** GitHub Actions' SSH sessions are non-interactive, so `nvm`/`node`/`pm2` won't be found unless the NVM init lines sit at the **top** of `~/.bashrc`. Fix it once with:
```bash
sed -i '/NVM_DIR/d' ~/.bashrc
sed -i '/nvm.sh/d' ~/.bashrc
sed -i '/nvm bash_completion/d' ~/.bashrc
sed -i '1s/^/export NVM_DIR="$HOME\/.nvm"\n[ -s "$NVM_DIR\/nvm.sh" ] \&\& \\. "$NVM_DIR\/nvm.sh"\n[ -s "$NVM_DIR\/bash_completion" ] \&\& \\. "$NVM_DIR\/bash_completion"\n\n/' ~/.bashrc
source ~/.bashrc
```

### Step 5 — Install PM2
```bash
npm install -g pm2
```

### Step 6 — Set global git config
```bash
git config --global pull.rebase false
```

### Step 7 — Verify everything
```bash
node -v && npm -v && pm2 -v
```

---

## Phase 2 — First-Time Manual Deploy

> Do this once per app, before CI/CD exists, to confirm everything actually runs. Repeat the same steps for `api`, `admin`, and `client`.

### Step 1 — Create working folders in root's home
```bash
mkdir -p ~/api ~/admin ~/client
```

### Step 2 — Clone the repo (example: client)
```bash
cd ~/client
git clone https://github-repository-link .
```
> The trailing `.` clones directly into the current folder instead of creating a nested `repo-name/` subfolder.

### Step 3 — Set up environment variables
```bash
nano .env
# paste and fix all required env vars → Ctrl+X → Y → Enter
```

### Step 4 — Install dependencies & build
```bash
npm install
npm run build
```

### Step 5 — Move the app into `/var/www`
```bash
sudo mkdir -p /var/www
cd /var/www
sudo cp -r ~/client ./
cd /var/www/client
```

### Step 6 — Start the app with PM2

```bash
# API (port defined inside .env, no need to pass it again)
pm2 start npm --name "api" -- start

# Client (Next.js)
pm2 start npm --name "client" -- start

# Admin (Next.js — needs an explicit port since it shares the same start script)
pm2 start npm --name "admin" -- start -- -p 3001
```

> Two Next.js apps can't both bind to the default port 3000 — that's why `admin` is explicitly started on `3001`.

### Step 7 — Persist PM2 across reboots
```bash
pm2 save
pm2 startup
# run the command it prints, then pm2 save again
```

### Step 8 — Install & configure Nginx
```bash
sudo apt install nginx -y
sudo nano /etc/nginx/sites-available/appName
```
See [Nginx Domain Convention](#-nginx-domain-convention) below for the exact config block and domain naming.

```bash
sudo ln -s /etc/nginx/sites-available/appName /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl restart nginx
```

### Step 9 — SSL with Certbot
```bash
sudo apt install certbot python3-certbot-nginx -y
certbot --nginx -d your-domain.com -d www.your-domain.com
```
> If Certbot complains about email requirements, use:
> `certbot --nginx -d api.your-domain.com --register-unsafely-without-email`

### Step 10 — Auto-renew SSL with cron
```bash
sudo apt install cron -y
sudo systemctl enable cron && sudo systemctl start cron
crontab -e
```
Add this line:
```
0 3 * * * certbot renew --quiet
```

Repeat Steps 1–10 for `admin` and `api`.

---

## Phase 3 — GitHub Actions CI/CD

> After this phase, every `git push` to `main` automatically pulls, rebuilds, and restarts the app on the VPS.

### Step 1 — Generate an SSH key (on your LOCAL machine, not the VPS)
```bash
ssh-keygen -t ed25519 -C "yourgithubemail@example.com"
cat ~/.ssh/id_ed25519.pub   # public key  → goes on the VPS
cat ~/.ssh/id_ed25519       # private key → goes in GitHub Secrets
```

### Step 2 — Add the public key to the VPS
```bash
nano ~/.ssh/authorized_keys
# paste the public key content → Ctrl+X → Y → Enter
```

### Step 3 — Add GitHub Secrets (repeat for all 3 repos)

Go to: **GitHub repo → Settings → Secrets and variables → Actions → New repository secret**

| Secret | Value |
|---|---|
| `SSH_HOST` | Your VPS IP address |
| `SSH_USER` | `root` (or your deploy user) |
| `SSH_KEY` | Full content of `id_ed25519`, including the BEGIN/END lines |
| `APP_PATH` | e.g. `/var/www/api` |

### Step 4 — Create deploy scripts on the VPS

These live in `~/` (root's home) and are triggered by GitHub Actions on every push to `main`. Pick the variant that matches each app.

<details>
<summary><b>📜 deploy-server.sh — plain JavaScript (Node/Express)</b></summary>

```bash
nano ~/deploy-server.sh
```
```bash
set -e
source ~/.bashrc
cd /var/www/api
git fetch origin main
git reset --hard origin/main
npm install
pm2 restart api || pm2 start index.js --name api
```
</details>

<details>
<summary><b>📜 deploy-server.sh — TypeScript (NestJS/Express)</b></summary>

```bash
nano ~/deploy-server.sh
```
```bash
set -e
source ~/.bashrc
cd /var/www/api
git fetch origin main
git reset --hard origin/main
npm install
npm run build
pm2 restart api || pm2 start dist/server.js --name api
```
</details>

<details>
<summary><b>📜 deploy-client.sh — Next.js</b></summary>

```bash
nano ~/deploy-client.sh
```
```bash
set -e
source ~/.bashrc
cd /var/www/client
git fetch origin main
git reset --hard origin/main
npm ci
npm run build
pm2 restart client || pm2 start npm --name client -- start
```
</details>

<details>
<summary><b>📜 deploy-admin.sh — Next.js (second app, needs its own port)</b></summary>

```bash
nano ~/deploy-admin.sh
```
```bash
set -e
source ~/.bashrc
cd /var/www/admin
git fetch origin main
git reset --hard origin/main
npm ci
npm run build
pm2 restart admin || pm2 start npm --name admin -- start -- -p 3001
```
</details>

<details>
<summary><b>📜 deploy-admin.sh — React / Vite (static build, not PM2)</b></summary>

```bash
nano ~/deploy-admin.sh
```
```bash
set -e
source ~/.bashrc
cd /var/www/client
git fetch origin main
git reset --hard origin/main
npm ci
npm run build
rm -rf /var/www/html/*
cp -r dist/* /var/www/html/
```
</details>

Make all scripts executable:
```bash
chmod +x ~/deploy-server.sh ~/deploy-client.sh ~/deploy-admin.sh
```

> **First deploy tip:** clone with a token over HTTPS so the VPS never has to prompt for credentials:
> ```bash
> cd /var/www
> git clone https://USERNAME:TOKEN@github.com/ORG/REPO.git api
> git clone https://USERNAME:TOKEN@github.com/ORG/REPO.git client
> git clone https://USERNAME:TOKEN@github.com/ORG/REPO.git admin
> ```

### Step 5 — Create the workflow file in each repo

Create `.github/workflows/deploy.yml`:

<details>
<summary><b>⚡ api-repo — deploy-server.yml</b></summary>

```yaml
name: Deploy Server

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: Deploy Server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            bash ~/deploy-server.sh
```
</details>

<details>
<summary><b>⚡ client-repo — deploy-client.yml</b></summary>

```yaml
name: Deploy Website

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: Deploy Website
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            bash ~/deploy-client.sh
```
</details>

<details>
<summary><b>⚡ admin-repo — deploy-admin.yml</b></summary>

```yaml
name: Deploy Admin

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: Deploy Admin
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            bash ~/deploy-admin.sh
```
</details>

Push to `main` and confirm the **Actions** tab shows a green run.

---

## Nginx Domain Convention

Each app gets its own server block in `/etc/nginx/sites-available/`:

```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;

    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Naming convention:**

| App | Domain | Port |
|---|---|---|
| Client (public site) | `your-domain.com` / `www.your-domain.com` | 3000 |
| Admin | `admin.your-domain.com` | 3001 |
| API | `api.your-domain.com` | 5000 (or whatever `.env` defines) |

> `www` is only needed on the public client domain — `admin.your-domain.com` and `api.your-domain.com` don't need a `www` variant.

Enable and reload:
```bash
sudo ln -s /etc/nginx/sites-available/appName /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl restart nginx
```

---

## Real Issues and Fixes

### 1. `pm2`/`node`/`npm` not found during CI/CD deploy

**Symptom:** GitHub Actions SSH step fails with `pm2: command not found`, even though it works fine when SSH'd in manually.

**Cause:** NVM is only loaded for *interactive* shells. GitHub Actions' `appleboy/ssh-action` runs a non-interactive shell, so `~/.bashrc`'s NVM block needs to load unconditionally, and every deploy script needs to `source ~/.bashrc` at the top.

**Fix:** Move the NVM init lines to the very top of `~/.bashrc` (see [Phase 1, Step 4](#step-4--install-nvm--nodejs)) and always start deploy scripts with:
```bash
set -e
source ~/.bashrc
```

---

### 2. Two Next.js apps competing for port 3000

**Symptom:** Admin dashboard silently binds to the same port as the client, or fails to start.

**Cause:** `next start` defaults to port 3000 with no way to set it via `.env`.

**Fix:** Pass the port explicitly through PM2's extra args:
```bash
pm2 start npm --name "admin" -- start -- -p 3001
```

---

### 3. Certbot fails without an email

**Symptom:** Certbot prompts for an email and blocks non-interactive SSH runs.

**Fix:** Skip the email requirement:
```bash
certbot --nginx -d api.your-domain.com --register-unsafely-without-email
```

---

### 4. Not sure what's running on a port

**Symptom:** "Port already in use" or unclear which PM2 process owns which port.

**Fix:**
```bash
sudo ss -tulnp
```
Shows every listening port along with its owning PID — cross-reference against `pm2 list`.

---

### 5. `git clone` creates a nested folder

**Symptom:** Code ends up at `~/client/client/...` instead of `~/client/...`.

**Cause:** `git clone <url>` creates a folder named after the repo by default.

**Fix:** Add a trailing `.` to clone straight into the current directory:
```bash
git clone https://github-repository-link .
```

---

### 6. Deploy script overwrites local `.env` changes

**Symptom:** `git reset --hard origin/main` wipes out anything manually edited on the server.

**Cause:** `.env` should never be committed to git in the first place — if it isn't tracked, `reset --hard` won't touch it. If it *is* tracked, this is the danger.

**Fix:** Make sure `.env` is in `.gitignore` in every repo, and create it manually once on the VPS (same as the Docker setup's philosophy — env files live only on the server, never in git).

---

## Quick Reference

### Docker vs PM2 Commands

| Docker | PM2 |
|---|---|
| `docker ps` | `pm2 list` |
| `docker logs api` | `pm2 logs api` |
| `docker logs api -f` | `pm2 logs api` (streams by default) |
| `docker compose restart api` | `pm2 restart api` |
| `docker compose stop api` | `pm2 stop api` |
| `restart: always` in compose | `pm2 save` + `pm2 startup` |

### Container / Process Management
```bash
pm2 list                  # show all running apps
pm2 restart api           # restart one app
pm2 stop client           # stop one app
pm2 delete admin          # remove an app from PM2
pm2 logs api --lines 50   # recent logs
pm2 logs api              # live logs
pm2 save                  # persist current process list
```

### Checking Ports
```bash
sudo ss -tulnp
```

### SSL Renewal (manual test)
```bash
certbot renew --dry-run
```

---

## Additional Setup

### Restart an app
```bash
pm2 restart app-name
```

### Run a second Next.js app on a different port
```bash
pm2 start npm --name "app-name" -- start -- -p 3001
```

### Redirect a bare domain to `www`
```nginx
# Redirect non-www → www
server {
    listen 80;
    server_name your-domain.com;
    return 301 http://www.your-domain.com$request_uri;
}

# Main app on www
server {
    listen 80;
    server_name www.your-domain.com;

    client_max_body_size 100M;

    location / {
        proxy_pass http://localhost:applicationPort;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

---

<div align="center">

### Built from real production experience — every issue documented, every fix included.

*From a fresh VPS to a live app with automated PM2 + Nginx + GitHub Actions CI/CD — no Docker required.*

</div>
