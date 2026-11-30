# Minecraft Java Server on Ubuntu Server 26.04

**Author:** Alazar Setarge
**Project:** Pulling It All Together: Linux Final Project (Minecraft Server path)

---

## 1. Overview

This was a project where I hosted a Minecraft Server on an Ubuntu gui-stripped VM in VMware Fusion. 
The VM uses bridged networking so it gets its own IP on the local network. Players can join the game
from the same network and the Mac host manages the server via SSH. UFW allows only the 2 ports that are needed 
for the server which are SSH (22) and Minecraft (25565).

| Item | Value |
|---|---|
| Host / Hypervisor | macOS / VMware Fusion |
| Guest OS | Ubuntu Server 26.04 LTS |
| VM resources | 2 vCPUs, 3.3 GiB RAM, 19 GB disk |
| Java | OpenJDK 25 (headless) |
| Minecraft | Java Edition 26.3 (official Mojang `server.jar`) |
| Server name (MOTD) | `Alazar's Final Linux Server` |
| Ports | `22/tcp` SSH, `25565/tcp` Minecraft |

---

## 2. Architecture

```mermaid
flowchart LR
    subgraph LAN["Local Network (Router assigns IPs via DHCP)"]
        Player["Player Device<br/>Minecraft Java Client"]
        subgraph Host["Mac Host"]
            Terminal["Terminal<br/>ssh alazar@VM-IP"]
            subgraph Fusion["VMware Fusion: Bridged Adapter"]
                subgraph VM["Ubuntu Server 26.04 VM"]
                    UFW["ufw<br/>ALLOW 22, 25565<br/>DENY all else"]
                    SSHD["OpenSSH :22"]
                    MC["Minecraft 26.3<br/>Java 25, 2 GB heap<br/>:25565"]
                    UFW --> SSHD
                    UFW --> MC
                end
            end
        end
    end
    Terminal -- "SSH (admin)" --> UFW
    Player -- "Game traffic" --> UFW
```

**Bridged vs. NAT:** In bridged mode the VM shows up to the router as its own device, with its own MAC address and its own DHCP-assigned IP, so any device on the network can reach it directly. With NAT, the VM would hide behind the Mac and other devices couldn't connect.

---

## 3. Setup Summary

```bash
# Java 25 + tools
sudo apt update
sudo apt install -y openjdk-25-jre-headless curl jq tmux openssh-server

# Download the official server jar (latest release, from Mojang's manifest)
mkdir ~/minecraft && cd ~/minecraft
MANIFEST=$(curl -s https://piston-meta.mojang.com/mc/game/version_manifest_v2.json)
LATEST=$(echo "$MANIFEST" | jq -r '.latest.release')
VERSION_URL=$(echo "$MANIFEST" | jq -r --arg v "$LATEST" '.versions[] | select(.id==$v) | .url')
VERSION_JSON=$(curl -s "$VERSION_URL")
wget -O server.jar "$(echo "$VERSION_JSON" | jq -r '.downloads.server.url')"

# First run + accept the EULA
java -Xmx2G -Xms1G -jar server.jar nogui
sed -i 's/eula=false/eula=true/' eula.txt

# Firewall (SSH first so remote sessions aren't cut off)
sudo ufw allow 22/tcp
sudo ufw allow 25565/tcp
sudo ufw enable
```

![Firewall rules](images/ufw-status.png)

### Configuration changed in `~/minecraft/server.properties`

| Property | Value |
|---|---|
| `motd` | `Alazar's Final Linux Server` |
| `difficulty` | `easy` |
| `gamemode` | `survival` |
| `max-players` | `20` |
| `white-list` | `true` |
| `server-port` | `25565` |
| `online-mode` | `true` |

Edit with `nano ~/minecraft/server.properties`, then restart the server.

---

## 4. Connecting

| Who | How |
|---|---|
| **Find the VM's IP** (in the VM) | `hostname -I` |
| **Admin from the Mac** | `ssh alazar@<VM-IP>` |
| **Players** | Minecraft Java 26.3 → Multiplayer → Add Server → `<VM-IP>:25565` |
| **Test the port without the game** (from the Mac) | `nc -vz <VM-IP> 25565` |

![Testing](images/nc-run.png)

The IP comes from DHCP and **changes between networks**, so always check it first.

---

## 5. Running the Server

