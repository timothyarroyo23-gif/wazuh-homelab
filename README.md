<<<<<<< HEAD
# 🛡️ Wazuh Homelab — My First SIEM Setup

So I finally did it. I built my own security monitoring lab and honestly it was one of the coolest things I've done in a while. If you've ever wanted to know what's happening on your network, who's trying to get in, and what vulnerabilities exist on your machines — this is the project for you.

This repo documents everything I did, the mistakes I made, and how I fixed them. Because let's be real — nothing goes perfectly the first time, and that's where the real learning happens.

---

## 🤔 What Even Is This?

**Wazuh** is a free, open-source security platform that acts like a 24/7 security guard for your machines. It monitors everything — login attempts, file changes, vulnerabilities, suspicious processes — and alerts you when something sketchy happens.

Think of it like having a security camera system but for the inside of your computer.

**Linode (Akamai Cloud)** is where I hosted it. Instead of running Wazuh on my own machine 24/7, I spun up a cloud VM, let it run there, and it monitors everything remotely. New users get **$100 in free credits** which is more than enough to get started.

---

## 🖥️ What I Built

- A Wazuh SIEM server running in the cloud on Linode
- Agents installed on my **CachyOS (Arch Linux)** machine and a **Windows** machine
- Real-time **Slack alerts** that ping me whenever someone tries to log into my server with the wrong password
- Full monitoring dashboard accessible from any browser

---

## ⚙️ Requirements

| Item | Spec |
|------|------|
| Linode Plan | 8GB RAM minimum |
| OS | Ubuntu 22.04 LTS |
| Ports Required | 22, 80, 443, 1514, 1515 |
| Cost | Free with Linode's $100 credit |

---

## 🚀 Setup Guide

