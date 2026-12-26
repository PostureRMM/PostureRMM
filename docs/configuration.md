# Configuration

<!-- Mirrored verbatim to PostureRMM/PostureRMM; never edit on the hub.
Each release publishes it there — deploy/release/check-public-docs.sh. -->

**Every setting is optional, and a default install sets none of them.** The compose file from the
release carries its own version, the database password is generated on the first start (by
`preflight.sh`, or by the database itself when you start with `docker compose up -d`), and the server
generates its login-session key, TLS certificate and internal bastion secret the first time it
starts. Read this section when you want a real hostname, a different port, your own certificate or a
split deployment — not before installing.

To set anything, put it in a file called `.env` beside `docker-compose.yml`. If `preflight.sh` has
already run it wrote one for you — **add your lines to that file** rather than replacing it, so the
generated database password survives. `env.example` on the release page is a commented starting
point. Values are read when a container starts, so run `docker compose up -d` after an edit.

## Settings most installs touch

| Setting | Default | What it does |
|---|---|---|
| `POSTURERMM_VERSION` | the version baked into your `docker-compose.yml` | Release tag to pull for the server and bastion images. |
| `POSTURERMM_DOMAIN` | this host's primary address, recorded by `preflight.sh` on first run; with neither this nor `POSTURERMM_SERVER__PUBLIC_URL` set, the first sign-in asks for it | Hostname agents and browsers use to reach this server. A DNS name or a bare IP. Drives the certificate the server generates and the URL baked into agent install commands. Set it to a DNS name if you have one. |
| `POSTURERMM_HOST_NAME` | this host's name, recorded by `preflight.sh` on first run | The name the first-run page offers for your Organization. Change it before first login if you want another; it has no other effect. |
| `POSTURERMM_HTTPS_PORT` | `443` | Host port HTTPS is published on. The agent install URL follows this value, so changing this one number moves both. |
| `POSTGRES_PASSWORD` | generated on first run: by `preflight.sh` into `.env`, or by the database into the `posturermm-db-auth` volume when `.env` has none | Password for `posturermm`, the PostgreSQL superuser. Only the `db` and `db-setup` containers receive it: the server logs in as `posturermm_owner` and `posturermm_app`, whose passwords `db-setup` generates. |

**`POSTURERMM_VERSION` pins a release.** There is no `latest` fallback, so the stack can never
upgrade itself behind your back. A fresh install leaves it alone; to move an existing install to a
new release, follow [Upgrade](quickstart.md#upgrade).

**The address chosen at the first sign-in** is kept in `/app/data/public-url` on the `posturermm-data`
volume. To change it later, set `POSTURERMM_DOMAIN` in `.env` and run `docker compose up -d`: a value
there always wins. Agents already installed keep the address they were installed with.

**A bare IP in `POSTURERMM_DOMAIN` is fine.** Agents are unaffected — they pin the certificate — but
browsers keep warning until you import the generated CA into the browser or operating-system trust
store.

**`POSTGRES_PASSWORD` is write-once.** The database volume is initialized with whatever value is
present at the first start and PostgreSQL keeps it thereafter, so changing it later makes PostgreSQL
reject the server and the stack stays down on an authentication failure. That includes adding one to
an install that generated its own. It is generated once and never rewritten. Set it by hand only for an externally-managed credential, and only
before the first start.

## Your own PostgreSQL

`db-setup` gives the backend two roles on its bundled database: `posturermm_owner` (no SUPERUSER,
BYPASSRLS, CREATEROLE or CREATEDB) owns the database and migrates it, and `posturermm_app` has DML
grants only and serves requests. The backend refuses a superuser. On a PostgreSQL of your own, version
17 or later, provide the same two: `DATABASE_OWNER_URL` (owning the database, a member of `pg_read_all_stats`)
and `DATABASE_URL` (owning nothing), with the `pgcrypto` extension available.

## Address, ports and TLS

| Setting | Default | What it does |
|---|---|---|
| `POSTURERMM_HTTP_PORT` | `80` | Host port for the HTTP redirect and the plaintext agent bootstrap. |
| `POSTURERMM_HTTPS_BIND` | every address | Host address HTTPS is published on. Set `127.0.0.1` when a reverse proxy on this host already owns the public port. |
| `POSTURERMM_TLS__ENABLED` | `true` | Whether the server terminates TLS itself. Set `false` only when your own TLS terminator fronts it, in which case the server serves plain HTTP on port 3000 instead. |
| `POSTURERMM_SERVER__PUBLIC_URL` | `https://<POSTURERMM_DOMAIN>:<POSTURERMM_HTTPS_PORT>`, else the address chosen at the first sign-in | URL written into agent install commands, enrollment links, invitation links and the SSO redirect URI; the generated certificate is issued for its host. Set it only when the URL clients use differs from the default, as behind a tunnel, reverse proxy or split DNS. |
| `POSTURERMM_SERVER__CORS_ORIGINS` | empty, meaning same-origin | Comma-separated browser origins allowed to call this server. Empty allows only your own origin, which the admin UI needs; set it only for a browser app hosted elsewhere. `*` allows every origin but cannot carry session cookies, so it suits bearer-token callers only. |
| `POSTURERMM_SERVER__AGENT_TRUST_MODE` | derived from the certificate | How agents trust this server's certificate: `system_roots` (the endpoint's trust store), `pin` (the CA fingerprint in the install command) or `tofu` (the CA met on first contact). Unset, it is `pin` for the generated certificate, else `system_roots`. Set `system_roots` behind a proxy or tunnel. |
| `POSTURERMM_TLS__CA_KEY_PATH` | `/app/tls/ca.key` | Where the internal CA private key lives. Keep it as shipped: it must be an **absolute** path inside the `posturermm-tls` volume, or the key lands outside it and is lost when the container is recreated. |

