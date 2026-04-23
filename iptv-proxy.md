# IPTV Bypass Proxy — Claude Code Skill

**Trigger:** User says their IPTV is blocked, buffering, or ISP is interfering with streams.  
**What this does:** Builds an HTTPS reverse proxy that sits between the user's TV app and their IPTV server, bypassing ISP-level TCP Reset (RST) injection. Handles CDN redirects internally so streams never touch the blocked connection.

---

## Step 0 — Gather information before touching anything

Ask the user these questions if not already answered. Do not proceed until you have all answers.

```
1. What is your IPTV server URL? (e.g. http://provider.com:8080)
   → If they say "I don't know" or "the provider set it up" → go to Step 0.5 first
2. Do you have a VPS? (yes → which provider / do you have SSH access?)
3. Do you own a domain? (e.g. monipathos.com — needed for HTTPS)
4. What IPTV app are you using? (TiviMate / IPTV Smarters / iboplayer / other)
5. What device is your TV? (Android TV / Samsung Tizen / LG webOS / Apple TV)
```

Store answers as:
- `IPTV_HOST` — e.g. `dream4k.co`
- `IPTV_PORT` — e.g. `8080`
- `IPTV_BACKEND` — `http://$IPTV_HOST:$IPTV_PORT`
- `HAS_VPS` — yes/no
- `DOMAIN` — e.g. `monipathos.com`
- `PROXY_SUBDOMAIN` — e.g. `tv` (final URL: `https://tv.monipathos.com`)

---

## Step 0.5 — Discover the IPTV server URL (when user doesn't know it)

This is the most common scenario: the provider sent credentials only, or pre-configured an app. The server URL is hidden somewhere — find it using one of these methods in order.

### Method 1 — Check the existing app settings (fastest, try first)

Ask the user to open their IPTV app and look for a settings or account screen. The server URL is almost always visible there under a label like "Server", "Host", "Portal URL", or "M3U URL".

**App-by-app instructions:**

| App | Where to find the server URL |
|-----|------------------------------|
| **IPTV Smarters Pro** | Settings (gear icon) → Account Info → Server URL |
| **TiviMate** | Settings → Playlists → tap the playlist → URL |
| **iboplayer Pro** | My List → long-press the playlist → Edit → Host URL |
| **GSE IPTV** | Remote Playlists → tap the playlist → URL |
| **Duplex Play** | Settings → Subscriptions → Server |
| **Formuler / MyTVOnline** | Portal settings screen on first boot, or Settings → Portal URL |
| **STB Emulator** | Settings → Portals → Portal 1 URL |
| **VLC (if M3U was imported)** | Media → Open Recent → shows the original URL |
| **Smart TV built-in app** | Check the app's Account or About screen |

If the URL is visible, extract the host and port and skip to Step 1.

---

### Method 2 — Check the provider's welcome message

Ask the user: *"Did your provider send you an email, SMS, or WhatsApp message when they activated your subscription?"*

Provider activation messages almost always include one of these formats:
```
Server: http://provider.com:8080
Username: abc123
Password: xyz789

— or —

M3U URL: http://provider.com:8080/get?username=abc&password=xyz&type=m3u_plus

— or —

Portal URL: http://provider.com/c/
```

Parse whichever format they have to extract `IPTV_HOST` and `IPTV_PORT`.

---

### Method 3 — Inspect network traffic on Mac (no app needed)

If the app is on an Android TV or phone that's on the same WiFi as the Mac, intercept the traffic. This requires ~3 minutes.

**On Mac:**
```bash
# Install mitmproxy
brew install mitmproxy

# Start the proxy (listens on port 8080 of the Mac)
mitmproxy --listen-port 8888 --ssl-insecure
```

**On the Android TV / Phone:**
1. Go to WiFi settings → long-press your network → Modify Network → Advanced → Proxy
2. Set proxy to: Mac's local IP (run `ipconfig getifaddr en0` on Mac), port `8888`
3. Open the IPTV app and let it load
4. Back on the Mac, mitmproxy will show all HTTP requests — look for requests to a non-Google/Apple domain on port 8080 or similar