### Step 1 — Sign Up for Linode
Go to [linode.com](https://linode.com) and create an account. New users get $100 in free credits — plenty to run this lab for free while you're learning.

### Step 2 — Deploy Wazuh from the Marketplace
1. In Cloud Manager, click **Create → Linode**
2. Click the **Marketplace** tab
3. Search for **Wazuh** and select it

> ⚠️ Make sure you select Wazuh from the **Marketplace tab** — not just a plain Ubuntu image. The Wazuh-specific fields (email, sudo username, password) should appear in the form. If you don't see those fields, you picked the wrong thing.

### Step 3 — Configure Your Instance
Fill in the Wazuh-specific fields:

| Field | Notes |
|-------|-------|
| SOA Email | Used for SSL certificate |
| Sudo Username | No capitals or special characters |
| Sudo Password | Save this somewhere safe |
| Plan | 8GB RAM minimum |
| Image | Ubuntu 22.04 LTS |

### Step 4 — Open Your Firewall Ports BEFORE It Finishes
This is important — go into your Linode Cloud Firewall and open these ports **before** the install finishes:

| Port | Purpose |
|------|---------|
| 22 | SSH access |
| 80 | HTTP (needed for SSL certificate) |
| 443 | HTTPS (dashboard) |
| 1514 | Wazuh agent communication |
| 1515 | Wazuh agent enrollment |

> ⚠️ I learned this the hard way. If port 80 is blocked, the SSL certificate generation fails and the whole install breaks. Open the ports first.

### Step 5 — Wait for It to Install
Wazuh takes **15-20 minutes** to fully install. Don't reboot, don't SSH in and mess with things — just let it run.

You can SSH in and run `htop` to watch the progress. When you see `wazuh-indexer` and `wazuh-manager` in the process list, you're almost there.

```bash
ssh root@YOUR_LINODE_IP
htop
```

### Step 6 — Find Your Credentials

Here's where people get confused (including me). The credentials file is NOT in the root home directory. It's in your **sudo user's** home folder.

```bash
# See what sudo user was created
ls /home

# Read the credentials file
cat /home/YOUR_SUDO_USERNAME/.credentials
```

The `.credentials` file contains your admin username and password for the Wazuh dashboard.

### Step 7 — Access the Dashboard
Go to your Linode → **Network tab** → copy your **Reverse DNS** address.

Open in browser:
```
https://YOUR_REVERSE_DNS
```

> ⚠️ Must be `https://` with the S. Won't work without it.

Log in with:
- **Username:** `admin`
- **Password:** from your `.credentials` file

---

## 🤖 Installing Agents

Agents are the programs you install on the machines you want to monitor. Without agents, Wazuh has nothing to watch.

Go to **Agents → Deploy New Agent** in the dashboard and pick your OS.

### Ubuntu / Debian / Windows
Just copy and paste the command Wazuh gives you. Done in 30 seconds.

### Arch Linux (CachyOS, Manjaro, EndeavourOS)

This one's trickier. Arch doesn't use the standard package format Wazuh provides, so you need to go through the AUR.

**First, check your server version — your agent must match:**
```bash
/var/ossec/bin/wazuh-control info
```

**Download the build files:**
```bash
yay -G wazuh-agent
cd ~/.cache/yay/wazuh-agent/wazuh-agent
```

**Change the version to match your server:**
```bash
sed -i 's/pkgver=CURRENT_VERSION/pkgver=YOUR_SERVER_VERSION/' PKGBUILD
```

**Build and install:**
```bash
makepkg -si --skipinteg
```

**Remove config lines that older Wazuh versions don't support:**
```bash
sudo sed -i '/<users>yes<\/users>/d' /var/ossec/etc/ossec.conf
sudo sed -i '/<groups>yes<\/groups>/d' /var/ossec/etc/ossec.conf
sudo sed -i '/<services>yes<\/services>/d' /var/ossec/etc/ossec.conf
sudo sed -i '/<browser_extensions>yes<\/browser_extensions>/d' /var/ossec/etc/ossec.conf
```

**Configure, enroll, and start:**
```bash
sudo sed -i 's/MANAGER_IP/YOUR_SERVER_ADDRESS/' /var/ossec/etc/ossec.conf
sudo /var/ossec/bin/agent-auth -m YOUR_SERVER_ADDRESS
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

> 💡 I used AI to help me figure out the Arch-specific steps. Nothing wrong with that — but every command it gave me, I made it explain what that command does and why before I ran it. That's how you actually learn instead of just copy-pasting blindly.

---

## 🔔 Setting Up Slack Alerts

This is my favorite part. Every time someone tries to brute force my server, I get a Slack message instantly.

**1. Create a Slack webhook** at api.slack.com/apps → Incoming Webhooks

**2. Add this to your Wazuh server's config:**
```bash
nano /var/ossec/etc/ossec.conf
```

Add inside the `<ossec_config>` section:
```xml
<integration>
  <name>slack</name>
  <hook_url>YOUR_SLACK_WEBHOOK_URL</hook_url>
  <alert_format>json</alert_format>
  <rule_id>5710</rule_id>
</integration>
```

> ⚠️ Make sure it says `rule_id` not `ruke_id`. I made that typo and spent way too long wondering why Slack wasn't getting anything 😅

**3. Restart Wazuh:**
```bash
sudo systemctl restart wazuh-manager
```

Rule 5710 = SSH authentication failures. The moment someone tries a wrong password on your server, Slack gets pinged.

---

## 🛠️ Troubleshooting

### The credentials file isn't showing up
You're probably in the wrong directory. Run `ls /home` to find your sudo username, then `cat /home/USERNAME/.credentials`.

### The dashboard URL is timing out
- Make sure you're using `https://` not `http://`
- Check that ports 80 and 443 are open in your Linode Cloud Firewall
- Wazuh might still be installing — run `htop` and wait for it to settle

### Agent won't connect (hangs on "Requesting a key")
Ports 1514 and 1515 are blocked. Open them in:
1. Your Linode Cloud Firewall
2. UFW on the Wazuh server: `sudo ufw allow 1514/tcp && sudo ufw allow 1515/tcp`

### Version mismatch error on agent enrollment
Your agent version doesn't match the server. Check server version with `/var/ossec/bin/wazuh-control info` and install the matching agent version.

### Arch Linux agent won't start after install
Remove incompatible config lines:
```bash
sudo sed -i '/<users>yes<\/users>/d' /var/ossec/etc/ossec.conf
sudo sed -i '/<groups>yes<\/groups>/d' /var/ossec/etc/ossec.conf
sudo sed -i '/<services>yes<\/services>/d' /var/ossec/etc/ossec.conf
sudo sed -i '/<browser_extensions>yes<\/browser_extensions>/d' /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-agent
```

---

## 📁 Repo Structure

```
wazuh-homelab/
├── README.md                  ← You are here
├── attack-analysis/
│   └── honeypot_analysis.md  ← Real attack data from my honeypot
└── screenshots/              ← Add your own during setup
```

---

## 📚 Resources

- [Linode Wazuh Marketplace Docs](https://www.linode.com/docs/marketplace-docs/guides/wazuh/)
- [Wazuh Official Documentation](https://documentation.wazuh.com)
- [NetworkChuck on YouTube](https://www.youtube.com/@NetworkChuck) — the video that inspired this project

---

## 🔗 Watch the Full Video

> Coming soon — I'll link the YouTube walkthrough here once it's uploaded. It covers everything in this README plus all the mistakes I made along the way (there were many).

---

## ⭐ Found This Helpful?

Drop a star on the repo — it helps other people find it. And if you run into issues I didn't cover, open an issue and I'll help you out.

Happy hacking. 🎯
=======
# wazuh-homelab
>>>>>>> 4e6e078fa2b0c2c08a9e5ab8c5c37292c3460eef
