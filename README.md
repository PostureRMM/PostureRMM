<!-- Mirrored verbatim to PostureRMM/PostureRMM as README.md; never edit on the hub.
Each release publishes it there (deploy/release/check-public-docs.sh). Its links resolve on the hub. -->

<div align="center">

<img src="./docs/brand/logo-lockup.svg" alt="PostureRMM" width="380" />

### Endpoint management, patching, vulnerabilities and compliance.<br/>One self-hosted console. Private and secure by design.

[![Latest release](https://img.shields.io/github/v/release/PostureRMM/PostureRMM?label=release&color=4f46e5)](https://github.com/PostureRMM/PostureRMM/releases/latest)
![Beta](https://img.shields.io/badge/status-beta-4f46e5)
![Free up to 50 endpoints](https://img.shields.io/badge/free-up%20to%2050%20endpoints-16a34a)
![Windows and Linux](https://img.shields.io/badge/endpoints-Windows%20%7C%20Linux-475569)

**[Quick start](#quick-start)** · **[Docs](docs/quickstart.md)** · **[Releases](https://github.com/PostureRMM/PostureRMM/releases)** · **[Discussions](https://github.com/PostureRMM/PostureRMM/discussions)**

</div>

https://github.com/user-attachments/assets/f8f811e9-cd39-4ec7-bbf1-d4665191860d

## What it is

A self-hosted RMM for Windows and Linux fleets that also tells you how secure they are, then fixes it.

- **Manage:** patching (Windows, Linux, third-party apps), software deployment, remote desktop and terminal, monitoring and alerts.
- **Secure:** CVEs matched to what's actually installed, plus thousands of DISA STIG and Microsoft baseline checks with one-click fixes that are re-checked afterwards.
- **Private:** nothing connects in, and your fleet data never leaves your network.
- **Free:** every feature, up to 50 endpoints.

## Where is the code?

PostureRMM is closed source, free up to 50 endpoints. This repository holds the documentation and the releases; the software itself is under **[Releases](https://github.com/PostureRMM/PostureRMM/releases/latest)**. Every release ships `SHA256SUMS.txt`, a software bill of materials (SBOM) for each binary and image, and a signed release statement that agents check before they upgrade. To verify a download, put `SHA256SUMS.txt` beside it and run `sha256sum -c --ignore-missing SHA256SUMS.txt`; the steps, with SBOM examples, are in **[Verifying a release](docs/PRODUCTION.md#verifying-a-release)**. The Windows agent is not yet code-signed, so a strict application-control policy may need an allow rule (see [docs/PRODUCTION.md](docs/PRODUCTION.md#agent-rollout)).

## Quick start

On a Linux host with nothing else to prepare:

```bash
curl -fsSL https://get.posturermm.com | sudo sh
```

No values to choose, no certificates, no DNS. Open the address it prints, sign in, and enroll your first endpoint. The steps are in **[docs/quickstart.md](docs/quickstart.md)**; requirements, Windows Server, air-gapped installs and installing by hand are in **[docs/install.md](docs/install.md)**.

**Docker Compose.** If you already run Docker with Compose 2.13 or newer, one file is enough:

```bash
mkdir posturermm && cd posturermm
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.yml
docker compose up -d --wait
docker exec posturermm-backend cat /app/data/bootstrap-admin-password
```

The last line shows the one-time password. Open `https://<this server>/`, sign in as `admin@localhost`, and say which address your endpoints will use to reach the server.

<details>
<summary><b>Prefer to read the script first?</b></summary>

<br/>

Download `get.sh` from the [latest release](https://github.com/PostureRMM/PostureRMM/releases/latest), read it and run it with `sudo sh get.sh`. Or do the same by hand:

```bash
mkdir posturermm && cd posturermm
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/docker-compose.yml
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/preflight.sh
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/backup.sh
curl -LO https://github.com/PostureRMM/PostureRMM/releases/latest/download/restore.sh
chmod +x preflight.sh backup.sh restore.sh && sudo ./preflight.sh
```

</details>

<details>
<summary><b>On Windows Server</b></summary>

<br/>

Download **[posturermm-server-setup.exe](https://github.com/PostureRMM/PostureRMM/releases/latest/download/posturermm-server-setup.exe)** onto Windows Server 2022 or 2025 and run it as an administrator. Click Next until it finishes: it installs the database, the server and the Bastion as Windows services and shows the address and first password. Details are in **[docs/install.md](docs/install.md#install-on-windows-server)**.

</details>

## Upgrade

On the server that runs PostureRMM, from any folder:

```bash
curl -fsSL https://get.posturermm.com | sudo sh
```

It finds your install, backs up the database, upgrades in place and waits until PostureRMM is ready. Database migrations can't be undone, so the backup is your way back.

On Docker Desktop for Windows, on a server with no internet, or to do it by hand, follow **[docs/quickstart.md](docs/quickstart.md#upgrade)**. Then upgrade the agents from the **Endpoints** page: press **Upgrade all**. What changed in every release you're skipping: the [release notes](docs/release-notes.md).

<details>
<summary><b>Features and the Posture Score</b></summary>

<br/>

Three pillars, equally weighted, rolled into one Posture Score that drills down to the check or measurement behind it.

| Pillar | What it measures |
|---|---|
| **Prevention** | DISA STIG, Microsoft Security Baselines and the PostureRMM Recommended hardening profile |
| **Patching** | CVE exposure, patch latency, and operating system and application end of life |
| **Performance** | Disk health and fill, SSD wear, thermal throttling, battery health, reboot age, time sync and services |

What isn't measured yet lowers the maximum instead of counting as a failure, so a score is never a guess. A new fleet reads "Not measured", not zero.

The **[feature matrix](docs/feature-matrix.md)** lists what each release does, on Windows and on Linux.

**Everything in the box**

| | |
|---|---|
| **Compliance** | STIG and baseline audits for Windows and Linux. Authored fixes per endpoint or across the fleet, behind a safety gate that refuses anything that would cut off your own access. Every fix is re-checked and can be reverted. Crosswalks for HIPAA, PCI DSS, SOC 2, ISO 27001, CMMC and Cyber Essentials. |
| **Patching** | Windows updates scanned against Microsoft's own applicability engine, with no internet needed on the endpoint. Linux updates from the distribution's own advisories. Third-party apps from a curated catalog plus every app in winget. Canary rollouts and maintenance windows. |
| **Vulnerabilities** | CVE matching across NVD, MSRC, GHSA, EPSS and CISA KEV, aware of version ranges, for software and the operating system. |
| **Software** | Inventory on Windows and Linux, one-click install and uninstall, your own `.msi`, `.exe` or `.msix` packages, and a blocklist for unapproved remote-access tools. |
| **Remote access** | Remote desktop in the browser, a real terminal, file transfer, and scripts with approval and live output. No separate tool, no separate agent. |
| **Fleet** | Dynamic groups, network discovery, hardware and disk-health inventory, restarts confined to the maintenance windows you allow them in, with a warning to the user, custom monitors, and alerts to email, webhooks, Slack, Teams and more. |
| **Access and audit** | OIDC single sign-on, role-based access with group scoping, 2FA, scoped API keys, an audit trail you can forward over syslog, and escrowed BitLocker and local admin passwords. |

</details>

<details>
<summary><b>Screenshots</b></summary>

<br/>

Every screen is the product running against a demo fleet of 25 endpoints: made-up hostnames, real public CVEs.

<img src="./docs/screenshots/dashboard.png" alt="The Dashboard: a Posture score of 86 with its trend, the Prevention, Patching and Performance scores each with its main gap, the age of open CVEs by severity, the share of fixes that met their fix-by date, and a severity trend" width="900" />

<img src="./docs/screenshots/fleet.png" alt="The Endpoints page, with an Add endpoints button and Endpoints, Enrollment and Network tabs: a fleet posture of 86 above a list of 25 Windows and Linux endpoints with their Posture, Prevention, Patching and Performance scores" width="900" />

<img src="./docs/screenshots/device.png" alt="One endpoint, a Windows Server 2016 file server with a Poor posture score of 30: its findings by pillar, live CPU, memory and disk use with a nearly full system disk, protection readings, and recent activity" width="900" />

<img src="./docs/screenshots/benchmarks.png" alt="The Standards page: the DISA STIG and Microsoft Security Baseline benchmarks that apply to the fleet, each with the endpoints that have gaps, the endpoints not measured, how many pass, and a Fix gaps action" width="900" />

<img src="./docs/screenshots/software.png" alt="The Installed software page: 15 titles, each with its vendor, fleet footprint, update status, CVE and KEV counts and an Update or Deploy action, and the installed version in the name where a title is installed in more than one version" width="900" />

<img src="./docs/screenshots/vulnerabilities.png" alt="The Vulnerabilities page: 13 open CVEs matched to installed software, with severity, CVSS, EPSS, risk and the CISA KEV due date for each" width="900" />

<img src="./docs/screenshots/deploy.png" alt="The Deploy page for one CVE: the What, Who and When steps beside a plan of five Windows updates in install order for seven endpoints, ending in a Deploy button" width="900" />

<img src="./docs/screenshots/bastion.png" alt="The Bastion page: the last and next sync with the sync interval, an empty queue with nothing stalled, and feed sync health showing a verified signature, its signing key and the manifest hash" width="900" />

</details>

<details>
<summary><b>Compliance content: twenty-one platforms</b></summary>

<br/>

**5,073 atomic compliance checks**, imported from upstream DISA SCAP/XCCDF, the Microsoft Security Compliance Toolkit and ComplianceAsCode by dedicated importers, not hand-transcribed, alongside PostureRMM's own hardening checks.

| Platform | Checks |
|---|---|
| Windows 11 · 10 | 618 · 561 |
| Windows Server 2022 · 2019 · 2016 · 2025 | 460 · 455 · 340 · 497 |
| Microsoft 365 Apps · Edge · Chrome · Firefox · Acrobat Reader · Acrobat Pro | 325 · 79 · 39 · 26 · 23 · 22 |
| Defender Antivirus | 43 |
| Defender Firewall | 20 |
| Ubuntu 22.04 · 24.04 · 26.04 | 103 · 103 · 67 |
| Debian 12 · 13 | 208 · 208 |
| RHEL 9 · 10 (and Rocky, AlmaLinux) | 403 · 473 |

The ACSC Essential Eight, Cyber Essentials v3.3, ISO/IEC 27001:2022 Annex A, NIST SP 800-53 Rev 5.2.0, CMMC Levels 1 and 2, the HIPAA Security Rule, PCI DSS v4.0.1 and the SOC 2 common criteria are coverage lenses that list every requirement, report what is measured, name who holds the evidence for the rest, and never claim a level or certification. Checks and posture rules are YAML, not code: you can read them, and so can your auditor.

</details>

<details>
<summary><b>How it stays private</b></summary>

<br/>

Remote management tools are among the most abused software there is (see [LOLRMM](https://lolrmm.io)). PostureRMM is built so it can't become another entry on that list: your server accepts no inbound connection from us and can't be reached by us at all.

```
        ┌────────────────────┐
        │  PostureRMM Feed   │   threat intel, patch metadata, app catalog
        └─────────┬──────────┘
                  │ HTTPS, outbound only, on your schedule
┌─────────────────┼───────────────────────────────────────────┐
│ YOUR NETWORK    ▼                                           │
│   Bastion (Rust) ── the only component that reaches us      │
│      │                                                      │
│      ▼                                                      │
│   Backend (Rust) ── TLS edge, API, admin UI, scheduler      │
│      │              outbound: only what you configure       │
│      ├── PostgreSQL                                         │
│      └── Agents (Rust) ── Windows or Linux, no runtime deps │
└─────────────────────────────────────────────────────────────┘
```

- **Everything runs on your network.** Enrollment, scanning, fixes, patch installs, software deployment, remote desktop and reports. Endpoints never reach out, and even Windows Update scanning happens without contacting Microsoft.
- **The internet only brings fresh content:** new CVEs, patches, baselines and the app catalog. The Bastion fetches it on your schedule. Leave it always on, or open a Bastion connection and close it again; anything requested meanwhile queues and goes out next time.
- **Almost nothing leaves.** Your install has an opaque identifier, and it is sent with every feed request; each license check adds your version, tier and active endpoint count. Nothing about your endpoints or their contents ever leaves your server — we never learn which machines you run, what is on them, or what failed a check. No activation and no license token are needed. The identifier is shown in the product with this same sentence one click from it.
- **No cloud version** to migrate you to.

</details>

<details>
<summary><b>System requirements</b></summary>

<br/>

| | Server (backend and database) | Bastion |
|---|---|---|
| **CPU** | 2 vCPU | 1 vCPU |
| **RAM** | 4 GB on Linux; 8 GB on a Windows PC (Docker Desktop gives containers half of it) | 1 GB |
| **Disk** | 100 GB recommended; 10 GB is the least the installer accepts. The updates and installers it downloads are kept beside the database | 10 GB; it holds each file it fetches for about an hour |
| **OS** | Linux x86-64 with Docker or Podman; Windows Server 2022 or 2025 with the native installer; Windows 10 or 11 with Docker Desktop to try it | The same, or any Linux host that runs containers |
| **Runtime** | Docker Engine 20.10+ with Compose v2, or Podman 5+ as root | The same |

By default the Bastion runs beside the server, so one machine covers both. `preflight.sh` installs a container runtime for you on Debian, Ubuntu, RHEL, Rocky and AlmaLinux. These figures leave generous headroom: a nine-endpoint demo fleet ran the backend in about 230 MB of RAM at peak.

</details>

<details>
<summary><b>Configuration and production</b></summary>

<br/>

Every setting is optional, and a default install sets none. `preflight` generates the database password and records the host's address; the server generates its session key, TLS certificate and Bastion secret on first start.

- **[docs/configuration.md](docs/configuration.md)**: a real hostname, another port, your own certificate, a split deployment, logging and audit.
- **[docs/PRODUCTION.md](docs/PRODUCTION.md)**: running it in earnest, with a Bastion in a DMZ, backup and restore, metrics and troubleshooting.
- **[docs/proxy.md](docs/proxy.md)**: proxies for segmented networks, and laptops away from the office.

</details>

## Feedback and support

PostureRMM is in beta, built by one person, and every bit of feedback helps: bugs, ideas, or "why would anyone need this".

- **[Discussions](https://github.com/PostureRMM/PostureRMM/discussions)** for questions and ideas
- **[Issues](https://github.com/PostureRMM/PostureRMM/issues)** for bugs and feature requests
- **[Releases](https://github.com/PostureRMM/PostureRMM/releases)** for the compose file, preflight scripts, offline bundle and agent installers
- **[Security policy](SECURITY.md)** to report a vulnerability privately, never as a public issue

## License

Proprietary: see [LICENSE](LICENSE), which is short and written to be read. Free for up to 50 endpoints with every feature. That's not a trial, not a cut-down edition and not "personal use only". Paid plans aren't available yet.
