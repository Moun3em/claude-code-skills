# Claude Code Skills

Reusable slash commands for [Claude Code](https://claude.ai/code) and Cursor.

## Install any skill in 30 seconds

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/Moun3em/claude-code-skills/main/<skill-name>.md \
  -o ~/.claude/commands/<skill-name>.md
```

Then in any Claude Code session, type `/<skill-name>` to invoke it.

---

## Available Skills

### `/iptv-proxy` — IPTV Bypass Proxy

**Problem:** ISP is blocking or RST-injecting your IPTV streams.  
**What it does:** Guides Claude Code to build a full HTTPS reverse proxy on your VPS (or laptop) that tunnels IPTV traffic, rewrites CDN redirects, and gets you a valid SSL cert — automatically.

**Covers:**
- VPS path: works with any existing Traefik/Docker setup (e.g. n8n on Hostinger)
- No-VPS path: local nginx on Mac (same WiFi) or Cloudflare Tunnel (free, anywhere)
- Server URL discovery when you only have a username and password
- App configuration for IPTV Smarters Pro, TiviMate, iboplayer, GSE, and more
- Full troubleshooting and maintenance reference

```bash
# Install
curl -fsSL https://raw.githubusercontent.com/Moun3em/claude-code-skills/main/iptv-proxy.md \
  -o ~/.claude/commands/iptv-proxy.md
```

Then type `/iptv-proxy` in Claude Code.

---

## How skills work

Each `.md` file in `~/.claude/commands/` becomes a slash command in Claude Code.  
Claude reads the file as its operating instructions and executes the task end-to-end.

Skills are written to be executed by Claude, not humans — they contain verification steps, branching logic, and exact commands to run at each stage.

## Contributing

PRs welcome. Each skill should be a single self-contained `.md` file that Claude Code can follow without any external dependencies beyond what it installs itself.