The server is started from the **VM's local console** in VMware Fusion. That console window becomes the Minecraft server console, where `whitelist`, `list`, `stop` and other commands are typed. **SSH from the Mac** is used for Linux-side administration (firewall, logs, IP, processes).

```bash
cd ~/minecraft
java -Xmx2G -Xms1G -jar server.jar nogui
```

**Startup alias.** A `mcstart` alias in `~/.bashrc` runs both steps with one command:

![Alias Type](images/aliasmcstart.png)

```bash
echo "alias mcstart='cd ~/minecraft && java -Xmx2G -Xms1G -jar server.jar nogui'" >> ~/.bashrc
source ~/.bashrc
mcstart          # starts the server
type mcstart     # shows what the alias runs
```

The alias is saved in `~/.bashrc`, so it loads automatically at every new login. Terminals that were already open when it was added need `source ~/.bashrc` once (or a log out and back in).

To stop it, type `stop` in the server console. This saves the world, then exits.

**Optional: tmux.** A server started over SSH stops when the SSH session closes. Running it inside `tmux` (`tmux new -s mc`, detach with `Ctrl+B` then `D`, reattach with `tmux attach -t mc`) keeps it alive and lets the console be reached remotely.

---

## 6. Command Reference

### Minecraft server console (VM window in Fusion)
| Task | Command |
|---|---|
| Add a player to the whitelist | `whitelist add <username>` |
| Show the whitelist | `whitelist list` |
| Turn the whitelist on/off | `whitelist on` / `whitelist off` |
| Give or remove admin | `op <username>` / `deop <username>` |
| Who's online | `list` |
| Kick or ban | `kick <username>` / `ban <username>` |
| Change difficulty live | `difficulty <peaceful\|easy\|normal\|hard>` |
| Change a player's mode | `gamemode creative <username>` |
| Set the time / weather | `time set day` / `weather clear` |
| Save now | `save-all` |
| Stop the server | `stop` |

### Linux shell
| Task | Command |
|---|---|
| Start the server (alias) | `mcstart` |
| Show what the alias runs | `type mcstart` |
| VM IP | `hostname -I` |
| OS version | `lsb_release -a` |
| Java version | `java --version` |
| Firewall rules | `sudo ufw status numbered` |
| Is port 25565 listening? | `ss -tlnp \| grep 25565` |
| Is the server process running? | `pgrep -a java` |
| SSH service status | `sudo systemctl status ssh` |
| Who's logged into the VM | `who` |
| Live server log | `tail -f ~/minecraft/logs/latest.log` |
| Search the log for joins | `grep "joined the game" ~/minecraft/logs/latest.log` |
| Memory / disk / CPU | `free -h` / `df -h /` / `top` |
| View settings | `grep -E 'motd\|port\|white-list\|max-players' ~/minecraft/server.properties` |
| Back up the world | `tar -czf ~/world-backup-$(date +%F).tar.gz -C ~/minecraft world` |
| Change the port | set `server-port=`, then `sudo ufw allow <port>/tcp`, then restart |
| Shut down the VM | `sudo shutdown now` |

---

## 7. Security

- **ufw** default-denies incoming traffic and allows only SSH and Minecraft.
- **Whitelist** limits who can join, and **`online-mode=true`** requires genuine Microsoft accounts, which blocks spoofed usernames.
- **LAN only.** There's no router port forwarding, so the server isn't exposed to the internet.
- The server runs as a **regular user**, not root.

---

## 8. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `jq: parse error` while downloading | Mistyped manifest URL returned an XML `BlobNotFound` error | Use the exact URL `version_manifest_v2.json` |
| Server needs a newer Java | 26.3 requires Java 25, but 21 was installed | `sudo apt install openjdk-25-jre-headless` |
| `ufw allow OpenSSH` fails | The profile only exists once `openssh-server` is installed | `sudo ufw allow 22/tcp` |
| IP changed | DHCP lease renewed / different network | `hostname -I` before connecting |
| Can't connect on campus Wi-Fi | Client isolation blocks device-to-device traffic | Use a phone hotspot for the Mac and the client |
| Player can't join | Not on the whitelist, or the client version doesn't match | `whitelist add <user>`; use client 26.3 |
| `WARNING: restricted method` at startup | Java 25 deprecation notices from bundled libraries | Harmless |
