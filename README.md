# How to Build Your Own Git Remote Server and UI with Gitea

In today’s DevOps world, Git has become the backbone of modern software development. Whether you’re managing open-source contributions, enterprise codebases, or personal projects, **version control** is at the center of collaboration.  

Most of us use platforms like **GitHub, GitLab, or Bitbucket**, but sometimes organizations or individuals want **full control over their source code**. This is where building your own Git remote server makes sense.  

In this article, we’ll go step by step to set up a **Git remote server** with a clean **web UI using Gitea**, a lightweight, self-hosted GitHub alternative.  

This guide is **hands-on, detailed, and beginner-friendly**, with explanations of every command and configuration.  

---

## 📌 Why Build Your Own Git Remote Server?

Before diving into commands, let’s understand the “why”:

- 🔐 **Security & Ownership** – Your code stays on your own infrastructure.  
- 💡 **Learning** – Understand how Git works behind the scenes.  
- 🏢 **Industry Practices** – Many enterprises run **self-hosted GitLab/Gitea** for compliance.  
- ⚡ **Customization** – Add integrations, workflows, and CI/CD pipelines exactly how you want.  
- 💰 **Cost Control** – No limits on private repos or collaborators.  

So if you’re aiming to be a **DevOps engineer** or want to manage your own private GitHub-like platform, this project is perfect.  

---

## 🛠️ Prerequisites

You’ll need:

- A Linux server (Ubuntu 20.04/22.04 recommended)  
- A non-root sudo user (e.g., `git`)  
- Git installed  
- Gitea (installed manually, not via Docker)  
- SSH access for secure communication  

---

## ⚙️ Step 1: Create a Git User

It’s best practice not to run Git repos as `root`. Let’s create a dedicated user.

```bash
sudo adduser git
```

Explanation:
- `adduser git` → Creates a new system user named `git`.  
- This user will own all repositories and configurations.  

Switch to this user:

```bash
su - git
```

---

## ⚙️ Step 2: Create a Bare Git Repository

A **bare repository** is a repo without a working directory — it only stores Git metadata and history. This is how remote repos work.

```bash
mkdir -p ~/repos
cd ~/repos
git init --bare myproject.git
```

Explanation:
- `mkdir -p ~/repos` → Creates a folder to store repos.  
- `git init --bare myproject.git` → Initializes a bare repo called `myproject.git`.  

This repo is now ready to accept pushes from developers.  

---

## ⚙️ Step 3: Clone and Push to the Remote Repo

On your **local machine** (developer system):

```bash
git clone git@your-server-ip:/home/git/repos/myproject.git
cd myproject
echo "# My First Project" > README.md
git add README.md
git commit -m "Initial commit"
git push origin master
```

Explanation:
- `git clone` → Copies the remote repo locally.  
- `git add` → Stages changes.  
- `git commit` → Saves changes to Git history.  
- `git push origin master` → Sends changes to your Git server.  

At this point, you already have your own **Git remote server** running — but without a UI.  

---

## ⚙️ Step 4: Install Gitea for Web UI

Now let’s add a **web interface** with [Gitea](https://gitea.io), an open-source GitHub alternative.

### 4.1 Install Dependencies

```bash
sudo apt update
sudo apt install git sqlite3 -y
```

- `git` → version control system  
- `sqlite3` → lightweight database for Gitea  

### 4.2 Create Gitea Directories

```bash
sudo mkdir -p /var/lib/gitea/{custom,data,log}
sudo chown -R git:git /var/lib/gitea/
sudo chmod -R 750 /var/lib/gitea/
```

Explanation:
- `custom` → for configs  
- `data` → repositories and data  
- `log` → log files  

### 4.3 Download Gitea Binary

```bash
wget -O gitea https://dl.gitea.com/gitea/1.22.0/gitea-1.22.0-linux-amd64
chmod +x gitea
sudo mv gitea /usr/local/bin/
```

This installs the **Gitea binary** globally.  

---

## ⚙️ Step 5: Configure Gitea Service

We want Gitea to run as a system service.  

Create a systemd unit file:

```bash
sudo nano /etc/systemd/system/gitea.service
```

Paste the following:

```ini
[Unit]
Description=Gitea (Self Hosted Git)
After=syslog.target
After=network.target

[Service]
RestartSec=2s
Type=simple
User=git
Group=git
WorkingDirectory=/var/lib/gitea/
ExecStart=/usr/local/bin/gitea web --config /etc/gitea/app.ini
Restart=always
Environment=USER=git HOME=/home/git GITEA_WORK_DIR=/var/lib/gitea

[Install]
WantedBy=multi-user.target
```

Save and exit.  

Start Gitea:

```bash
sudo systemctl daemon-reload
sudo systemctl enable gitea
sudo systemctl start gitea
```

Now Gitea will start at boot and can be managed with `systemctl`.  

---

## ⚙️ Step 6: Configure Gitea

Visit:  
👉 `http://your-server-ip:3000`  

You’ll see the **Gitea installation screen**.  

Key fields to configure:

- **Database** → Choose SQLite (simple setup).  
- **Repository Root Path** → `/var/lib/gitea/data`  
- **Application URL** → `http://your-server-ip:3000/`  
- **Admin Account** → Create your first admin user.  

---

## ⚙️ Step 7: Example `app.ini` Config File

Once installed, Gitea stores settings at `/etc/gitea/app.ini`. Example:

```ini
[server]
DOMAIN           = your-server-ip
SSH_DOMAIN       = your-server-ip
HTTP_PORT        = 3000
ROOT_URL         = http://your-server-ip:3000/
DISABLE_SSH      = false
START_SSH_SERVER = true
SSH_PORT         = 22
LFS_START_SERVER = true

[database]
DB_TYPE  = sqlite3
PATH     = /var/lib/gitea/data/gitea.db

[security]
INSTALL_LOCK = true
SECRET_KEY   = changeme123
```

### Explanation:
- `DOMAIN` → Public domain/IP  
- `ROOT_URL` → URL for accessing Gitea  
- `DISABLE_SSH` → false → enables SSH cloning  
- `DB_TYPE` → using SQLite  
- `SECRET_KEY` → encryption key for sessions  

---

## ⚙️ Step 8: Using Gitea

Now you can:
- Create new repositories via UI  
- Import existing projects  
- Manage users and access permissions  
- Push/pull using SSH or HTTPS  

Example to push via SSH:

```bash
git remote add origin ssh://git@your-server-ip:22/username/myproject.git
git push -u origin master
```

---

## ⚙️ Step 9: Secure with Nginx (Optional)

For production, add HTTPS.  

Install Nginx:

```bash
sudo apt install nginx -y
```

Basic config (`/etc/nginx/sites-available/gitea`):

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Enable config:

```bash
sudo ln -s /etc/nginx/sites-available/gitea /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

Add SSL with Let’s Encrypt:

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d your-domain.com
```