The first request the app makes is almost always to the IPTV server. Note the host and port.

```bash
# Alternative: use tcpdump to passively sniff (no proxy config needed on TV)
# Run on Mac while TV loads the app
sudo tcpdump -i en0 -n "port 8080 or port 80 or port 1935 or port 25461" 2>/dev/null | head -20
```

Look for repeated connections to the same non-local IP — that's the IPTV server.

---

### Method 4 — Inspect the M3U file directly (if they have one)

If the provider sent an M3U file or URL:

```bash
# If they have a URL
M3U_URL="http://whatever-they-were-given"
curl -s "$M3U_URL" | head -5
# The server URL is embedded in every stream line:
# #EXTINF:...
# http://provider.com:8080/live/user/pass/123.ts
#                    ^^^^ this is the host:port

# If they have a .m3u file
head -20 ~/Downloads/playlist.m3u | grep "http"
```

Extract the host and port from any stream URL in the file.

---

### Method 5 — Ask the provider directly

If none of the above work, instruct the user to message their provider and ask:
> *"What is the server URL / portal URL for manual configuration? I need the host and port."*

Legitimate providers always provide this on request. If they refuse, that's a red flag about the service quality.

---

**Once `IPTV_HOST` and `IPTV_PORT` are known, return to Step 1.**

---

## Step 1 — Verify the IPTV server is alive

Run from the user's machine:

```bash
curl -sI --max-time 10 http://$IPTV_HOST:$IPTV_PORT | head -5
```

**Expected:** Any HTTP response (200, 401, 302, 400 — all fine).  
**If timeout/no response:** The server itself is down, not the ISP. Stop and ask user to contact provider.  
**If 401:** Normal — auth required. Continue.

Test if the ISP is doing RST injection specifically:
```bash
curl -sI --max-time 5 http://$IPTV_HOST:$IPTV_PORT && echo "REACHABLE" || echo "BLOCKED — RST injection confirmed"
```

---

## Step 2 — Choose the path

### Path A: User has a VPS → go to Section A  
### Path B: No VPS → go to Section B

---

---

# SECTION A — VPS PATH

**Requirements:** SSH access to the VPS as root.

## A1 — Connect and probe the VPS

```bash
# Identify VPS IP
dig +short $VPS_HOSTNAME

# Test SSH (replace with actual key/hostname)
ssh root@$VPS_IP "whoami && uname -a"
```

**If SSH works:** proceed.  
**If SSH fails with "Permission denied (publickey)":** The key isn't in `authorized_keys`. Ask user to log in via their provider's web console (Hostinger hPanel → Terminal, DigitalOcean → Console, etc.) and run:
```bash
echo "YOUR_PUBLIC_KEY" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

## A2 — Detect what's already running on the VPS

```bash
ssh root@$VPS_IP "
  echo '=== Docker ===' && docker --version 2>/dev/null || echo NOT_INSTALLED
  echo '=== Compose ===' && docker compose version 2>/dev/null || echo NOT_INSTALLED
  echo '=== Traefik ===' && docker ps --format '{{.Names}} {{.Image}}' 2>/dev/null | grep -i traefik || echo NOT_RUNNING
  echo '=== Nginx ===' && which nginx 2>/dev/null && nginx -v 2>&1 || echo NOT_INSTALLED
  echo '=== Port 443 ===' && ss -tlnp | grep ':443' || echo PORT_FREE
  find /docker /opt /home -name 'docker-compose.yml' 2>/dev/null | head -5
