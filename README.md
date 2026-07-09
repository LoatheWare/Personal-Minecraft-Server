# Minecraft Server on VirtualBox (TLauncher-compatible)

A step-by-step log of setting up a self-hosted Minecraft server inside a VirtualBox VM, configured to accept **TLauncher** (offline/cracked) clients, and exposed to the internet via **playit.gg** since router port forwarding wasn't available.

Built for a small friend group (~5 players).

---

## Table of Contents

- [Overview](#overview)
- [1. VM Specs](#1-vm-specs)
- [2. Networking Setup (VirtualBox)](#2-networking-setup-virtualbox)
- [3. Install Java](#3-install-java)
- [4. Download the Paper Server Jar](#4-download-the-paper-server-jar)
- [5. First Run & EULA](#5-first-run--eula)
- [6. Configure server.properties](#6-configure-serverproperties)
- [7. Running the Server Persistently (screen)](#7-running-the-server-persistently-screen)
- [8. Local Firewall (VM)](#8-local-firewall-vm)
- [9. Exposing the Server with playit.gg](#9-exposing-the-server-with-playitgg)
- [10. Giving Ops / Permissions to Players](#10-giving-ops--permissions-to-players)
- [Troubleshooting Log](#troubleshooting-log)
- [Notes on TLauncher](#notes-on-tlauncher)

---

## Overview

**Goal:** Host a Minecraft server for ~5 people, accessible to players using TLauncher (not official Java/Bedrock accounts), without access to the home router for port forwarding.

**Stack:**
- Host OS running VirtualBox
- VM: Ubuntu Server (headless)
- Server software: [PaperMC](https://papermc.io/) (Minecraft 1.21.x)
- Tunneling: [playit.gg](https://playit.gg/) (no router access needed)

---

## 1. VM Specs

For ~5 players on Paper/vanilla:

| Resource | Allocation |
|---|---|
| RAM | 4 GB (Java given ~3 GB of it) |
| CPU | 2 cores |
| Disk | 20 GB+ |
| OS | Ubuntu Server 22.04/24.04 LTS |

Headless server OS — no GUI needed, keeps resource usage low.

---

## 2. Networking Setup (VirtualBox)

Used **Bridged Adapter** so the VM gets its own IP on the LAN, just like a physical device:

`VM Settings → Network → Attached to: Bridged Adapter`

> ⚠️ **Common gotcha:** Bridged networking can silently block traffic if the host's network adapter doesn't allow promiscuous traffic through the virtual switch. Fix:
>
> `VM Settings → Network → Adapter 1 → Advanced → Promiscuous Mode → Allow All`
>
> This was one of the fixes required in this setup to get connections through at all.

---

## 3. Install Java

```bash
sudo apt update
sudo apt install openjdk-21-jre-headless -y
```

Java 21 for Minecraft 1.20.5+. Use Java 17 for 1.18–1.20.4.

---

## 4. Download the Paper Server Jar

> ⚠️ **Important:** The old `api.papermc.io/v2` download API was **shut down Dec 31, 2025**. Current API is `fill.papermc.io/v3`, and it **requires** a non-generic `User-Agent` header (must include contact info) plus `jq` to parse the JSON response.

```bash
sudo apt install jq -y

mkdir -p ~/mcserver && cd ~/mcserver

USER_AGENT="MyMinecraftServer/1.0 (contact: your-email@example.com)"
VERSION="1.21.10"   # set to the Minecraft version you want

BUILD_INFO=$(curl -s -H "User-Agent: $USER_AGENT" \
  "https://fill.papermc.io/v3/projects/paper/versions/$VERSION/builds")

DOWNLOAD_URL=$(echo "$BUILD_INFO" | jq -r \
  'map(select(.channel == "STABLE")) | .[0] | .downloads."server:default".url')

echo "Download URL: $DOWNLOAD_URL"

curl -H "User-Agent: $USER_AGENT" -o server.jar "$DOWNLOAD_URL"
```

**Verify the download is a real jar (not an HTML error page):**

```bash
file server.jar
# Should output: server.jar: Java archive data (JAR)
```

---

## 5. First Run & EULA

```bash
java -Xms2G -Xmx3G -jar server.jar nogui
```

First run fails intentionally and generates `eula.txt`. Accept it:

```bash
sed -i 's/eula=false/eula=true/' eula.txt
```

---

## 6. Configure server.properties

This is the critical part for TLauncher support:

```bash
sed -i 's/online-mode=true/online-mode=false/' server.properties
```

Key settings used:

```properties
online-mode=false
server-port=25565
max-players=10
```

- `online-mode=false` disables Mojang account verification — required for TLauncher/offline clients to connect at all. Without it, players get a **"Failed to verify username"** error.
- `server-ip=` was left **blank on purpose** — this makes the server listen on all network interfaces (`0.0.0.0`), which is the correct/expected setting.

> ⚠️ **`server.properties` is only read on startup.** Editing it while the server is running does nothing — you must fully `stop` and restart the server for changes (like `online-mode`) to take effect.

---

## 7. Running the Server Persistently (screen)

Since closing the SSH/terminal session would kill the server, it's run inside a detachable `screen` session:

```bash
sudo apt install screen -y

cd ~/mcserver
screen -S mc
java -Xms2G -Xmx3G -jar server.jar nogui
```

Wait for:
```
[Server thread/INFO]: Done (X.Xs)! For help, type "help"
```

Detach without killing it: **`Ctrl+A` then `D`**

Reattach later to view console / run commands:
```bash
screen -r mc
```

> ⚠️ **The server does NOT auto-start on VM reboot.** After every VM restart, you must manually `cd ~/mcserver`, start a new `screen -S mc` session, and launch the jar again. (A `systemd` service can automate this — not yet set up in this log.)

Check if the server process is actually alive:
```bash
ps aux | grep java
```

Check if it's actually listening on the port:
```bash
sudo ss -tulnp | grep 25565
```

---

## 8. Local Firewall (VM)

```bash
sudo ufw allow 25565/tcp
sudo ufw allow 25565/udp
```

(In this setup `ufw` was actually `inactive`, so it wasn't the blocker — but it's good practice to open the port regardless in case the firewall gets enabled later.)

---

## 9. Exposing the Server with playit.gg

No access to the home router for port forwarding, so [playit.gg](https://playit.gg) is used to tunnel the server to a public address.

### Setup

```bash
curl -SsL https://github.com/playit-cloud/playit-agent/releases/latest/download/playit-linux-amd64 -o playit
chmod +x playit
./playit
```

1. Run the agent — it prints a claim URL. Open it once in a browser to link the agent to a playit.gg account.
2. In the playit.gg dashboard, create a **Minecraft Java** tunnel pointing at:
   - Local IP: `127.0.0.1`
   - Local Port: `25565`
3. playit.gg generates a public address, e.g.:
   ```
   technical-loaded.gl.joinmc.link
   ```
4. **Verify your email** (`account@playit.gg` sends a verification link) — tunnels may be limited/unstable until verified.

### Address to give friends

Friends put the playit.gg address directly into TLauncher's "Add Server" field:

```
technical-loaded.gl.joinmc.link
```

(Check the dashboard for whether a specific port needs to be appended — if shown as `address:port`, include the port too.)

### Running it persistently

Same as the Minecraft server — run in its own `screen` session so it survives disconnecting:

```bash
screen -S playit
./playit
# Ctrl+A then D to detach
```

**Start order matters:** start the Minecraft server first, *then* start playit, so the tunnel has something live to point to.

---

## 10. Giving Ops / Permissions to Players

To allow in-game commands (`/gamemode`, `/tp`, `/give`, etc.), players need **operator (OP)** status.

From the server console (`screen -r mc`):

```
op PlayerUsername
```

> Username must exactly match the name used in TLauncher (case-sensitive).

Repeat per player:
```
op Friend1Name
op Friend2Name
```

Detach again with `Ctrl+A` then `D`.

**Verify in-game:**
```
/gamemode creative
```
No permission error = success.

> ⚠️ OP grants full server control (including `/stop`, unrestricted world editing). Only grant it to trusted people.

---

## Troubleshooting Log

Real issues hit during this setup, in case others run into the same:

| Symptom | Cause | Fix |
|---|---|---|
| `invalid or corrupt jarfile` on first run | Download URL had a literal `[latest]` placeholder instead of a real build number — downloaded an error page, not a jar | Use the real PaperMC API to fetch the actual build URL |
| `sed: can't read eula.txt: no such file or directory` | Server never actually ran (bad jar), so `eula.txt` was never generated | Fix the jar download first, then re-run the server once to generate the file |
| Old PaperMC API stopped returning builds | `api.papermc.io/v2` was deprecated/shut down Dec 31, 2025 | Switch to `fill.papermc.io/v3`, add required `User-Agent` header, use `jq` to parse |
| TLauncher: "getsockopt" error / can't connect at all | Server wasn't actually running (`ps aux \| grep java` returned nothing — `screen` session had died/never started); separately, Bridged Adapter traffic was being dropped | Restart server properly inside `screen -S mc`; enable **Promiscuous Mode: Allow All** on the VM's network adapter |
| `screen -r mc`: "There is no screen to be resumed matching mc" | Server session wasn't running (VM had been restarted, or crashed) | Start a new session: `screen -S mc` |
| `Unable to access jarfile server.jar` | Not in the correct working directory, or a leftover Java process had a lock on the file | `cd ~/mcserver` before running; check `ps aux \| grep java` for zombie processes and `kill -9 [PID]` if needed |
| TLauncher: "Failed to verify username" | `online-mode` was still `true`, or `server.properties` was edited without restarting the server (properties only load on startup) | Set `online-mode=false`, fully `stop` the server from console, then restart it |
| `Test-NetConnection` from Windows failed even though `ping` succeeded | Ping only tests ICMP/network layer — server process wasn't running at all, so nothing was listening on TCP 25565 | Confirm the Java process is actually alive and `ss -tulnp` shows it listening before testing connectivity |

---

## Notes on TLauncher

TLauncher lets players join without an official Mojang/Microsoft account. To support this, the server must run with `online-mode=false`, which disables Mojang's account authentication check.

Trade-offs to keep in mind:
- Usernames are **not verified** — anyone can claim any username. Fine for a closed friend group, not suitable for a public server.
- Works seamlessly with the playit.gg tunnel setup above — no additional config needed beyond `online-mode=false`.