**CORS origins.** A browser's cross-origin write or WebSocket upgrade is refused with 403 unless its
origin is listed explicitly; `*` does not count.

**Bringing your own certificate.** Obtain it however you like — acme.sh, certbot, a commercial CA —
and put `server.crt` and `server.key` into the `posturermm-tls` volume, with no `.auto-generated`
marker file beside them. The server leaves certificates it did not generate untouched and serves
them as they are, and agents then validate against the platform trust store instead of the internal
CA. Drop both files or neither: a half-populated volume is an error at start, deliberately.
The server never renews a certificate you brought. When it has under 30 days left, the dashboard
shows a super admin a banner and the server log says so once a day; replace the two files and the
server loads them within a day, or at its next restart.

**Reissuing the generated certificate.** A certificate this server generated before this release
lacks the Authority Key Identifier that strict TLS clients require (Python 3.13 and later, by
default), so they refuse it even with the CA trusted. A new install has it, and so does any
certificate minted from here on, such as after a `POSTURERMM_DOMAIN` change. To mint one now
without changing the domain, delete the generated certificate and its marker, never `ca.crt` or
`ca.key`, and restart:

```bash
docker compose exec backend rm /app/tls/server.crt /app/tls/server.key /app/tls/.auto-generated
docker compose restart backend
```

Only the certificate is replaced. The CA and its fingerprint stay as they are, so enrolled agents
keep working. Skip this step when no strict client connects to your install.

**Renewal.** The generated certificate renews itself. The server checks it at start and once a day,
and when less than 60 of its 825 days remain it replaces it, signed by the same CA and without a
restart. Enrolled agents notice nothing, and no network is involved. A certificate you brought
yourself is never touched.

## The Bastion and the content feed

The Bastion is the only container that reaches the PostureRMM feed (the backend connects out only to destinations you configure, such as alert channels). It has no configuration file to create
and nothing is mounted into it — it runs on its built-in defaults and takes the overrides below. A
TOML file works too if you prefer one, mounted at `/app/config/bastion.toml`, but no install needs
one.