"
```

This determines which sub-path to take:

| Situation | Sub-path |
|-----------|----------|
| Traefik already running in Docker | **A3-Traefik** (most common — e.g. n8n setups) |
| Docker installed, no Traefik | **A3-Fresh** |
| No Docker at all | **A3-Bare** |

---

## A3-Traefik — Add proxy to existing Traefik stack

Find the existing compose file:
```bash
ssh root@$VPS_IP "find / -name 'docker-compose.yml' 2>/dev/null | grep -v proc"
```

Read the compose file and identify:
1. The `traefik` service name and `certificatesresolvers` name (commonly `mytlschallenge`)
2. The `volumes` block at the bottom

Then on the VPS, create the nginx config and append the service. **The iptv-proxy service must go BEFORE the top-level `volumes:` block.**

```bash
# SSH into VPS and run all of this as one block
ssh root@$VPS_IP bash << 'ENDSSH'
COMPOSE_FILE="/docker/n8n/docker-compose.yml"   # adjust path from Step A2 find result
CERT_RESOLVER="mytlschallenge"                   # adjust from your traefik config
PROXY_DOMAIN="tv.monipathos.com"                 # adjust to user's subdomain
IPTV_BACKEND="http://dream4k.co:8080"            # adjust to user's backend

# 1. Write nginx config
mkdir -p $(dirname $COMPOSE_FILE)
cat > $(dirname $COMPOSE_FILE)/iptv-nginx.conf << 'EOF'
server {
    listen 80;
    resolver 8.8.8.8 1.1.1.1 valid=30s;

    # Rewrite server_info so app routes all traffic through our proxy
    location /player_api.php {
        proxy_pass IPTV_BACKEND_PLACEHOLDER;
        proxy_set_header Host IPTV_HOST_PLACEHOLDER;
        proxy_set_header Accept-Encoding "";
        sub_filter '"url":"IPTV_HOST_PLACEHOLDER","port":"IPTV_PORT_PLACEHOLDER"' '"url":"PROXY_DOMAIN_PLACEHOLDER","port":"443"';
        sub_filter '"port":"IPTV_PORT_PLACEHOLDER"' '"port":"443"';
        sub_filter '"https_port":""' '"https_port":"443"';
        sub_filter '"server_protocol":"http"' '"server_protocol":"https"';
        sub_filter_once off;
        sub_filter_types *;
    }

    # Live streams — rewrite CDN redirect Location to go through our relay
    location /live/ {
        proxy_pass IPTV_BACKEND_PLACEHOLDER;
        proxy_set_header Host IPTV_HOST_PLACEHOLDER;
        proxy_redirect ~^http://([^/]+)(/.*)$ /relay/$1$2;
        proxy_buffering off;
        proxy_read_timeout 3600s;
        proxy_connect_timeout 10s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }

    # Relay: proxy CDN streams without exposing CDN IP to client
    location ~ ^/relay/([^/]+)(/.+)$ {
        set $cdn_host $1;
        set $cdn_path $2;
        proxy_pass http://$cdn_host$cdn_path;
        proxy_set_header Host $cdn_host;
        proxy_buffering off;
        proxy_read_timeout 3600s;
        proxy_connect_timeout 10s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }

    location / {
        proxy_pass IPTV_BACKEND_PLACEHOLDER;
        proxy_set_header Host IPTV_HOST_PLACEHOLDER;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_read_timeout 3600s;
    }
}
EOF

# Substitute real values into config
IPTV_HOST=$(echo $IPTV_BACKEND | sed 's|http://||' | cut -d: -f1)
IPTV_PORT=$(echo $IPTV_BACKEND | sed 's|http://||' | cut -d: -f2)
CONFIG_FILE=$(dirname $COMPOSE_FILE)/iptv-nginx.conf
sed -i "s|IPTV_BACKEND_PLACEHOLDER|$IPTV_BACKEND|g" $CONFIG_FILE
sed -i "s|IPTV_HOST_PLACEHOLDER|$IPTV_HOST|g" $CONFIG_FILE
sed -i "s|IPTV_PORT_PLACEHOLDER|$IPTV_PORT|g" $CONFIG_FILE
sed -i "s|PROXY_DOMAIN_PLACEHOLDER|$PROXY_DOMAIN|g" $CONFIG_FILE

