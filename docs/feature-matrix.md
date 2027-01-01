# Feature matrix

What PostureRMM does and on which endpoint OS, as of this release.

<!-- Generated from the product's feature registry. Do not edit by hand. -->

## Posture scores

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Posture scores | Scores each endpoint and the fleet on three pillars, Prevention for hardening, Patching for vulnerabilities, patch speed and end-of-life software, and Performance for hardware health, capacity and stability, against targets and weights you set, and shows how each is moving. | ✓ | ✓ |
| Risk register | Gathers what puts the fleet at risk into one worklist and records a risk you choose to accept, for one CVE or for one update on one endpoint from its Vulnerabilities tab, which covers only that update's own findings. | ✓ | ✓ |

## Patching

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Operating system updates | Finds the operating system updates each endpoint is missing and installs them, online or from packages the server delivers, so endpoints with no internet access are patched too. | ✓ (Windows updates and SQL Server security updates, with Extended Security Updates status) | ✓ (apt on Debian and Ubuntu, dnf on Rocky, Alma and registered RHEL, with a preview of each change) |
| Third-party application updates | Keeps the applications installed on each endpoint up to date, installing each update silently, and holds one version back when you hide it until you show it again or a newer one is out. | ✓ (each vendor's own installer, including per-user apps and MSIX packages, and a portable program winget installed (never one unzipped by hand), and Visual Studio Build Tools 2022 and 2026, which are updated but never first-installed) | ✓ (applications the distribution packages, through apt or dnf; a vendor's own repository is not used) |
| Restart management | Shows which endpoints are waiting for a restart and restarts one on request with a grace period first, never unasked. | ✓ | ✓ |
| Change history | Records every update, install and fix sent to endpoints with its outcome, shows an install's output as it runs and lets you stop it, cancels a change for the endpoints that have not started, and flags the changes that need an operator. | ✓ | ✓ |

