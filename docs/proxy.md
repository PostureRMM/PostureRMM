# Proxies and roaming endpoints

<!-- Mirrored verbatim to PostureRMM/PostureRMM; never edit on the hub.
Each release publishes it there — deploy/release/check-public-docs.sh. -->

A proxy is optional and runs in one of two modes:

- **Segment** (the default) is for segmented networks. Agents that cannot reach your server point at a proxy
  in their own segment, which relays for them and caches downloads.
- **Edge** is for agents outside your network, such as laptops away from the office. Start at
  [Edge mode](#edge-mode-agents-outside-your-network), then [Roaming endpoints](#roaming-endpoints).

## Set up a segment proxy

1. In the admin UI, **Endpoints → Network → Proxies → Create proxy** (or `POST /api/v1/proxies`). The dialog
   shows the secret once, in a command for Windows Server and a whole `.env` for a Docker host. Set the
   server's public URL first: both need it.
2. Start the proxy.

   **Docker host:** fetch the compose file and save the `.env` from step 1 beside it. On its last line, put the
   host agents reach the proxy by.

   ```bash
   curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.proxy.yml
   cat > .env <<'END'
   POSTURERMM_PROXY_BACKEND_URL=https://posturermm.example.com
   POSTURERMM_PROXY_ID=<id from step 1>
   POSTURERMM_PROXY_SECRET=<secret from step 1>
   POSTURERMM_PROXY_BACKEND_CA_PIN=<server CA fingerprint from step 1>
   POSTURERMM_PROXY_TLS_HOSTNAME=<proxy-host>
   END
   docker compose -f docker-compose.proxy.yml up -d
   ```

   With no route out, take `docker-compose.proxy.yml` and `proxy-image.tar` from the offline bundle instead,
   and run `docker load -i proxy-image.tar` before `up -d`.

   **Windows Server:** download `posturermm-proxy-setup.exe` from the
   [latest release](https://github.com/PostureRMM/PostureRMM/releases/latest) (your server does not host it)
   and run the line from step 1 in an elevated prompt:

   ```
   posturermm-proxy-setup.exe /BackendUrl=<server URL> /ProxyId=<id> /ProxySecret=<secret> /BackendCaPin=<fingerprint>
   ```

   `/BackendCaPin` is only for a server with its own certificate. Setup refuses a fingerprint that does not
   match the certificate the server presents; a server it cannot reach only warns. The proxy runs as the
   `PostureRMM-Proxy` service, with its cache under `C:\ProgramData\PostureRMM\Proxy`. Setup opens both of its
   ports in Windows Firewall: 8443 for agents and 8080 for installing them.
3. Name the proxy's address in `POSTURERMM_SERVER__TRUSTED_PROXIES` on your server. Without it, every audit row
   from that segment shows the proxy instead of the endpoint.
4. Open the proxy, choose **Edit** and set its **Agent address**, `https://<proxy-host>:8443`. For agents already
   installed in that segment, [change the backend URL](PRODUCTION.md#changing-the-agents-backend-url) to it.

### Install an agent through the proxy

Open **Endpoints → Enrollment → Add endpoints**, choose the proxy under **Connect through** and copy the
command. The endpoint then never needs to reach your server. It downloads the installer from
`http://<proxy-host>:8080`, because it cannot trust the proxy's certificate yet, so **port 8080 must be
reachable from it**. Afterwards the agent talks to `https://<proxy-host>:8443` and pins the proxy's CA.

A proxy is listed once it has an Agent address and has sent its first heartbeat. In any Organization but the
default one, create an install key instead: its window has the same **Connect through** choice.

## What works through a proxy

| Run live through a proxy | Windows 11 | Debian 13 |
|---|---|---|
| Paths the proxy relays | `/api/v1/agent/*`, `/repo/*` and the install paths `/install-agent.sh`, `/install.ps1`, `/install/info` and `/downloads/*` only | Same |
| Install paths on plain HTTP, port 8080 | The same four install paths, read-only; everything else is a 404 | Same |
| Install the agent through the proxy | Not proven yet | Not proven yet |
| Enroll, check-in, inventory, compliance scan, Fix gaps | Works | Works |
| Script, file upload and download, services and processes | Works | Works |
| Remote terminal | Works | Works |
| Remote desktop, event logs, tamper protection, tray and self-service | Works | n/a |
| winget app patch (download cached by the proxy) | Works | n/a |
| Linux package patch (`/repo/`) | n/a | Works |
| Agent upgrade | Not proven yet | Same-version reinstall works |
| Windows Update offline payload | Not proven yet | n/a |
| Certificate deploy | Not proven yet | Not proven yet |

## Proxy settings

Built-in defaults, then an optional TOML file (an absent one is not an error), then `POSTURERMM_PROXY_*` environment variables.

| Variable | Default | Meaning |
|---|---|---|
| `POSTURERMM_PROXY_MODE` | `segment` | `segment` or `edge`. |
| `POSTURERMM_PROXY_BACKEND_URL` | — | Where to relay. Required in segment mode; an edge proxy refuses to start with it. |
| `POSTURERMM_PROXY_ID` | — | Proxy record ID from the UI. Required. |
| `POSTURERMM_PROXY_SECRET` | — | Shared secret from the UI. Required. |
| `POSTURERMM_PROXY_BACKEND_CA_PIN` | — | Server CA fingerprint from the UI. Without it the proxy trusts only a public certificate. |
| `POSTURERMM_PROXY_TLS_HOSTNAME` | — | The host agents reach the proxy by; its certificate is issued for it. Required. |
| `POSTURERMM_PROXY_LISTEN_ADDRESS` | `0.0.0.0:8443` | Listener. |
| `POSTURERMM_PROXY_BOOTSTRAP_LISTEN_ADDRESS` | `0.0.0.0:8080` | The plain-HTTP install port, serving the four install paths and nothing else. The install commands name port 8080, so publish that port, not another one forwarded to it. On Windows Server, setup opens port 8080 whatever this says: if you change the port, add your own firewall rule for it. Not started when `TLS_ENABLED=false`, since the main listener is then plain too. |
| `POSTURERMM_PROXY_BACKEND_LISTEN_ADDRESS` | `0.0.0.0:8444` | Edge mode only: where your server's connections arrive. |
| `POSTURERMM_PROXY_EDGE_ALLOW_ENROLLMENT` | `false` | Edge mode only: `true` lets new agents enroll through the proxy. |
| `POSTURERMM_PROXY_EDGE_MAX_AGENTS` | `10000` | Edge mode only: live agent connections, 1 to 1,000,000. See [Capacity](#capacity). |
| `POSTURERMM_PROXY_EDGE_MAX_CONNECTIONS_PER_IP` | `256` | Edge mode only: open connections from one source address, 1 to 100,000. |
| `POSTURERMM_PROXY_TLS_ENABLED` | `true` | `false` serves plain HTTP. Only for a proxy behind your own TLS terminator. |
| `POSTURERMM_PROXY_TLS_CERT` / `_KEY` | — | Segment mode only: your own certificate chain and key, served instead of the minted one. An edge proxy refuses to start with either set. |
| `POSTURERMM_PROXY_LOG_LEVEL` | `info` | `debug` adds a line for every check-in, `/repo` request and download, thousands a minute on a busy proxy. |
| `POSTURERMM_PROXY_CONFIG` | `./config/posturermm-proxy.toml` | Optional TOML, mounted by you. |

## Certificates

A proxy mints its own certificate authority on first start and keeps it in the `posturermm-proxy-tls` volume.
Agents pin it, and the proxy's page in the admin UI shows the **TLS CA fingerprint**. Behind an edge proxy you
never paste a fingerprint into an agent: your server sends each one a signed list of addresses that carries them.

- **Back up the `posturermm-proxy-tls` volume.** Without it the proxy mints a new authority, and every agent
  behind a segment proxy must be re-pinned. For an edge proxy, enter the new fingerprint under **Mode**; agents
  learn it at their next check-in through any address that still answers, which is one reason to run two.
- **Changing your server's CA** means setting the new `POSTURERMM_PROXY_BACKEND_CA_PIN` on every segment proxy.
- **An edge proxy always uses its own certificate.** Agents would refuse one from any other issuer, a public
  one included.

## Upgrade a proxy

Replace `docker-compose.proxy.yml` with the new release's, remove any `POSTURERMM_VERSION` you set in `.env`,
and start it again:

```bash
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.proxy.yml
docker compose -f docker-compose.proxy.yml up -d
```

Offline, copy `docker-compose.proxy.yml` and `proxy-image.tar` from the new bundle instead, and run
`docker load -i proxy-image.tar` before `up -d`. The certificate authority survives, so agents and your server
keep their pin. Once the proxy is healthy,
`docker image rm ghcr.io/posturermm/posturermm-proxy:<previous version>` frees the old image; delete the copied
tar too.

An edge proxy and your server connect at any mix of versions, but upgrade the server first or soon after. A
server at 1.45.0 or older allows 200 agent connections through an up-to-date edge proxy: further agents still
check in, but get no remote session or live action until you upgrade the server.

## Health and load

- **`GET /health`** answers **503** with `{"status":"degraded","backend_reachable":false}` when the proxy cannot
  reach your server. Read that as "server down", not "proxy down": serving from cache is correct then.
- **A proxy is offline** after 3 minutes without a heartbeat.
- **Loaded** marks a proxy at 8,000 open connections, so you can add one before it fills. A super admin changes
  the figure in the **Proxy load warning** card on the **Proxies** page.
- **"Not reported"** means the proxy is too old to report its load.
- **Live sessions** are counted by your server, so a server restart empties the figure.

**Proxies** also warns when assignments leave agents without a fallback. Only active
endpoints you can see are counted, and each count opens exactly those:

| Warning | It means |
|---|---|
| Only one internet-facing proxy | One edge proxy exists and endpoints are sent to it, so they have no backup. |
| Endpoints off their assigned proxy | A manual assignment names a primary, and the endpoint last reported another address: the secondary, or your server. |
| Endpoints with no working secondary | A manual assignment's secondary is missing, has no agent address or is offline. |

## Edge mode: agents outside your network

You run an edge proxy on a server at your edge, such as a DMZ host, with port 8443 open to the internet.
**Your server opens the connection to the proxy; nothing connects from the edge into your network.** Every
instruction your server sends is signed, so the proxy can delay one but never forge one.

1. In the admin UI, **Endpoints → Network → Proxies → Create proxy**. Choose **Edge** and enter its **Agent
   address**, `https://<proxy-host>:8443`. For laptops that are never on your network, also tick **Let new
   endpoints enroll through this proxy** ([details](#enroll-roaming-endpoints)). The dialog shows the `.env`
   once: copy it.
2. On the edge host, save that `.env`, fetch the compose file beside it and start the proxy:

   ```bash
   curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.proxy.yml
   docker compose -f docker-compose.proxy.yml up -d
   docker compose -f docker-compose.proxy.yml logs proxy | grep "TLS CA fingerprint"
   ```

3. Open the proxy, choose **Mode** and enter the fingerprint it logged and the **Dial address**: the proxy's port
   8444 as your server reaches it, such as `proxy.example.com:8444` or `10.0.5.10:8444`. Your server connects
   within a minute. It checks the proxy's certificate first, against the fingerprint and the host in the Agent
   address, and never sends the secret to a proxy that fails. If your server's log says
   `the proxy's certificate is not for <host>`, correct the Agent address: it must name the proxy's
   `POSTURERMM_PROXY_TLS_HOSTNAME`.
4. Open the firewall, and nothing else:

   | From | To | Port |
   |---|---|---|
   | The internet | The edge host | 8443, where the proxy listens |
   | Endpoints installing through the proxy | The edge host | 8080, the plain-HTTP install port; only while you install |
   | Your server | The edge host | 8444, and from nowhere else |
   | The edge host | Your network | Nothing |

To serve agents on 443 instead, forward 443 to the proxy's 8443 and enter `https://<proxy-host>` as the Agent
address.

Good to know:

- **While your server is not connected,** during a restart for example, agents get a "try again" answer and
  resend what they had; nothing is lost. `GET /health` on the proxy says whether your server is connected.
- **Regenerating the secret** takes effect on your server at once: put the new one in the proxy's `.env` and
  recreate it with `docker compose -f docker-compose.proxy.yml up -d`.
- **Switching back to Segment** (**Mode → Segment**) drops your server's connection. The agents that use the proxy
  move to their secondary or your server until the proxy's `.env` points at your server again.
- **Remote desktop, terminal and file transfers** use connections of their own, so a large transfer never holds up
  other agents' check-ins.
- **Downloads are not cached** at the edge, and the proxy runs no network scans.

## Roaming endpoints

Laptops that leave your network stay managed through two edge proxies and one assignment that tells the
endpoints to use them. Think of two DNS servers: the second answers when the first does not.

```
internet ──8443─▶ edge proxy 1 ◀──8444──┐
                  (DMZ)                  your server (LAN only)
internet ──8443─▶ edge proxy 2 ◀──8444──┘   dials out to both
```

Your server itself is never published. It is the last address on every endpoint's list, used when the laptop
is back on your network.

### Run two proxies

1. Set up a second [edge proxy](#edge-mode-agents-outside-your-network) exactly as the first, with its own ID,
   secret, host name and dial address. Give each its **Agent address**: a proxy without one is never sent to any
   agent.
2. Under **Endpoints → Network → Proxies → Assignments**, choose **Create assignment**. Pick its **Mode** (below),
   the **Primary** and **Secondary** proxy, and who it applies to. Only an administrator with organization-wide
   scope can do this. When several assignments reach an endpoint, the most specific wins: an endpoint, then a
   group, a tag, a site, the whole fleet; among equals the oldest.
3. Let each roaming laptop check in once from a place that reaches your server. It receives its list then, and
   keeps it across restarts. Agents from before assignments existed ignore the list.

### How an endpoint chooses

- **Manual**: the primary, then the secondary, then your server; the first that answers.
- **Automatic**: no order. The endpoint times every proxy that has an agent address, and your server, and takes
  the fastest: the median of three connections, five seconds at most each.

The endpoint then **stays there**, and chooses again only when:

- the agent starts, or your server sends it a newer list;
- three check-ins in a row get no answer, a server error or a proxy's "try again", and at every third failure after that;
- its live connection to your server keeps failing to reconnect;
- an edge proxy answers that it is full;
- its network changes, once the network has been quiet for five seconds.

A **manual** endpoint that has left its primary tries it again every 15 minutes and moves back as soon as one
try succeeds. The console learns of the move at the next check-in. An **automatic** endpoint stays on the
fastest address until its next choice.

On Linux endpoints, `apt` and `dnf` fetch their packages through the address the agent chose.

### When no address answers

The endpoint keeps what it could not deliver and goes on trying. The console sees only that its **Last seen**
stops moving, and the offline alert fires as for any silent endpoint. The fault is in the endpoint's own
network, such as a captive portal or a firewall blocking 8443: test from the endpoint to each proxy's host name
on 8443.

Once it checks in again, the **Proxy** row on the device's **Overview** shows the address it is on, why, and the
last *No proxy reachable from T1 to T2* it recorded, in UTC. The back-online notice names the same stretch when it
ended after the alert fired, so a dead laptop reads differently from a broken proxy. An endpoint
that fell back to your server records nothing, because it was never without a way in.

### Enroll roaming endpoints

**An edge proxy refuses enrollment by default** (403), because it faces the internet. Until you allow it, enroll
laptops on the office network, then let them roam.

To enroll a laptop that is never on the office network:

1. Tick **Let new endpoints enroll through this proxy** when you create the proxy. For one you created without it,
   add `POSTURERMM_PROXY_EDGE_ALLOW_ENROLLMENT=true` to its `.env` and recreate it:

   ```bash
   docker compose -f docker-compose.proxy.yml up -d
   ```

2. Open the proxy's port 8080 to the internet while you install.
3. Open **Endpoints → Enrollment → Add endpoints**, choose the proxy under **Connect through**, and run the
   command on the laptop.

Your approval queue and install keys still gate admission.

### Capacity

An edge proxy holds up to **10,000** live agent connections. The next agent gets a `503` with `proxy_full` and
chooses another address at once. With two proxies, size each to carry the other's endpoints should one fail.

Two settings in the proxy's `.env` change the limits (or `max_agents` and `max_connections_per_ip` under
`[edge]` in its TOML file):

- `POSTURERMM_PROXY_EDGE_MAX_AGENTS`. The compose file raises the open-file limit to 65,536, enough for about
  60,000.
- `POSTURERMM_PROXY_EDGE_MAX_CONNECTIONS_PER_IP`. Raise it for a site with more than 256 endpoints behind one
  public address.

---

Back to [Production](PRODUCTION.md), the [quickstart](quickstart.md) or the [README](../README.md).