# 2. Find the line number of the top-level volumes: block and insert before it
VOLUMES_LINE=$(grep -n "^volumes:" $COMPOSE_FILE | head -1 | cut -d: -f1)
head -n $((VOLUMES_LINE - 1)) $COMPOSE_FILE > /tmp/compose.tmp

cat >> /tmp/compose.tmp << SERVICEBLOCK

  iptv-proxy:
    image: nginx:alpine
    restart: always
    volumes:
      - $(dirname $COMPOSE_FILE)/iptv-nginx.conf:/etc/nginx/conf.d/default.conf:ro
    labels:
      - traefik.enable=true
      - traefik.http.routers.iptv.rule=Host(\`$PROXY_DOMAIN\`)
      - traefik.http.routers.iptv.entrypoints=websecure
      - traefik.http.routers.iptv.tls=true
      - traefik.http.routers.iptv.tls.certresolver=$CERT_RESOLVER
      - traefik.http.routers.iptv.service=iptv-svc
      - traefik.http.services.iptv-svc.loadbalancer.server.port=80

SERVICEBLOCK

tail -n +$VOLUMES_LINE $COMPOSE_FILE >> /tmp/compose.tmp
mv /tmp/compose.tmp $COMPOSE_FILE

# 3. Validate and bring up
docker compose -f $COMPOSE_FILE config --quiet && echo "YAML VALID" && docker compose -f $COMPOSE_FILE up -d
ENDSSH
```

---

## A3-Fresh — Docker installed, no Traefik

Install the full stack from scratch:

```bash
ssh root@$VPS_IP bash << 'ENDSSH'
PROXY_DOMAIN="tv.yourdomain.com"
IPTV_BACKEND="http://provider.com:8080"
SSL_EMAIL="you@example.com"

mkdir -p /docker/iptv-proxy
cd /docker/iptv-proxy

# Write nginx config (same as A3-Traefik above)
cat > iptv-nginx.conf << 'EOF'
# ... (same nginx config as A3-Traefik)
EOF

cat > docker-compose.yml << EOF
services:
  traefik:
    image: traefik
    restart: always
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.web.http.redirections.entryPoint.to=websecure"
      - "--entrypoints.web.http.redirections.entryPoint.scheme=https"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.tlschallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.email=$SSL_EMAIL"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - traefik_data:/letsencrypt
      - /var/run/docker.sock:/var/run/docker.sock:ro

  iptv-proxy:
    image: nginx:alpine
    restart: always
    volumes:
      - ./iptv-nginx.conf:/etc/nginx/conf.d/default.conf:ro
    labels:
      - traefik.enable=true
      - traefik.http.routers.iptv.rule=Host(\`$PROXY_DOMAIN\`)
      - traefik.http.routers.iptv.entrypoints=websecure
      - traefik.http.routers.iptv.tls=true
      - traefik.http.routers.iptv.tls.certresolver=letsencrypt
      - traefik.http.routers.iptv.service=iptv-svc
      - traefik.http.services.iptv-svc.loadbalancer.server.port=80

volumes:
  traefik_data:
EOF

docker compose up -d
ENDSSH
```

## A3-Bare — No Docker installed

```bash
ssh root@$VPS_IP "
  apt-get update -qq
  apt-get install -y docker.io docker-compose-plugin
  systemctl enable --now docker
  docker --version && echo 'Docker ready'
"
# Then proceed with A3-Fresh above
```

---

## A4 — DNS Setup

Find where the domain's nameservers point:
```bash
dig NS $DOMAIN +short
```

| Nameservers contain | Where to add record |
|--------------------|---------------------|
| `namecheap` | Namecheap Dashboard → Advanced DNS |
| `cloudflare` | Cloudflare Dashboard → DNS |
| `vercel` | Vercel Dashboard → Domains |
| `registrar-servers.com` | Namecheap (their default NS) |
| `hstgr` / `hostinger` | Hostinger hPanel → DNS Zone |

Add an **A record**:
- Host: `tv` (or whatever subdomain)
- Value: VPS IP
- TTL: 300

Verify propagation (wait up to 5 min):
```bash
watch -n 10 "dig +short tv.$DOMAIN"
# Wait until it returns the VPS IP
```

---

## A5 — Full verification sequence

Run these in order. Each must pass before the next.

```bash
PROXY_URL="https://tv.monipathos.com"   # adjust
IPTV_USER="your_username"
IPTV_PASS="your_password"

# 1. DNS resolves to VPS
echo "1. DNS:" && dig +short tv.$DOMAIN

# 2. SSL cert is from Let's Encrypt (not Traefik self-signed)
echo "2. SSL:" && echo | openssl s_client -connect tv.$DOMAIN:443 -servername tv.$DOMAIN 2>/dev/null | openssl x509 -noout -issuer 2>/dev/null

# 3. API auth works and server_info points to our proxy
echo "3. API:" && curl -s "$PROXY_URL/player_api.php?username=$IPTV_USER&password=$IPTV_PASS" | python3 -m json.tool | grep -E '"url"|"port"|"server_protocol"'

# 4. Stream flows (look for MPEG-TS sync byte 0x47 = 'G' in hex dump)
echo "4. Stream:" && curl -sL --max-time 10 "$PROXY_URL/live/$IPTV_USER/$IPTV_PASS/1.ts" | xxd | head -3
```

**Pass criteria:**
1. Returns VPS IP
2. Issuer contains "Let's Encrypt"
3. `url` = your proxy domain, `port` = `443`, `server_protocol` = `https`
4. First bytes start with `47 40` (MPEG-TS sync)

---

---

# SECTION B — NO VPS PATH

**The short answer:** You do NOT need a VPS — but your laptop must stay on and connected while you watch TV. There are two sub-options.

---

## B1 — Local network only (TV and laptop on same WiFi)

**Best for:** Watching at home. Zero cost. No domain needed.

The laptop runs Nginx locally. The TV app connects to the laptop's local IP on port 8080. Works entirely inside your home network — no exposure to the internet.

**Laptop requirements:** macOS or Linux, stays on while watching.

### Setup on Mac:

```bash
# Install nginx
brew install nginx

# Get your Mac's local IP
ipconfig getifaddr en0   # WiFi
# or
ipconfig getifaddr en1
# Note this IP — e.g. 192.168.1.45

# Write nginx config
IPTV_HOST="dream4k.co"
IPTV_PORT="8080"
MAC_IP="192.168.1.45"   # replace with your actual IP

cat > /opt/homebrew/etc/nginx/servers/iptv-proxy.conf << EOF
server {
    listen 8888;
    resolver 8.8.8.8 1.1.1.1 valid=30s;

    location /player_api.php {
        proxy_pass http://$IPTV_HOST:$IPTV_PORT;
        proxy_set_header Host $IPTV_HOST;
        proxy_set_header Accept-Encoding "";
        sub_filter '"url":"$IPTV_HOST","port":"$IPTV_PORT"' '"url":"$MAC_IP","port":"8888"';
        sub_filter '"port":"$IPTV_PORT"' '"port":"8888"';
        sub_filter '"server_protocol":"http"' '"server_protocol":"http"';
        sub_filter_once off;
        sub_filter_types *;
    }

    location /live/ {
        proxy_pass http://$IPTV_HOST:$IPTV_PORT;
        proxy_set_header Host $IPTV_HOST;
        proxy_redirect ~^http://([^/]+)(/.*)$ /relay/\$1\$2;
        proxy_buffering off;
        proxy_read_timeout 3600s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }

    location ~ ^/relay/([^/]+)(/.+)\$ {
        set \$cdn_host \$1;
        set \$cdn_path \$2;
        proxy_pass http://\$cdn_host\$cdn_path;
        proxy_set_header Host \$cdn_host;
        proxy_buffering off;
        proxy_read_timeout 3600s;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }

    location / {
        proxy_pass http://$IPTV_HOST:$IPTV_PORT;
        proxy_set_header Host $IPTV_HOST;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_read_timeout 3600s;
    }
}
EOF

# Start nginx
brew services start nginx

# Verify it's running
curl -s http://localhost:8888/player_api.php?username=TEST\&password=TEST | head -50
```

**In your IPTV app — use HTTP not HTTPS:**
- Server: `http://192.168.1.45` (your Mac's local IP)
- Port: `8888`
- Username / Password: as normal

**Limitation:** No HTTPS — no domain. This is fine on a local network. Your ISP cannot RST-inject local traffic.

**Make it survive reboots:**
```bash
# nginx auto-starts with brew services — nothing extra needed
# But your Mac's IP may change. To make it static:
# System Preferences → Network → Advanced → TCP/IP → Configure IPv4 → Manually
# Set IP to e.g. 192.168.1.45, router to your gateway
```

---

## B2 — Cloudflare Tunnel (laptop exposed publicly, free, no VPS)

**Best for:** Watching away from home or on a Smart TV that can't use local IPs.  
**Cost:** Free (Cloudflare Tunnel is free tier).  
**Requires:** A domain managed on Cloudflare (free to transfer/use).

Cloudflare Tunnel creates a secure encrypted tunnel from your laptop to Cloudflare's edge — no open ports, no static IP, no VPS.

### Setup:

```bash
# Install cloudflared
brew install cloudflared

# Authenticate with Cloudflare (opens browser)
cloudflared tunnel login

# Create a tunnel
cloudflared tunnel create iptv-proxy
# Note the tunnel ID printed

# Set up nginx locally first (same as B1 above, port 8888)
brew install nginx
# ... (write same iptv-nginx.conf as B1)
brew services start nginx

# Create cloudflared config
mkdir -p ~/.cloudflared
cat > ~/.cloudflared/config.yml << EOF
tunnel: YOUR_TUNNEL_ID
credentials-file: /Users/$USER/.cloudflared/YOUR_TUNNEL_ID.json

ingress:
  - hostname: tv.yourdomain.com
    service: http://localhost:8888
  - service: http_status:404
EOF

# Add DNS record via cloudflared (automatic)
cloudflared tunnel route dns iptv-proxy tv.yourdomain.com

# Run the tunnel
cloudflared tunnel run iptv-proxy

# To run as background service
cloudflared service install
```

**In your IPTV app:**
- Server: `https://tv.yourdomain.com`
- Port: `443`
- Username / Password: as normal

Cloudflare handles HTTPS and certificate automatically. Your laptop's real IP is never exposed.

**Limitation:** Cloudflare's free tier may throttle very high bitrate 4K streams. If you see buffering on 4K, a VPS is better. 1080p works fine.

---

## B3 — Comparison table

| | Local Nginx (B1) | Cloudflare Tunnel (B2) | VPS (Section A) |
|---|---|---|---|
| Cost | Free | Free | ~$5/month |
| Laptop must be on | Yes | Yes | No |
| Works away from home | No | Yes | Yes |
| HTTPS / domain | No | Yes (free) | Yes |
| 4K reliable | Yes | Sometimes | Yes |
| Setup difficulty | Easy | Medium | Medium |
| Maintenance | None | None | Near zero |

---

---

# SECTION C — APP CONFIGURATION REFERENCE

Once the proxy URL is confirmed working, configure the IPTV app:

## Xtream Codes apps (TiviMate, IPTV Smarters Pro, iboplayer Pro)

| Field | Value |
|-------|-------|
| Server / Host URL | `https://tv.yourdomain.com` (VPS/Cloudflare) or `http://192.168.1.45` (local) |
| Port | `443` (HTTPS) or `8888` (local) |
| Username | your IPTV username |
| Password | your IPTV password |

**Recommended app ranking for large playlists (10k+ channels):**
1. **IPTV Smarters Pro** — fastest channel loading, best stability
2. **TiviMate** — best UI, Android TV only
3. **iboplayer Pro** — works but slow on large lists

## M3U URL format (if app doesn't support Xtream Codes natively)
```
https://tv.yourdomain.com/get?username=USER&password=PASS&type=m3u_plus&output=ts
```

## EPG / Guide URL
```
https://tv.yourdomain.com/xmltv.php?username=USER&password=PASS
```

---

---

# SECTION D — TROUBLESHOOTING

## Channels don't load (playlist times out)

```bash
# Check API responds
curl -s --max-time 30 "https://tv.yourdomain.com/player_api.php?username=USER&password=PASS" | python3 -m json.tool | head -20
```
- If timeout: DNS not pointing to VPS, or container not running. Check `docker ps`.
- If `auth: 0`: Wrong credentials.
- If connection refused: Traefik/nginx not running. Run `docker compose up -d`.

## Channels load but won't play

```bash
# Check if stream bytes arrive (look for 47 40 in hex = MPEG-TS sync)
curl -sL --max-time 10 "https://tv.yourdomain.com/live/USER/PASS/1.ts" | xxd | head -3
```
- If 400/502: CDN redirect not being followed. Check nginx relay config.
- If bytes arrive but start with `<html`: Backend returned an error page, not a stream.
- If connection refused: Backend IPTV server is down.

## SSL cert showing Traefik self-signed (not Let's Encrypt)

```bash
echo | openssl s_client -connect tv.yourdomain.com:443 -servername tv.yourdomain.com 2>/dev/null | openssl x509 -noout -issuer
```
- If `TRAEFIK DEFAULT CERT`: DNS not propagated yet, or certbot/ACME challenge failed.
- Wait 5 minutes, then run `docker compose restart traefik`.
- Check Let's Encrypt rate limits: max 5 certs per domain per week.

## Streams buffer after a few minutes

- The CDN IP may have changed. Check nginx relay logs:
  ```bash
  docker logs n8n-iptv-proxy-1 --tail 50 2>/dev/null
  ```
- If you see `upstream sent invalid header` or `connect() failed`, the CDN rotated. The relay config handles dynamic IPs — restart the container:
  ```bash
  docker compose restart iptv-proxy
  ```

## ISP still blocking after proxy setup

- Confirm streams route through VPS: `curl -sL https://tv.yourdomain.com/live/USER/PASS/1.ts | xxd | head -1`
- If stream data arrives on Mac but not on TV: TV app is bypassing proxy and hitting backend directly. Check the `server_info` rewrite:
  ```bash
  curl -s "https://tv.yourdomain.com/player_api.php?username=USER&password=PASS" | python3 -m json.tool | grep -E '"url"|"port"|"server_protocol"'
  ```
  Must show your proxy domain, port 443, protocol https.

---

---

# SECTION E — MAINTENANCE

## What auto-renews itself
- Let's Encrypt SSL: Traefik handles renewal every 90 days automatically.
- Docker containers: all have `restart: always` — survive VPS reboots.

## What may need a manual fix (rare)
| Event | Symptom | Fix |
|-------|---------|-----|
| IPTV provider changes CDN IPs | Streams 502 | `docker compose restart iptv-proxy` |
| Provider changes API structure | Channels load, streams fail | Update `sub_filter` lines in `iptv-nginx.conf`, recreate container |
| VPS IP changes | Everything breaks | Update DNS A record |
| Let's Encrypt rate limited | SSL error | Wait 1 week, restart traefik |

## Useful one-liners to keep handy

```bash
# Check all containers are running
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Tail nginx proxy logs live
docker logs -f n8n-iptv-proxy-1

# Restart just the proxy (zero downtime for n8n)
docker compose -f /docker/n8n/docker-compose.yml restart iptv-proxy

# Full stack restart
docker compose -f /docker/n8n/docker-compose.yml up -d

# Nuke and rebuild proxy only
docker compose -f /docker/n8n/docker-compose.yml up -d --force-recreate iptv-proxy
```
