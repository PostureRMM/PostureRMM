# Quickstart

<!-- Mirrored verbatim to PostureRMM/PostureRMM; never edit on the hub.
Each release publishes it there — deploy/release/check-public-docs.sh. -->

Already running PostureRMM? Jump to [Upgrade](#upgrade).

## Requirements

A Linux host (Windows Server: [see below](#install-on-windows-server)) with at least 4 GB of RAM, 10 GB free and `curl`, running Docker Engine 20.10+ with
Compose v2, or Podman 5+ as root. **Nothing to edit** — no values to choose, no certificates to
obtain, no DNS.

**Plan for 100 GB of disk.** 10 GB is the least the installer accepts, but the server keeps the update
files and installers it downloads on the same disk as its database. Under 100 GB the install warns
you and goes on; on an LVM host with unallocated space it also prints the one command that grows the
disk.

A host with no container runtime needs nothing done by hand: run the install below from a terminal
and it offers to install one. On RHEL, Rocky and AlmaLinux that is Podman
from the OS's own repositories; on Debian and Ubuntu it is Docker, through Docker's installer, which
needs the internet (a host with no route to it is told which packages to install instead; see
[Air-gapped install](#air-gapped-install)). It
shows the commands and asks first, and it never replaces a runtime that is already there. Run
without a terminal (from a configuration-management tool, say), it installs nothing and prints the
commands instead. SELinux can stay enforcing, and firewalld needs no change.

Debian and Ubuntu minimal images ship without `curl`: `sudo apt install curl` first.

Do not use `apt install docker-compose` as a version check: Ubuntu 22.04/24.04 and Debian 12
provide the legacy Python v1 there, which is not supported. `preflight.sh` probes both
`docker compose` and `docker-compose`, picks the newer, and prints instructions for your OS when
either is missing or too old.

Windows endpoints supported: **11, 10, and Server 2016 / 2019 / 2022 / 2025.** Linux endpoints
supported: **Debian 12/13, Ubuntu 22.04/24.04/26.04 LTS, RHEL, Rocky Linux and AlmaLinux 9/10**, on x86_64
with systemd.

## Install

```bash
curl -fsSL https://get.posturermm.com | sudo sh
```

It downloads the newest release into `/opt/posturermm`, checks every file against the release's
published checksums, then runs `preflight.sh`. That checks the host and that ports 443 and 80 are free, generates your database password, records this host's address as
the name agents will use to reach it, pulls the images and starts the stack. It needs `sudo` to install a
runtime and to run Podman, which runs the stack as root. Prefix `sudo` to the `docker` commands in these
docs too: the `.env` it writes is root's, and a fresh Docker install has not put your user in the `docker` group.

Running it again on a host that already has PostureRMM is an [upgrade](#upgrade). An install that never started, because the first run stopped at the image pull, is not: run the same command again and it finishes the install. The 10 GB free-space check applies to a first install only.
`--dir PATH` installs somewhere other than `/opt/posturermm`, and `--version X.Y.Z` installs that
release instead of the newest: add them after `sh -s --`, as in `… | sudo sh -s -- --version X.Y.Z`.

### Prefer to read the script first?

Download `get.sh` from the [latest release](https://github.com/PostureRMM/PostureRMM/releases/latest),
read it and run it with `sudo sh get.sh`. Or skip it and do the same by hand:

```bash
mkdir posturermm && cd posturermm
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.yml
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/preflight.sh
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/backup.sh
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/restore.sh
chmod +x preflight.sh backup.sh restore.sh && sudo ./preflight.sh
```

## Install on Windows Server

On **Windows Server 2022 or 2025** with Desktop Experience, 4 GB of RAM and 10 GB free (100 GB recommended). No Docker,
no PowerShell and nothing to download beyond the installer:

1. Download [posturermm-server-setup.exe](https://github.com/PostureRMM/PostureRMM/releases/latest/download/posturermm-server-setup.exe)
   and run it as an administrator. It is not code-signed yet, so Windows may say "Windows protected your
   PC": choose **More info**, then **Run anyway**.
2. Choose **Standard** to run the database, server and Bastion on this machine, or **Advanced** to
   choose components, such as a Bastion on its own DMZ host ([PRODUCTION.md](PRODUCTION.md#bastion-in-a-dmz)).
3. Keep ports 443 and 80 unless something else uses them. The installer names a port another program
   holds (IIS often holds 80) before it changes anything. Give a **server name** if you have a DNS
   name for this machine (such as `rmm.example.local`): agents keep the name they were installed with,
   and the server's certificate is issued for it. Left blank, it uses this machine's IP address.
4. The last page shows the address, the one-time password for `admin@localhost` and the SHA-256
   fingerprint of the server's certificate authority, and opens the browser. Sign in as below. Setup also
   adds a **PostureRMM console** shortcut to the Start menu. Missed the password? In an administrator Command Prompt:
   `type C:\ProgramData\PostureRMM\Server\backend\data\bootstrap-admin-password`

It runs as three Windows services: `PostureRMM-PostgreSQL`, `PostureRMM-Server` and `PostureRMM-Bastion`.
They start with Windows, and the installer opens the firewall for its two ports only. The database is a
private PostgreSQL 17 on `127.0.0.1:55432`, so a PostgreSQL you already run keeps port 5432. Settings,
data and logs are under `C:\ProgramData\PostureRMM\Server`.

**Upgrade** by running the newer `posturermm-server-setup.exe`. Before it replaces any file it backs the
database up to `C:\ProgramData\PostureRMM\Server\backups`, and the last page names the backup file. If the
backup fails, setup stops, replaces no file and starts the old services again. A database of your own is not
backed up by setup. **Uninstall** "PostureRMM Server" from Windows Settings → Apps →
Installed apps: it asks whether to delete the database, certificates and settings, and keeps them unless
you say yes. Deleting cannot be undone, and enrolled agents will not reconnect to a reinstall.

## First login

First boot writes the generated `admin@localhost` password to a 0600 file and never logs it;
`docker compose logs backend` shows the address to sign in at and the command below. Run from a terminal, `preflight.sh` waits for the backend and prints the
password with the URL, so you can log in at `https://<host>/` straight away. Only a terminal is shown
the value: run from CI or a config-management tool, whose output is logged, it prints this command
instead, which works at any time and from any folder (an install made with `--dir` has its own
folder in place of `/opt/posturermm`). Run it as root, or with `sudo` in front:

```bash
docker compose -f /opt/posturermm/docker-compose.yml exec backend cat /app/data/bootstrap-admin-password
```

Until you change that password, the sign-in page says **First sign-in on this server** and shows the
same command beside a copy button, so you do not need to come back here for it. The line goes away
once the password has changed.

Your browser will show the usual certificate notice for a server on your own network. Continue past it:
the server made its own certificate on first start, and `preflight.sh` (on Windows, the setup's last page)
prints its fingerprint if you want to check it. Once you are signed in it is under **Settings → Deployment →
License & this install**. To use your own certificate instead, see [PRODUCTION.md](PRODUCTION.md#tls-and-agent-trust).

You will then choose your own password (12 characters or more). The same page asks for your
organization's name, which starts as the server's own name; edit it as you like, or empty it to keep "Default". You can rename it
later under **Settings → Organizations**. Then set up an authenticator app, so have
your phone or password manager ready. Enter the code it shows and the page then lists your backup codes,
once: save them before you continue. The three steps (**Sign in**, **Secure your account**,
**First endpoint**) are drawn above the card, and once you continue you land on **Add endpoints** rather
than an empty Dashboard.

This password is one-time: once you change it, the next restart replaces that file with a note
saying so. If you lose it, [PRODUCTION.md](PRODUCTION.md#reset-admin-password) has the reset command.

Add your first endpoint with **Add endpoints** (the button on an empty Dashboard, or
under **Endpoints**), which hands you a one-line PowerShell command to run on it. For a Linux endpoint the same screen shows:

```bash
curl -fsSL http://<host>/install-agent.sh | sudo sh
```

or, on a host with no `curl`, `wget -qO- http://<host>/install-agent.sh | sudo sh`. It shows them
only once the Linux agent packages are on the server; until then it says why.

These commands start with a plain-HTTP download while the server uses its own certificate;
the page's **Is this safe?** line says so and **Download and verify** checks the script's
SHA-256 against the value printed on the page before it runs. See
[PRODUCTION.md](PRODUCTION.md#tls-and-agent-trust).

These commands carry no install key, so the endpoint arrives in the approval queue rather than
straight into the fleet; the installer's last lines say so and point at **Arrivals** on **Endpoints → Enrollment → Add endpoints**. Admit it from the same screen — or from **Approvals** under
**Endpoints → Enrollment** — and its first compliance scan finishes a few
minutes later. Bringing up a rack? Under **Arrivals**, choose how long and press **Admit** to
admit new devices automatically for that stretch (15 minutes to 24 hours); it closes itself, or
press **Close now**.

To do the same without the web UI, use an API key. On a fresh install the only account is the super admin, which belongs to no group, and a key reaches only its owner's groups: an Admin key made by that account is refused when it places an endpoint in a group or acts on one. Create the key as **Super admin** (through the API, send `"role": "super_admin"`; a key made without a role is read-only), or add your account to a group first and then make an Admin key. [Letting an AI client make changes](mcp.md#letting-an-ai-client-make-changes) explains the rule:
`GET /api/v1/enrollment-requests` lists the waiting endpoints,
`POST /api/v1/enrollment-requests/<id>/approve` admits one (send `{}`, or a `group_id` and
`tag_ids` to place it), and `DELETE /api/v1/enrollment-requests/<id>` discards it. **Settings → API
reference** has the details.

## Air-gapped install

Take `posturermm-offline-vX.Y.Z.tar.gz` from the same release, carry it across however your air gap
works, then:

```bash
tar xzf posturermm-offline-vX.Y.Z.tar.gz
cd posturermm-offline-vX.Y.Z
./install.sh
```

The bundle carries the PostureRMM images, the agent installers and the Compose plugin Podman needs. It
also holds `bastion-image.tar` and `proxy-image.tar`, one image each, for a Bastion or proxy on a host of
its own ([Bastion in a DMZ](PRODUCTION.md#bastion-in-a-dmz), [Proxy container](PRODUCTION.md#proxy-container));
`install.sh` does not use them.
It does not carry a container runtime, so what the host needs first depends on its OS family:

- **RHEL, Rocky Linux and AlmaLinux:** nothing. Run `sudo ./install.sh`. A host with no runtime is
  offered the `podman` and `podman-docker` packages from your dnf repositories (point dnf at your own
  mirror) and the bundled Compose plugin. It shows the commands and asks first.
- **Debian and Ubuntu:** install Docker Engine and the Compose plugin from your own package mirror
  before `./install.sh`: the packages `docker-ce`, `docker-ce-cli`, `containerd.io` and
  `docker-compose-plugin`. Docker's own installer script needs the internet, so with no route to it
  `install.sh` lists these packages and stops; it downloads nothing.

`install.sh` checks the runtime and Compose first, and stops with the fix if either is missing, before
it loads anything.

Same stack, with `docker load` in front of the pull. `install.sh` loads the bundled images, copies
the compose file and scripts into `/opt/posturermm`, the folder the online install uses (`--dir <folder>`
picks another), puts the agent installer in place, says which versions it put there, and then runs
`preflight.sh` there, the same script the online quickstart runs, which checks the host, generates the
database password and starts the stack. The install lives in `/opt/posturermm` and the stack is named
the same as an online one, so every command in this guide and on the sign-in page works as written. The
extracted bundle folder was only the carrier: once the stack is up you can delete it. The agent
installer travels inside the bundle, so first enrollment works with no internet at any point. To
upgrade it later, run the newer bundle's `install.sh` the same way: see [Offline bundle](#offline-bundle)
under Upgrade.

## Upgrade

```bash
curl -fsSL https://get.posturermm.com | sudo sh
```

It finds the running install, [backs it up](PRODUCTION.md#backup--restore) (database migrations
cannot be undone), fetches the new release, restarts the stack and waits until it is ready. It
prints the version before and after, and the folder holding the backup. If the backup fails it
stops before changing anything. `--no-backup` skips the backup, and `--version X.Y.Z` upgrades to
that release instead of the newest.

Run from any folder: the install is found from the running stack. When the stack was started
from another folder than the one you are in, the script says which folder it upgrades and leaves
the current one alone. It never installs a second copy beside an existing one. If PostureRMM
containers or its database volume exist but no install folder can be found (after
`docker compose down`, say), it stops, names what it found and asks you to run it again from the
install folder or with `--dir <folder>`. Nothing is changed. A folder only counts as the install
when the database volume belongs to it, so an old copy of `docker-compose.yml` and `.env` (an
extracted release, a backup) is refused rather than mistaken for the install. A folder you moved
or renamed needs `COMPOSE_PROJECT_NAME=<old name>` in its `.env`; the message gives the name.

An install that is stopped can be upgraded too, also after `docker compose down`. The backup
starts only the database, dumps it, and stops it again; the backend is not started until the
upgrade itself starts it.

Before the backup it checks that the disk holding the install folder has room for the database
and the data volumes, with a margin. When it does not, it stops before touching anything, says
how much space is needed, and offers `--no-backup`. Free some space first if you can: the
backup is what lets you go back.

After the restart it waits for as long as the database migrations need, and prints "Still
starting" every half minute while it does. Large databases can take several minutes. It gives up
only when the backend stops, writes nothing to its log for 15 minutes, or 2 hours pass; the
message then names the backup folder and the way back, `sudo ./restore.sh <folder>` run in the install
folder ([how](PRODUCTION.md#restore-on-the-same-host)); there is no reason to restore while it is still working.

Once it is done, the first console page a super administrator opens shows **Upgrade complete**: the version
now running, the one before it when known, and what is new in this release. It appears once for each
super administrator and each upgrade; **Continue** or Escape closes it.

### Offline bundle

On a server with no route out, take `posturermm-offline-vX.Y.Z.tar.gz` of the newer release across your
air gap, extract it to a new folder and run its `install.sh` there:

```bash
tar xzf posturermm-offline-vX.Y.Z.tar.gz
cd posturermm-offline-vX.Y.Z
sudo ./install.sh
```

It makes the same upgrade as the online command, with the images loaded from the bundle and nothing
downloaded. It finds the install from the running stack, so the folder you run it in does not
matter, and it never starts a second stack beside the first: the install keeps its folder, Compose
project and database volume (an install an earlier bundle started from its own folder is upgraded there). It stops before changing anything when the bundle is older than what is
installed (migrations cannot be undone) and when the [backup](PRODUCTION.md#backup--restore) it takes
first fails. Then it loads the images, puts the new agent installers in place, starts the new version,
waits until it is ready and prints the version before and after and the backup folder. If the new
version does not come up it names the backup and the way back, `sudo ./restore.sh <folder>` run in the
install folder ([how](PRODUCTION.md#restore-on-the-same-host)), which pulls nothing either.

`--dir <folder>` names the install when it cannot be found from the running stack (after
`docker compose down`, say), and `--no-backup` skips the backup. Images older than the version it
replaced are removed afterwards; that one stays, because the restore goes back to it.

### Prefer to read the script first?

Back up first with `sudo ./backup.sh`, which every release ships beside `preflight.sh` (and `restore.sh`, the way back)
([how](PRODUCTION.md#backup--restore)). Then, in the folder
holding your `docker-compose.yml` (in PowerShell, `curl.exe -LO`; on Linux, `sudo` before `docker`):

```bash
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.yml
docker compose pull
docker compose up -d
```

The new `docker-compose.yml` carries its release's version, so there is nothing to edit.

Then upgrade the agents: **Endpoints** says how many are behind, with **Upgrade all** beside it, or
tick some and choose **Upgrade agent**. To have it happen by itself, add an upgrade policy (Endpoints →
Enrollment → Upgrade policies): it upgrades the agents it covers inside each machine's maintenance
window, or at once on a machine with none. Upgrade policies are a ranked list and the first enabled one that
covers a machine is the only one that acts on it. Put a policy for the machines you want held back
(or tried first) above the whole-fleet **Default**, which is always last, and use Move up and Move
down to order the rest. Each row shows how many machines it reaches and how many it governs; the
governs count opens exactly those machines. What changed and any manual step, for every release you are
skipping: the [release notes](https://github.com/PostureRMM/PostureRMM/blob/main/docs/release-notes.md). Pinning a
version: [configuration.md](configuration.md).

## Next

Every setting is optional. See [configuration.md](configuration.md) for hostnames, ports, your own
certificate, split deployments, the content feed, and log and audit tuning.

[PRODUCTION.md](PRODUCTION.md) is the operator's runbook: a Bastion in a DMZ, the segment proxy,
backup and restore, upgrades, metrics and troubleshooting.

---

Back to the [README](../README.md).
