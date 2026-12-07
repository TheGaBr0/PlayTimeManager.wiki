# Web dashboard

PlayTimeManager can serve a small **read-only web page** with the data of every player: playtime, AFK time, join streaks, goals, rewards and the session journal. It runs inside the plugin, with no extra software to install.

---

## Quick start

1. In `config.yml`, set `web.enabled` to `true`.
2. Restart the server. Changes to the `web` section are not applied by `/playtimereload`.
3. Create an account from the console or in game (requires the `playtime.web` permission):
   ```bash
   /playtimeweb adduser Steve
   ```
   A random password is generated and shown **only once**. To choose your own (at least 8 characters), add it at the end: `/playtimeweb adduser Steve MyPassword123`.
4. Open `http://127.0.0.1:8765` in a browser on the same machine as the server and log in.

Running `adduser` for an existing name changes that account's password and closes its open sessions.

---

## What it shows

| Page | Content |
|------|---------|
| **Overview** | Total playtime, AFK share, players per day for the last 30 days, top players, when players join (heatmap), session statistics from the journal, and the type and size of the database |
| **Players** | Every player with sorting and search, and who is online or was online today. Click a player for their details: journal, daily trend chart, goals and join streak rewards |
| **Goals** | Every goal with its requirements, rewards and the players who completed it |
| **Rewards** | Every join streak reward with its icon, requirements and who received it or is waiting to claim it |

<table>
<tr>
<td align="center" width="50%"><a href="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-overview.png"><img src="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-overview.png" alt="Overview" width="400"></a><br><sub>Overview</sub></td>
<td align="center" width="50%"><a href="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-player.png"><img src="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-player.png" alt="Player details" width="400"></a><br><sub>Player details</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-goal.png"><img src="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-goal.png" alt="Goal details" width="400"></a><br><sub>Goal details</sub></td>
<td align="center" width="50%"><a href="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-rewards.png"><img src="https://raw.githubusercontent.com/wiki/TheGaBr0/PlayTimeManager/images/dashboard-rewards.png" alt="Join streak rewards" width="400"></a><br><sub>Join streak rewards</sub></td>
</tr>
</table>

Click an image to enlarge it.

Reward icons are loaded from a public CDN (`cdn.jsdelivr.net`), so the browser of whoever opens the dashboard needs internet access to see them. If an icon can't be loaded, a placeholder is shown instead.

Heavier queries are cached for a short time so that many people can look at the dashboard without loading the database. The overview refreshes every 30 seconds and the database size every 6 hours, so very recent changes can take a moment to show up.

---

## Configuration

```yaml
web:
  enabled: false
  bind-address: "127.0.0.1"
  port: 8765
  session-hours: 12
  trust-proxy-headers: false
  secure-cookie: false
  allowed-hosts: []
```

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `false` | Turns the dashboard on. Requires a restart |
| `bind-address` | `127.0.0.1` | The address the dashboard listens on. Leave it as is to allow only local access |
| `port` | `8765` | The port the dashboard listens on |
| `session-hours` | `12` | How long a login stays valid before the user must log in again |
| `trust-proxy-headers` | `false` | Read the visitor's address from `X-Forwarded-For`. Only enable it behind a reverse proxy you control |
| `secure-cookie` | `false` | Set to `true` when the dashboard is served over HTTPS |
| `allowed-hosts` | `[]` | Host names accepted by the dashboard. Needed when it is reached through a proxy or from the internet, for example `["stats.example.com"]` |

---

## Accounts

Each person logs in with their own username and password, so access can be given and taken away one person at a time. Accounts are stored **hashed** in `plugins/PlayTimeManager/web-users.txt`, and they have nothing to do with Minecraft accounts or permissions: they only exist for the dashboard.

Manage them with the [`/playtimeweb`](./Commands#playtimeweb) command. To cut someone off immediately, remove their account or use `/playtimeweb logout <name>`.

After **5 wrong passwords** an account is locked for **5 minutes**.

---

## Making it reachable from the internet

By default only the machine running the server can open the dashboard. There are two ways to let other people in:

| | Secure (HTTPS reverse proxy) | Not secure (direct HTTP) |
|---|---|---|
| Setup | Needs a reverse proxy and a certificate | Only needs `config.yml` and an open port |
| Passwords and sessions | Encrypted | Sent **in clear text** |
| Password and brute-force protection | Yes | Yes |
| Recommended | ✅ Yes | ⚠️ Only if you accept the risk |

In both cases a login is always required, an account is locked for 5 minutes after 5 wrong passwords, and each address can try to log in at most 10 times per minute.

### Option 1: not secure (direct HTTP)

The dashboard is exposed directly, with no encryption.

> ⚠️ **Your password travels in clear text.** Anyone able to watch the traffic between the browser and the server (for example on a public Wi-Fi) can **sniff** it, or steal the session cookie and use the dashboard as you. The password and the brute-force limit don't protect against this. If you choose this option, use a password you don't use anywhere else and avoid logging in from networks you don't trust.

```yaml
web:
  enabled: true
  bind-address: "0.0.0.0"
  port: 8765
  trust-proxy-headers: false
  secure-cookie: false
  allowed-hosts: ["play.example.com"]
```

1. Restart the server.
2. Open the port (here `8765`) in your firewall or hosting panel. On shared hosting, use a port your provider assigned to you.
3. Open `http://play.example.com:8765`.

`allowed-hosts` takes the domain or IP address you type in the browser, without `http://` and without the port. If you list any, every other name is refused. If you leave it empty, any name is accepted.

Keep `secure-cookie: false`: with `true` the browser won't keep you logged in over HTTP.

At startup the console warns `(exposed: put it behind HTTPS!)`. This is expected with this option.

### Option 2: secure (HTTPS reverse proxy)

The dashboard itself only speaks plain HTTP, so **put it behind an HTTPS reverse proxy** such as nginx or Caddy, which encrypts the traffic.

1. Keep `bind-address: "127.0.0.1"` and let the proxy forward to `http://127.0.0.1:8765`.
2. Add the public host name to `allowed-hosts`.
3. Set `secure-cookie: true`.
4. If the proxy sets `X-Forwarded-For`, set `trust-proxy-headers: true` so that the per-address login limit applies to the real visitor and not to the proxy.

Example for nginx:

```nginx
server {
    listen 443 ssl;
    server_name stats.example.com;
    # ssl_certificate ... / ssl_certificate_key ...

    location / {
        proxy_pass http://127.0.0.1:8765;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
    }
}
```

```yaml
web:
  enabled: true
  allowed-hosts: ["stats.example.com"]
  secure-cookie: true
  trust-proxy-headers: true
```

> ⚠️ Only enable `trust-proxy-headers` if every request really passes through your proxy. Otherwise visitors can fake their address.

---

## Troubleshooting

- **The page doesn't open:** make sure `web.enabled` is `true` and that you restarted the server. If the dashboard can't start, for example because another program already uses the port, the console shows `Could not start the web dashboard` with the reason. In that case change `port`.
- **"The web dashboard is disabled" from the command:** same as above, `/playtimeweb` only works while the dashboard is enabled.
- **The page shows `Forbidden`:** the host name or IP used in the browser must be listed in `allowed-hosts`.
- **Logged out right after logging in over HTTP:** set `secure-cookie` to `false`. Use `true` only with HTTPS.
- **Reward icons are missing:** the browser couldn't reach `cdn.jsdelivr.net`, or the reward uses a material with no texture, such as a player head.
