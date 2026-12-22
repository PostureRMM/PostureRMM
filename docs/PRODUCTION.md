# PostureRMM Production Deployment

<!-- Mirrored verbatim to PostureRMM/PostureRMM; never edit on the hub.
Each release publishes it there — deploy/release/check-public-docs.sh. -->

[quickstart.md](quickstart.md) installs the stack,
[configuration.md](configuration.md) lists settings,
[sso.md](sso.md) sets up single sign-on and [mcp.md](mcp.md) connects an AI
client.

## Architecture

```
Browser / Agent → HTTPS/443 → backend → db:5432
                                (terminates TLS and serves /api, /health,
                                 /install, /downloads, /winget, /repo, and the
                                 MiniJinja + HTMX admin UI at /)
HTTP bootstrap → HTTP/80 ───────┘

bastion → HTTPS → Feed API
bastion → HTTP  → backend:3000 (admin API, status, sync)
```

There is no separate web tier. The backend's `:80` listener redirects to HTTPS
except for the plaintext
`/install.ps1`, `/install-agent.sh` and `/downloads/*` bootstrap paths, and its
`:3000` plane is never published. Only the Bastion reaches the feed.

## License

PostureRMM is proprietary software, licensed under the
[End-User License Agreement](../LICENSE) shipped with every release; installing
or running it accepts those terms. PostureRMM is in beta. It is free for up to 50
endpoints, with every feature; paid plans are not available yet. Only builds we
publish are covered.

## TLS and agent trust

**The default install is self-signed, and agents pin the certificate
authority.** Nothing is obtained before your first endpoint enrolls: a fresh
install works offline on a LAN with no domain.

Agents do *not* use the system root store on a default install. The install
script stamps the CA's SHA-256 fingerprint into the agent, which then checks
chain, validity and hostname against a trust anchor of exactly one certificate.

Two consequences:

- **Rotating the leaf is safe.** Changing `POSTURERMM_DOMAIN` re-mints only the
  leaf; the CA is reused, so enrolled agents keep working.
- **Replacing the CA is a fleet event, but not a manual one.** It happens on
  first boot, or when you remove `ca.crt` + `ca.key` or move between a public
  and a private certificate. Enrolled agents lose their
  transport, then recover on their own: after a few failed check-ins each asks
  the `:80` bootstrap listener for the current authority and adopts it **only**
  if the server can prove it knows that endpoint's enrollment secret; the fleet
  reconverges within minutes. Losing both files costs agents nothing, only what
  trusted the old CA by hand (browsers, trust stores, tools). Back both up.

**The pin is delivered over plain HTTP.** Port 80 serves `/install.ps1`
deliberately: with a self-signed certificate a fresh endpoint cannot validate an
HTTPS fetch. Enrollment roots in one unauthenticated fetch on your LAN, which
pinning narrows to a single request; the approval queue gates admission.
**With a real certificate** the install screens lead with the `https://`
one-liner, so no one on the path can rewrite a SYSTEM script; a labelled
`http://` form below it serves Windows Server 2016, whose PowerShell cannot
complete the HTTPS fetch.