| Setting | Default | What it does |
|---|---|---|
| `POSTURERMM_BASTION__URL` | `http://bastion:8300` | URL the server uses to reach the Bastion — by default the bastion container in the same compose file, so a single-host install sets nothing. Set it only when the Bastion runs on a separate host, e.g. `https://bastion.dmz.example:8443`. |
| `POSTURERMM_BASTION__SECRET` | generated once and passed between the two containers through a shared volume | Shared secret the server and the Bastion authenticate with. At least 32 characters, the same on both sides; the Bastion refuses to start on a shorter one. `openssl rand -hex 32` makes a good one. |
| `POSTURERMM_BASTION__CA_PIN` | empty | SHA-256 fingerprint of the CA a Bastion on its own host serves HTTPS from: the 64 hex characters it logs at start (colons and capitals are fine). Empty trusts public certificates only, and a plain `http://` URL ignores it. Set on the server; a malformed value stops it at start. There is no setting to skip certificate checks. |
| `BASTION_ENABLED` | `1` | Whether `docker-compose.yml` starts its own Bastion container. Set `0` on the server when the Bastion runs on another host, so no idle one starts. |
| `POSTURERMM_SERVER__TLS_HOSTNAME` | empty | Set on the Bastion host: the Bastion serves HTTPS on :8300 from a CA and certificate it mints for this name, a DNS name or an IP address. It must be the host of the server's `POSTURERMM_BASTION__URL`, because the server checks the name. Empty serves plain HTTP, as a co-located Bastion does. |
| `POSTURERMM_SERVER__TLS_DIR` | `./data/tls` | Where the Bastion keeps that CA and certificate. The compose file puts it on the Bastion's data volume, so the fingerprint the server pins survives restarts. |
| `POSTURERMM_FEED__API_URL` | `https://feed.posturermm.com` | Where the Bastion fetches content from. Set it only to point at a mirror of your own. |
| `POSTURERMM_FEED__DEPLOYMENT_ID` | empty | Installation ID sent with the Bastion's own feed requests; leave it unset on a single-host install. **A Bastion on its own host cannot read the server's ID, so it is required there**: copy it from Settings → Deployment → License & this install. |
| `POSTURERMM_FEED__TIER` | `community` | Feed channel. Leave it at `community`, the only channel the feed publishes. |
| `POSTURERMM_BASTION__STREAM_PACING_MS` | `2000` | Pause between per-stream feed imports on a pull tick. Raise it if a small host struggles during the first sync; `0` disables pacing. |
| `POSTURERMM_BASTION__COMMIT_PACING_MS` | `500` | Pause between the bounded commits within one stream. Raise it if a small host stalls during the first sync; `0` disables pacing. |

**Feed pacing.** A first sync imports a full backfill, which can stall PostgreSQL on a host with
little memory. The defaults add about 76 and 95 seconds to that first sync and nothing to later ones.

### Disk space for downloads

