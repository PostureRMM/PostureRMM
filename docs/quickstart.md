# Quickstart

<!-- Mirrored verbatim to PostureRMM/PostureRMM; never edit on the hub.
Each release publishes it there — deploy/release/check-public-docs.sh. -->

On the Linux host that will run PostureRMM:

```bash
curl -fsSL https://get.posturermm.com | sudo sh
```

The host needs 4 GB of RAM, 10 GB free (plan for 100 GB) and `curl`. If it has no Docker or Podman, the installer offers to add one.
There is nothing to edit, and no certificate or DNS name to obtain. [Requirements in full](install.md#requirements).

### Docker Compose

If you already run Docker with Compose 2.13 or newer, one file is enough. This is also the way on a
distribution the installer does not know, such as NixOS:

```bash
mkdir posturermm && cd posturermm
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.yml
docker compose up -d --wait
docker exec posturermm-backend cat /app/data/bootstrap-admin-password
```

The last line prints the one-time password. Open `https://<this server's address>/` and sign in as
`admin@localhost`. The first sign-in asks which address your endpoints will use, then restarts the
server with a new certificate for it, so your browser warns a second time.

On Podman, use the installer above: it also sets up what Podman needs to run Compose and to start
PostureRMM again after a reboot.

## Sign in

The installer ends with the address to open and a one-time password for `admin@localhost`. To read
the password again, run this as root or with `sudo`:

```bash
docker exec posturermm-backend cat /app/data/bootstrap-admin-password
```

Your browser warns about the certificate, because the server made its own. Continue past it, or
[use your own](PRODUCTION.md#tls-and-agent-trust).

Have an authenticator app ready. **Save the backup codes before you continue: they are shown once.**

## Add an endpoint

You land on **Add endpoints**. Copy the command for Windows or Linux and run it on the endpoint as an
administrator. The endpoint then waits under **Arrivals** on the same page: admit it there, and its first
compliance scan finishes a few minutes later.

## Upgrade

On the server, from any folder:

```bash
curl -fsSL https://get.posturermm.com | sudo sh
```

It backs up first, upgrades in place and waits until PostureRMM is ready. **Database migrations cannot be
undone**, so the backup is [the way back](PRODUCTION.md#restore-on-the-same-host).

With no internet, carry the newer release's offline bundle across and run its installer:

```bash
tar xzf posturermm-offline-vX.Y.Z.tar.gz
cd posturermm-offline-vX.Y.Z
sudo ./install.sh
```

On Windows Server, run the newer `posturermm-server-setup.exe`; it keeps the server's address, ports and
your edits to `backend\.env` unless you enter something different. On Docker Desktop, or to do it by hand,
follow [Upgrade by hand](install.md#upgrade-by-hand).

Then upgrade the agents: on **Endpoints**, press **Upgrade all**. What changed, and any manual step, is in
the [release notes](release-notes.md).

## Other ways to install

### Install on Windows Server

Run [posturermm-server-setup.exe](https://github.com/PostureRMM/PostureRMM/releases/latest/download/posturermm-server-setup.exe)
as an administrator on Windows Server 2022 or 2025. [Steps](install.md#install-on-windows-server).

### Air-gapped install

Carry `posturermm-offline-vX.Y.Z.tar.gz` from the [latest release](https://github.com/PostureRMM/PostureRMM/releases/latest)
across and run its `install.sh`. [Steps](install.md#air-gapped-install).

## Next

- [Install options](install.md): requirements, installing by hand, and how each upgrade behaves.
- [Configuration](configuration.md): every setting, all of them optional.
- [Production](PRODUCTION.md): backup and restore, a Bastion in a DMZ and troubleshooting.
- [Proxies and roaming endpoints](proxy.md): segmented networks, and laptops away from the office.
- [Lost the admin password?](PRODUCTION.md#reset-admin-password)

---

Back to the [README](../README.md).
