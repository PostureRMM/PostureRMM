# Install options

<!-- Mirrored verbatim to PostureRMM/PostureRMM; never edit on the hub.
Each release publishes it there — deploy/release/check-public-docs.sh. -->

The [quickstart](quickstart.md) is all most installs need. This page has the requirements in full, the
other ways to install, and what each kind of upgrade does.

## Requirements

**Server:** a Linux host with 4 GB of RAM, 10 GB free and `curl`, running Docker Engine 20.10+ with
Compose v2, or Podman 5+ as root. For Windows Server, see [below](#install-on-windows-server).

- **Plan for 100 GB of disk.** The server keeps the update files and installers it downloads on the same
  disk as its database. Under 100 GB the install warns you and goes on; under 10 GB a first install stops.
- **Ports 443 and 80** must be free.
- **No container runtime?** Run from a terminal, the installer shows the commands and asks before it adds
  one: Podman from the OS repositories on RHEL, Rocky Linux and AlmaLinux, Docker through Docker's own
  installer (which needs the internet) on Debian and Ubuntu. Without a terminal it installs nothing and
  prints the commands. It never replaces a runtime that is already there.
- **Debian and Ubuntu minimal images** ship without `curl`: run `sudo apt install curl` first. Their
  `docker-compose` package can be the old Python v1 (Ubuntu 22.04 and 24.04, Debian 12), which is not
  supported.
- **SELinux** can stay enforcing, and firewalld needs no change.

**Windows endpoints:** Windows 11 and 10, and Windows Server 2016, 2019, 2022 and 2025.

**Linux endpoints,** on x86_64 with systemd: Debian 12 and 13, Ubuntu 22.04, 24.04 and 26.04 LTS, and
RHEL, Rocky Linux and AlmaLinux 9 and 10.

## The one-line install

```bash
curl -fsSL https://get.posturermm.com | sudo sh
```

It downloads the newest release into `/opt/posturermm`, checks every file against the release's published
checksums and runs `preflight.sh`, which checks the host, generates the database password, records this
host's address as the name agents will use, pulls the images and starts the stack.

Options go after `sh -s --`, as in `… | sudo sh -s -- --version X.Y.Z`:

| Option | What it does |
|---|---|
| `--dir PATH` | Installs somewhere other than `/opt/posturermm`, or names the install to upgrade. |
| `--version X.Y.Z` | Installs or upgrades to that release instead of the newest. |
| `--no-backup` | Upgrades without a backup. You then have no way back. |

- **A first run that stopped** before PostureRMM started, at the image pull for example: run the same
  command again and it finishes the install.
- **Use `sudo` with the `docker` commands in these docs.** The `.env` it writes is root's, Podman runs the
  stack as root, and a fresh Docker install has not put your user in the `docker` group.
- **From CI or a configuration-management tool,** the one-time password is not printed, because that output
  is logged. The installer prints the command that reads it instead.

## Install by hand

To read the script first, download `get.sh` from the
[latest release](https://github.com/PostureRMM/PostureRMM/releases/latest) and run it with `sudo sh get.sh`.
Or do the same without it:

```bash
mkdir posturermm && cd posturermm
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.yml
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/preflight.sh
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/backup.sh
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/restore.sh
chmod +x preflight.sh backup.sh restore.sh && sudo ./preflight.sh
```

## Install on Windows Server

On **Windows Server 2022 or 2025** with Desktop Experience, 4 GB of RAM and 10 GB free (100 GB
recommended). It needs no Docker, no PowerShell and no other download.

1. Download [posturermm-server-setup.exe](https://github.com/PostureRMM/PostureRMM/releases/latest/download/posturermm-server-setup.exe)
   and run it as an administrator. It is not code-signed yet, so Windows may say "Windows protected your
   PC": choose **More info**, then **Run anyway**.
2. Choose **Standard** to run everything on this machine, or **Advanced** to choose components, such as a
   Bastion on its own DMZ host ([Bastion in a DMZ](PRODUCTION.md#bastion-in-a-dmz)).
3. Keep ports 443 and 80 unless something else uses them (IIS often holds 80). Give a **server name** if
   this machine has a DNS name: agents keep the name they were installed with, and the certificate is
   issued for it. Left blank, it uses this machine's IP address.
4. The last page shows the address, the one-time password for `admin@localhost` and the SHA-256 fingerprint
   of the server's certificate authority. Missed the password? In an administrator Command Prompt:
   `type C:\ProgramData\PostureRMM\Server\backend\data\bootstrap-admin-password`

It runs as three services that start with Windows: `PostureRMM-PostgreSQL`, `PostureRMM-Server` and
`PostureRMM-Bastion`. The installer opens the firewall for its two ports only. The database is a private
PostgreSQL 17 on `127.0.0.1:55432`, so a PostgreSQL you already run keeps port 5432. Settings, data and logs
are under `C:\ProgramData\PostureRMM\Server`.

**Upgrade** by running the newer `posturermm-server-setup.exe`. It first backs the database up to a new
folder in `C:\ProgramData\PostureRMM\Server`, and the last page names the file. If the backup fails, setup
replaces no file and starts the old services again. **It does not back up a PostgreSQL of your own.** For a
backup that can bring the whole server back, see [Windows Server installs](PRODUCTION.md#windows-server-installs).

The server then updates its database, which can take several minutes on a large one. Setup waits, and gives up
only when the server stops or keeps restarting, writes nothing to its log for 15 minutes, or 2 hours pass. If
the last page says the server is **still starting**, do not run setup again: open the console address in a while.

**Uninstall** "PostureRMM Server" from Windows Settings → Apps → Installed apps. It asks whether to delete
the database, certificates and settings, and keeps them unless you say yes. **Deleting cannot be undone, and
enrolled agents will not reconnect to a reinstall.**

## Air-gapped install

Take `posturermm-offline-vX.Y.Z.tar.gz` from the [latest release](https://github.com/PostureRMM/PostureRMM/releases/latest),
carry it across, then:

```bash
tar xzf posturermm-offline-vX.Y.Z.tar.gz
cd posturermm-offline-vX.Y.Z
sudo ./install.sh
```

The bundle carries the PostureRMM images, the agent installers and the Compose plugin Podman needs, so the
first endpoint enrolls with no internet at any point. It does not carry a container runtime:

- **RHEL, Rocky Linux and AlmaLinux:** the installer offers `podman` and `podman-docker` from your dnf
  repositories, so point dnf at your own mirror.
- **Debian and Ubuntu:** first install `docker-ce`, `docker-ce-cli`, `containerd.io` and
  `docker-compose-plugin` from your own package mirror.

`install.sh` never contacts a registry. If the bundle lacks an image, it stops and names it: get a fresh copy
of the bundle. If a first run stops before the database has started, fix the cause and run the same command
again.

It installs into `/opt/posturermm` (`--dir <folder>` picks another), as the online install does, so every
command in these docs works as written. Once the stack is up you can delete the extracted folder.

The bundle also holds `bastion-image.tar` and `proxy-image.tar`, for a
[Bastion](PRODUCTION.md#bastion-in-a-dmz) or [proxy](proxy.md) on a host of its own.

## First sign-in and enrollment

- **The one-time password** sits in a file only root can read, and is never logged. Once you change it, the
  next restart replaces the file with a note. An install made with `--dir` has its own folder in place of
  `/opt/posturermm` in the command that reads it.
- **The certificate's fingerprint** is printed by `preflight.sh`, and shown on the last page of the Windows
  setup. Once you are signed in it is under **Settings → Deployment → License & this install**.
- **A Linux endpoint** installs with `curl -fsSL http://<host>/install-agent.sh | sudo sh` or, with no
  `curl`, `wget -qO- http://<host>/install-agent.sh | sudo sh`.
- **The install commands start over plain HTTP** while the server uses its own certificate. **Download and
  verify** on the same page checks the script's SHA-256 before it runs. See
  [TLS and agent trust](PRODUCTION.md#tls-and-agent-trust).
- **Bringing up a rack?** Under **Arrivals** on **Endpoints → Enrollment → Add endpoints**, choose how long
  and press **Admit** to admit new devices automatically for 15 minutes to 24 hours. **Close now** ends it.

### Approve endpoints through the API

`GET /api/v1/enrollment-requests` lists the waiting endpoints,
`POST /api/v1/enrollment-requests/<id>/approve` admits one (send `{}`, or a `group_id` and `tag_ids` to place
it) and `DELETE /api/v1/enrollment-requests/<id>` discards it.

A key reaches only its owner's groups, and the first account belongs to none. Create the key as **Super
admin** (through the API, `"role": "super_admin"`; a key made without a role is read-only), or add your account
to a group first and make an Admin key.
[Letting an AI client make changes](mcp.md#letting-an-ai-client-make-changes) explains the rule.

## How an upgrade behaves

The one-line command and the offline bundle's `install.sh` upgrade the same way. The bundle loads its images
instead of pulling them, and refuses to go back to an older release than the one installed.

- **It finds the install from the running stack,** so the folder you run it in does not matter, and it never
  starts a second copy beside the first.
- **It backs up first** ([what a backup holds](PRODUCTION.md#backup--restore)) and prints the folder. It stops
  before changing anything if the backup fails or the disk has no room for it. `--no-backup` skips it, but the
  backup is what lets you go back: free some space first if you can.
- **It waits for the database migrations,** which can take several minutes on a large database. It gives up
  only when the backend stops, writes nothing to its log for 15 minutes, or 2 hours pass. Do not restore while
  it is still working.
- **If the new version does not start,** it names the backup and the way back:
  `sudo ./restore.sh <folder>`, run in the install folder ([how](PRODUCTION.md#restore-on-the-same-host)).
- **It removes images older than the version it replaced.** That one stays, because a restore goes back to it.

**A stopped install** can be upgraded too. If no install folder can be found, after `docker compose down` for
example, it changes nothing and asks for `--dir <folder>`. A folder you moved or renamed needs
`COMPOSE_PROJECT_NAME=<old name>` in its `.env`; the message gives the name.

## Upgrade by hand

**Back up first with `sudo ./backup.sh`** ([how](PRODUCTION.md#backup--restore)): database migrations cannot be
undone. Then, in the folder holding your `docker-compose.yml` (in PowerShell, `curl.exe -LO`; on Linux, `sudo`
before `docker`):

```bash
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.yml
docker compose pull
docker compose up -d
```

The new file carries its release's version, so there is nothing to edit. To stay on one version, see
[Configuration](configuration.md#settings-most-installs-touch).

## Upgrade agents automatically

Agents stay on their version until you upgrade them: **Upgrade all** on **Endpoints**, or tick some and
choose **Upgrade agent**. An upgrade policy (**Endpoints → Enrollment → Upgrade policies**) does it for you,
inside each machine's maintenance window, or at once on a machine with none.

The first enabled policy that covers a machine is the only one that acts on it. Put a policy for machines you
want held back, or tried first, above the whole-fleet **Default**, which is always last.

---

Back to the [quickstart](quickstart.md) or the [README](../README.md).