## Software

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Software inventory | Lists the applications installed on each endpoint. | ✓ (with each application's own icon, read from the endpoint) | ✓ (dpkg, rpm and snap packages) |
| Install and remove software | Installs an application on endpoints silently and removes one that is installed. Deployable opens on a grid of categories over the whole winget index, each with what is on the fleet and owed an update, and a search across every app. Endpoints ticked in the Endpoints list open Deploy with those endpoints chosen. A deployment can start on a number of endpoints, or on the ones with a tag, and wait for approval before the rest. | ✓ (from the app catalog with each vendor's installer, and removes a copy installed for a single user or an app from the Microsoft Store) | ✓ (any package in the distribution's own repositories, and removes the distribution package) |
| Startup items | Lists what starts with an endpoint and enables, disables or deletes an item. | ✓ | ✓ (services, cron at reboot and rc.local) |
| Browser extensions | Lists the extensions in each user's Chrome, Edge and Firefox profiles and sets which extensions each browser may install or run, through the browser's own policy. | ✓ | ✓ |
| Self-service | Lets a signed-in user update apps, request an app or apply safe fixes from the tray, where an administrator allows it. The Prevention page shows how far the PC is along each area and app of the standard it is scored on, with a Fix for each and one Fix all that applies only safe settings and restarts nothing. | ✓ | ✗ |

## Vulnerabilities

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Vulnerability detection | Matches installed software, runtimes that run without an install record and the Java, Python, Node and .NET libraries bundled inside applications to known vulnerabilities from the National Vulnerability Database, and closes a finding once the fix is installed. | ✓ (also flaws in Windows itself, matched to each endpoint's build and the Microsoft updates it is still missing) | ✓ (also matched against the Debian, Ubuntu, Red Hat, Rocky and Alma security advisories, which state the fixes each distribution backports) |
| Exploit and exposure signals | Ranks each vulnerability by its EPSS exploit likelihood, CISA's known-exploited list and due date, public exploit code and whether the software listens on a port the firewall allows, in one risk score. | ✓ | ✓ |
| Vulnerability triage | Lists the vulnerabilities of the fleet or of one endpoint by risk, filtered by severity, exploitation or exposure, opens one with its evidence and the endpoints it affects, sends its fix to one endpoint or all, shows how many endpoints are fixed and which failed or wait, with a retry or cancel for each, keeps a fixed endpoint listed for 90 days, and exports the list or one vulnerability's endpoints as CSV or JSON. | ✓ | ✓ |
| Not affected | Marks a vulnerability as not affecting one, several or every endpoint, with the reason you give, from its page, its drawer, an endpoint's Vulnerabilities tab or the Risk register. Those findings leave every count and score and stay closed through scans and app updates until you put them back, and both acts are in the audit log. | ✓ | ✓ |
| Fix-by deadlines | Sets how many days each organization has to fix a vulnerability by severity, with presets for the Essential Eight and Cyber Essentials, and marks the findings that run late. | ✓ | ✓ |

## Compliance

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Compliance checks | Runs the compliance benchmarks on an endpoint and reports which checks pass or fail. | ✓ (registry, security policy, audit policy, services, files, WMI and user rights) | ✓ (kernel settings, config files, packages, systemd units, PAM, audit rules, mounts and SELinux or AppArmor) |
| Fix compliance gaps | Applies the fix for a failing check, or every safe fix on an endpoint at once while skipping changes marked risky, and holds groups to a benchmark that fixes drift on its own or alerts when a passing check fails again. | ✓ (registry, security policy, audit policy, services, optional features, file permissions and user rights) | ✓ (kernel settings, file modes, config files, systemd units, audit rules, packages and kernel modules) |
| DISA STIG benchmarks | Checks endpoints against the DISA STIG rules for the operating system and the applications it covers, exports a STIG Viewer checklist for one endpoint, a group or the whole fleet, or an endpoint's plan of action and milestones, and records a person's review of the rules no tool can check. | ✓ (1,550+ checks) | ✓ (650+ checks) |
| Vendor hardening baselines | Checks endpoints against the published hardening baseline for their operating system, plus checks PostureRMM wrote itself where no published benchmark covers a setting. | ✓ (1,900+ checks, Microsoft security baselines) | ✓ (850+ checks, the ComplianceAsCode project's content) |
| Security frameworks | Shows how much of NIST SP 800-53, CMMC levels 1 and 2, HIPAA, PCI DSS, SOC 2, ISO 27001 and Cyber Essentials PostureRMM can measure, requirement by requirement and as coverage rather than a pass mark, and exports the evidence and a report for an auditor. | ✓ (also the Essential Eight and the ASD and NCSC Windows guidance) | ✓ |
| Antivirus and hardening signals | Reports antivirus status from Windows Security Center and hardening signals such as Secure Boot, TPM and RDP lockdown. | ✓ | ✗ |
| Disk encryption | Reports whether each endpoint's system disk is encrypted and turns encryption on once the recovery key is stored on the server, where it can still be found after the endpoint is deleted. | ✓ (BitLocker) | ✗ |
| Backup monitoring | Reads each endpoint's last backup job result from the event logs of supported backup products. | ✓ | ✗ |

## Remote access

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Remote desktop | Opens a remote desktop session to an endpoint in the browser, signing in with a stored credential if you choose. | ✓ | ✗ |
| Screen share and screenshots | Shows a technician the signed-in user's screen, for helping at their desk, or captures it as one image. | ✓ | ✗ |
| Remote terminal | Opens a shell on an endpoint in the browser. | ✓ (PowerShell, PowerShell 7 and Command Prompt) | ✓ (Bash and sh) |
| Remote file manager | Lists the folders and files on an endpoint, sends a file into any folder on it and fetches one from any folder. | ✓ | ✓ |

## Monitoring & alerts

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Performance monitoring | Reports CPU, memory, disk and network readings from each endpoint and shows them live. Click a spike to see which programs were using the most processor, memory or disk, kept by name only for 30 days. | ✓ | ✓ |
| Processes and services | Lists the running processes and open network connections on an endpoint and stops a process, and lists services, starts, stops or restarts one and changes how it starts. | ✓ (also sets what happens when a service fails) | ✓ (systemd units) |
| Event logs | Reads an endpoint's event logs. | ✓ | ✓ (the systemd journal) |
| Hardware health | Reports the health of each physical disk, CPU temperature and thermal throttling, and a battery's capacity, charge cycles and power state. | ✓ | ✓ (disk health needs smartctl; servers report no battery) |
| System stability | Counts crashes and unexpected shutdowns and says why each Windows one happened, checks that the services an endpoint relies on to run and be managed are healthy, and reports how far its clock is from its time source. | ✓ (checks Windows Update, BITS, Event Log and Task Scheduler) | ✓ (checks journald, cron and ssh) |
| Endpoint monitors | Alerts when a named service stops or a named process is missing, an event log or journal entry matches, a host, port or web address stops answering as expected, or an approved script's exit code or output fails a rule. | ✓ | ✓ |
| Network device monitoring | Watches switches, UPS units and printers over SNMP from an agent you choose, and alerts when a check fails. | ✓ | ✓ |
| Alerts | Shows the alerts that fired and the ones still open, and sets the rules and notification channels behind them. | ✓ | ✓ |

## Automation

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Run scripts | Runs a script on an endpoint and returns the result. | ✓ (PowerShell, CMD and batch) | ✓ (sh and Bash) |
| Automations | Schedules work for endpoints, on the whole fleet except the endpoints and tags you name if you like, tries a number of endpoints or the ones with a tag first, runs saved automations, an approved script on a repeating schedule among them, and keeps a library of baselines and scripts. | ✓ | ✓ |

## Reports

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Scheduled reports | Generates reports on demand or on a schedule, among them an executive summary, compliance results and the software across the fleet, and keeps each one to view and download. | ✓ | ✓ |
| Patch and vulnerability reports | Lists the open vulnerabilities one row per CVE with the ones attackers are using first, the updates still owed each with the endpoints that owe it, and which vulnerabilities are overdue under your fix-by policy with the share fixed on time. | ✓ | ✓ |

## Identity & access

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Local accounts and groups | Lists an endpoint's local accounts and who has administrator rights, creates, deletes, enables, disables or resets an account, and adds a user to a local group or removes one. | ✓ | ✓ |
| Local admin password rotation | Replaces the local administrator password with a generated one and stores it on the server, where it can still be found after the endpoint is deleted. | ✓ (the built-in administrator) | ✓ (root) |
| Installer elevation | Lets a standard user run an installer as administrator when a rule trusts its publisher's certificate, optionally pinned to file hashes, records each elevation and stops anything else it starts, and reports the installers users asked to elevate. | ✓ (the right-click "Run as administrator with PostureRMM" runs the installer in the user's session from a verified copy) | ✗ |
| Deploy certificates | Installs a trusted certificate on an endpoint or removes it. | ✓ (root and intermediate stores) | ✓ (root certificates, on Debian and Red Hat family hosts) |
| Users and roles | Controls who can sign in to an organization and with which role. | ✓ | ✓ |
| Single sign-on and directories | Lets people sign in through single sign-on or a directory, and adds and removes their accounts from it. | ✓ | ✓ |
| My account and preferences | Manages your own profile, password and two-factor sign-in, and your theme, table row height, time display, start page, sidebar and saved views. | ✓ | ✓ |

## Devices & inventory

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Endpoint list, groups and tags | Lists every enrolled endpoint with its posture, organizes endpoints into static groups or dynamic groups that fill from a rule, labels them with your own tags, and leaves an endpoint you must keep out of scores and reports for a reason and a review date, with its Excluded tag, a count on every page that drops it, and a note beside the trend when an exclusion moved it. | ✓ | ✓ |
| Hardware inventory | Reports each endpoint's hardware, when it last started and its timezone, so scheduled work runs in its local time. | ✓ | ✓ |
| Custom properties | Reads a value from an endpoint, such as a file version, registry value, environment variable or WMI query, and shows it on the device. | ✓ | ✗ |

## Platform

| Feature | What it does | Windows | Linux |
|---|---|---|---|
| Agent management | Upgrades the agent on one endpoint, or on every selected or matching endpoint from the Endpoints list, to a release the server serves, restarts it, retrieves its log or uninstalls it. | ✓ | ✓ (rolls back to the previous package if an upgrade fails) |
| Tamper protection | Refuses attempts to stop, delete or uninstall the agent without a password. | ✓ | ✗ |
| Secure agent connection | Signs every request, instruction and remote session frame between agent and server, and has the agent prove its identity when it opens a live connection. | ✓ | ✓ |
| Proxy assignments | Gives endpoints a primary and a secondary proxy, or lets each agent use the fastest, moves on its own when an address stops working, trusts only a proxy list it was sent signed, and shows on the device page which address it is on, why, and the last stretch it could reach none. | ✓ | ✓ |
| Tray app for users | Shows a signed-in user their device's posture, maintenance notices and your branding, the notifications you send (with action buttons if you add them) and, unless you turn them off, performance warnings such as a nearly full disk. | ✓ | ✗ |
| Organizations | Splits one install into isolated workspaces for your teams or customers, each with its own defaults, starting with the time zone new schedules use. | ✓ | ✓ |
| Install settings | Holds the license, data retention, certificate trust, brand and PSA connection for the whole install. | ✓ | ✓ |
| API keys and reference | Creates API keys with a role and a lifetime, lists and revokes them (counting the keys unused for 90 days), and lists the integration API's operations, showing which are not documented yet. | ✓ | ✓ |
| Audit log | Records who did what in PostureRMM and can forward those events to another system. | ✓ | ✓ |
| System health | Shows the health of the server itself, including its feeds, its Bastion connection and its background tasks. | ✓ | ✓ |