**Add endpoints** says which of these applies to your server. Under a
self-signed certificate its *Is this safe?* line explains that the first
download is plain HTTP because a new endpoint cannot check the server's own
certificate yet, and that putting a trusted certificate in front of the server
(Let's Encrypt or your own CA) makes the command `https://` by itself.

**Download and verify** is the same command with a check in front of it, for
reviewers who want the script pinned before it runs as SYSTEM or root. It
downloads `install.ps1` (Windows) or `install-agent.sh` (Linux) over the same
hop, compares the script's SHA-256 with the value printed on the HTTPS page and
runs it only on a match; on a mismatch it stops with an error and runs nothing.
Windows uses `Get-FileHash`, which PowerShell 5.1 and Server 2016 have; Linux
uses `sha256sum -c`. The hash is of the script this server hands out, not of the
agent package, and the script carries your server address, trust anchor, the
current agent release and, for a keyed command, the install key. So the hash
changes with each agent upgrade and with each key: copy the command from the
page or the key dialog each time, never from an old note. A release that lands
between loading the page and running the command also fails the check; reload
and copy again.

[configuration.md](configuration.md) covers bringing your own certificate. If your
*edge* (a reverse proxy, a tunnel) terminates TLS with a certificate the backend
never generated, set `POSTURERMM_SERVER__AGENT_TRUST_MODE=system_roots`.

## Fronting the backend with your own proxy

[configuration.md](configuration.md) explains why
`POSTURERMM_SERVER__TRUSTED_PROXIES` defaults to empty; running the stack as
shipped, there is nothing to do. With your own terminator in front, three
settings are required:

1. **`POSTURERMM_SERVER__TRUSTED_PROXIES` = your terminator's address.** Skip
   it and every request resolves to the proxy: audit rows record the proxy, not
   the actor, and ten failed logins from anywhere return 429 to every user. The
   backend warns once on a forwarding header from an untrusted address: that
   means this setting is missing. The proxy must send `X-Forwarded-For` with
   the client it saw as the last entry (nginx `$proxy_add_x_forwarded_for`,
   Caddy's default). `X-Real-Ip` is ignored unless you also set
   `POSTURERMM_SERVER__TRUST_X_REAL_IP=true`, which is only safe when the proxy
   overwrites that header (nginx `proxy_set_header X-Real-IP $remote_addr;`).
2. **`Strict-Transport-Security` is your terminator's to send.** The backend
   sends HSTS only when it terminates TLS itself.
3. **Forward `Host` unchanged** (nginx: `proxy_set_header Host $host;`).
   Browsers lacking `Sec-Fetch-Site` must send an `Origin` matching `Host`, or
   their forms get 403 `cross-origin request refused`.

List a PostureRMM **proxy**'s address here too, so agent audit rows name
the agent, not the proxy.

## Bastion in a DMZ

By default the Bastion runs beside the backend at `http://bastion:8300` and shares
a bearer secret the backend generates on first boot.

For a split topology (Bastion on a DMZ host, backend/db/admin UI in the
protected zone) the hosts cannot share that volume. Generate one secret with
`openssl rand -hex 32` and put it in the `.env` beside each compose file. The
Bastion serves HTTPS itself from a certificate it mints on first start, and the
server pins it: there is no reverse proxy to run and no certificate to buy.

1. **On the DMZ host** — take
   [`docker-compose.bastion.yml`](https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.bastion.yml)
   from the release page, then create
   `.env` beside it with the generated secret, the
   Installation ID from the protected-zone console (Settings → Deployment →
   License & this install) and the name the protected zone reaches this host by
   (a DNS name or an IP address) — the compose refuses whichever is absent. The
   release's version is already in the file you downloaded; set
   `POSTURERMM_VERSION` only to run a different one:
   ```bash
   POSTURERMM_BASTION__SECRET=<generated-64-character-hex-value>
   POSTURERMM_FEED__DEPLOYMENT_ID=<installation-id-from-the-console>
   POSTURERMM_SERVER__TLS_HOSTNAME=bastion.dmz.example
   docker compose -f docker-compose.bastion.yml up -d
   docker compose -f docker-compose.bastion.yml ps   # healthy after ~30 s
   docker compose -f docker-compose.bastion.yml logs bastion | grep fingerprint
   ```
   A DMZ host with no route out takes two files from the release's offline
   bundle (`posturermm-offline-vX.Y.Z.tar.gz`, extracted on any machine)
   instead: `docker-compose.bastion.yml` and `bastion-image.tar`, the Bastion
   image alone. Copy both to the host and run
   `docker load -i bastion-image.tar` before the first `up -d`.

   The `logs` command prints `TLS CA fingerprint: <64 hex characters>`. The
   certificate lives on the `posturermm-bastion-data` volume, so the fingerprint
   survives restarts and upgrades; deleting the volume mints a new one.
2. **On the protected-zone host** — leave `docker-compose.yml` as-is; set
   these in `.env`. The host in the URL must be the TLS hostname from step 1,
   because the server checks the name in the certificate:
   ```bash
   POSTURERMM_BASTION__URL=https://bastion.dmz.example:8300
   POSTURERMM_BASTION__SECRET=<the-same-generated-64-character-hex-value>
   POSTURERMM_BASTION__CA_PIN=<the-fingerprint-from-step-1>
   BASTION_ENABLED=0   # this host starts no Bastion container of its own
   docker compose up -d   # recreates what changed and removes the idle Bastion
   ```
   The Bastion this host ran before the split left two volumes behind. Nothing
   uses them now, and they can go (`<project>` is the install directory's name,
   `posturermm` for a default install; `docker volume ls | grep bastion` lists them):
   ```bash
   docker volume rm <project>_posturermm-bastion-auth <project>_posturermm-bastion-data
   ```
   A wrong or malformed pin stops the server at start with a message naming
   `POSTURERMM_BASTION__CA_PIN`; there is no setting that skips the check.
3. **Verify authentication** — every `/api/v1/*` route requires
   `Authorization: Bearer <secret>`; a wrong or missing value returns `401`
   naming `POSTURERMM_BASTION__SECRET`.
4. **Verify feed reachability** —
   ```bash
   # /health answers only "the process is listening", which is all the container
   # healthcheck may ever mean. /health/ready reports whether the Bastion can
   # reach the feed and where its identity came from. Both /health endpoints are
   # public — the container healthcheck and any load balancer need them without
   # the shared secret — and neither names a secret: /health/ready reports THAT
   # an identity is set, never its value. /health/ready ALWAYS answers 200: a
   # Bastion with its connection closed is doing what it was told, and a
   # probe in front of it must not restart it.
   curl -sk https://localhost:8300/health/ready   # on the DMZ host
   {"verdict":"rejected",
    "deployment_id":{"configured":false,"last_attempt_source":"unset"},
    "upstream":{"feed_origin":"https://feed.posturermm.com",
                "last_success_unix":null,"last_success_seconds_ago":null,
                "last_attempt_unix":1756500000,"last_attempt_seconds_ago":12,
                "last_attempt_outcome":"http_error","last_attempt_status":401}}
   ```

   | `verdict` | What it means |
   |---|---|
   | `contacted` | a feed fetch has succeeded; `last_success_seconds_ago` says how long ago |
   | `not_yet_contacted` | an identity exists but nothing has succeeded yet — the normal reading while the Bastion connection is closed, and not an alarm |
   | `rejected` | the feed refused the identity; `last_attempt_status` carries the `401`/`403` |
   | `awaiting_first_request` | no identity configured and no request has arrived yet. A co-located Bastion learns its identity from the backend's first pull, so a fresh install reads this for its first seconds; not an alarm |
| `misconfigured` | a request arrived with no identity from any source and nothing has succeeded — set `POSTURERMM_FEED__DEPLOYMENT_ID` to the Installation ID from the console (Settings → Deployment → License & this install) |

5. **Firewall** — protected zone → DMZ, outbound only, to port 8300 on the
   Bastion. No inbound rule from the DMZ is required or supported; the Bastion
   never initiates a connection inward.

The shared secret authenticates the backend and the pin authenticates the
Bastion; the hop is encrypted.

Changing the split URL, secret or pin means updating `.env` and recreating the
backend container; a changed secret needs the same value on the Bastion host.

**Upgrading the split Bastion.** On the DMZ host, replace
`docker-compose.bastion.yml` with the new release's (its version is baked in, so
`.env` needs no edit; a `POSTURERMM_VERSION` you set there still wins, so remove
it) and run `docker compose -f docker-compose.bastion.yml up -d`, which pulls the
new image. Offline, copy `docker-compose.bastion.yml` and `bastion-image.tar` from
the new bundle to the host instead, and run `docker load -i bastion-image.tar`
before `up -d`. The certificate and its pin live in
the `posturermm-bastion-data` volume and survive, so the server needs no change.
Once it is healthy, `docker image rm ghcr.io/posturermm/posturermm-bastion:<previous
version>` frees the old image; delete the copied tar too. Size that volume for the
Windows Update offline catalog, about 0.7 GB, which it caches at the first scan.

A SuperAdmin sets the sync interval on System health → Bastion: 15 minutes to 24 hours, hourly by default.

## Proxy container

A proxy is optional and runs in one of two modes. **Segment** (the default) is for
segmented networks: agents that cannot reach the backend point at a proxy in their
own segment, which relays for them and caches downloads. **Edge** is for agents
outside your network, such as laptops away from the office (see
[Edge mode](#edge-mode-agents-outside-your-network)). It ships as the release
download `docker-compose.proxy.yml`, also in the offline bundle beside `proxy-image.tar`, its image alone.

On **Windows Server**, run `posturermm-proxy-setup.exe` from the release instead: it asks for the
values in step 1 below and runs the proxy as the `PostureRMM-Proxy` service on port 8443, with its
cache under `C:\ProgramData\PostureRMM\Proxy`. Before it installs anything, setup checks the server
URL and the fingerprint. On an `https://` server it reads the certificate the server presents (no
internet needed; the proxy secret is never sent): a server this computer does not trust needs the
fingerprint, and one that does not match what the server presents is refused, showing both values.
Setup never fills the fingerprint in for you. A server it cannot reach only warns, since the proxy may be
installed before its network path is open.

### Registering it

1. In the admin UI, **Endpoints → Network → Proxies → Create proxy** (or `POST /api/v1/proxies`). The
   "Proxy created" dialog shows the one-shot secret in both install forms. **Windows Server** is one
   line to run from an elevated prompt: `posturermm-proxy-setup.exe /BackendUrl=<server URL>
   /ProxyId=<id> /ProxySecret=<secret>`, plus `/BackendCaPin=<fingerprint>` on a self-signed server.
   **Docker host** is the ID, the secret, the server URL and, on a self-signed server, the server CA
   fingerprint, each to paste into `.env` below. The server URL is the server's public URL; with none set the
   Windows group asks you to set it first and shows no line. The server does not host the installer: take it
   from the release.
2. On a Docker host in the segment, fetch it and write `.env` beside it:

```bash
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.proxy.yml
cat > .env <<'EOF'
POSTURERMM_PROXY_BACKEND_URL=https://posturermm.example.com
POSTURERMM_PROXY_ID=<id from step 1>
POSTURERMM_PROXY_SECRET=<secret from step 1>
POSTURERMM_PROXY_BACKEND_CA_PIN=<server CA fingerprint from step 1>
POSTURERMM_PROXY_TLS_HOSTNAME=<proxy-host>
EOF
docker compose -f docker-compose.proxy.yml up -d
```

   A host with no route out takes `docker-compose.proxy.yml` and `proxy-image.tar` from the
   offline bundle instead of the download, and runs `docker load -i proxy-image.tar` before
   `up -d`.

3. Point that segment's agents at `https://<proxy-host>:8443`, the host named
   in `POSTURERMM_PROXY_TLS_HOSTNAME`. The proxy injects `X-Forwarded-For` and `X-Proxy-ID`, so the audit
   log records the real endpoint — provided
   `POSTURERMM_SERVER__TRUSTED_PROXIES` names the proxy's address. Omit it and
   every row from that segment shows the proxy.
4. To install the agent on an endpoint that reaches only the proxy: set the proxy's
   **Agent address** (open the proxy, choose **Edit**, enter `https://<proxy-host>:8443`), then
   open **Endpoints → Enrollment → Add endpoints**, choose the proxy under **Connect through**
   and copy the command. Every command on the page (Linux, PowerShell and MSI) then starts from
   the proxy, so the endpoint never needs to reach your server. A proxy is listed once it has an
   Agent address and has reported its CA fingerprint, which its first heartbeat does. The
   endpoint downloads the installer from `http://<proxy-host>:8080`, the proxy's plain-HTTP
   install port, because it cannot yet trust the proxy's own CA; that port must be reachable from
   it (see `POSTURERMM_PROXY_BOOTSTRAP_LISTEN_ADDRESS` below). Once installed, the agent talks
   to `https://<proxy-host>:8443` and pins the proxy's CA.

### What works through a proxy

| Run live through a proxy | Windows 11 | Debian 13 |
|---|---|---|
| Paths the proxy relays | `/api/v1/agent/*`, `/repo/*` and the install paths `/install-agent.sh`, `/install.ps1`, `/install/info` and `/downloads/*` only | Same |
| Install paths on plain HTTP, port 8080 | The same four install paths, read-only; everything else is a 404 | Same |
| Install the agent through the proxy (the **Connect through** choice on Endpoints → Enrollment → Add endpoints) | Not proven yet | Not proven yet |
| Enroll, check-in, inventory, compliance scan, Fix gaps | Works | Works |
| Script, file upload and download, services and processes | Works | Works |
| Remote terminal | Works | Works |
| Remote desktop, event logs, tamper protection, tray and self-service | Works | n/a |
| winget app patch (download cached by the proxy) | Works | n/a |
| Linux package patch (`/repo/`) | n/a | Works |
| Agent upgrade | Not proven yet | Same-version reinstall works |
| Windows Update offline payload | Not proven yet | n/a |
| Certificate deploy | Not proven yet | Not proven yet |

### Configuring it

Built-in defaults, an optional TOML file, then `POSTURERMM_PROXY_*` environment
variables. The image ships no config file; an absent one is not an error.

| Variable | Default | Meaning |
|---|---|---|
| `POSTURERMM_PROXY_MODE` | `segment` | `segment` or `edge`. |
| `POSTURERMM_PROXY_BACKEND_URL` | — | Where to relay. Required in segment mode; an edge proxy refuses to start with it. |
| `POSTURERMM_PROXY_ID` | — | Proxy record ID from the UI. Required. |
| `POSTURERMM_PROXY_SECRET` | — | Shared secret from the UI. Required. |
| `POSTURERMM_PROXY_BACKEND_CA_PIN` | — | Server CA fingerprint from the UI; omit for a real certificate. |
| `POSTURERMM_PROXY_TLS_HOSTNAME` | — | The host agents reach the proxy by; its certificate is issued for it. Required. |
| `POSTURERMM_PROXY_LISTEN_ADDRESS` | `0.0.0.0:8443` | Listener. |
| `POSTURERMM_PROXY_BOOTSTRAP_LISTEN_ADDRESS` | `0.0.0.0:8080` | The plain-HTTP install surface: `GET`/`HEAD` of `/install.ps1`, `/install-agent.sh`, `/install/info` and `/downloads/*` and nothing else. An endpoint fetches its installer here before it trusts the proxy's CA, so **port 8080 must be reachable from the endpoints that install through the proxy**; the commands on Add endpoints name `http://<proxy-host>:8080`, so publish that port, not another one forwarded to it. Not started when `TLS_ENABLED=false`, since the main listener is then plain too. |
| `POSTURERMM_PROXY_BACKEND_LISTEN_ADDRESS` | `0.0.0.0:8444` | Edge mode only: where your server's connections arrive. |
| `POSTURERMM_PROXY_EDGE_ALLOW_ENROLLMENT` | `false` | Edge mode only: `true` lets new agents enroll through the proxy. |
| `POSTURERMM_PROXY_TLS_ENABLED` | `true` | `false` is the plaintext opt-out. See the TLS note below. |
| `POSTURERMM_PROXY_TLS_CERT` / `_KEY` | — | Segment mode only: your own certificate chain and key, served instead of the minted one. An edge proxy refuses to start with either set. |
| `POSTURERMM_PROXY_LOG_LEVEL` | `info` | `debug` adds one line for every check-in and `/repo` request the proxy relays and every download it streams, which on a busy proxy is thousands of lines a minute. At `info`, read the proxy's load on its page (Check-ins per minute). |
| `POSTURERMM_PROXY_CONFIG` | `./config/posturermm-proxy.toml` | Optional TOML, mounted by you. |

**TLS.** The proxy serves HTTPS from a CA it mints and keeps in the
`posturermm-proxy-tls` volume; agents pin it, and its page in the admin UI shows
the **TLS CA fingerprint**. Losing the volume means re-pinning every agent behind
the proxy. `TLS_ENABLED=false` is only for a proxy behind your own TLS
terminator. With no `BACKEND_CA_PIN` the proxy trusts only a public certificate,
and changing the server's CA means re-pinning every proxy.

**Upgrading a proxy.** Replace `docker-compose.proxy.yml` with the new release's
(its version is baked in, so `.env` needs no edit; remove any `POSTURERMM_VERSION`
you set there) and run `docker compose -f docker-compose.proxy.yml up -d`, which
pulls the new image. Offline, copy `docker-compose.proxy.yml` and `proxy-image.tar`
from the new bundle to the host instead, and run `docker load -i proxy-image.tar`
before `up -d`. The minted CA lives in the
`posturermm-proxy-tls` volume and survives, so agents and your server keep their pin.
Once it is healthy, `docker image rm ghcr.io/posturermm/posturermm-proxy:<previous
version>` frees the old image; delete the copied tar too.

**Liveness.** `GET /health` answers **503** with
`{"status":"degraded","backend_reachable":false}` when the backend is
unreachable; treat that as "backend down", not "proxy down", since serving from
cache is correct then. A proxy is offline after 3 minutes
without a heartbeat (three missed 60s beats), and **Proxies** shows it as such.

**Load.** Each heartbeat carries the agent connections the proxy holds open, its
check-ins per minute and how many connections it has refused at its cap (an edge
proxy only). **Proxies** shows them as Connections and Load, and on the proxy's
page. A proxy marks as **Loaded** at 8,000 open connections, against the 10,000
it is built for, so you can add one before it fills. A super admin changes the
figure on the **Proxies** page, in its **Proxy load warning** card; it applies at the
next page load. A proxy older than this release reports none of it, and the page says
"Not reported" rather than showing zero.

**Warnings above the list.** **Proxies** warns, only while it is true, when
proxy assignments leave agents without a fallback. *Only one internet-facing
proxy* means exactly one edge proxy exists and an endpoint is sent to it, so
roaming endpoints have no backup. *Endpoints off their assigned proxy* counts
agents under a manual assignment whose primary has an agent address and whose
last reported address is any other: the secondary, or the backend itself, which
counts as off. An agent that has reported no address yet (an older agent) is not
counted, and an automatic assignment has no primary to be off. *Endpoints with no
working secondary* counts agents under a manual assignment whose secondary is
missing, has no agent address, or is offline (after 3 minutes without a heartbeat). Only
active endpoints you can see are counted, and each count opens exactly those
endpoints in **Endpoints**. The **Live sessions** column and the proxy's page
show the remote sessions (RDP, terminal, files) open now on endpoints last seen
through that proxy. The proxy cannot count them, so the server counts its own
open sessions at each page load; a server restart empties the figure.

### Edge mode: agents outside your network

An edge proxy keeps laptops managed when they are off your network. You run it on
a server at your edge, such as a DMZ host, with port 8443 open to the internet.
**Your server opens the connection to the proxy; nothing connects from the edge
into your network.** Every instruction your server sends is signed, so the proxy
can delay one but never forge one. An install with no edge proxy makes no such
connection.

1. In the admin UI, **Endpoints → Network → Proxies → Create proxy**. Choose
   **Edge** and enter its **Agent address**, `https://<proxy-host>:8443`.
   To let laptops that are never on your network enroll through it, tick **Let new
   endpoints enroll through this proxy**; it is off by default
   ([details](#enrolling-roaming-endpoints)).
   The dialog shows the `.env` once, with the enrollment line when you ticked the box; copy it. Your server seals the secret for
   an edge proxy, so you never type it back.
2. On the edge host, fetch `docker-compose.proxy.yml` as above, save that `.env`
   beside it and start the proxy. Copy the `TLS CA fingerprint` it logs:

```bash
docker compose -f docker-compose.proxy.yml up -d
docker compose -f docker-compose.proxy.yml logs proxy | grep "TLS CA fingerprint"
```

3. Open the proxy, choose **Mode** and enter the **Dial address**, the proxy's
   port 8444 as your server reaches it (`proxy.example.com:8444`, or an
   internal address like `10.0.5.10:8444`), and the **Proxy CA fingerprint**
   from step 2. Your server connects within a minute, and the proxy shows as
   online at its next heartbeat. Before it sends anything, your server checks
   the proxy's certificate against that fingerprint and against the host in
   the Agent address, so the certificate must carry that host (the proxy's
   `POSTURERMM_PROXY_TLS_HOSTNAME`, never the dial address when they differ): a
   proxy that fails the check never receives the secret. When the certificate
   does not name that host, your server's log says so (`the proxy's certificate is
   not for <host>`) and the fix is the Agent address; a wrong fingerprint is
   reported as one.
4. Open the firewall:

   | From | To | Port |
   |---|---|---|
   | The internet | The edge host | 8443, where the proxy listens |
   | Endpoints installing through the proxy | The edge host | 8080, the plain-HTTP install port; only while you install |
   | Your server | The edge host | 8444, and from nowhere else |
   | The edge host | Your network | Nothing |

To serve agents on 443 instead, forward 443 to the proxy's 8443 and enter
`https://<proxy-host>` as the Agent address.

Then assign the proxy to your roaming endpoints, as
[Roaming endpoints](#roaming-endpoints) describes. Agents trust the proxy by
its TLS CA fingerprint, exactly as with a segment proxy.

Good to know:

- **New agents cannot enroll through an edge proxy** unless you opt in
  ([details](#enrolling-roaming-endpoints)); until then, enroll on the office network.
- **While your server is not connected,** for example during a restart, agents get
  a short "try again" answer and resend what they had; nothing is lost.
  `GET /health` on the proxy reports whether your server's connections are open.
- **Switching an edge proxy back to Segment** drops your server's connection to
  it. The Mode form says so before you save, with the number of agents that use
  the proxy, and asks once (not at all while your server has never connected to
  it). Those agents use their secondary proxy or your
  server until the proxy's `.env` points at your server again.
- **Remote desktop, terminal and file transfers** travel on connections of their
  own, so a large transfer never holds up other agents' check-ins.
- **Downloads are not cached** at the edge, and the proxy runs no network scans.
- **Regenerating the secret** of an edge proxy takes effect on your server at
  once: put the new secret in the proxy's `.env` and restart it.
- **Mode → Segment** turns it back into a segment proxy: your server closes its
  connections to it.

## Roaming endpoints

Laptops that leave your network stay managed when they can reach your server
through an internet-facing proxy. The setup is two edge proxies, registered as in
[Edge mode](#edge-mode-agents-outside-your-network), and one assignment telling
the endpoints to use them. Think of two DNS servers: an endpoint tries the first,
and the second answers when the first does not.

### Firewall layout

```
internet ──8443─▶ edge proxy 1 ◀──8444──┐
                  (DMZ)                  your server (LAN only)
internet ──8443─▶ edge proxy 2 ◀──8444──┘   dials out to both
```

Three rules, and no others:

1. **Internet → each edge host, port 8443**, where the proxy listens.
2. **Your server → each edge host, port 8444**, and from nowhere else.
3. **Edge host → your network: nothing.** An edge proxy's configuration names no
   backend (it refuses to start with one) and your server opens every connection.

Your server itself is never published. A laptop away from the office cannot reach
it and does not need to: it is the last address on every endpoint's list, used
when the laptop is back on your network.

### Certificates

**By default there is nothing to do.** An edge proxy mints its own certificate
authority on first start and keeps it in the `posturermm-proxy-tls` volume.
Your server checks that authority before it sends the proxy its secret, using the
fingerprint you entered under **Mode**. Agents check it too: the proxy reports its
fingerprint to your server, and your server hands each agent a signed list that
carries it. You never paste a fingerprint into an agent. Each address in the list
has its own fingerprint, which is never relaxed: an address whose fingerprint an
agent cannot enforce is left out of that agent's list.

- **Back up the `posturermm-proxy-tls` volume.** Without it the proxy mints a new
  authority. Enter the new fingerprint under **Mode** so your server can connect
  again; agents learn it from the list your server sends at their next check-in,
  through any address that still answers. This is another reason to run two.
- **An edge proxy always uses its own certificate.** Do not set
  `POSTURERMM_PROXY_TLS_CERT` or `POSTURERMM_PROXY_TLS_KEY` on one: it refuses to
  start and its log names the setting. Agents pin the proxy's own authority, so a
  certificate from any other issuer, a public one included, would be refused by
  every agent.

### Run two proxies

Register a second edge proxy exactly as the first, with its own ID, secret, host
name and dial address. Then, for each:

1. Open the proxy, choose **Edit** and set its **Agent address**, such as
   `https://proxy1.example.com`. A proxy with no agent address is never sent to
   any agent.
2. Under **Endpoints → Network → Proxies → Assignments**, choose **Create
   assignment**. Name it, pick its **Mode** (below) and the **Primary** and
   **Secondary** proxy, and say who it applies to: the whole fleet, or groups,
   endpoints, tags or sites (tags and sites are offered once the organization
   has any). Only an administrator with organization-wide scope
   can create or change assignments. When several assignments reach an endpoint,
   the most specific wins: an endpoint, then a group, a tag, a site, the whole
   fleet; among equals the oldest.

An endpoint receives its list on a check-in, so each roaming laptop must check in
once after the assignment exists, from a place that reaches your server. Agents
from before assignments existed ignore the list. An endpoint keeps its list
across restarts, and a failure never removes an address from it.

### How an endpoint chooses

The assignment's **Mode** sets the order:

- **Manual**: the endpoint tries the primary, then the secondary, then your
  server, and takes the first that answers.
- **Automatic**: there is no order. The endpoint times every proxy that has an
  agent address, and your server, and takes the fastest. Each address is timed
  with three connections, five seconds at most each, and the median counts.

Whichever it picks, the endpoint **stays there**. It chooses again only when:

- the agent starts, or your server sends it a newer list;
- three check-ins in a row fail, meaning no answer or a server error
  (a proxy with no connection to your server answers "try again", which counts),
  and again at every third failure after that;
- its live connection to your server keeps failing to reconnect;
- an edge proxy answers that it is full;
- the endpoint's network changes (an address added or removed), once the network
  has been quiet for five seconds.

After a failover to the secondary, or to your server, a **manual** endpoint
tries its primary again 15 minutes after the move and every 15 minutes after a
try that fails, with the same connection and fingerprint check it uses to
connect, and moves back to it as soon as one try succeeds. The tries run on
their own, between check-ins and whether or not check-ins are succeeding, so a
recovered primary gets its endpoints back within 15 minutes of the move. The
console learns of the move at the endpoint's next check-in, up to one check-in
interval (five minutes by default) later. An **automatic** endpoint has no primary; it stays on the fastest address
until its next choice. While an endpoint is off its assigned proxy, **Proxies**
counts it under *endpoints off their assigned proxy* (the warnings above the
list, described under Proxy container).

On Linux endpoints, `apt` and `dnf` fetch their packages through the address the
agent chose, checked against that address's own fingerprint.

**When every address fails**, the endpoint keeps what it could not deliver,
stays where it is and measures again at the next third failure. While it is cut
off the console cannot tell: an endpoint reports only by checking in, so the
symptom is an endpoint whose **Last seen** stops moving, and the offline alert
fires as for any silent endpoint. The fault is in the endpoint's own network,
such as a captive portal or a firewall blocking 8443. Test from the endpoint to
each proxy's host name on 8443.

Once the endpoint checks in again it reports the stretch. On **Endpoints**, the
device's **Overview** has a **Proxy** row: the address the endpoint is on, whether
it is the primary or the secondary, why it is there, and the last
*No proxy reachable from T1 to T2* it recorded. T1 is the first check-in that
failed and T2 the check-in that got through; both are UTC. An endpoint that fell
back to your server, or reached a single address that failed on its own, records
nothing, because it was never without a way in. The row appears for an endpoint
with proxies assigned, and for one that lost every address even after its
assignment was removed. The back-online notice for an endpoint-offline alert
names the same stretch (*HOST has not checked in for 30 minutes. No proxy reachable from
6 Dec 2026, 10:02 UTC to 6 Dec 2026, 10:41 UTC.*) when it ended after the alert
fired, so a dead laptop reads differently from a broken proxy. An agent from
before this release, or a notice sent before the endpoint's report arrived,
shows no stretch.

### Enrolling roaming endpoints

**An edge proxy refuses enrollment by default** (it answers 403 and the new agent
does not enroll), because it faces the internet. Until you allow it, enroll laptops on the office
network with the usual install command, then let them roam.

To enroll a laptop that is never on the office network, allow enrollment through the proxy and
install through it. Tick **Let new endpoints enroll through this proxy** when you create the
proxy, then open **Endpoints → Enrollment → Add endpoints**, choose the proxy under
**Connect through**, copy the command and run it on the laptop. Every command on the page then
starts from the proxy (`http://<proxy-host>:8080` for the first download, then
`https://<proxy-host>` for the agent), which needs the proxy's **Agent address** set and its
port 8080 open to the internet while you install. With no proxy chosen, the page's commands name
your server, which an endpoint outside your network cannot reach.

The tick makes the `.env` the dialog shows carry
`POSTURERMM_PROXY_EDGE_ALLOW_ENROLLMENT=true`. For a proxy you created without it, add that line to
its `.env` and recreate it (the page's caption under **Connect through** says so for an edge proxy):

```bash
docker compose -f docker-compose.proxy.yml up -d
```

`true` or `1` switches it on, `false` or `0` off, and any other value stops the
proxy at start. Your approval queue and install keys still gate admission.

### Capacity

An edge proxy holds up to **10,000** live agent connections. The next one gets
`503` with a `proxy_full` code and a 30-second `Retry-After`; the agent takes
that as its cue to choose another address at once. The default carries 10,000
agents and suits most installs. To change it, set
`POSTURERMM_PROXY_EDGE_MAX_AGENTS` (1 to 1,000,000) in the proxy's `.env`, or
`max_agents` under `[edge]` in its optional TOML file; the compose file raises the
open-file limit to 65,536, enough for a cap of about 60,000. Open connections from
one source address are limited too, to 256 by default
(`POSTURERMM_PROXY_EDGE_MAX_CONNECTIONS_PER_IP`, or `max_connections_per_ip`, 1 to
100,000), which a site whose endpoints share one public address may need to raise.

**Proxies** shows each proxy's load (*Connections*, *Load*, *Live sessions*) and
its page also shows check-ins per minute and connections *refused at the cap*.
A proxy is marked **Loaded** at 8,000 open connections by default, so you can add
one before it fills. A super admin changes the figure on the **Proxies** page, in its
**Proxy load warning** card (1 to 1,000,000; it applies at the next page load). With two proxies, size each to carry the other's endpoints
should one fail.

## Agent rollout

1. **Create the key** — Endpoints → Enrollment → Keys → Create install key.
   The key is optional and only skips the approval queue; without it the
   one-liner still enrolls, inert, until you admit the endpoint from Endpoints.
   `POSTURERMM_SERVER__ALLOW_AUTO_ENROLLMENT=true` admits keyless enrollments
   instantly: a trusted-LAN convenience, an open door on anything internet-facing.
   A key is shown in full once, when it is created or rotated; the server keeps
   only a hash. Keys you create start `pik_`; keys from earlier releases start
   `frt_` and keep working. Key names are unique within an organization. A second
   rollout takes **Create install key** from the key's row or drawer (same group and tags, its own command), which leaves
   the first key working; **Rotate** replaces a key and stops every script that
   carries the old one. The Keys list shows each key's Expires, Enrolled (the
   endpoints in your fleet list that enrolled with it) and Last used, so a live
   key reads differently from an abandoned one.
2. **Run the one-liner** on the target Windows endpoint (elevated PowerShell):
   ```powershell
   irm "http://posturermm.example.com/install.ps1?key=..." | iex
   ```
   The shim writes `C:\ProgramData\PostureRMM\install-key.txt`, downloads the
   MSI and runs `msiexec /i /qn SERVERURL=https://posturermm.example.com`; the
   agent reads the key file on first boot, enrolls, and self-cleans it.

**How an install ends.** Both installers speak as the Linux one does below: progress lines start
`PostureRMM:`, and a refusal or failure prints `PostureRMM: error:` on stderr first. Each then
closes with one block, `PostureRMM: Agent installed.` or `PostureRMM: The agent install failed.`,
with *When*, *Server*, what changed (a failure says what it left *Untouched* instead), a *Next* row
when there is something to do, and the log paths. It says *installed*, never that the agent is
reporting, because no installer checks that the server heard from it. A command without a key ends
"Unless this server admits new endpoints on its own, it waits for approval: open Endpoints →
Enrollment → Add endpoints and admit it under Arrivals"; a keyed command ends "It should appear in Endpoints within about 30 seconds";
a machine that was already enrolled here is told nothing more. On Windows the error line and the
block are kept in `C:\ProgramData\PostureRMM\logs\last-install-result.txt`, and the *MSI log* row
appears only when the Windows installer ran: a refused key, a checksum failure, a refused move and
an agent already installed never write one. A machine whose agent is newer than the server's is
refused before anything on it changes ("Upgrade the server, or uninstall the agent first"); a move
to this server still goes through. The wizards (`posturermm-server-setup.exe`,
`posturermm-proxy-setup.exe`) end their last page the same way: what is running, or that PostureRMM
may not be running and what setup had already replaced, then a `Log:` line and a `Next:` line.

**Where the MSI comes from.** You never place it: an **offline install** gets
it from the bundle, an **online install** from the product feed on the Bastion's
first pull. Until then Endpoints → Enrollment → Add endpoints names the agent version
with a *Fetching*, *Queued* or *Unavailable* pill, says why, and shows no install command; the
step list reads *Waiting for the agent installer*. While the Bastion connection is closed the pill
reads *Queued*, with how long the oldest request has waited (*oldest 3d*), and the page offers
the command once the download lands. A download the Bastion refused (a checksum mismatch, a source that is
gone) reads *Unavailable* and says why.

For SCCM / Intune / GPO flows, take the MSI URL and checksum from Admin UI →
Endpoints → Enrollment → Add endpoints → MSI and GPO and pass `SERVERURL` on the `msiexec`
command line. To enroll without approval, create an install key: its one-time
reveal includes a PowerShell line that writes `install-key.txt` beside the MSI
and runs `msiexec` with `SERVERURL`, so run it in the folder holding the MSI.

**Application control.** The Windows agent is not yet code-signed, so Smart
App Control, or an App Control or AppLocker policy requiring signed code, can
block the tray: the user sees *Part of this app has been blocked*, once per
sign-in, and has no tray. Under your own policy, allow
`C:\Program Files\PostureRMM\Agent\` by path.

**The install key travels in the URL's query string** (`?key=`), the only place
the one-line installers can take it, so a reverse proxy may log it. Revoke it
when the rollout ends.

**An invalid key stops the install.** Before changing anything, both installers ask the server that
served them whether the key is good (`/install/info`, also answered on port 80 under a
self-signed certificate). An expired, revoked or unknown key, or one from a deactivated
Organization, ends in one message, "This install key is not valid", with nothing installed; the
installer never says which. If the server cannot be reached the installer warns and carries on,
and the agent's own enrollment decides.

**A key places only a new enrollment.** Re-running a keyed command on a machine already enrolled
here changes nothing: the installer says so, and the machine stays in its group (select it in
Endpoints and use **Move to group**). A keyed agent that reinstalls over an endpoint outside its key's group waits in the
approval queue; the card names the key and the group it did not cover.

### Linux endpoints

Debian 12/13, Ubuntu 22.04/24.04/26.04 LTS, RHEL, Rocky Linux and AlmaLinux 9/10, on
x86_64 with systemd. Run the install screen's command as a user who can `sudo`:

```bash
curl -fsSL "http://posturermm.example.com/install-agent.sh?key=..." | sudo sh
wget -qO- "http://posturermm.example.com/install-agent.sh?key=..." | sudo sh   # no curl
curl -fsSL http://posturermm.example.com/install-agent.sh | sudo sh            # keyless
```

It follows Windows' scheme rule without the Server 2016 fallback, with the same
[trust caveat](#tls-and-agent-trust) and the same **Download and verify** option
(`curl -fsSL -o "$f" … && echo "<sha256>  $f" | sha256sum -c - && sudo sh "$f"`, with
`wget -qO` for hosts without curl). The script refuses an unsupported host,
checks the package's SHA-256, writes `/etc/posturermm/agent.conf` (mode 0600) and
the install key, and installs the `.deb` or `.rpm`, which starts
`posturermm-agent.service`. Its messages start `PostureRMM:`, and a refusal prints
`PostureRMM: error:` on stderr first. It ends in one closing block on stdout, `PostureRMM: Agent
installed.` or `PostureRMM: The agent install failed.`, which gives the server, what changed (or
what a failure left untouched) and the next step. It keeps the lines in
`/var/log/posturermm/install-last.txt` when that directory already exists and only root can write
to it; it never creates the directory or follows a link, and a failure to write the file never
fails the install.

Installing the package by hand (`dpkg -i`, `rpm -i`) on a host whose `agent.conf` holds no
`ServerUrl` enables the service but does not start it, and prints how to connect it: run
the install command from Endpoints → Enrollment → Add endpoints, or set `ServerUrl` and
`systemctl start posturermm-agent`. An upgrade restarts the service as before.

| Path | Holds |
|---|---|
| `/etc/posturermm/agent.conf` | `ServerUrl`, `TrustMode`, `ServerCertPin` and the [local policy](#local-endpoint-policy) switches, as `Name=Value` lines |
| `/var/lib/posturermm` | Credentials and state; `upgrade/` keeps one previous package for rollback |
| `/var/cache/posturermm` | Rebuildable cache: the agent's private apt or dnf tree |
| `/var/log/posturermm/agent.log` | The agent log. Panics also reach the journal: `journalctl -u posturermm-agent` |
| `/var/log/posturermm/install-last.txt` | What the last run of the install script printed, ending in its closing block |

A failed upgrade rolls back to the kept package. `apt purge posturermm-agent` or
`dnf remove posturermm-agent` deletes config, state and cache and keeps the
logs; `apt remove` keeps everything. Each removal prints which of the two happened and
reminds you that the endpoint stays listed in the console until you decommission it there; an
upgrade prints nothing.

Not on Linux: the tray companion, remote desktop and tamper protection. Scripts
run in `sh` or `bash`. Updates are distribution packages the server carries,
installed from the agent's private source list; registered RHEL uses its own
repositories. Unregistered RHEL, and AlmaLinux 10 on a CPU without x86-64-v3,
are scanned, not patched.

### Tamper protection

Windows only. Settings → Deployment → Tamper protection sets one password,
applied at each agent's next check-in. Administrators are then refused `sc stop`,
`sc delete` and `msiexec /x` (without `TAMPERPASSWORD=`). `manage stop`,
`manage pre-uninstall` and `config set` ask for the password without echo;
scripts pass `--password`. Five wrong ones shut the agent to attempts for five
minutes, restarts included. Each wrong or shut-out attempt is also audited against
the device. SYSTEM can still stop it.

An uninstall from Apps & features cannot take `TAMPERPASSWORD=`, so it is refused with a
message box naming the password and where to turn protection off. A silent, Intune, Group
Policy or remote uninstall gets no box and fails the same way (Windows Installer error 1603).

### Removing the agent from a server or proxy machine

On Windows the PostureRMM server (with its database and Bastion) and the proxy install beside
the agent, under `C:\Program Files\PostureRMM` and `C:\ProgramData\PostureRMM`. Removing the
agent takes only its own `Agent` program folder and the agent's own files and folders in the data
folder. Anything under `Server` or `Proxy`, program or data, stays, and so do the Defender
exclusions for the two shared folders while either exists. The parent folders go only when empty.

An agent that upgraded itself still has the installer it was first installed from in Windows's
cache, and Apps & features runs that older installer, which removes the whole `PostureRMM` folder.
The current agent refuses such an uninstall on a machine that also has a `Server` or `Proxy`
folder, with a message box (or Windows Installer error 1603 when silent), and removes nothing.
Use "Uninstall agent" on the device in the console instead, which removes only the agent.

### Local endpoint policy

| | Windows | Linux |
|---|---|---|
| Refuse scripts | `msiexec /i … REFUSESCRIPTS=1`, or `RefuseScripts` = `1` (REG_SZ or REG_DWORD) under `HKLM\SOFTWARE\PostureRMM\Agent` or the Group Policy key `HKLM\SOFTWARE\Policies\PostureRMM\Agent` | `RefuseScripts=1` in `/etc/posturermm/agent.conf`, before or after the install script |
| Refuse the remote terminal | `REFUSETERMINAL=1`, or `RefuseTerminal` in the same keys | `RefuseTerminal=1` in the same file |
| Refuse remediation | `REFUSEREMEDIATION=1`, or `RefuseRemediation` in the same keys. Every compliance fix and undo; the endpoint is still scanned and scored | `RefuseRemediation=1` in the same file |
| Who can change it | Administrators. No server setting, task or upgrade overrides it | root |
| Effect | The agent refuses at the point of execution, from the next use, with no restart. From the next check-in the console stops offering it (Run script, the terminal, Fix, Apply all safe fixes) and says the endpoint's local policy refuses it | Same |
| Allowing again | `0`, `false`, `no`, `off` or blank. Any other value in any of those places refuses, and so does one the agent cannot read | Same |

**Files.** An agent moves files to and from any folder on the endpoint, and the Files card on the Remote tab opens at the top of the system drive (`C:\`, or `/`). An endpoint that refuses scripts, the remote terminal or remediation keeps both directions to its two transfer folders (`C:\ProgramData\PostureRMM\transfer\downloads` and `…\uploads` on Windows, `/var/lib/posturermm/downloads` and `/uploads` on Linux), whatever its configuration says, because writing a file as SYSTEM or root runs code. The card then shows Download and Upload disabled outside those folders, says which refusal keeps it there, and has a button for each folder.

### Keeping one device to its transfer folders

To stop a device moving files outside its two transfer folders without refusing anything else, set either or both switches in the agent's config file (`C:\ProgramData\PostureRMM\posturermm-agent.toml`, or `/etc/posturermm/posturermm-agent.toml`) under `[remote_access]`, then restart the agent service:

```toml
[remote_access]
downloads_any_folder = false
uploads_any_folder = false
```

Both default to `true`. The agent stops reporting `feature:transfer_any_folder` while either is `false`, and the card for that device reads "This device only moves files through its own transfer folders", with Download and Upload disabled outside them. The older `allow_arbitrary_downloads` and `allow_arbitrary_uploads` keys are no longer read: every Windows install before this release shipped them set to `false`, and an upgrade does not replace the config file, so honouring them would have kept the limit on every existing device. Every transfer outside the two folders writes an audit line to the agent's log, and the console records each in Activity as before.

### Changing the agent's backend URL

The agent reads `ServerUrl` at boot from
`HKLM\SOFTWARE\PostureRMM\Agent\ServerUrl` on Windows, or from
`/etc/posturermm/agent.conf` on Linux. Change it one of two ways:

1. **Per-machine** — elevated PowerShell prompt:
   ```powershell
   posturermm-agent.exe config set server.url https://posturermm.example.com
   ```
   On Linux, as root:
   ```bash
   sudo posturermm-agent config set server.url https://posturermm.example.com
   ```

   ```bash
   # A different CA also needs its pin. With tamper protection on, restart
   # the service yourself.
   posturermm-agent config set server.pin <CA fingerprint>
   ```

2. **Fleet-wide (SCCM / Intune / GPO)** — push an explicit reinstall:
   ```cmd
   msiexec /x posturermm-agent.msi /qn          # add TAMPERPASSWORD=… if protection is on
   msiexec /i posturermm-agent.msi SERVERURL=https://new-host.example.com /qn
   ```
   `SERVERURL=` always wins; omitted, the existing value stays. On Linux, the new server's one-liner
   re-writes `agent.conf` and restarts the agent.

   **To a different installation (Windows or Linux):** run its install command; the
   agent drops the old credentials and enrolls here. With tamper protection
   on, run `manage pre-uninstall` first.

### Agent events in the system log

The agent reports four events to the operating system's own log, for your SIEM or EDR to watch.
The event IDs are fixed: a rule that keys on an ID keeps working across upgrades, and a future
event takes the next free number.

- **Windows:** the Application log, source `PostureRMM-Agent`, Event ID as below. For example:
  `Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='PostureRMM-Agent'; Id=2}`
- **Linux:** the journal, identifier `posturermm-agent`. Each record carries the ID in the field
  `POSTURERMM_EVENT_ID`, so `journalctl POSTURERMM_EVENT_ID=2` lists one event. Errors have <!-- env-setting-allow: a journal field the agent writes, not a setting an operator sets -->
  `PRIORITY=3` and warnings `PRIORITY=4`.

| ID | Level | Meaning | What to do |
|---|---|---|---|
| 1 | Error | The agent hit an unexpected fault and stopped. The message begins `PANIC at` and names where. | The service manager restarts the agent. If it repeats, send the message and the [agent log](#linux-endpoints) to support. |
| 2 | Error | Enrollment failed: the server refused it, or could not be reached after 5 tries. The message names the cause. | Read the message. For an install key that expired, was revoked or is wrong, create a new key in Add endpoints and run the installer again. For an unreachable server, check from the endpoint that the name resolves, the port is open and the certificate is trusted. The service manager restarts the agent, so an unreachable server logs this event again on every restart. |
| 3 | Warning | The agent's server address changed from one value to another. The message names both. | If you changed it on purpose ([Changing the agent's backend URL](#changing-the-agents-backend-url)), do nothing. Otherwise treat the endpoint as compromised: it may now report to someone else's server. Isolate it and find out who changed the address. A first install is not logged. |
| 4 | Warning | The server speaks a protocol version the agent does not. Enrollment continues, but some features may not work. | Upgrade the agent or the server so the two match ([Upgrading](#upgrading)). This is ordinary version skew, not a repoint, so it has its own ID. |

## Operations

```bash
# Status + logs
docker compose ps
docker compose logs -f backend
docker compose logs -f bastion

# Console access log: one JSON line per console/API request (who, which route,
# status, latency), under target "access". Route templates only, never a URL.
docker compose logs backend | grep '"target":"access"'

# The same lines are kept on the data volume, one file per UTC day, 90 days or
# 500 MB, so they survive `docker compose up --force-recreate`. Read them in place:
docker compose exec backend sh -c 'ls /app/data/logs; tail -n 20 /app/data/logs/access.*.jsonl'

# Restart a single service
docker compose restart backend

# Drop into the DB shell, as the superuser
docker compose exec db psql -U posturermm posturermm
```

**Container logs are capped** at four 25 MB files per container (`x-logging`).

### Upgrading

The [quickstart](quickstart.md#upgrade) one-liner backs up first
([Backup & Restore](#backup--restore); migrations cannot be undone), then pulls
and starts the new release; `up -d` creates the
[database roles](configuration.md#your-own-postgresql). Upgrading by hand, run
`sudo ./backup.sh` first.
The [release notes](release-notes.md) cover skipped versions; a manual step stops the
backend at start and prints the recipe.

Once the new version answers, the one-liner removes PostureRMM's own images older than the version
it just replaced (backend, Bastion and, where a proxy container runs here, proxy) and says how much
room that gave back. The new version and the one it replaced stay, because `restore.sh` goes back to
that one and a host with no route out cannot pull it again. It removes nothing else: never another
vendor's image, never Postgres, never an image a container still uses. A failed upgrade removes
nothing, and a failed removal never fails an upgrade. Running the one-liner again on the version
already installed, which is how an install is repaired, says "Repairing" and "Repaired." and
removes no image, so the rollback from the upgrade before it is still there.

### Windows Server installs

`posturermm-server-setup.exe` ([quickstart](quickstart.md#install-on-windows-server)) runs the same
server as the containers, under three services. Everything it writes is under
`C:\ProgramData\PostureRMM\Server`; the agent's own `C:\ProgramData\PostureRMM` is never touched.

| What | Where |
|---|---|
| Server settings (the same keys as compose's `.env`) | `backend\.env`; restart `PostureRMM-Server` after an edit |
| Bastion settings | `bastion\posturermm-bastion.toml` |
| Logs | `logs\`, one rotated file per service, plus `install.log` |
| Pre-upgrade database backups | `backups\*.dump` (`pg_dump -Fc`); the database only, so not a restorable set |
| Database superuser password | `db-admin-password`, readable by Administrators only |

#### Backup

A database backup alone does not bring a server back. The server keeps its certificate authority,
sign-in key and two-factor key in files; a server restored without them makes every enrolled agent
reject its certificate and locks out two-factor sign-in. `backup.ps1` backs up all of it as one set.
In a PowerShell window opened as administrator:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Program Files\PostureRMM\Server\scripts\backup.ps1"
```

It needs no internet. It writes a `posturermm-backup-<date and time>` folder under
`C:\PostureRMM-Backups` (add `-Destination <folder>` to choose another; uninstalling PostureRMM never
removes either), readable by Administrators and SYSTEM only. It stops `PostureRMM-Server` while it
copies the files and starts it again afterwards, also when the backup fails; a failed backup deletes
its folder and exits with an error. The last line names the folder. The set holds:

| In the folder | What it is |
|---|---|
| `posturermm.dump` | The database |
| `backend\` | `.env` and the `data` folder: certificate authority, server certificate and keys, sign-in key, two-factor key |
| `bastion-auth\` | The secret the server and its Bastion share |
| `bastion\`, `db-admin-password` | Bastion settings; the database superuser password |
| `ca-fingerprint.txt` | The certificate authority's SHA-256 fingerprint, for the check after a restore |
| `SHA256SUMS`, `version.txt` | Checksums of every file; the release the set was taken on |
| `external\`, `external.txt` | Only when your settings keep a key or certificate outside the data folder: the numbered copies and where each came from |

**Copy the whole folder off this machine** to a place only administrators can read: it holds the
database password and private keys. With a PostgreSQL you run yourself (the Database component
unticked) the script refuses and writes nothing: back that database up with your own tools, and copy
`backend\.env` and `backend\data` while `PostureRMM-Server` is stopped.

#### Restore

This works on a fresh machine with no internet. Run `posturermm-server-setup.exe` of the release in
`version.txt`, with the same choices as the original install; the set's `backend\.env` shows its
address and ports, and agents reach the server by that address. Setup starts the server, which makes
a certificate authority of its own. Steps 2 and 3 stop that server and replace its files before any
agent can reach this machine, so nothing keeps the new one. In a PowerShell window opened as
administrator:

```powershell
$set  = 'D:\restore\posturermm-backup-20261208T214500Z'   # the folder you copied here
$data = 'C:\ProgramData\PostureRMM\Server'
$pg   = 'C:\Program Files\PostureRMM\Server\pgsql\bin'

# 1. Check the copy is whole. This prints nothing when every file is intact.
Get-Content "$set\SHA256SUMS" | ForEach-Object {
    $hash, $name = $_ -split '  ', 2
    if ((Get-FileHash "$set\$name" -Algorithm SHA256).Hash -ne $hash) { "DAMAGED: $name" }
}

# 2. Stop the server Setup started.
Stop-Service PostureRMM-Server, PostureRMM-Bastion

# 3. Put the backup's files back. The new database keeps its own password file (pgpass).
robocopy "$set\backend\data" "$data\backend\data" /MIR /XD downloads /XF pgpass
Copy-Item "$set\backend\.env" "$data\backend\.env" -Force
robocopy "$set\bastion-auth" "$data\bastion-auth" /MIR

# 4. Replace the database's contents with the backup's: all of it, or nothing if a line fails.
$dump = "$set\posturermm.dump"
$sql  = "$data\backend\restore.sql"
$env:PGPASSWORD = (Get-Content -Raw "$data\db-admin-password").Trim()
& "$pg\pg_restore.exe" -f $sql $dump
$restored = $LASTEXITCODE -eq 0   # a damaged dump stops here
if ($restored) { & "$pg\psql.exe" -h 127.0.0.1 -p 55432 -U posturermm -d posturermm -q -o NUL -1 -v ON_ERROR_STOP=1 -c 'SET client_min_messages = warning; DROP SCHEMA IF EXISTS posturermm_private CASCADE; DROP SCHEMA public CASCADE; CREATE SCHEMA public AUTHORIZATION pg_database_owner;' -f $sql; $restored = $LASTEXITCODE -eq 0 }
Remove-Item Env:\PGPASSWORD
Remove-Item $sql -ErrorAction SilentlyContinue

# 5. Start again, only on the backup's database.
if ($restored) { Start-Service PostureRMM-Server, PostureRMM-Bastion; 'Restored.' } else { 'NOT RESTORED: the database is unchanged. Read the error above, then repeat step 4.' }
```

The last line must read `Restored.` If it reads `NOT RESTORED`, leave the server stopped: it would run
the backup's keys on the wrong database. If the set has an `external` folder, copy each numbered
file back to the path `external.txt` names, before step 5. Give the server a minute to start, then
check that the restored certificate authority is the one the backup recorded:

```powershell
$der = [Convert]::FromBase64String(((Get-Content -Raw "$data\backend\data\tls\ca.crt") -replace '-----[A-Z ]+-----|\s', ''))
$now = 'SHA256 Fingerprint=' + (([Security.Cryptography.SHA256]::Create().ComputeHash($der) | ForEach-Object { $_.ToString('X2') }) -join ':')
$now -eq (Get-Content "$set\ca-fingerprint.txt").Trim()    # must print True
```

`False` means the server started on the wrong files: stop `PostureRMM-Server`, repeat step 3 and
start it again. Then sign in, check an account with two-factor sign-in, and confirm an enrolled agent
checks in. Everything recorded after the backup is gone. To go back to a pre-upgrade `.dump` instead,
stop both services as in step 2 and run steps 4 and 5 with `$dump` set to that file; it restores the
database only.

**Advanced** setup splits the install. On a DMZ host, tick only the Bastion: it asks for the shared
secret from the server's `bastion-auth\shared-secret` and for a TLS hostname, prefilled with this
computer's DNS name, and listens on 8300 over HTTPS from a certificate it mints for that name. Leave the
hostname empty for plain HTTP. When setup finishes, copy the `Bastion TLS CA fingerprint` line from
`logs\install.log`. On the server, untick the Bastion and give its URL, `https://` and the same name,
and the fingerprint; setup stores it as `POSTURERMM_BASTION__CA_PIN` beside the URL in `backend\.env`.

To use a PostgreSQL 15 or later you already run, untick the Database. Setup asks for a superuser URL,
uses it once to create the `posturermm` database and its two roles, keeps only those roles' passwords,
and asks for it again at each upgrade. That database's backups, upgrades and restores are yours: the
pre-upgrade backup above covers only the bundled database.

**Unattended installs.** `/VERYSILENT` takes the wizard's values as parameters and asks the same
questions: the proxy takes `/BackendUrl=`, `/ProxyId=`, `/ProxySecret=`, `/BackendCaPin=` and `/TlsHostname=`;
the server takes `/COMPONENTS=` plus, for a split install, `/BastionUrl=` and `/BastionCaPin=` (server) or `/BastionSecret=`
and `/BastionTlsHostname=` (Bastion host; a first silent install with none serves HTTPS for this computer's DNS name,
an upgrade with none keeps the hostname in `bastion\posturermm-bastion.toml`). On an upgrade, a parameter left out keeps what the host already holds: the server's Bastion URL and pin
(`backend\.env`), the Bastion's `bastion-auth\shared-secret`, the proxy service's ID and secret; a first
install needs them. A value setup would refuse in the wizard stops a silent setup before it changes
anything: exit code 1, no message box, the reason in `logs\install.log` and in the setup log (`/LOG=`).
A configure step that fails after the files are copied exits with code 10. Any non-zero exit means
PostureRMM may not be running; read `logs\install.log`.

### Verifying a release

`SHA256SUMS.txt` lists every release file, SBOMs included. In the directory
holding your downloads:

```bash
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt
```

`posturermm-sbom-<version>.tar.gz` holds the CycloneDX 1.5 SBOMs, one per binary and per
image (an image's also lists its Debian packages). Unpack it for your scanner,
or read one directly:

```bash
tar -xzf posturermm-sbom-X.Y.Z.tar.gz
jq -r '.components[] | "\(.name) \(.version)"' sbom-image-backend-X.Y.Z.cdx.json
```

A binary with no SBOM beside it embeds its dependency list; the exit code is
non-zero when a RustSec advisory matches:

```bash
cargo install cargo-audit --locked
cargo audit bin --max-binary-size 1000000000 posturermm-agent-X.Y.Z.exe
```

### Pushing the images into a private registry

Never required: `docker load` from the offline bundle on each host is the
supported path. A site running Harbor, Artifactory or Nexus can seed one from the
same bundle:

```bash
# Option A — docker load + retag + push
docker load -i images.tar
docker tag ghcr.io/posturermm/posturermm-backend:X.Y.Z registry.internal/posturermm-backend:X.Y.Z
docker push registry.internal/posturermm-backend:X.Y.Z
# ...repeat for bastion and postgres...

# Option B — skopeo, no local docker daemon needed
skopeo copy docker-archive:images.tar:ghcr.io/posturermm/posturermm-backend:X.Y.Z \
  docker://registry.internal/posturermm-backend:X.Y.Z
```

Then point the stack at the internal registry without editing `docker-compose.yml`: create
`docker-compose.override.yml` beside it, with your registry's names for the four images, and put
the version you pushed in `.env` as `POSTURERMM_VERSION`:

```yaml
services:
  db:
    image: registry.internal/postgres:17.10
  db-setup:
    image: registry.internal/posturermm-backend:${POSTURERMM_VERSION}
  backend:
    image: registry.internal/posturermm-backend:${POSTURERMM_VERSION}
  bastion:
    image: registry.internal/posturermm-bastion:${POSTURERMM_VERSION}
```

`docker compose config --images` lists the result. Plain `docker compose` commands in that folder
read the override file automatically, so `docker compose pull` and `docker compose up -d` use your
registry. `preflight.sh` and `get.sh` name `docker-compose.yml` on their command line, which makes
Compose skip the override: on such a host start and upgrade with `docker compose` itself.

### Prometheus metrics

`/metrics` is served on the backend's internal `:3000` plane only, which is
never published to the host; `:443` and `:80` 404 it. Scrape it from the same
Compose network (`docker network connect posturermm_default <your-scraper>`):

```yaml
# prometheus.yml
scrape_configs:
  - job_name: posturermm
    static_configs:
      - targets: ["backend:3000"]
```

```bash
# Confirm it answers, from the host running the stack:
docker compose exec backend curl -s http://localhost:3000/metrics | head
```

With `POSTURERMM_TLS__ENABLED=false` the single `:3000` listener carries
`/metrics`; do not proxy that path to the public side.

### The backend turns PostgreSQL's JIT off

Every pooled connection runs `SET jit = off` (a `psql` shell still reports `on`),
against your own PostgreSQL too. JIT was the only variable:

| query | with JIT | without |
|---|---|---|
| compliance fleet rollup | 940 ms | 191 ms |
| patching fleet queue | 178 ms | 72 ms |

No query was faster with JIT on.

### The database container needs 256 MB of shared memory

Postgres keeps its parallel-query and statistics memory in `/dev/shm`, and every
open pooled connection holds about 1 MB of it. Docker's default is 64 MB, which
fills on a busy install and fails a heavy report (the evidence pack) with
`could not resize shared memory segment ... No space left on device`. The
shipped `docker-compose.yml` sets `shm_size: 256m` on `db`; it is a ceiling, not
a reservation, so an idle install uses a few MB of it. Compose applies it when
the container is recreated, so after upgrading run `docker compose up -d`. If
you run the database yourself in Docker, pass `--shm-size=256m`.

### Adding disk space

The server keeps the update files and installers it downloads on its own disk, and the database
lives there too. A full disk stops the database, so a download never takes the last of the space:
a tenth of the disk (never under 5 GB or over 20 GB) always stays free. When free space falls under that,
the server first deletes files nothing needs (the oldest first, and never one a queued install,
a queued deployment or an app-store offer is waiting for). If that is not enough, downloads wait
by themselves, a banner tells a super admin "Disk almost full" on every page, and everything
continues on its own once there is room. Plan for **100 GB** so that this does not happen in the
first weeks.

To see the space, run `df -h /var/lib/docker` on the server (Windows Server: look at the drive in
File Explorer).

**Ubuntu Server often leaves half the disk unused.** Its guided install makes the system volume
about half the size of the disk, so a 100 GB disk can show only about 49 GB. Check whether the
rest is just waiting to be used:

```sh
sudo vgs
```

If the `VFree` column shows a size (for example `48.00g`), run this one command to give all of it
to the system. It works while the server is running, and nothing is lost:

```sh
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

If `VFree` shows `0`, the disk itself is too small: make the virtual disk larger in your
hypervisor, then run `sudo growpart /dev/sda 3` and `sudo pvresize /dev/sda3` (your disk and
partition names are in `lsblk`), and run the `lvextend` line above. On Windows Server, open Disk
Management, right-click the drive and choose **Extend Volume**.

### Data retention

Settings → Deployment → What does it keep and what does it delete? (SuperAdmin) controls four
windows, all enforced daily by the same scheduler job:

| Setting | Default | Notes |
|---|---|---|
| Task history | 90 days | Terminal `tasks` rows. Deployment stats are materialized to the parent `deployments` row first, so fleet-level history survives the prune. |
| Compliance snapshot | 365 days | Daily per-endpoint compliance percentage, feeds trend charts and evidence packs. |
| Posture snapshot | 365 days | Daily per-endpoint posture score, feeds fleet sparklines. Same shape and growth rate as the compliance snapshot, and the same default window: **upgrading an existing deployment begins pruning rows older than 365 days immediately**. There is no unlimited option for this window. |
| Audit log | **Kept forever** | The one window that defaults to unlimited, and the only one of the four with an unlimited option at all, so upgrading never starts deleting an existing operator's history on its own. Untick **Keep audit log forever** and enter a day count to opt into pruning. The box stores 0 for "forever"; the API takes 0 the same way. |

The first three take 30–3650 days; audit-log pruning takes 1–3650. Pruning
runs in bounded batches, and pruning the audit log writes one more audit row
(`audit_log_prune`) naming the row count and the cutoff. Rows a configured audit
sink has not yet received are never pruned; the run logs how many. A run that
cannot read all four windows prunes nothing and logs the key at fault, not
falling back to the defaults; save a real number and the next run recovers.

The same page holds the endpoint lifecycle. An endpoint with no check-in for the
**inactive** window (default 7 days) drops out of the fleet score and the license
cap, and rejoins on its next check-in. **Auto-delete inactive endpoints** is off by
default: turned on, the daily sweep deletes every inactive endpoint silent longer
than the delete window (default 90 days, always longer than the inactive window),
with all its history, and this cannot be undone. Ticking the box shows how many
endpoints the next sweep would delete, and the switch only turns on through its own
red **Turn on auto-delete** button; **Save with auto-delete off** beside it, which is also what Enter in a
box does, saves the other windows and leaves deletion off.

A restart does not postpone the job: when the server starts, a job that is
overdue runs within a few minutes of boot, and one that ran recently waits out the
rest of its interval, so an installation restarted more often than daily still
prunes.

Three telemetry histories are pruned hourly on fixed windows you do not set:
performance metrics and endpoint reachability at **30 days**, disk SMART history
at **2 years**.

### Forwarding the audit log

Settings → Audit log, on its Forwarding tab (SuperAdmin), sends every audit row to one
syslog receiver: RFC 5424 over TLS, RFC 5425 octet-counted framing, standard port
6514. Rows go in order and queue while the receiver is down. Each is one JSON
object (facility 13, severity notice, APP-NAME `posturermm`, MSGID the action):

```
<109>1 2026-10-05T11:07:37.123456Z rmm.example.com posturermm - login_success - {"seq":42,"instance_id":"…","organization":{"id":"…","name":"…"},"id":"…","timestamp":"…","action":"login_success","user_id":…,"user_email":…,"resource_type":…,"resource_id":…,"details":…,"ip_address":…,"user_agent":…}
```

The receiver's certificate must name the host you enter in a subject alternative
name; a common name alone is refused. Paste the CA that signed it, or leave the
box blank for a public CA. **Send test message** tries the form before you save
it (action `audit_forwarding_test`, `seq` 0). Every recipe below terminates the
TLS in rsyslog.

#### rsyslog

Install `rsyslog-gnutls` and add `/etc/rsyslog.d/posturermm.conf`, which writes
one JSON object per line:

```
global(
  DefaultNetstreamDriver="gtls"
  DefaultNetstreamDriverCAFile="/etc/ssl/posturermm/ca.pem"
  DefaultNetstreamDriverCertFile="/etc/ssl/posturermm/server.pem"
  DefaultNetstreamDriverKeyFile="/etc/ssl/posturermm/server.key"
)
module(load="imtcp" StreamDriver.Name="gtls" StreamDriver.Mode="1"
       StreamDriver.AuthMode="anon")
template(name="posturermm-json" type="string" string="%msg%\n")
ruleset(name="posturermm") {
  action(type="omfile" file="/var/log/posturermm-audit.json" template="posturermm-json")
}
input(type="imtcp" port="6514" ruleset="posturermm")
```

To require a client certificate, paste one with its key into the form and set
`StreamDriver.AuthMode="x509/name" PermittedPeer="<name in that certificate>"`;
the global CA file must be the CA that signed it.

#### Splunk

Run the rsyslog recipe and have a Splunk forwarder on that host read the file
(Splunk's TCP inputs do not unwrap RFC 5425 framing):

```
[monitor:///var/log/posturermm-audit.json]
sourcetype = _json
index = posturermm
```

#### Microsoft Sentinel

Sentinel reads syslog through Azure Monitor Agent (AMA) on a Linux forwarder.
Give that forwarder a data collection rule with a **Linux Syslog** source
(facility `audit`, minimum level Notice) and the rsyslog `global()` and
`module()` lines above. AMA forwards only rsyslog's default ruleset, so drop the
template and ruleset and bind the input to it: `input(type="imtcp" port="6514")`.

Rows land in the `Syslog` table with the JSON in `SyslogMessage`; ingestion
strips semicolons from `user_agent`, and the JSON stays valid.

```kusto
Syslog
| where SyslogMessage has "\"instance_id\""
| extend j = parse_json(extract(@"(\{.*\})", 1, SyslogMessage))
| project TimeGenerated, action = tostring(j.action), user = tostring(j.user_email), details = j.details
```

#### Wazuh

Wazuh's syslog listener has no TLS. Run the rsyslog recipe on the Wazuh server or
an agent host and read the file:

```
<localfile>
  <log_format>json</log_format>
  <location>/var/log/posturermm-audit.json</location>
</localfile>
```

No stock rule matches this stream; write rules on the JSON fields.

#### Spotting a gap, and re-sending

`seq` is gapless per `instance_id`, so a hole at the receiver is a row it lost
(TCP has no acknowledgement). Numbering starts at the first row after you save
the sink, a repeat after a retry is normal, and `seq` 0 is the test message,
filed under the Organization of the operator who sent it, with `details.test`
set to `true`. The Re-send dialog starts at the next number to go out and shows
the last number forwarded and the newest. On an rsyslog host:

```bash
jq -r 'select(.seq > 0) | "\(.instance_id) \(.seq)"' /var/log/posturermm-audit.json |
  sort -u -k1,1 -k2,2n |
  awk '$1==i && $2!=p+1 {print i": missing "p+1"-"$2-1} {i=$1; p=$2}'
```

In Sentinel:

```kusto
Syslog
| where SyslogMessage has "\"instance_id\""
| extend j = parse_json(extract(@"(\{.*\})", 1, SyslogMessage))
| project instance = tostring(j.instance_id), seq = tolong(j.seq)
| where seq > 0
| distinct instance, seq
| sort by instance asc, seq asc
| extend prev_instance = prev(instance), prev_seq = prev(seq)
| where instance == prev_instance and seq - prev_seq > 1
| project instance, missing_from = prev_seq + 1, missing_to = seq - 1
```

To fill a hole, choose **Re-send from a sequence number** on the page's health
panel and enter the first missing number. Every row from there on goes out again,
duplicates included, and the re-send is itself audited. The panel also shows the
backlog and last error; the `audit_forwarding_stalled` alert fires when rows have
waited and nothing has been sent for 30 minutes.

## Security Checklist

- [x] TLS termination by the backend itself
- [x] The backend publishes 80/443 only; its `:3000` plane, the DB and the Bastion stay on the internal Docker network
- [x] The backend connects out only to configured destinations (alerts, SSO, LDAP, syslog), never to PostureRMM
- [x] JWT signing secret auto-provisioned to `posturermm-data` volume (or externally supplied via `JWT_SECRET`, 32+ chars)
- [x] Keyless enrollment waits in the approval queue; install keys are the opt-in unattended lane
- [x] TOTP 2FA mandatory for every password sign-in (SSO: the IdP's MFA)
- [x] Audit-log source IP is trustworthy: forwarding headers are believed only from a peer named in `POSTURERMM_SERVER__TRUSTED_PROXIES` — a client cannot forge its address into the trail
- [x] Signing out revokes the session's refresh token server-side and records a `logout` event

## Backup & Restore

Treat the database, secret-bearing volumes and `.env` as one backup set. A
database dump alone appears to restore, but the backend then silently
auto-provisions a new internal CA, JWT signing secret and TOTP key on first
boot: the UI looks healthy while enrolled agents reject the new certificate and
TOTP enrollments and backup codes stop working.

```bash
sudo ./backup.sh
```

Run it from the directory holding `docker-compose.yml` and `.env` (`/opt/posturermm` for an
install made by the one-line command); `backup.sh` and `restore.sh` ship with every release beside
`preflight.sh`, and an offline bundle carries both. It briefly stops the backend so its volumes cannot change
mid-archive, writes the set to a private `posturermm-backup-<UTC timestamp>` folder next to
`docker-compose.yml`, with a `SHA256SUMS` file covering it, and restarts the backend, waiting until it is
ready. It names each stage as it starts, and ends with the folder, its size and the `restore.sh` command that goes back to it.
If any step fails it restarts the backend, removes the incomplete folder, says which step failed and exits non-zero.
The one-line upgrade runs it for you first. An install made before `backup.sh` existed gets it with
`curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/backup.sh`, saved beside `preflight.sh`; `restore.sh` is fetched the same way.

Copy the whole directory off-host as one unit. It holds database contents,
private keys, authentication secrets and the database password — store it with
the same controls as production credentials.

| Artifact | What it preserves | What breaks if it is omitted |
|---|---|---|
| `posturermm.sql` | The portable backup of `posturermm-db-data`: users, endpoints, configuration, audit history, and all other relational state | The application data is gone. A raw copy of the live PostgreSQL volume is not a substitute for `pg_dump`. |
| `posturermm-tls.tar.gz` | `posturermm-tls`: the internal CA and key, leaf certificate and key, and auto-generation sentinel | Every agent pinned to the old leaf/CA rejects the replacement certificate and stops connecting. |
| `posturermm-data.tar.gz` | `posturermm-data`: the auto-provisioned `jwt-secret`, `totp-secret`, and other backend-persisted secret material | Existing access tokens no longer validate. More importantly, stored TOTP secrets cannot be decrypted and MFA backup-code hashes no longer verify, locking 2FA users out. `totp-secret` also seals stored credentials, the SSO client secret, the license bearer token and the audit-forwarding, notification-channel and PSA-connection secrets (lose it and you re-enter them), and the escrowed BitLocker recovery keys and local-administrator passwords: without it every escrowed value is unreadable, and nothing re-sends one. Agents cannot re-anchor to a new CA until each checks in again, so losing this with `posturermm-tls` strands them. |
| `docker-compose.yml` | The compose file of the release the backup was taken on, which names that release's version. | `restore.sh` cannot put the stack back on the version the data belongs to. A restore by hand then needs that release's compose file, not `latest`. |
| `.env` | `POSTGRES_PASSWORD` and any operator-supplied `JWT_SECRET` or `POSTURERMM_CREDENTIAL_KEY` | PostgreSQL credentials no longer match, explicitly supplied JWT keys rotate, and, where `POSTURERMM_CREDENTIAL_KEY` is set, the stored credentials sealed under it become unusable. None of these is in `pg_dump`. |

Four volumes are deliberately excluded; none holds authoritative data. Three are
caches: `posturermm-bastion-data`, `posturermm-binary-store` (refetchable
installer blobs; an offline deployment may need to repopulate them) and
`posturermm-downloads`. The fourth, `posturermm-bastion-auth`, is regenerated on
first boot, or comes from `POSTURERMM_BASTION__SECRET` in `.env` when the Bastion
is DMZ-split.

### Restore on the same host

When an upgrade fails, or the data on this host is damaged, `restore.sh` takes
the host back to a backup. The one-line upgrade prints this command when the new
version does not start or become ready:

```bash
cd /opt/posturermm
sudo ./restore.sh posturermm-backup-YYYYMMDDTHHMMSSZ
```

Run it from the directory holding `docker-compose.yml` and `.env`, with the
backup directory as its one argument. Before it changes anything it checks the
backup and refuses, exiting non-zero and saying what is wrong, when:

- no directory is named, or the directory lacks any of `.env`, `docker-compose.yml`,
  `posturermm.sql`, `posturermm-data.tar.gz`, `posturermm-tls.tar.gz`,
  `ca-fingerprint.txt` or `SHA256SUMS`;
- the files no longer match `SHA256SUMS`;
- this host does not have the images of the version the backup was taken on.

`restore.sh` pulls nothing and needs no internet. The images of the version you
upgraded from are still on the host after an upgrade; if they are not, it names the
missing ones. Load them (an offline host: from that release's offline bundle) or
pull them, then run it again. A running stack is not touched while any of this is
refused.

It then stops the stack, puts back the backup's `docker-compose.yml` and `.env`
(the files they replace are kept as `docker-compose.yml.before-restore` and
`.env.before-restore`), replaces the database, secret and TLS volumes with the
backup's, loads the dump while the backend is still stopped, starts the stack and
waits until it is ready, as long as the upgrade does (it gives up when the backend
stops, writes nothing to its log for 15 minutes, or 2 hours pass). The
caches (`posturermm-downloads`, `posturermm-binary-store` and the Bastion volumes) are
left as they are.

**Everything recorded after the backup is gone**: enrollments, changes and audit
entries since it was taken. When the restore is done it compares the CA the backend
now uses with the fingerprint in `ca-fingerprint.txt` and prints the result.
Enrolled agents keep working only when the two match; if they differ, `restore.sh`
exits non-zero and says so. If a step fails after the stack was stopped, it names
the step and leaves the backup untouched; run it again, which starts over from the
backup. Then sign in, check a 2FA account and confirm an enrolled agent checks in.

### Restore onto a fresh host

The manual route, for a host that has lost its install. Restore only onto a fresh
host with no existing PostureRMM containers or named volumes, and **do not run `docker compose up` yet**: a backend booted against
empty volumes silently writes new secrets and a new CA, which a later restore
cannot undo.

Fetch the compose file for the release the backup came from — not `latest`,
which would restore an older dump under a newer backend — and put the backup
directory beside it:

```bash
mkdir posturermm && cd posturermm
curl -LO https://github.com/PostureRMM/PostureRMM/releases/download/vX.Y.Z/docker-compose.yml
```

Agents reach this server by the address baked into their install, so give the
replacement host the lost host's address before you restore.

```bash
# Point this at the complete backup directory and verify it before use.
BACKUP_DIR="$(pwd)/posturermm-backup-YYYYMMDDTHHMMSSZ"
(cd "$BACKUP_DIR" && sha256sum -c SHA256SUMS)

# Restore configuration first; Compose needs these values even to create the
# stopped containers. This intentionally precedes every Compose command.
install -m 600 "$BACKUP_DIR/.env" .env

# Create all three containers and empty named volumes without starting them.
docker compose create db backend bastion
ARCHIVE_IMAGE="$(docker inspect posturermm-db --format '{{.Config.Image}}')"

# Populate every archived volume BEFORE the backend first starts.
docker run --rm --volumes-from posturermm-backend \
  --mount "type=bind,src=$BACKUP_DIR,dst=/backup" "$ARCHIVE_IMAGE" \
  tar -xzf /backup/posturermm-data.tar.gz -C /app/data
docker run --rm --volumes-from posturermm-backend \
  --mount "type=bind,src=$BACKUP_DIR,dst=/backup" "$ARCHIVE_IMAGE" \
  tar -xzf /backup/posturermm-tls.tar.gz -C /app/tls

# Restore PostgreSQL while the backend is still stopped. db-setup first: the
# dump hands its objects to the backend's role, which must exist.
docker compose start db
until docker compose exec -T db pg_isready -U posturermm -d posturermm \
  >/dev/null; do sleep 2; done
docker compose run --rm db-setup &&
docker compose exec -T db psql -v ON_ERROR_STOP=1 -U posturermm posturermm \
  < "$BACKUP_DIR/posturermm.sql" &&

# Only now may the backend boot; bring the application services back together.
# Chained to the load above on purpose: a backend that boots over a half-loaded
# database migrates it, and the restore can no longer simply be repeated.
docker compose up -d
until docker compose exec -T backend curl -sf http://localhost:3000/health/ready \
  >/dev/null; do sleep 2; done
docker compose ps
```

After restore, verify an existing login and a 2FA-enabled account before
declaring recovery complete, and check the restored CA against the fingerprint
the backup recorded — if they differ, the backend booted before the TLS volume
was populated and every enrolled agent is about to stop connecting:

```bash
docker cp posturermm-backend:/app/tls/ca.crt ./restored-ca.crt
openssl x509 -in ./restored-ca.crt -noout -fingerprint -sha256
cat "$BACKUP_DIR/ca-fingerprint.txt"
rm ./restored-ca.crt
```

Then confirm an enrolled agent checks in without a reinstall.

## Reset admin password

The sign-in page's "Forgot your password?" links here. There is no emailed reset: an installation may have no SMTP, and the product does not assume one.

- **Any user:** an administrator resets it in **Settings → Users**, typing a password or choosing **Generate one**, which shows a new password once. The user signs in with it and must choose a new one.
- **The only administrator, or nobody can sign in:** reset it on the server, with the email you sign in with. The bootstrap password file is one-time: once changed, the next restart overwrites it with a note.

  With Docker, from any folder, while PostureRMM is running (under Podman, `podman` for `docker`):

  ```bash
  sudo docker exec -it posturermm-backend ./posturermm-backend reset-admin-password admin@localhost
  ```

  On a Windows Server install, in a PowerShell window opened as administrator:

  ```powershell
  cd C:\ProgramData\PostureRMM\Server\backend
  & "C:\Program Files\PostureRMM\Server\bin\posturermm-backend.exe" reset-admin-password admin@localhost
  ```

  The new password prints to your terminal, never the server's log; the next login must change it. Live sessions end; API keys survive. It is **deliberately unauthenticated**: anyone with that access can already read the server's keys and write the `users` table.

  If the email matches no active password account, the command says so and lists the active administrators who have one: the account may sign in through single sign-on, be deactivated or be spelled differently.

  **Authenticator and backup codes lost too?** Add `--clear-2fa` to delete the account's TOTP enrollment and backup codes (audited as `totp_admin_reset`); without it, 2FA is untouched.
- **Single sign-on or a directory:** reset your password at the provider. PostureRMM holds no password for those accounts.

## Troubleshooting

- **Backend won't start:** `docker compose logs backend`. Migrations log themselves on startup.
- **Backend stops with "Configuration error":** a setting holds a value the server cannot read. The line names it; fix it in `.env` (see [configuration.md](configuration.md)) and run `docker compose up -d`.
- **Backend stops with "upgraded by a newer PostureRMM":** the database was upgraded by a later release than the one you started. Start that release or a newer one, or restore the backup taken before the upgrade ([Backup & Restore](#backup--restore)). The server changed nothing.
- **502 from your upstream proxy, or a blank UI / 404:** the backend is not ready; `docker compose ps` should show it `healthy` (allow 20 s).
- **Backend not serving HTTPS:** verify the `posturermm-tls` volume is mounted with `server.crt` and `server.key`.
- **A Windows host is down after a restart:** Docker Desktop runs only while someone is signed in. Sign in and wait for "Engine running".
- **Agent can't connect:** verify DNS resolution, port 443 reachable, cert valid. `POSTURERMM_SERVER__PUBLIC_URL` must match what the agent sees.
- **Upgrades of one Windows endpoint fail with `predates signed release statements`:** re-run the [install one-liner](#agent-rollout) on it; it upgrades in place.
- **Bastion returning 401 to the backend:** the bearer secret disagrees. Both sides must hold the same 32+ character `POSTURERMM_BASTION__SECRET` (or, unset on the Bastion, the file at `[bastion] secret_path`).
- **Bastion returning 502 on feed pulls:** it could not reach the feed origin. Check egress from the DMZ host to `[feed] api_url` (default `https://feed.posturermm.com`) and `docker compose logs bastion`.
- **Lost the admin password:** see [Reset admin password](#reset-admin-password).

---

Back to the [README](../README.md), the [quickstart](quickstart.md), or
[configuration.md](configuration.md).