The server keeps the files it downloads (update files, installers, Linux packages) on its own disk.
A download never takes the last of the space: a tenth of the disk, never under 5 GB or over
20 GB, stays free, and that reserve is not a setting. Under it, the server frees files nothing needs first and
otherwise holds the download until there is room; see
[Adding disk space](PRODUCTION.md#adding-disk-space). Nothing here needs setting.

### Running the Bastion on its own host

Take `docker-compose.bastion.yml` from the release page, put it on the DMZ host with an `.env`
beside it, and start it with `docker compose -f docker-compose.bastion.yml up -d`. It publishes
:8300 over HTTPS; point the protected-zone server at it with `POSTURERMM_BASTION__URL`, pin the
certificate it minted with `POSTURERMM_BASTION__CA_PIN` and set `BASTION_ENABLED=0` there. The
[runbook](PRODUCTION.md#bastion-in-a-dmz) has the steps in order.

Three values are required there, and the compose file refuses to start without any of them:

- **`POSTURERMM_BASTION__SECRET` must match on both sides.** There is no shared volume across
  hosts to pass it through, so generate one value — `openssl rand -hex 32` — and put the **same**
  value in the `.env` on both hosts.
- **`POSTURERMM_FEED__DEPLOYMENT_ID` must be set.** The feed rejects unidentified requests, and a
  Bastion running alone has no server to take an Installation ID from. Copy the Installation ID
  from Settings → Deployment → License & this install in the server's console and put it here. It
  covers the Bastion's own requests only; license requests carry the server's Installation ID, which
  the Bastion passes on unchanged.
- **`POSTURERMM_SERVER__TLS_HOSTNAME` must name this host.** Use the DNS name or IP address the
  server reaches it by; it is the host in the server's `POSTURERMM_BASTION__URL`. At start the
  Bastion logs `TLS CA fingerprint: …`; copy that value to `POSTURERMM_BASTION__CA_PIN` in the
  server's `.env`.

### The server's installation ID

The server creates its installation ID itself on first boot (a random UUID) and keeps it in its
database from then on; an existing install keeps the one it has. The console shows it under
Settings → Deployment → License & this install. There is no setting to choose it.
<!-- env-setting-allow: names the removed setting so an operator who still has it finds this note -->
`POSTURERMM_BASTION__DEPLOYMENT_ID` and `[bastion] deployment_id` no longer exist; a server that
still carries either starts normally, ignores it, and logs a warning naming it. Remove the setting.

## Keys and logging

| Setting | Default | What it does |
|---|---|---|
| `JWT_SECRET` | generated on the first start, kept in the `posturermm-data` volume | Signing key for login sessions. At least 32 characters. Set it only to rotate the key or to supply one from your own key management. |
| `POSTURERMM_AUTH__TOTP_SECRET` | generated on the first start, kept in the `posturermm-data` volume | Encrypts stored TOTP secrets and agents' trust re-anchor keys, and peppers MFA backup-code hashes. Deliberately independent of `JWT_SECRET`, so rotating the session key does not brick stored 2FA enrollments. Set it only to rotate or to supply your own. |
| `POSTURERMM_AUTH__REMOTE_SESSION_REAUTH_INTERVAL_SECS` | `20` | How often an **already-open** remote session (terminal, RDP, screen share, file transfer, live script output) re-checks that its operator is still authorized. Lower it to shorten the window in which a revoked operator's open session survives. |
| `POSTURERMM_AUTH__REMOTE_SESSION_MAX_SECS` | `43200` (12 hours) | The longest an **already-open** remote session may stay open, however busy it is; at the limit it closes and the operator opens a new one. Credential revocation and the idle timeout apply as before. `0` turns the cap off. |
| `POSTURERMM_CREDENTIAL_KEY` | unset | Stored credentials work without it, encrypted under a key derived from `totp-secret` in the `posturermm-data` volume. Set it only if an earlier release had you set it; it is then still used and the log says so. Exactly 64 hexadecimal characters. |
| `LOG_LEVEL` | `info` | Server log level: `trace`, `debug`, `info`, `warn` or `error`. |
| `POSTURERMM_LOGGING__ACCESS_LOG_MAX_MB` | `500` | Size cap of the on-disk access log in `posturermm-data` (`/app/data/logs/access.YYYY-MM-DD.jsonl`, one file per UTC day). The oldest day goes first. `0` turns the file off; the lines still go to the container log. Written at `LOG_LEVEL` `info` or lower. |
| `POSTURERMM_LOGGING__ACCESS_LOG_RETENTION_DAYS` | `90` | Days of access log kept. Whichever of this and the size cap is reached first applies. The lines hold client IPs and user emails, so lower it if you need them gone sooner. `0` turns the file off. |
| `RUST_LOG` | `info` | Bastion log level. Takes a level, or per-module directives such as `info,posturermm_bastion=debug`. |

**Remote session checks.** Deactivating a user closes their sessions at once; the re-check interval
bounds the delay for deleting or demoting one. The maximum length is checked on the same tick, so a
session can overshoot it by up to that interval.

Do not add or change `POSTURERMM_CREDENTIAL_KEY` once credentials are stored: values are sealed
under whichever key was in use, and nothing re-seals them, so they become unreadable. A malformed
value does **not** stop the server: it logs a warning and leaves stored credentials
switched off, so check the startup log after setting it.

## Source address in the audit log

Every audit entry records the client's address. `POSTURERMM_SERVER__TRUSTED_PROXIES` — comma-separated
IPs or CIDRs, **default empty** — names the addresses whose `X-Forwarded-For` header (its right-most
hop, the one the proxy appended) the server believes when it writes that column.

The server does **not** believe `X-Real-Ip` by default, even from a listed proxy: Caddy's default
`reverse_proxy` and nginx without `proxy_set_header X-Real-IP $remote_addr;` pass a client's own
`X-Real-Ip` straight through, which would let any client choose the address behind the `/winget` and
`/repo` LAN gate, the failed-login limiter and your audit log. If your proxy sets only `X-Real-Ip`, or
overwrites it, set `POSTURERMM_SERVER__TRUST_X_REAL_IP=true` and the server reads it first.

Empty is the safe default: the server records the address that actually connected and ignores
forwarding headers, so a client talking straight to it cannot write an address of its own choosing
into your audit log. Running this compose stack as shipped, leave it empty. Set it only when your
own reverse proxy fronts the server, and set it to that proxy's address — forget to, and every audit
entry records the proxy instead of the client. That mistake is wrong but visible. The reverse one,
believing a header from an address that is not a proxy, is invisible, which is why it is not the
default.

## Agent download relay

When an agent needs an installer or update and the server does not hold it, the server fetches it
on the agent's behalf (the **download relay**). It fetches only from the hosts in
`POSTURERMM_SERVER__DOWNLOAD_RELAY_ALLOWLIST` (TOML: `server.download_relay_allowlist`), a
comma-separated list. **Default** (used while the setting is empty): `github.com`,
`githubusercontent.com`, `download.microsoft.com`, `catalog.s.download.windowsupdate.com`,
`download.windowsupdate.com`, `cdn.winget.microsoft.com`. Setting it **replaces** that list, so keep
the entries you still need. Files the server already holds are served without consulting this list.

Two rules, applied to every request and to every redirect the host answers with:

- **A name is matched as written.** `github.com` allows itself and its subdomains. A redirect to any
  other host is refused, so a vendor cannot send the server somewhere you did not list.
- **A name can never lead inside your network.** After DNS, the relay refuses any address that is
  loopback, private (`10/8`, `172.16/12`, `192.168/16`, IPv6 `fc00::/7`), link-local (including the
  cloud metadata address `169.254.169.254`), shared (`100.64/10`) or unspecified, and it connects
  only to the addresses it checked, so DNS that answers differently the second time gains nothing.
  A refused request is answered `403`, and the server logs the URL.

**An internal mirror is allowed on purpose, by IP.** An entry that is an **IP address or a CIDR**
(`10.20.0.5`, `10.20.0.0/24`, `fd00:20::/64`) is your explicit statement that the relay may reach
those addresses. It matches URLs whose host is such an address, and it also lets an allow-listed
*name* that resolves inside that range through. Nothing else does: an allow-listed hostname alone
never reaches a private address, and an entry covers only the addresses it spells out.

```bash
# .env — vendor CDNs, plus one internal mirror
POSTURERMM_SERVER__DOWNLOAD_RELAY_ALLOWLIST=github.com,download.microsoft.com,10.20.0.0/24
```

If the server reaches the internet through an HTTP proxy (`HTTPS_PROXY`), the proxy resolves the
destination, so the address rule cannot see it. Name the proxy by IP address, or add its address as
an IP/CIDR entry here, so the relay can reach the proxy itself.

## API key request limit

Each API key may make **600 requests per minute**; request 601 inside the window gets `429 Too Many
Requests` with a `Retry-After` header giving the seconds until a slot opens. The limit is per key,
so one runaway script does not slow another key or a signed-in user. There is no setting for it. The
count is held in the server's memory: restarting the server resets every key's count.

API keys work only in the `Authorization: Bearer` header; a key sent as the session cookie is
refused. Every API call a key makes that changes something is written to the audit log with the
method, the path and the key's first seven characters (and the tool's name, when an AI client made
it through `/mcp`). Reads are not logged.

## Proxy settings

A proxy runs from its own compose file and `.env`: see [Proxies and roaming endpoints](proxy.md#proxy-settings).

## Where the images come from

The images come from one public namespace — `ghcr.io/posturermm` — which needs no `docker login`.
The shipped `docker-compose.yml` fixes that namespace and no setting changes it. To pull from a
registry of your own, add a `docker-compose.override.yml` beside it that names your images: see
[Pushing the images into a private registry](PRODUCTION.md#pushing-the-images-into-a-private-registry).

`NVD_API_KEY` and `GITHUB_TOKEN` are not settings for this stack. The server never calls NVD or
GitHub directly — vulnerability and application data arrive as prepared content through the Bastion.

---

Back to the [README](../README.md) for the quickstart and what PostureRMM does.
