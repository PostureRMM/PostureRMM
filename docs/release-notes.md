# PostureRMM release notes

What changed in every release, newest first. The hub keeps only the newest release's files, so upgrade to it directly; the notes of earlier releases stay on this page. To upgrade, follow the [upgrade steps](quickstart.md#upgrade).

Jump to: [1.48.0](#v1.48.0) · [1.47.0](#v1.47.0) · [1.46.0](#v1.46.0) · [1.45.0](#v1.45.0) · [1.44.0](#v1.44.0) · [1.43.1](#v1.43.1) · [1.42.0](#v1.42.0) · [1.41.2](#v1.41.2) · [1.41.1](#v1.41.1) · [1.40.1](#v1.40.1) · [1.38.2](#v1.38.2) · [1.37.1](#v1.37.1) · [1.37.0](#v1.37.0) · [1.36.0](#v1.36.0) · [1.35.0](#v1.35.0) · [1.34.1](#v1.34.1) · [1.34.0](#v1.34.0) · [1.33.2](#v1.33.2) · [1.33.1](#v1.33.1) · [1.33.0](#v1.33.0) · [1.32.1](#v1.32.1) · [1.32.0](#v1.32.0) · [1.31.0](#v1.31.0) · [1.30.0](#v1.30.0) · [1.29.0](#v1.29.0) · [1.28.1](#v1.28.1) · [1.28.0](#v1.28.0)

<a id="v1.48.0"></a>

## Version 1.48.0

PostureRMM now says why a PC crashed, warns when a processor runs hot, and shows a device's whole state on one short page.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Upgrade your agents soon after the server: crash reasons need the new agent, and a few actions wait for it (see Worth knowing).

### New

- **See why Windows crashed.** A device's Performance tab and the crash alert now say what the stop code means and what the device was doing just before, for example "a processor core stopped responding" with the processor at 95 °C. The newest five crashes are listed.
- **Processor temperature alert.** The new "Processor running hot" rule warns when a processor averages 90 °C or more for 10 minutes, at most once a day per device. You can change the temperature and the time in the rule.
- **A shorter device Overview.** Four scores, then the facts about the device, then what is wrong, with one line for each problem. People, hardware, network and agent details open in a side panel, and recent activity is on the Activity tab.

### Fixed

- **One Windows crash counted up to three times.** With the new agent, each crash counts once.
- **The processor temperature was up to an hour old.** The Performance tab now shows the newest minute's reading, and none while the device is offline.
- **The loading bar kept running after the page had loaded.** This could happen after a click on a device's 7-day or 30-day performance charts.
- **Two custom role permissions did nothing.** Reading the audit log and reading every group now work for the people who hold them.
- **My account showed "Helpdesk" for a custom role.** It now shows the role's own name and what it can reach.
- **A PC still read "Remote Desktop off" after you turned it on.** The page now tells you to run Collect inventory from Run action and reload the tab, which refreshes the reading.

### Security

This release includes security hardening. All installs before 1.48.0 should upgrade.

### Worth knowing

- **The temperature rule is on, but sends nothing yet.** It is added to existing installs too, and its alerts show in the console. Choose a notification channel in the rule to get a message.
- **Some actions need the new agent.** Until a device's agent is upgraded, you cannot set a local user's password on it or connect to it with a stored Remote Desktop credential. Typing the credential still works. SNMP monitors read "Agent too old" until the agent that runs them is upgraded.
- **API keys can no longer manage access.** A script that uses a key to create API keys, to add or invite users, or to change single sign-on, LDAP or SCIM settings will stop working. Do these in the console, signed in. SCIM provisioning itself is not affected.
- **"Administer" left the custom role editor.** It never gave a custom role anything, so nobody loses access.

<a id="v1.47.0"></a>

## Version 1.47.0

PostureRMM now gives a fairer posture score, says plainly what holds a device back, and installs the Windows Malicious Software Removal Tool.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Upgrade your agents after the server: the Removal Tool and some of the fixes below need the new agent.

### New

- **Install the Windows Malicious Software Removal Tool (KB890830).** Microsoft's monthly release is now an update you can send, like any other. It scans the endpoint without showing a window. If malicious software is still there afterwards, the task fails and names the tool's log.
- **Accept a risk from the device.** When a rule fails on a device, an Admin can choose Accept risk right there, with only that device ticked. The device then says until when the risk is accepted, and by whom, and its score follows within moments instead of an hour.
- **Restart choice for mixed updates.** One app installed for a single person no longer hides the restart choice for everything else you ticked. The dialog names the apps that do not wait for the restart.

### Fixed

- **A console tab left open used more and more memory.** Lists that refresh by themselves, such as Changes and Endpoints, now stay at a steady size for as long as the tab is open.
- **Updates promised a restart that never came.** The Update dialog now separates updates that always restart Windows from those that only might. An endpoint reads "Restart required" only when the installer asked for one.
- **"Update" was offered with nothing to install.** A device now says why no Windows update can be sent: it needs a restart, a first scan or an Extended Security Updates license, or Microsoft offers nothing newer.
- **An update being installed could be sent again.** It now reads Queued or Running and links to its Change, and every page of the device agrees on whether a restart is planned.
- **Patching kept an old score after an update.** The scan that checks an update now waits for the restart, and runs again if the restart stopped it.
- **An uninstalled Windows update still read as installed.** The next full scan corrects it, and shows the older updates the device needs again.
- **Fixes timed out behind a long Windows update.** Queued work now waits for the update to finish. A result that arrives late is recorded, so the fix can be checked and undone.
- **Event log permissions failed on a healthy Windows.** The checks now accept the accounts that Windows itself adds.
- **Changes named Windows updates by a long title.** They now start with the KB number, and a Change counts its fixes the same way in the list and in its panel.
- **Patching was slow on devices with thousands of CVEs.** It could take over 10 seconds to open when a combined .NET update was waiting.
- **Uninstalling the agent asked to close its own tray icon.** It now closes by itself.
- **A Store app could disappear at the next sign-in.** Installing an app again for a person who had not signed out since it was removed looked fine until Windows deleted it. The install now stops and says to sign out and in first.
- **An agent upgrade read as failed when that version was already running.** It now reads as done.
- **Links in the console stopped working after a release.** Release notes, the backup guide and the setup download now keep working on older versions.

### Security

Nothing.

### Worth knowing

- **Scores will move.** The event log checks changed for every supported Windows version, so trends on those profiles restart.
- **One Windows Server 2025 check no longer counts.** "Generate security audits" left the Recommended profile, because Windows gives that right back to its own print service at every start. It is still in the DISA STIG view.
- **An accepted risk is how an out-of-support Windows reaches 100.** The rule keeps failing, and the risk needs an end date.

<a id="v1.46.0"></a>

## Version 1.46.0

PostureRMM is now simpler to install, clearer about what it did and why, and more exact about who may do what. This is the largest set of fixes so far.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

If the server uses your own PostgreSQL, it must be version 17 or later. Many of the fixes below need the new agent, so upgrade your agents after the server. Then read Worth knowing: a few defaults and scores change.

### New

- **Install with one file.** `docker compose up -d` with only the compose file is now a complete install. The database makes its own password, and the first sign-in asks for the server's address. Offline installs also work on Podman.
- **Deploy from the Endpoints list.** Tick up to 100 endpoints and choose Deploy, which says how many of them are offline. An app's panel can also install it on the endpoints that do not have it. Operators can deploy to the endpoints in their groups, and cancel, stop and retry those Changes.
- **Safer automations.** Start with the endpoints that carry a chosen tag and hold the rest for approval, leave endpoints or tags out of a whole-fleet automation with "Except", or run an approved library script that needs no input on a schedule. Linux package updates are not held for approval. An automation now says which endpoints it skipped, and why.
- **Hide one version of an app update.** It is no longer offered or sent, and the next version is offered again. An Admin limited to groups hides it for their own endpoints.
- **A page for each CVE that you can act on.** It shows where the CVE is fixed, what is installed now and how far its fix has got, and exports its endpoints as CSV or JSON.
- **More from Reports.** Report on one group, send a custom report on a schedule as a PDF, or download a DISA STIG checklist for every endpoint in one file. The Executive summary now says whether things are getting better.
- **Uninstall Microsoft Store apps.** An app one user installed is removed for that user, and one that Windows gives every new user is removed for everyone. Apps that come with Windows, such as Paint or Solitaire, cannot be removed this way.
- **Disk failing alert.** It is on by default and Critical. If you already have alert channels, add one to this rule. The first channel you add can also be sent the alerts that are already open.

### Fixed

- **Windows Server 2016 had no tray icon, messages or screen share.** The tray had not started there since 1.41.0. It works again with the new agent.
- **App updates could restart a PC.** PostureRMM now tells Windows installers not to restart the PC. An EXE package you upload still needs its own no-restart switch.
- **Cancel change left work behind.** A cancelled Change also asks online endpoints to drop the tasks they have not started, and restarts nothing.
- **A hung script could not be stopped.** Stop ends it with everything it started, and its output so far is kept.
- **Remote sessions opened out of view and ended without a reason.** An open tool now takes the whole tab, a terminal keeps its output, and every session ends with one plain sentence.
- **Remote sessions could stay open on the endpoint.** Closing a terminal, remote desktop or screen share now ends it on the endpoint too, also when the connection drops.
- **A screen share ended at an admin prompt or a locked screen.** It now stays open, tells you why the picture stands still, and moves again when the prompt closes or the screen is unlocked. It also follows a new display size.
- **Changes named the wrong state.** A queued task names the task it waits for, and you can cancel it. A restart that waits for the user's answer says so, and says when it asks again.
- **"Close it first" could warn nobody.** It finds more open apps, says so when nobody was warned, and tells the person to close an app themselves when it runs as administrator.
- **A new administrator password could be lost.** With password rotation on, an endpoint that was busy for more than 10 minutes changed its password after the server had stopped waiting, and the server did not keep it. It does now. Endpoints that read "No escrowed secrets yet" are rotated again by themselves.
- **The MSI command could not enroll an endpoint when the server uses its own certificate.** The command on Add endpoints now makes the agent trust that certificate first. If you deploy the MSI with Group Policy, Intune or SCCM, copy the command again.
- **An approved re-enrollment disappeared from Add endpoints.** It now stays in the list and shows how far the endpoint has got.
- **Activity did not name the service.** Its rows, and the Audit log's, now say which service, startup item or process an action was about.
- **A server outage raised false alarms.** Endpoints now get time to check in again before anyone is alerted, and tasks that finished meanwhile no longer read as timed out.
- **An endpoint's problems were hard to read.** Its Overview now says each one in plain words, with one button that fixes it or shows it.
- **Upgrading a Windows server reset its settings.** The address, ports and TLS settings you changed are kept. A silent setup that uses your own PostgreSQL now finishes.
- **Uninstalls and failed installs gave no useful error.** A failed Change now shows the installer's exit code and any message it gave.
- **Pages were slow on large fleets.** Deploy, Endpoints, Software, Dashboard, Patching and the CVE pages load faster.

### Security

This release includes security hardening. All installs before 1.46.0 should upgrade.

### Worth knowing

- **Scores will move.** Windows 10 and Server 2016 to 2022 endpoints that are behind on updates score lower for Patching, more CVEs count as overdue, and several Recommended profiles have new versions, so some trends restart.
- **Accepted risks have their own place.** The Vulnerabilities list opens on CVEs that nobody has accepted, and accepted findings no longer count in reports and dashboard figures. The CVE list export gains a "Risk Accepted" column.
- **Groups no longer nest.** Each group under a parent is renamed by its place, for example "London / Servers", and group names are unique in an Organization. Endpoints and install keys assigned directly to a dynamic group move to Unassigned, and the group's rule still picks its members.
- **Policies on dynamic groups now apply.** Blocklists and browser extension policies aimed at a dynamic group had no effect before. Check any that are set to Enforce before you upgrade.
- **Admins limited to groups can do less, and more.** They can no longer edit library scripts or properties that the whole Organization shares, or rename or delete its tags. They can now restart, upgrade, decommission and reinstate endpoints in their own groups.
- **API keys are revoked for good.** Deactivating a person, or removing their access to an Organization, switches off their keys there. Giving the access back does not bring them back.
- **The API changed.** Groups lose `parent_id` and `path`, the catalog-age setting and `/api/v1/admin/catalog-verification` are gone, and unknown Organization settings are refused with a 422. Every report CSV except the POA&M ends with an `Organization` column.
- **Windows proxies need one more step.** After upgrading a proxy on Windows, choose Regenerate secret and run its setup again with the new one, so that the secret moves into a locked file. The steps are in [the production guide](https://github.com/PostureRMM/PostureRMM/blob/main/docs/PRODUCTION.md).
- **A first Windows install can stop at an existing folder.** If the data folder holds files that another account owns, setup names the path and stops. Upgrades never stop for this.
- **The Windows backup script checks its folder.** `backup.ps1` refuses a `-Destination` folder that other accounts can change, such as one made in File Explorer. Leave the option out, or name a folder that does not exist yet.
- **Agent uninstalls take 6 to 7 minutes to read done.** The server now waits until it is sure the agent has gone.

<a id="v1.45.0"></a>

## Version 1.45.0

Segmented and airgapped networks are now a simple setup: a Bastion that brings its own HTTPS, and endpoints that enroll through a proxy.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

No manual steps, unless your Bastion runs on its own host: see Worth knowing.

### New

- **A Bastion in a DMZ serves HTTPS itself.** It mints its own certificate on first start and logs a fingerprint; paste that fingerprint into the server's settings and the connection is verified. There is no reverse proxy to run and no certificate to buy. The Windows Bastion-only setup asks for the same name.
- **Enroll endpoints that can only reach a proxy.** Add endpoints has a new "Connect through" choice. Pick a proxy, and the install command fetches the script and the agent from that proxy and points the agent at it.
- **Edge proxies set up in one pass.** Create proxy asks for Segment or Edge first, then only for what that mode needs, including whether new endpoints may enroll through it. The proxy's drawer says exactly what is still missing.
- **The device page names its proxy.** An endpoint that connects through a proxy shows which one, linked to the proxy's details.
- **A Change is one card with a timeline.** Every Change, for one endpoint or many, shows each endpoint's steps on a shared time axis, so a straggler stands out. Canary rollouts keep their own page.
- **Linux software shows whether it is current.** Installed packages are compared with the newest build in their distribution's repositories and read "Current", "Newer build in repo" or "Update ready". Red Hat Enterprise Linux packages still read "Not assessed".
- **Smaller downloads for DMZ hosts.** The offline bundle now also carries the Bastion image and the proxy image as separate files, so a DMZ host loads only the one it needs.

### Fixed

- **An offline install ignored the commands the sign-in page showed.** A fresh offline install now lives in `/opt/posturermm`, like an online one, so the commands work as printed. Offline installs already running from a bundle folder are upgraded where they are.
- **An offline install could finish with no agent to hand out.** If the server cannot read the extracted bundle, the installer now stops and prints the command that fixes it.
- **Windows endpoints behind a proxy could not scan for updates offline.** The Windows Update catalog and other downloads now work through the proxy's address.
- **Save was out of reach in tall dialogs on small screens.** Every dialog scrolls, and its buttons stay in view.
- **The first-run Organization name was a string of random characters.** It now suggests the host's name.
- **"Last successful feed check" read "never" during a long first sync.** It now shows that content is arriving and that the first sync has not finished.
- **Endpoints waiting for approval filled their log with errors.** The agent logs one line saying it is waiting, and the install script names the page where you admit it.
- **Read-only roles were offered buttons that led to an error.** Helpdesk and Auditor now see the automation buttons grayed out, with the reason.
- **Dashboard panels and page headers did not line up.** The two trend panels share one layout, the "Target 85" label no longer collides with the trend line, and the Prevention, Patching and Performance pages keep the same header height.

### Security

Nothing.

### Worth knowing

- **A Bastion on its own host now needs a TLS hostname.** Before starting the new `docker-compose.bastion.yml`, set `POSTURERMM_SERVER__TLS_HOSTNAME` in its `.env`, then set the server's Bastion URL to `https://` and add the fingerprint as `POSTURERMM_BASTION__CA_PIN`. The steps are under [Bastion in a DMZ](https://github.com/PostureRMM/PostureRMM/blob/main/docs/PRODUCTION.md#bastion-in-a-dmz). A Bastion on the same host as the server needs no change.
- **A proxy opens one more port.** The new `docker-compose.proxy.yml` publishes 8080, which serves only the install script and the agent packages. Open it to endpoints that install through the proxy.

<a id="v1.44.0"></a>

## Version 1.44.0

Scores that tell the truth, Linux hardening you can finish from the console, and device pages that say each thing once.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

### New

- **Audit and password-quality prerequisites on Linux.** Every Linux baseline now checks that the audit subsystem and the password-quality module are installed, and Fix all safe installs them from the PostureRMM package repository, so an offline install can satisfy them. The audit-rule checks that depend on them say "Blocked by" and link the one check to fix.
- **Missing patches automations update Linux packages.** A Missing patches rule now installs pending package updates on Linux endpoints too.
- **Upcoming Critical CVEs on the device Patching card.** The card names the Critical CVEs still inside their waiting window, and the count opens exactly those CVEs.
- **Performance readings carry their rule's verdict.** On the device Performance tab, a drive, the uptime, the clock and memory are colored and worded by the rule that judges them, and link to it. The tab's headline is the Performance score.
- **Crash counts open the matching events.** The crash drawer splits its count by kind and opens Live › Event logs filtered to the same event IDs and the same 14 days.
- **One restart for several updates.** Several updates that each ask for a restart deploy together and restart once.

### Fixed

- **A score read 100 or "Full marks" while findings were open.** Below full, every score and benchmark pass rate now reads 99 at most.
- **A Linux kernel looked behind after it was installed.** A kernel installed above the running one now reads "Installed, waiting for restart" and no longer counts as missing anywhere.
- **Fix guidance showed every operating system's steps.** A device shows only the steps for its own OS; fleet views show the steps for the systems that fail the rule, labeled.
- **The device Benchmarks card could hide the scored baseline.** PostureRMM Recommended is always the first row, with the Prevention score, and each check counts the benchmarks it belongs to.
- **Audit-rule fixes failed on some RHEL-family hosts.** Audit rules are read and written the way the host's own rule loader builds them.
- **Some Linux hardening checks failed on a value stricter than required.** Settings where a higher value is stricter now pass at or above the required value.
- **An unscored rule appeared as a finding.** Rules that are only observed leave the device's What's wrong list unless PostureRMM can fix them.
- **Several dialogs and drawers said the same thing twice.** Activity, Run action and the update dialog say each fact once, name what actually happens on that OS, and confirm titles are questions.
- **The "Using the most" panel could lose your sort or log an error** when you clicked quickly on the Performance charts.

### Security

Nothing.

### Worth knowing

- **Bulk fixes have a new name.** "Remediate all safe fixes" is now "Fix all safe", matching its button; existing history is renamed on upgrade.
- **Some compliance profile titles changed.** Ubuntu titles end "LTS" and RHEL titles end "family" everywhere, so a saved search or report filter on an old title may need updating.

<a id="v1.43.1"></a>

## Version 1.43.1

Software opens on categories, a stuck installer says what it was waiting on, and many readings that misled now say what is true.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Upgrade your agents too: the open-app handling, the disk-full notice, the clearer installer errors and naming a stuck installer's window need agents on 1.43.1.

### New

- **Browse deployable software by category.** Software → Deployable opens on a grid of categories (Browsers, Communication, Security, Developer tools and more), each with how many apps can deploy, how many are on your devices and how many have updates. A search across every app and an "On your fleet" summary sit above it.
- **Remove an extra per-user copy of an app.** When an app is installed both for one user and for the whole machine, the per-user copy never gets updates. Its row now offers to remove it, as an ordinary change you confirm.
- **A stuck installer says what it was waiting on.** When an install stops responding and is ended, the change names the window the installer was showing, such as a setup dialog asking a question.
- **Restart a device when its update finishes, from the Update dialog.** When you install one update or a set of Linux packages from a device's pending updates and it needs a restart, the dialog now offers to restart the device once it finishes, after a short grace period. It is off unless you tick it. To restart after several Windows updates, deploy them together from Deploy.
- **Restarts are labeled on a device's uptime bar.** Each mark on the bar now says "Restarted" with its date and time, a key under the bar names it, and the marks are easier to point at.
- **Choose what "Using the most" shows.** The Performance page's list of top programs switches between CPU, Memory and Disk, and opens on Memory.
- **Vulnerabilities only the vendor can fix say so.** When a vulnerable library ships inside an app and no newer version of that app exists yet, the finding says it is waiting on the app's vendor instead of offering a fix that cannot work.

### Fixed

- **An app installed both per user and machine-wide kept offering an update to the per-user copy that never took effect.** That copy is no longer sent updates; remove it instead. Microsoft Store apps are not affected.
- **Devices whose Windows updates are all blocked by their license offered "Pending updates" as the fix.** The fix now names the license, such as "Needs a licensed edition" or "Needs ESU", and the pending list and its footer say the same.
- **"Needs a licensed edition" appeared on updates an evaluation edition still accepts.** Only updates released after the edition's cutoff carry it now; an older update that cannot install yet says why, for example that it waits on a servicing stack update.
- **A change kept saying "Reboot required" after the device restarted.** It now says when the device restarted, and Recent activity shows the restart at the time it happened.
- **An open Microsoft Store app, like the new Teams, could be closed during an update without being asked, or not noticed as open.** It is closed only when you chose to close open apps, and it is always seen as open.
- **Some apps installed without a product code were not checked for being open.** They are found by their exact name and handled like any other app.
- **The disk-full notice could show a percentage and a free-space figure that did not match.** Both now come from the same reading.
- **The agent window listed standards for apps the device does not have, and showed "All set" next to "0 of N".** It lists only installed apps, and "All set" appears only when everything is set.
- **Agents kept trying, and failing, to upgrade to a release they could not verify.** The upgrade policy now skips such a release.
- **Epic Games Launcher showed vulnerabilities that belong to a different product.** It is now matched only against its own versions.
- **Failed changes stayed under Needs attention after a later attempt succeeded.** A failure is cleared once a later install of the same Linux packages or app succeeds on that device.
- **A failed Windows installer said only "InstallFinalize failed".** The change now shows the installer's own error message.
- **Evaluation editions of Windows Server 2016 said the updates they still accept were missing from the feed.** The feed now carries the last updates each such edition accepts, and the device says plainly that nothing newer will install until the edition is licensed. Windows 10 without extended security updates gets its own sentence.

### Security

Nothing.

### Worth knowing

- **Windows Server 2012 and 2012 R2 are not supported.** The agent installer now refuses them and says why: Microsoft no longer ships security fixes for them. Windows 10, Windows 11 and Windows Server 2016 or newer are supported.
- **New vulnerabilities reach your console within the hour.** The content feed now picks up newly published CVEs and Linux distribution advisories every hour instead of overnight. Every install gets this through its feed connection, whatever its version.
- **More apps become deployable on their own.** Each night the feed checks more apps from the full Windows Package Manager catalog (download, silent install switches, malware scan) and makes them deployable, starting with apps that have known vulnerabilities and no update offered yet.

<a id="v1.42.0"></a>

## Version 1.42.0

Every change now shows what ran and how far it got, deploying is one page, and far more vulnerable software gets an update.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Upgrade your agents too: the agent window's warnings and safe fixes, file transfers to any folder, winget command-line tools, download progress, the live Linux package count, closing an open app and the programs behind a Performance spike need agents on 1.42.0.

### New

- **Live progress for every change.** Open a change to see one bar and a table of what ran: each app, fix, script or restart with its own progress, and the version it went from and to. A download says how many MB of how many are done. Linux changes show each server on its own row. A postponed update says which app was open and offers Retry.
- **One page to deploy.** Deploy is a list of what will be installed, with Who, When and Options above it. Each row names the app, its old and new version and the vulnerability it fixes.
- **Choose what happens when an app is open.** Let its installer handle it, close the app after a five-minute warning, or skip that device.
- **Act on several rows at once, on every table.** Every table whose rows have an action has checkboxes, a device's vulnerabilities and software included. One answer names any row that was refused.
- **Accept the risk of one update, or leave a device out of the numbers.** Accepting an update on a device takes only its own vulnerabilities off the worklist; the Risk register's Accepted tab lists each one with Reopen, and the vulnerabilities list filters Open or Accepted. A machine that must stay on, like an old server, can be excluded from scores and reports with a reason and a review date. It stays monitored and patched, and every page that leaves it out says so.
- **A new Performance page on each device.** Four large charts for CPU, memory, every drive and network traffic, with storage, restarts and drive health below, refreshed each minute. Click a spike to see which programs were using the most.
- **The agent window tells people what to do.** It warns of a serious problem, such as a full drive or a failing disk, with one notification and a button that opens the right Windows page. Where you turn on End-user hardening, it lists your security standard by area, with one button to apply every safe fix.
- **PostureRMM Recommended covers your apps.** 68 safe settings for Edge, Chrome, Firefox, Microsoft 365 Apps, Defender and Acrobat join it. A person using the app won't notice them, and app settings count only on devices that have the app.

### Fixed

- **"Not yet offered" hid a missing license.** Windows 10 without extended security updates and evaluation editions of Server 2016 now say which license the fix needs.
- **An update could not be sent, with no reason.** The row says why, and links to the vendor's download when you have to do it by hand.
- **Installs on Red Hat servers waited forever.** A registered server installs through its own repositories at once; an unregistered one says it needs a subscription.
- **A vulnerable library said "No fix available" when updating its app fixes it.** It now offers that app's update.
- **Revo Uninstaller, BCUninstaller and winget command-line tools never got an update.** They do now, including FFmpeg, ripgrep and jq when winget installed them.
- **Visual Studio Build Tools 2022 and 2026 now update.** The 2017 and 2019 versions say what to do instead.
- **One open app stopped the other updates on that device.** Now only that app waits, and you can retry it by itself.
- **A device's software list could stay on the old version after two updates.** It refreshes after each one.
- **Opening the notifications' open CVEs drew a second sidebar inside the page.** The link opens the list.
- **One vulnerability no endpoint needed blocked a whole deployment.** You can take it out and deploy the rest.
- **A script that asks for a value failed when a monitor ran it.** A monitor no longer accepts such a script.
- **A device's Prevention, Patching and Performance tabs opened on score panels.** They open on the list of what to fix.

### Security

This release includes security hardening. All installs before 1.42.0 should upgrade.

### Worth knowing

- **File transfers reach any folder.** The file browser uploads to the folder you are looking at and downloads any file in it. To keep a device to its two transfer folders, set `downloads_any_folder = false` and `uploads_any_folder = false` in the agent's configuration file. A device whose local policy refuses scripts, the terminal or remediation already keeps to them. The older `allow_arbitrary_*` settings are no longer read.
- **Prevention scores move.** PostureRMM Recommended gains the app settings above and drops a few settings people noticed or that wait on the cloud, so expect the Prevention score to change after the first content sync. Each dropped setting is still measured under its STIG or Microsoft baseline.
- **The audit log moved to Settings, under This install.** Its address is the same.
- **Compact rows is one setting for all tables, in the account menu.** A choice saved for a single table is gone.
- **The sidebar is regrouped.** Reports sits with the dashboard, and changes and automation sit with alerts under Operate.

<a id="v1.41.2"></a>

## Version 1.41.2

A bug-fix release: Restart Service works from the device page, and the Windows server setup works on a PC that already has the agent.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents stay on their version until you upgrade them; the tray fixes below take effect once a device runs this version.

### New

- **Nothing new.** This release only fixes problems.

### Fixed

- **Restart Service said the service name was missing.** The device page now shows a box for each value a script needs and sends what you type. Deploy and runs on several endpoints have nowhere to type one, so they say what is missing instead of failing on every endpoint. The 1.41.1 notes said this was fixed; it was not.
- **The Windows server setup failed on a PC that already had the agent.** It installs, and the last page shows the "Open PostureRMM in the browser" checkbox again.
- **Running the same upgrade twice removed the version you could go back to.** A repeated upgrade keeps the previous version's images, so a restore still works offline.
- **Narrator never read the device portal's messages.** It now speaks them, such as a scan starting, and says when a screen share starts. A short Windows notification tells everyone when a screen share ends.
- **The device portal shortened version numbers.** An update to 3.0.24 no longer reads "to 3.0".

### Security

Nothing.

### Worth knowing

- **Agents have one new notification.** People see "Screen sharing has ended" when a share stops and the portal is not open in front.

<a id="v1.41.1"></a>

## Version 1.41.1

Windows machines that are behind on updates now show the vulnerabilities they really have, you can make custom roles and undo one fix at a time, and dialogs say who they reach before you confirm.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents stay on their version until you upgrade them: Endpoints says how many are behind, with Upgrade all beside it. The agent fixes below take effect once a device runs this version. Two fixes need new content from the feed, so on an offline install they arrive with your next Bastion connection.

### New

- **Custom roles.** A Super Admin can make a named role from a list of permissions on the Roles tab of Settings › Users, then edit, duplicate or delete it. Pick it when you create or edit a user.
- **Windows vulnerabilities by build.** A Windows machine now lists every vulnerability its build is exposed to, even when no scan named a missing update. A machine that was years behind used to show only a few. Look in Patching › Vulnerabilities, the Risk register and the device's Vulnerabilities tab.
- **Not affected.** Mark a vulnerability as not applying to one, several or every endpoint, with the reason you give. It leaves the counts and scores and stays closed through scans and app updates until you put it back. Both acts are in the audit log.
- **Changes you can undo one fix at a time.** On a Change with several fixes, each fix has its own Revert. Each endpoint row opens to what happened there and what to do next. Needs attention lists one problem per endpoint and subject, however many times it was tried. A fix with nothing to act on reads Not applicable, never Failed.
- **Upgrade agents from the Endpoints list.** Tick endpoints, or select all matching, and choose Upgrade agent. After a server upgrade, the first page a Super Admin opens shows what is new.
- **Dialogs say who they reach.** Bulk actions on Endpoints list the endpoints they touch, signed-in ones first. Policy dialogs and Run script show how many endpoints they reach, and Save waits while no endpoint is reached.
- **Browse, download and upload files on a device.** The Files row on a device's Remote tab lists folders, downloads from the agent's downloads folder and uploads into its uploads folder.
- **Live lists say how old they are.** Endpoints, a running Change and the page that waits for a new device say when the list was last read, and whether it is live, paused or stopped. A stopped one has a Retry button.
- **Long forms open in two columns.** On a wide screen, maintenance windows, monitors, alert rules, blocklists and catalog apps show far more at once, most of them without scrolling.
- **Built-in scripts for Linux.** The script library now carries six Linux scripts, such as Check Disk Space and Clear Package Cache, and every new Organization starts with all built-in scripts.

### Fixed

- **Removing the Windows agent could delete a server or proxy installed beside it.** It now removes only its own files. On a machine still running an older agent, use Uninstall agent in the console, not Apps & features.
- **Windows vulnerability counts were wrong in both directions.** A hotpatched machine counted vulnerabilities it did not have. A vulnerability in a role that is not installed, such as IIS or DNS Server, counted anyway. A failed or waiting update closed its vulnerabilities as patched. A vulnerability whose fix was installed, or on offer, read "No fix available". All of these now read correctly.
- **"All Prevention fixes" in Deploy filed far too many tasks.** It counted every fixable check against every endpoint. It now files only the safe fixes that are failing on each endpoint, and the count on the button is what it files.
- **A download could fill the server's disk.** Downloads now keep free space, free files nothing needs and otherwise wait until there is room.
- **An alert rule's history vanished when you deleted the rule.** Alerts it fired stay in history under its name.
- **A decommissioned endpoint kept raising offline alerts.** It is no longer an alert target and its open alerts are cleared.
- **An Endpoint offline alert fired while the device still read Online.** The wait is at least 11 minutes now.
- **The Restart Service built-in script always said the service name was missing.** It reads the parameter the agent sends.
- **Fix and Restart on Performance said "Agent offline".** They are queued and reach the device at its next check-in.
- **An agent refused once by the server stayed on polling until its service restarted.** It retries after a few minutes.
- **A Windows .NET update could say "No offline copy" and never reach 100.** It installs the variant that matches the runtime on the endpoint.
- **A queued per-user app install counted as done in the Patching score.** It counts once the new version is reported.
- **Ubuntu and Debian fixes aged from the CVE record, not the advisory that shipped them.** A fix released this week no longer reads as a year old.
- **A Linux update that replaces a subpackage failed as a whole.** It installs, and a Linux install reports a restart only if it caused one.
- **The executive report showed 0 completed patch installs.** It counts Windows updates and Linux package installs too.
- **An endpoint on a network with no default route lost its address.** The agent now reports the address that reaches the server.
- **A Windows service the agent was not allowed to read counted as not installed.** It now reads as could not be read, with Windows' own reason.
- **The bar for ticked endpoints could cover the list's column headings.** It stays one line at every width, and actions that do not fit are under More.
- **Overlapping preference saves undid each other.** A deleted saved view came back and a theme could vanish. Each save keeps the others' fields.
- **A Community install read "Last sync: Never" after every restart.** The last license pull is kept.
- **A long tail of wording and layout fixes.** Pages, dialogs and the tray say the same thing in the same words, and error messages name the cause and the next step.

### Security

This release includes security hardening. All installs before 1.41.1 should upgrade.

### Worth knowing

- **A score can show Measuring instead of a number.** A pillar needs at least half of its scored rules measured before it gets a score. Until then it reads "Measuring · N of M rules", and a new install shows this at first.
- **Scores and counts can move after the upgrade.** Windows machines that were behind on updates now show their vulnerabilities by build, which raises their open counts and can lower Patching scores. Vulnerabilities in roles that are not installed and on hotpatched builds no longer count, so those scores can rise. More than 20 Critical findings on one endpoint inside the alert window arrive as one alert.
- **Release files have new names.** The Windows setup files are posturermm-server-setup.exe and posturermm-proxy-setup.exe; links with the old capital letters still download them. The Linux packages are posturermm-agent-VERSION-amd64.deb and posturermm-agent-VERSION-x86_64.rpm, and the software bill of materials is posturermm-sbom-VERSION.tar.gz. Repoint any script that fetches them by name.
- **Exports have new file names and headings.** A list export is now named `page-organization-date`, such as `endpoints-contoso-2026-12-09.csv`, so the Endpoints, Prevention and Risk register exports are no longer fleet.csv, compliance-posture.csv and remediations.csv. A report download is named for its report and Organization. A CSV cut at the row limit says so in its name and has no "# Truncated" line. In the Software CSV, Vendor is now Publisher and CPE Confidence is now Vulnerability Match.
- **The test alert and webhook text changed.** Send test now sends a sample Critical alert from "Sample rule" on "sample-endpoint", and its text starts with "Test · ". A receiver that opens tickets should ignore kind "test". The offline text now reads "HOST has not checked in for 30 minutes". The API returns a null rule id for an alert whose rule was deleted, plus the rule's name.
- **Pages moved or were renamed.** API keys have their own page under Settings › API keys, no longer inside My account. The App store switch is under Settings › App store; a bookmark to its old place opens Posture scoring. The third Approvals view is Decommissioned, not Blocked. Install keys has a Revoked view. The Software hub is six tabs, with Extensions and Elevation each holding two views. Old addresses still open.
- **Apply patch is now Install.** A finding's Install opens the same confirm as every other update, with the CVEs it closes and a Schedule choice.
- **Installer output changed.** The agent install scripts for Windows and Linux start their messages with PostureRMM: and end with "Agent installed." or "The agent install failed.", no longer SUCCESS or FAILED. Update anything that reads that output. The log files keep their paths.
- **Older agents report some things the old way.** A fix with nothing to act on shows Failed until the agent is upgraded.
- **Upgrades remove PostureRMM's old images.** Once the new version answers, images older than the version it replaced are deleted. The previous one stays for a restore.

<a id="v1.40.1"></a>

## Version 1.40.1

Compliance frameworks become full checklists, the server installs natively on Windows, and the app says in plain words what it found and what each button will do.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

### New

- **Framework checklists.** PCI DSS, SOC 2, CMMC, ISO 27001, HIPAA, NIST 800-53, Cyber Essentials and Essential Eight list every requirement, what passes it, and evidence you can export.
- **A Windows installer for the server.** One setup.exe, with a backup script that saves everything a restore needs.
- **Vulnerability due dates.** Set a fix-by policy, then see what is due and overdue.
- **A clearer dashboard and reports.** Your score, its trend and each area's biggest problem; a report on screen is the PDF you send.
- **Open ports by program.** Each endpoint lists the programs that listen, and whether the firewall lets them through.

### Fixed

- **Deploy counted endpoints an update could not run on.** It now says who gets each update, who is skipped and why.
- **A restart read Done while Windows was still installing.** It waits for the endpoint to come back.
- **Confirmations didn't say what they would change.** They now name the endpoints and the change.
- **Report tables cut rows off.** Rows carry on to the next page under their headings.
- **Users could miss a restart prompt.** It stays until answered, even with the tray icon hidden.

### Security

This release includes security hardening. All installs before 1.40.1 should upgrade.

### Worth knowing

- **Upgrade policies are ranked.** Only the first that matches an endpoint applies; yours keep their creation order.
- **New API keys default to least privilege and 90 days.** Set a role and expiry for anything broader.
- **A bulk restart needs a list of endpoints.** "Select all matching", or a filter sent through the API, no longer restarts anything.

<a id="v1.38.2"></a>

## Version 1.38.2

One-line install and upgrade, scopes by tag and site, Linux package deploy, and container-aware agents.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

### New

- **One-line install and upgrade.** `curl -fsSL https://get.posturermm.com | sudo sh` installs on a fresh Linux host, or backs up and upgrades an existing one.
- **Aim by tags and sites.** Maintenance windows, scans, policies, alert rules and monitors can target tags and sites, not just groups.
- **Restarts belong to the maintenance window.** A window says whether it may restart machines; with none, nothing restarts unasked.
- **Install Linux packages** from Deploy → Software.
- **Container-aware agents.** In an LXC, host-only checks read Not measured instead of failing.
- **Easier enrollment.** One Add endpoints page with inline approve, plus an optional admission window.
- **Light, dark and color-vision themes.** Choose one under Settings → Preferences.

### Fixed

- **The Linux Vulnerabilities tab failed on very large packages.** It now loads.
- **Heavy reports failed on Docker for lack of shared memory.** They now complete.
- **A Windows agent moved to a new server enrolled twice.** It now enrolls once.
- **Downloads showed as failed while the Bastion connection was closed.** They no longer read as failed while the connection is closed.

### Security

This release includes security hardening. All installs before 1.38.2 should upgrade.

### Worth knowing

- **Restart rules moved onto maintenance windows**, reaching exactly the machines they did before.
- **An empty scope now reaches nothing.** Existing "everyone" scopes became Whole fleet on upgrade.
- **Pages moved:** scripts are under Automation → Library, Audit log is under Operate, and the ATT&CK pages are retired.
- Performance and Prevention Overviews no longer export; rule pages and Reports still do.

<a id="v1.37.1"></a>

## Version 1.37.1

More of your installed apps now get updates: per-user installs update in place, apps link more accurately, and installs that used to fail quietly now succeed or say why.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. The agent fixes below take effect once a device runs this version, and the GPU-Z download fix takes effect once your Bastion runs it.

### New

- **Per-user apps update in place.** When an app is installed only for one user and its publisher ships a per-user installer, the update runs in that user's own session the next time they are signed in. Copies installed for the whole machine are updated exactly as before, and moving a per-user copy to a machine-wide install stays a choice you make.
- **More apps recognized for updates.** An installed app that matches no catalog code is now matched by its name and publisher when exactly one catalog app fits. Apps that ship one product per year, such as Visual Studio Build Tools 2019, 2022 and 2026, match only their own year, so you are never offered a different product as an "update".
- **Installers that replace the old version.** Where the publisher says an update must remove the previous version first, PostureRMM does so. Where the publisher says an app cannot be updated over itself, the deployment is refused up front instead of failing on the device.
- **Apps PostureRMM cannot deploy say so.** Apps whose installer cannot run silently, such as the EA app and Visual Studio Build Tools, show as not deliverable with the reason, instead of offering a Deploy that would fail. Their vulnerabilities still count.
- **Dynamic groups in access scopes.** An operator whose access is scoped to a dynamic group now sees and manages exactly that group's current members, and changes to tags, Role or custom fields update membership straight away.
- **Stat tiles are easier to read.** Figures inside cards sit on a raised tile instead of a dark box, and tiles that repeated a number already on the page are gone.

### Fixed

- **GPU-Z, and some other apps, were never offered updates.** Their downloads were refused by the vendor. PostureRMM now downloads them the way Windows Package Manager does.
- **An update waiting for the user to close an app held up every other task on that device.** Other tasks now run while it waits, and an update you pushed to an open app is postponed straight away.
- **Some apps (TreeSize Free, for example) were never offered their latest build** because Windows reported a shortened version number. The full build is now read from the program itself.
- **Versions written with a leading "v" were compared wrongly**, so some up-to-date apps showed as outdated. They compare correctly now.
- **After a Python update, an old copy stayed listed under the user's apps.** It is removed once the update is verified.

### Security

This release includes security hardening. All installs before 1.37.1 should upgrade.

### Worth knowing

- **Not deliverable is a new update state.** Apps in it appear in your update lists with the reason, but are left out of "Deploy all" and of policies.

<a id="v1.37.0"></a>

## Version 1.37.0

More of your installed apps now get updates: per-user installs update in place, apps link more accurately, and installs that used to fail quietly now succeed or say why.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. The agent fixes below take effect once a device runs this version, and the GPU-Z download fix takes effect once your Bastion runs it.

### New

- **Per-user apps update in place.** When an app is installed only for one user and its publisher ships a per-user installer, the update runs in that user's own session the next time they are signed in. Copies installed for the whole machine are updated exactly as before, and moving a per-user copy to a machine-wide install stays a choice you make.
- **More apps recognized for updates.** An installed app that matches no catalog code is now matched by its name and publisher when exactly one catalog app fits. Apps that ship one product per year, such as Visual Studio Build Tools 2019, 2022 and 2026, match only their own year, so you are never offered a different product as an "update".
- **Installers that replace the old version.** Where the publisher says an update must remove the previous version first, PostureRMM does so. Where the publisher says an app cannot be updated over itself, the deployment is refused up front instead of failing on the device.
- **Apps PostureRMM cannot deploy say so.** Apps whose installer cannot run silently, such as the EA app and Visual Studio Build Tools, show as not deliverable with the reason, instead of offering a Deploy that would fail. Their vulnerabilities still count.
- **Dynamic groups in access scopes.** An operator whose access is scoped to a dynamic group now sees and manages exactly that group's current members, and changes to tags, Role or custom fields update membership straight away.
- **Stat tiles are easier to read.** Figures inside cards sit on a raised tile instead of a dark box, and tiles that repeated a number already on the page are gone.

### Fixed

- **GPU-Z, and some other apps, were never offered updates.** Their downloads were refused by the vendor. PostureRMM now downloads them the way Windows Package Manager does.
- **An update waiting for the user to close an app held up every other task on that device.** Other tasks now run while it waits, and an update you pushed to an open app is postponed straight away.
- **Some apps (TreeSize Free, for example) were never offered their latest build** because Windows reported a shortened version number. The full build is now read from the program itself.
- **Versions written with a leading "v" were compared wrongly**, so some up-to-date apps showed as outdated. They compare correctly now.
- **After a Python update, an old copy stayed listed under the user's apps.** It is removed once the update is verified.

### Security

This release includes security hardening. All installs before 1.37.0 should upgrade.

### Worth knowing

- **Not deliverable is a new update state.** Apps in it appear in your update lists with the reason, but are left out of "Deploy all" and of policies.

<a id="v1.36.0"></a>

## Version 1.36.0

Automation gets its own home, STIG checklists export straight to STIG Viewer, and you can act on every device a filter matches, not just one page of them.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. The two agent fixes below take effect once a device runs this version.

### New

- **Automation hub.** Recurring deployments, scheduled scans, maintenance windows, restart rules and patch baselines live together under Automation in the sidebar, with ready-made recipes such as "Patch everything nightly". A new automation reads back as a plain-English summary before you save it, and a recurring automation lets you choose whether it runs on your clock or on each device's own.
- **Select all matching, then act.** On Endpoints, Software, Patching, the Risk register and Network discovery, ticking the page offers "Select all N matching". A bulk action or a deployment then covers every device or update the filter matches. If the list changes before you confirm, nothing is sent and you are shown the new count.
- **STIG checklist export.** Export a device's DISA STIG results as a `.cklb` file that STIG Viewer 3 opens, from a benchmark's Devices view or the device's Benchmarks card.
- **Record manual STIG reviews.** For rules no scanner can check, record who reviewed them on which device, the result and a note, one device or many at once. Reviews expire after 12 months, ask for a re-review when the STIG version changes, and never change a score.
- **Reports read as documents.** The Executive summary is a one-page brief with its detail in an appendix. It shows one compliance figure and your known-exploited vulnerabilities. New ISO 27001 Annex A and Essential Eight coverage reports are added.
- **See where the points went.** Each device's Prevention, Patching and Performance tabs show which findings cost points and how many.
- **Your own fields on endpoints.** Add fields such as owner or site, as a choice list or free text. Use them as list columns and filters, set them in bulk, stamp them from an install key, and find them in exports.
- **Alerts and updates you can manage by hand.** Acknowledge, snooze or resolve a triggered alert, hide a Windows update across your organization, and accept a risk with who and when recorded.

### Fixed

- **A Windows 10 servicing stack update showed as missing on up-to-date machines.** It no longer does, once the device runs this agent version.
- **A newly approved device showed hardware, disk and service rules as "Not measured" for up to an hour.** It reports them at its next check-in. When a check genuinely cannot read the device, the reason is shown.
- **Returning to a browser tab sometimes asked you to sign in again.** You stay signed in.
- **The endpoint, software and patching lists were slow to open.** They load two to three times faster.
- **Kernel updates on Linux listed thousands of CVEs with no context.** Large CVE counts are grouped, say what they count, and name the advisories that fix them.
- **Periodic jobs restarted their clock every time the server restarted.** They resume from their last run.

### Security

This release includes security hardening. All installs before 1.36.0 should upgrade.

### Worth knowing

- **Policy pages moved.** The Policies pages are now Automation. Windows feature policies moved to Prevention › Windows features, benchmark assignments to Prevention › Assignments, app control to Software › Blocked apps, and agent upgrade policies to Settings › Agent releases. Old addresses redirect to the new ones.
- **Reboot moved into the More menu** of the bulk bar on Endpoints, next to Decommission. It still asks for confirmation.
- **The Executive summary CSV changed.** It has one compliance headline, the Prevention score, plus unique open CVEs and known-exploited figures. The weekly "Average compliance" rows are gone. The JSON export keeps both fields.
- **Install keys now start with `pik_`.** Existing keys keep working.

<a id="v1.35.0"></a>

## Version 1.35.0

Pending updates now count every copy that needs updating, including copies one user installed, and false .NET vulnerabilities are gone.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy; the tray fix below needs an agent on this version.

### New

- **Per-user copies count as pending.** An app one user installed for themselves now counts in a device's "Pending (N)", in the endpoint list's patch count and its export, in the Patch Status report and on the device Overview, with the split between machine and per-user copies shown.
- **Node.js Current moves to Node.js LTS.** When winget stops publishing a package and another one carries the same product line on, as Node.js Current did with Node.js LTS, the device is offered the newer version as an in-place upgrade. A link is made only when the new installer itself proves it replaces the old one, never from the name.
- **A warning before an install path moves.** Before an update swaps an MSI install for an MSIX, the deploy wizard, the device's Pending updates and the tray say which copy is removed and that the new one lives under `C:\Program Files\WindowsApps`.
- **Pending update details.** Clicking an update on a device's Pending updates opens a side panel with its versions, owner and the CVEs it closes.
- **CVEs with no fix are grouped by product.** On a device's Vulnerabilities tab, CVEs that have no fix yet are grouped under the installed product they affect.
- **The disk fill forecast explains itself.** The rule shows which volume is growing, how fast, and when it would fill.
- **The device Overview matches the Endpoints page.** The posture header is the same one the Endpoints page uses, with each pillar's score and top finding.

### Fixed

- **.NET showed dozens of vulnerabilities it did not have.** Each .NET release line is now matched against its own version numbers.
- **The Vulnerabilities panel offered an update the Updates tab did not show.** Both read the same catalog decision.
- **The tray's update list went blank during "Update all".** Updates it started stay listed while they install.
- **A device's Pending updates said "Deploy".** It says "Install".
- **A stray scrollbar appeared after the last tab on a device page.** It is gone.

### Security

This release includes security hardening. All installs before 1.35.0 should upgrade.

### Worth knowing

- **Pending counts may rise after upgrading.** Copies that a single user installed now count, as they already did on the device's Updates tab.
- **An MSIX update moves the app's install path.** Repoint anything pinned to the old path, such as a scheduled task or a firewall rule.

<a id="v1.34.1"></a>

## Version 1.34.1

Updates now reach apps that only ship as a zip or an MSIX, apps installed for a single user, and CVEs the National Vulnerability Database has not scored yet.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. Zip-packaged apps and the move from an MSI install to an MSIX install need an agent on this version; older agents are told to upgrade instead of trying.

### New

- **Zip-packaged apps can be updated.** About 500 apps that winget publishes as a zip around an installer, such as MobaXterm and Microsoft GameInput, can now be deployed. The agent checks the download, unpacks it, runs the installer inside, and cleans up.
- **Apps that moved to MSIX update cleanly.** When a new version ships only as an MSIX, as PowerShell 7.7 does, the agent removes the older MSI install and installs the MSIX in its place, instead of leaving two copies.
- **Updates for apps installed by one user.** Store apps and other apps a user installed for themselves, such as WinDbg, are offered their updates in the tray and on the device's Updates tab, and install in that user's session. Deploys, the deploy wizard and policies update each user's own copy the same way. The device shows these as "Update available (user)" with the user's name.
- **A severity for every CVE.** When the National Vulnerability Database has not scored a CVE yet, common for Linux kernel CVEs, PostureRMM uses the rating from Ubuntu, Debian or Red Hat, the rating Rocky Linux and AlmaLinux also follow. It is shown with its source, for example "Medium · Ubuntu", and is never presented as a CVSS score.
- **Each machine uses its own distribution's rating.** A device's vulnerabilities, counts and Patching score use the rating from that machine's own distribution. Fleet-wide lists show the highest rating any distribution gives.
- **SQL Server drivers by major version.** OLE DB Driver 18 and 19, and ODBC Driver 17 and 18, are listed and updated separately.

### Fixed

- **Hovering the Severity trend chart hid some of its layers.** The chart stays fully drawn while you hover.
- **Linux kernel CVEs were listed against a small tool instead of the kernel.** They are listed against the kernel, once per machine, on Debian, Ubuntu and Red Hat-family systems.
- **Thousands of CVEs read "Not yet scored".** They now carry their distribution's rating, and CVEs with only a CVSS 4.0 or 2.0 score show that score's severity.
- **A Windows Update scan sometimes failed while the update service was restarting.** The agent waits and tries once more.
- **An OLE DB Driver 18 install was offered Driver 19.** Each major version is offered its own updates.
- **On a phone, the search box cut off its placeholder text.** It shows in full.

### Security

Nothing.

### Worth knowing

- **Patching scores may drop after upgrading.** CVEs that were "Not yet scored" now have a severity and count toward Patching, as they would in other scanners.
- **"Medium · Ubuntu" and similar labels are distribution ratings, not CVSS scores.** Risk scores still use CVSS only.

<a id="v1.34.0"></a>

## Version 1.34.0

Updates now reach apps that only ship as a zip or an MSIX, apps installed for a single user, and CVEs the National Vulnerability Database has not scored yet.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. Zip-packaged apps and the move from an MSI install to an MSIX install need an agent on this version; older agents are told to upgrade instead of trying.

### New

- **Zip-packaged apps can be updated.** About 500 apps that winget publishes as a zip around an installer, such as MobaXterm and Microsoft GameInput, can now be deployed. The agent checks the download, unpacks it, runs the installer inside, and cleans up.
- **Apps that moved to MSIX update cleanly.** When a new version ships only as an MSIX, as PowerShell 7.7 does, the agent removes the older MSI install and installs the MSIX in its place, instead of leaving two copies.
- **Updates for apps installed by one user.** Store apps and other apps a user installed for themselves, such as WinDbg, are offered their updates in the tray and on the device's Updates tab, and install in that user's session. Deploys, the deploy wizard and policies update each user's own copy the same way. The device shows these as "Update available (user)" with the user's name.
- **A severity for every CVE.** When the National Vulnerability Database has not scored a CVE yet, common for Linux kernel CVEs, PostureRMM uses the rating from Ubuntu, Debian or Red Hat, the rating Rocky Linux and AlmaLinux also follow. It is shown with its source, for example "Medium · Ubuntu", and is never presented as a CVSS score.
- **Each machine uses its own distribution's rating.** A device's vulnerabilities, counts and Patching score use the rating from that machine's own distribution. Fleet-wide lists show the highest rating any distribution gives.
- **SQL Server drivers by major version.** OLE DB Driver 18 and 19, and ODBC Driver 17 and 18, are listed and updated separately.

### Fixed

- **Hovering the Severity trend chart hid some of its layers.** The chart stays fully drawn while you hover.
- **Linux kernel CVEs were listed against a small tool instead of the kernel.** They are listed against the kernel, once per machine, on Debian, Ubuntu and Red Hat-family systems.
- **Thousands of CVEs read "Not yet scored".** They now carry their distribution's rating, and CVEs with only a CVSS 4.0 or 2.0 score show that score's severity.
- **A Windows Update scan sometimes failed while the update service was restarting.** The agent waits and tries once more.
- **An OLE DB Driver 18 install was offered Driver 19.** Each major version is offered its own updates.
- **On a phone, the search box cut off its placeholder text.** It shows in full.

### Security

Nothing.

### Worth knowing

- **Patching scores may drop after upgrading.** CVEs that were "Not yet scored" now have a severity and count toward Patching, as they would in other scanners.
- **"Medium · Ubuntu" and similar labels are distribution ratings, not CVSS scores.** Risk scores still use CVSS only.

<a id="v1.33.2"></a>

## Version 1.33.2

A new look for the whole console, one-click vulnerability scans, wider vulnerability coverage from CVSS 4.0 and 2.0 scores and vendor-supplied product data, and pages that explain every finding they show.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. The tray portal's new look needs an agent on this version.

### New

- **A new look.** The console uses the Inter typeface, a darker and calmer palette, a single indigo accent for actions, and colored status pills for scores and states. The sidebar lists only the main areas, with labels. Each page switches between its views from tabs under its title, and the sign-in page carries the product's branding. Endpoint lists show each machine's operating system as an icon, and search results and slide-overs show what kind of thing you are looking at. Every page now uses the same summary figures, tabs, tables, buttons, empty states and colored notifications, and clicking a row in any list opens its details in a side panel beside the list. The agent's tray window, where users see and run their updates, takes the same typeface and colors once the endpoint runs this release's agent.
- **Endpoints at a glance.** The Endpoints page opens with your fleet's posture score and a card for each pillar naming its top finding. Click a pillar's health band to filter the list to those endpoints. The list refreshes every 30 seconds, and the endpoint count and Export sit in the page header.
- **One-click vulnerability scan.** A device's Collect actions include Vulnerability scan. It asks the agent for a fresh inventory and, on Windows, a Windows Update scan, then re-checks everything for CVEs. It is also in the Endpoints bulk actions and on the API. If one part cannot run, for example because a Windows Update scan is already running, the other still runs and you are told what was skipped.
- **Vulnerability scores for more CVEs.** When the National Vulnerability Database has no CVSS 3 score for a CVE, PostureRMM now uses its CVSS 4.0 or 2.0 score. Each score is labelled with its version in the console, exports and the API. New CVEs the database has not analysed yet are matched from the affected products their publisher listed.
- **Every finding explains itself.** The rule drawers on the Prevention, Patching and Performance pages say what was measured, what was expected and how to fix it. Each change names what started it and who, and you can retry a change's failed targets as a new change.
- **Sort any list.** Column headers sort on the remaining lists, including network discovery, baselines, the risk register, certificates, monitors, messaging, Bastion feed streams and Reports. Long lists such as scripts, alert rules and policies page through your whole history and state the true total.
- **One Reports list.** Report definitions and generated reports are one list, and a row click opens it.
- **A device page that groups by pillar.** A device has one Patching tab (pending updates, vulnerabilities, deployments and baselines) and one Performance tab with its live views. It also shows the device's last boot time, and a Linux endpoint's point release.
- **A redesigned Install agent page.** The install command sits beside a live checklist: checked in, enrolled, first scan done. When the endpoint arrives you see its name and address and can open it. The page opens on the platform most of your fleet runs.
- **Software opens on what your fleet runs most.** The Software page sorts by how many endpoints run each app and hides Windows' own built-in apps such as Calculator, Camera and Clock. They are one click away under Built-in apps. The Status column sorts, and an app with known CVEs but no update in the catalog now says so.
- **The whole winget catalog.** Beyond the apps we curate, PostureRMM now knows every app in winget, about 16,000 of them. It shows update available, and CVEs where the product match is certain, for any of them you run. An app links to your installed software only on its exact product or package code, never on its name. Apps winget publishes a silent install for can be deployed; the rest show as detect only. The Catalog tab pages through them with Curated, Discovered and All views.

### Fixed

- **Windows Update installs showed no progress.** A device now reports downloading, downloaded and installing.
- **A device with a fast clock read "Restart in 7h", and some times were off.** Every time a device reports is stored on server time, and clock skew is measured.
- **The CVE page said "No fix available" next to a fix it could not send.** It now says what applies, and Linux findings name their advisory.
- **An empty Updates tab claimed "no missing updates" before any scan had run.** It says so only after a complete scan.
- **Fleet Patching pages did not say how many endpoints had never been scanned.** They do now.
- **Signing in with a backup code from the two-factor form failed.** It works.
- **Dialogs holding a table were cramped and pushed Use off screen.** They are wider, and their cells wrap.
- **Counts were printed inconsistently.** Thousands are grouped everywhere, and open CVEs and findings use one vocabulary and one rounding.
- **A flat disk volume showed a fill projection.** It no longer does.
- **Dialogs, menus and toasts were a lighter grey than the pages behind them.** They now sit on the dark palette, one step above the panel.
- **Score columns had uneven gaps.** List columns are aligned consistently: text on the left, scores, counts and actions centerd.
- **The dashboard trend chart carried a vertical "Model v10" label.** The chart is clean; the caption beneath it says when the scoring model changed.

### Security

This release includes security hardening. All installs before 1.33.2 should upgrade.

### Worth knowing

- **The console looks different.** Navigation moved: the sidebar holds the main areas, and the tabs under each page title switch between views. Nothing was removed.
- **Reboot dialogs now ask for a reason of at least ten characters.** The reason is kept with the change.
- **Exports and the endpoint API gained columns** for the CVSS figure and its version. A script that reads columns by position should be checked.
- **Built-in Windows apps are hidden from the Software page by default.** Use the Built-in apps view to see them. Agents on this version also recognize apps your hardware vendor or administrator pre-installed.
- **Clickable counts in tables are plain until you point at them.** They turn the link color on hover or keyboard focus.
- **Users can no longer change their own email address.** An administrator changes it for them.
- **Administrators limited to groups have a narrower reach.** Creating groups, rolling out agents to the whole Organization, creating install keys not tied to a group, changing proxies, and linking an Organization to a PSA company need a super admin. An administrator with no assigned groups counts as limited.
- **API keys cannot sign in, change a password or manage two-factor sign-in** for anyone, at any role. Use the console for those.
- **Evidence packs exported before this version no longer verify against your server.** Export them again.
- **Remote sessions end after 12 hours.** Change it with `POSTURERMM_AUTH__REMOTE_SESSION_MAX_SECS`; `0` turns the limit off.
- **Behind a reverse proxy, the client address now comes from `X-Forwarded-For` only.** If your proxy sends only `X-Real-Ip`, set `POSTURERMM_SERVER__TRUST_X_REAL_IP=true`.
- **The installer download helper refuses addresses inside your network.** To use an internal mirror, add its IP address or range to the allowed list; `POSTURERMM_SERVER__DOWNLOAD_RELAY_ALLOWLIST` now sets that list.
- **Report exports prefix formula-like cells with an apostrophe.** A cell starting with `=`, `+`, `-` or `@` that is not a plain number shows a leading `'` in a spreadsheet.

<a id="v1.33.1"></a>

## Version 1.33.1

A new look for the whole console, one-click vulnerability scans, wider vulnerability coverage from CVSS 4.0 and 2.0 scores and vendor-supplied product data, pages that explain every finding they show, and a round of security fixes across the API, agent connections and stored secrets.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. The tray portal's new look needs an agent on this version.

### New

- **A new look.** The console uses the Inter typeface, a darker and calmer palette, a single indigo accent for actions, and colored status pills for scores and states. The sidebar lists only the main areas, with labels. Each page switches between its views from tabs under its title, and the sign-in page carries the product's branding. Endpoint lists show each machine's operating system as an icon, and search results and slide-overs show what kind of thing you are looking at. Every page now uses the same summary figures, tabs, tables, buttons, empty states and colored notifications, and clicking a row in any list opens its details in a side panel beside the list. The agent's tray window, where users see and run their updates, takes the same typeface and colors once the endpoint runs this release's agent.
- **Endpoints at a glance.** The Endpoints page opens with your fleet's posture score and a card for each pillar naming its top finding. Click a pillar's health band to filter the list to those endpoints. The list refreshes every 30 seconds, and the endpoint count and Export sit in the page header.
- **One-click vulnerability scan.** A device's Collect actions include Vulnerability scan. It asks the agent for a fresh inventory and, on Windows, a Windows Update scan, then re-checks everything for CVEs. It is also in the Endpoints bulk actions and on the API. If one part cannot run, for example because a Windows Update scan is already running, the other still runs and you are told what was skipped.
- **Vulnerability scores for more CVEs.** When the National Vulnerability Database has no CVSS 3 score for a CVE, PostureRMM now uses its CVSS 4.0 or 2.0 score. Each score is labelled with its version in the console, exports and the API. New CVEs the database has not analysed yet are matched from the affected products their publisher listed.
- **Every finding explains itself.** The rule drawers on the Prevention, Patching and Performance pages say what was measured, what was expected and how to fix it. Each change names what started it and who, and you can retry a change's failed targets as a new change.
- **Sort any list.** Column headers sort on the remaining lists, including network discovery, baselines, the risk register, certificates, monitors, messaging, Bastion feed streams and Reports. Long lists such as scripts, alert rules and policies page through your whole history and state the true total.
- **One Reports list.** Report definitions and generated reports are one list, and a row click opens it.
- **A device page that groups by pillar.** A device has one Patching tab (pending updates, vulnerabilities, deployments and baselines) and one Performance tab with its live views. It also shows the device's last boot time, and a Linux endpoint's point release.
- **A redesigned Install agent page.** The install command sits beside a live checklist: checked in, enrolled, first scan done. When the endpoint arrives you see its name and address and can open it. The page opens on the platform most of your fleet runs.
- **Software opens on what your fleet runs most.** The Software page sorts by how many endpoints run each app and hides Windows' own built-in apps such as Calculator, Camera and Clock. They are one click away under Built-in apps. The Status column sorts, and an app with known CVEs but no update in the catalog now says so.
- **The whole winget catalog.** Beyond the apps we curate, PostureRMM now knows every app in winget, about 16,000 of them. It shows update available, and CVEs where the product match is certain, for any of them you run. An app links to your installed software only on its exact product or package code, never on its name. Apps winget publishes a silent install for can be deployed; the rest show as detect only. The Catalog tab pages through them with Curated, Discovered and All views.

### Fixed

- **API keys could reach beyond their role.** A key could set up two-factor sign-in for its owner and get a session with the owner's full role, reset another user's two-factor sign-in or password, or create a deployment policy that ran with its owner's rights. A key now acts only within its own role, and sign-in, password and two-factor changes need a signed-in person.
- **Administrators limited to some groups could act outside them.** Agent rollouts, install keys, proxies, groups, posture fixes and the custom app preview now keep to the administrator's assigned groups.
- **An enrolled agent could affect other devices.** An agent could answer data requests meant for other devices, and an enrolling device could take over another device's enrollment. Each agent now affects only its own device, and a decommissioned device's live connection is closed at once.
- **Secrets could be read or reused.** Any signed-in user could read the Organization's evidence-pack signing key. A notification channel kept its stored password or token when its destination changed. A local-account password waiting for an offline device was stored readable. All three are fixed.
- **Organization administrators could reach shared settings.** They could change the install command of apps shared by every Organization, list every company in your PSA, and link their Organization to another customer's PSA company. Those are now super admin tasks.
- **The installer download helper could be steered.** It now checks every redirect against your allowed list and refuses addresses inside your network.
- **Remote sessions outlived revoked access.** Shell, remote desktop and file sessions now close when the password, sign-in or API key that opened them is revoked.
- **A client could fake its address behind a reverse proxy.** Address-based limits and the local network check now use the address your proxy records.
- **Report exports could carry spreadsheet formulas from device data.** Cells that would run as a formula are made safe.

- **Windows Update installs showed no progress.** A device now reports downloading, downloaded and installing.
- **A device with a fast clock read "Restart in 7h", and some times were off.** Every time a device reports is stored on server time, and clock skew is measured.
- **The CVE page said "No fix available" next to a fix it could not send.** It now says what applies, and Linux findings name their advisory.
- **An empty Updates tab claimed "no missing updates" before any scan had run.** It says so only after a complete scan.
- **Fleet Patching pages did not say how many endpoints had never been scanned.** They do now.
- **Signing in with a backup code from the two-factor form failed.** It works.
- **An administrator could reset two-factor authentication for a user in another Organization.** That is refused and changes nothing.
- **Dialogs holding a table were cramped and pushed Use off screen.** They are wider, and their cells wrap.
- **Counts were printed inconsistently.** Thousands are grouped everywhere, and open CVEs and findings use one vocabulary and one rounding.
- **A flat disk volume showed a fill projection.** It no longer does.
- **Dialogs, menus and toasts were a lighter grey than the pages behind them.** They now sit on the dark palette, one step above the panel.
- **Score columns had uneven gaps.** List columns are aligned consistently: text on the left, scores, counts and actions centerd.
- **The dashboard trend chart carried a vertical "Model v10" label.** The chart is clean; the caption beneath it says when the scoring model changed.

### Worth knowing

- **The console looks different.** Navigation moved: the sidebar holds the main areas, and the tabs under each page title switch between views. Nothing was removed.
- **Reboot dialogs now ask for a reason of at least ten characters.** The reason is kept with the change.
- **Exports and the endpoint API gained columns** for the CVSS figure and its version. A script that reads columns by position should be checked.
- **Built-in Windows apps are hidden from the Software page by default.** Use the Built-in apps view to see them. Agents on this version also recognize apps your hardware vendor or administrator pre-installed.
- **Clickable counts in tables are plain until you point at them.** They turn the link color on hover or keyboard focus.
- **Users can no longer change their own email address.** An administrator changes it for them.
- **Administrators limited to groups have a narrower reach.** Creating groups, rolling out agents to the whole Organization, creating install keys not tied to a group, changing proxies, and linking an Organization to a PSA company need a super admin. An administrator with no assigned groups counts as limited.
- **API keys cannot sign in, change a password or manage two-factor sign-in** for anyone, at any role. Use the console for those.
- **Evidence packs exported before this version no longer verify against your server.** Export them again.
- **Remote sessions end after 12 hours.** Change it with `POSTURERMM_AUTH__REMOTE_SESSION_MAX_SECS`; `0` turns the limit off.
- **Behind a reverse proxy, the client address now comes from `X-Forwarded-For` only.** If your proxy sends only `X-Real-Ip`, set `POSTURERMM_SERVER__TRUST_X_REAL_IP=true`.
- **The installer download helper refuses addresses inside your network.** To use an internal mirror, add its IP address or range to the allowed list; `POSTURERMM_SERVER__DOWNLOAD_RELAY_ALLOWLIST` now sets that list.
- **Report exports prefix formula-like cells with an apostrophe.** A cell starting with `=`, `+`, `-` or `@` that is not a plain number shows a leading `'` in a spreadsheet.

<a id="v1.33.0"></a>

## Version 1.33.0

A new look for the whole console, one-click vulnerability scans, wider vulnerability coverage from CVSS 4.0 and 2.0 scores and vendor-supplied product data, pages that explain every finding they show, and a round of security fixes across the API, agent connections and stored secrets.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

Agents upgrade through your upgrade policy. The tray portal's new look needs an agent on this version.

### New

- **A new look.** The console uses the Inter typeface, a darker and calmer palette, a single indigo accent for actions, and colored status pills for scores and states. The sidebar lists only the main areas, with labels. Each page switches between its views from tabs under its title, and the sign-in page carries the product's branding. Endpoint lists show each machine's operating system as an icon, and search results and slide-overs show what kind of thing you are looking at. Every page now uses the same summary figures, tabs, tables, buttons, empty states and colored notifications, and clicking a row in any list opens its details in a side panel beside the list. The agent's tray window, where users see and run their updates, takes the same typeface and colors once the endpoint runs this release's agent.
- **Endpoints at a glance.** The Endpoints page opens with your fleet's posture score and a card for each pillar naming its top finding. Click a pillar's health band to filter the list to those endpoints. The list refreshes every 30 seconds, and the endpoint count and Export sit in the page header.
- **One-click vulnerability scan.** A device's Collect actions include Vulnerability scan. It asks the agent for a fresh inventory and, on Windows, a Windows Update scan, then re-checks everything for CVEs. It is also in the Endpoints bulk actions and on the API. If one part cannot run, for example because a Windows Update scan is already running, the other still runs and you are told what was skipped.
- **Vulnerability scores for more CVEs.** When the National Vulnerability Database has no CVSS 3 score for a CVE, PostureRMM now uses its CVSS 4.0 or 2.0 score. Each score is labelled with its version in the console, exports and the API. New CVEs the database has not analysed yet are matched from the affected products their publisher listed.
- **Every finding explains itself.** The rule drawers on the Prevention, Patching and Performance pages say what was measured, what was expected and how to fix it. Each change names what started it and who, and you can retry a change's failed targets as a new change.
- **Sort any list.** Column headers sort on the remaining lists, including network discovery, baselines, the risk register, certificates, monitors, messaging, Bastion feed streams and Reports. Long lists such as scripts, alert rules and policies page through your whole history and state the true total.
- **One Reports list.** Report definitions and generated reports are one list, and a row click opens it.
- **A device page that groups by pillar.** A device has one Patching tab (pending updates, vulnerabilities, deployments and baselines) and one Performance tab with its live views. It also shows the device's last boot time, and a Linux endpoint's point release.
- **A redesigned Install agent page.** The install command sits beside a live checklist: checked in, enrolled, first scan done. When the endpoint arrives you see its name and address and can open it. The page opens on the platform most of your fleet runs.
- **Software opens on what your fleet runs most.** The Software page sorts by how many endpoints run each app and hides Windows' own built-in apps such as Calculator, Camera and Clock. They are one click away under Built-in apps. The Status column sorts, and an app with known CVEs but no update in the catalog now says so.
- **The whole winget catalog.** Beyond the apps we curate, PostureRMM now knows every app in winget, about 16,000 of them. It shows update available, and CVEs where the product match is certain, for any of them you run. An app links to your installed software only on its exact product or package code, never on its name. Apps winget publishes a silent install for can be deployed; the rest show as detect only. The Catalog tab pages through them with Curated, Discovered and All views.

### Fixed

- **API keys could reach beyond their role.** A key could set up two-factor sign-in for its owner and get a session with the owner's full role, reset another user's two-factor sign-in or password, or create a deployment policy that ran with its owner's rights. A key now acts only within its own role, and sign-in, password and two-factor changes need a signed-in person.
- **Administrators limited to some groups could act outside them.** Agent rollouts, install keys, proxies, groups, posture fixes and the custom app preview now keep to the administrator's assigned groups.
- **An enrolled agent could affect other devices.** An agent could answer data requests meant for other devices, and an enrolling device could take over another device's enrollment. Each agent now affects only its own device, and a decommissioned device's live connection is closed at once.
- **Secrets could be read or reused.** Any signed-in user could read the Organization's evidence-pack signing key. A notification channel kept its stored password or token when its destination changed. A local-account password waiting for an offline device was stored readable. All three are fixed.
- **Organization administrators could reach shared settings.** They could change the install command of apps shared by every Organization, list every company in your PSA, and link their Organization to another customer's PSA company. Those are now super admin tasks.
- **The installer download helper could be steered.** It now checks every redirect against your allowed list and refuses addresses inside your network.
- **Remote sessions outlived revoked access.** Shell, remote desktop and file sessions now close when the password, sign-in or API key that opened them is revoked.
- **A client could fake its address behind a reverse proxy.** Address-based limits and the local network check now use the address your proxy records.
- **Report exports could carry spreadsheet formulas from device data.** Cells that would run as a formula are made safe.

- **Windows Update installs showed no progress.** A device now reports downloading, downloaded and installing.
- **A device with a fast clock read "Restart in 7h", and some times were off.** Every time a device reports is stored on server time, and clock skew is measured.
- **The CVE page said "No fix available" next to a fix it could not send.** It now says what applies, and Linux findings name their advisory.
- **An empty Updates tab claimed "no missing updates" before any scan had run.** It says so only after a complete scan.
- **Fleet Patching pages did not say how many endpoints had never been scanned.** They do now.
- **Signing in with a backup code from the two-factor form failed.** It works.
- **An administrator could reset two-factor authentication for a user in another Organization.** That is refused and changes nothing.
- **Dialogs holding a table were cramped and pushed Use off screen.** They are wider, and their cells wrap.
- **Counts were printed inconsistently.** Thousands are grouped everywhere, and open CVEs and findings use one vocabulary and one rounding.
- **A flat disk volume showed a fill projection.** It no longer does.
- **Dialogs, menus and toasts were a lighter grey than the pages behind them.** They now sit on the dark palette, one step above the panel.
- **Score columns had uneven gaps.** List columns are aligned consistently: text on the left, scores, counts and actions centerd.
- **The dashboard trend chart carried a vertical "Model v10" label.** The chart is clean; the caption beneath it says when the scoring model changed.

### Worth knowing

- **The console looks different.** Navigation moved: the sidebar holds the main areas, and the tabs under each page title switch between views. Nothing was removed.
- **Reboot dialogs now ask for a reason of at least ten characters.** The reason is kept with the change.
- **Exports and the endpoint API gained columns** for the CVSS figure and its version. A script that reads columns by position should be checked.
- **Built-in Windows apps are hidden from the Software page by default.** Use the Built-in apps view to see them. Agents on this version also recognize apps your hardware vendor or administrator pre-installed.
- **Clickable counts in tables are plain until you point at them.** They turn the link color on hover or keyboard focus.
- **Users can no longer change their own email address.** An administrator changes it for them.
- **Administrators limited to groups have a narrower reach.** Creating groups, rolling out agents to the whole Organization, creating install keys not tied to a group, changing proxies, and linking an Organization to a PSA company need a super admin. An administrator with no assigned groups counts as limited.
- **API keys cannot sign in, change a password or manage two-factor sign-in** for anyone, at any role. Use the console for those.
- **Evidence packs exported before this version no longer verify against your server.** Export them again.
- **Remote sessions end after 12 hours.** Change it with `POSTURERMM_AUTH__REMOTE_SESSION_MAX_SECS`; `0` turns the limit off.
- **Behind a reverse proxy, the client address now comes from `X-Forwarded-For` only.** If your proxy sends only `X-Real-Ip`, set `POSTURERMM_SERVER__TRUST_X_REAL_IP=true`.
- **The installer download helper refuses addresses inside your network.** To use an internal mirror, add its IP address or range to the allowed list; `POSTURERMM_SERVER__DOWNLOAD_RELAY_ALLOWLIST` now sets that list.
- **Report exports prefix formula-like cells with an apostrophe.** A cell starting with `=`, `+`, `-` or `@` that is not a plain number shows a leading `'` in a spreadsheet.

<a id="v1.32.1"></a>

## Version 1.32.1

1.32.1 is the first published build of the 1.32 line: 1.32.0 was tagged but its publishing step failed, so everything below is new since 1.31.0.

Connect an AI client to PostureRMM, automate most of the console over the API, see how every posture score is built, and get a smoother first install and a clearer tray portal.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

The first start can take a minute or two on a large vulnerability history. Agents upgrade through your upgrade policy, and nothing needs forcing. Upgrade your agents promptly: the tray portal changes, the clean Windows stop, the kept Windows Update catalog and the repaired feature list need an agent on this version.

If a script or AI client that uses Python 3.13 or newer refuses your install's certificate, see the optional step under Worth knowing.

### New

- **Connect an AI client.** PostureRMM answers the Model Context Protocol at `/mcp`, so an AI client such as Claude Code can read your fleet: posture, endpoints, vulnerabilities, compliance, alerts, changes and the audit log. There is nothing to install, and it works with no internet. Make a key under My account → API access. By default it can only look. A second key made with Allow AI writes can scan, apply safe fixes, cancel, stop or revert a Change, release or abort a canary, restart a service, tag endpoints and approve or reject a waiting computer, always within the key's role and groups. Revealing a stored credential, deleting an endpoint, managing users, Organizations or API keys, and security settings are never offered to an AI client. The guide is Connect an AI client.
- **Most console actions now have a documented API route.** Device actions, reverting or stopping a Change, enrollment approvals, groups and proxies, policies and maintenance windows, patch baselines, custom apps, the app catalog's icons and bulk enable, tags, property definitions, the script library and its approvals, alert rules, monitors, notification channels, messages, invitations, reports, network discovery, Bastion settings, license sync, install keys, user permissions, stored credential rotation, scoring, retention and brand settings, and Organization delete can all be driven by a key. Creating a Change takes an `Idempotency-Key`, so a retried call never dispatches twice. Every key call now records its outcome (succeeded, refused or failed) in the audit log, and a refusal says why. Security settings stay in the console. Anything that runs code on your endpoints, such as scripts and installer uploads, is never offered to an AI client either.
- **Posture scores show their working.** Each pillar's coverage sits beside its score, and a line on the dashboard says how the score is built. Prevention weighs checks by severity (high 50%, medium 35%, low 15%). Patching and Performance count each fact once, with partial credit where a measurement has several thresholds, so one problem no longer fails several rules. A CVE with no fix is labelled "No fix available". The letter grade is gone from the console.
- **See and fix end-of-life apps on a device.** The device's Patching tab lists every end-of-life app with its end date, the supported line, whether that line is already installed, what the rule costs the device in Patching points, and Install or Uninstall buttons.
- **A tray portal that matches the console.** It uses the dashboard's score card, buttons and tables, draws a 7-day posture trend and shows each app's own icon on update rows. Check in, Run scan and Restart agent say what happened ("Checked in 20:41", "Just ran. Try again at 20:43"). When an update had to wait for a program you closed, the toast says it is installing, and the Updated toast offers Reopen for that program.
- **The server's certificate renews itself.** The generated certificate is checked daily and replaced, with the same CA and no restart, once fewer than 60 days remain, so an install left running for years never goes dark. Agents notice nothing. If you brought your own certificate, a banner warns Super Admins in the last 30 days.
- **A smoother first install.** A keyless endpoint waiting for approval now shows on Endpoints, the dashboard and the Install page, and notices approval in about 20 seconds instead of up to 5 minutes. The first feed sync starts at once and brings the compliance content first, so Prevention no longer waits behind the vulnerability data. The first-run button installs the first endpoint, a Linux endpoint shows its real distribution while it waits, and the Windows installer script checks Docker Desktop's memory and turns on start-at-sign-in.
- **New app versions reach the feed within the hour.** Winget updates are collected hourly instead of nightly. Your Bastion's sync interval decides when they reach you.

### Fixed

- **A second, different script sent to the same device within seconds was silently dropped**, while you were told it was queued. Tasks are now told apart by what they carry, so a different script or different reboot arguments is queued, and a double click still yields one task.
- **The Bastion's "Auto pre-cache" switch did nothing.** Turned off, the Bastion stops pre-caching recommended apps automatically and keeps the cache as it is, instead of letting it age out a week later. Allow again, Retry all pending and the apps a deploy needs still fetch. The switch is on the API too.
- **Schedules created on the Schedules tab never ran.** They run now, and schedules already stored with no next run are given their next occurrence on upgrade, without all firing at once.
- **A group-limited account could reach beyond its groups.** Approving an enrollment, moving an endpoint, approving a reinstall and sending a message to "all" now stay inside the groups the person is assigned to, and the refusal says so.
- **A renamed or moved group kept its old path, and a group switched to static could refill itself.** The path and everything under it update with the change, and a late evaluation no longer adds members.
- **A new endpoint raised dozens of critical-vulnerability alerts within a minute.** Its first scan is now one alert, "N critical CVEs, K on KEV", linking to that endpoint's Critical vulnerabilities. Later CVEs still alert one by one.
- **An endpoint nothing had measured counted as fine.** It reads "Not yet measured", and the dashboard's empty score spread names what it is waiting for.
- **Windows 10 and 11 PCs were scored on checks written for servers, and a fully scanned PC could read about 21% coverage.** Prevention counts only checks for the endpoint's own platform.
- **A third-party app on an older release line read as outdated.** Java 17 is compared with the newest Java 17, and a .NET 8 install that is end of life no longer fails twice.
- **Pinned per-user app copies were counted current while the device listed them behind.** The baseline view and the device now agree.
- **A stopped Windows Time service on a standalone PC failed the time rule.** A trigger-start service that synced recently is healthy.
- **Stopping the Windows agent logged an error and reported a failed exit.** Stop always finishes its drain and exits cleanly, and a reboot gets the same grace.
- **The Windows agent fetched its offline Windows Update catalog (about 680 MB) again every day.** It is kept and reused, and an upgrade keeps the copy an older agent left.
- **A failed Windows features query wiped the device's feature list**, and feature-policy drift read Unknown until the next good collection. The last list is kept.
- **The agent log was noisy and unhelpful.** Probing the control pipe and a long outage no longer flood it, an announced restart is not a warning, and it says when the live connection is up, down or restored and what a deferred task is waiting for. Each signed-in user's tray logs to its own file.
- **`msiexec /x` failed on an agent with tamper protection off**, and an agent moved to a new server could be refused for good because of the old server's install key. Both work now, on Windows and Linux.
- **Message counts lost people as they answered, and pressing OK was not counted.** Recipients, Delivered, Dismissed and Clicked now read as a funnel.
- **Scores were printed on different scales.** The All Organizations leaderboard and the evidence pack print out of 100, and every score surface uses the same bands and rounding.
- **Large fleets were slow on the Vulnerabilities, Software, Changes and report pages.** They load faster.

### Worth knowing

- **Scores can move on upgrade without anything changing on your fleet.** The scoring model changed. Trend lines and 7-day changes that cross the change are withheld, and say so ("Scoring model updated to v10 on a date"). The coverage figure beside each pillar score on the Endpoints list is gone. It remains on the dashboard, the pillar pages and a device's own page.
- **Only Super Admins can change scoring weights, health bands and the self-service opt-in.** A group-limited Admin's Save is greyed out with the reason, in the console and over the API.
- **A group-limited Admin can no longer change network discovery.** Scan configurations and discovered devices cover the whole Organization, so creating, editing, deleting and scanning need an Admin who is not limited to groups. Helpdesk users see only network devices whose probe is in their groups.
- **A scheduled report runs with its owner's access as it is now.** If the owner was removed or disabled, it sends nothing and shows Failed with the reason. If the owner was demoted to Helpdesk, it covers only what that person can read. Create the report again under an account that should own it.
- **Optional: strict clients and an existing certificate.** A certificate this install generated before this release lacks an identifier that Python 3.13 and newer require, so those clients refuse it even with the CA trusted. A new install has it, and so does any certificate minted from now on. To re-mint yours now, follow "Reissuing the generated certificate" in the configuration guide. Enrolled agents keep working. Skip it if no strict client connects.
- **A Windows PC is for trying PostureRMM.** The server runs only while someone is signed in with Docker Desktop running. Put a server you leave unattended on Linux, or in a small Linux VM on Hyper-V.
- **Several features need the agent on this version:** the tray portal changes, the clean Windows stop, the kept catalog, the repaired feature list and the improved Windows Time verdict. Until then the device behaves as before.

<a id="v1.32.0"></a>

## Version 1.32.0

Connect an AI client to PostureRMM, automate most of the console over the API, see how every posture score is built, and get a smoother first install and a clearer tray portal.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

The first start can take a minute or two on a large vulnerability history. Agents upgrade through your upgrade policy, and nothing needs forcing. Upgrade your agents promptly: the tray portal changes, the clean Windows stop, the kept Windows Update catalog and the repaired feature list need an agent on this version.

If a script or AI client that uses Python 3.13 or newer refuses your install's certificate, see the optional step under Worth knowing.

### New

- **Connect an AI client.** PostureRMM answers the Model Context Protocol at `/mcp`, so an AI client such as Claude Code can read your fleet: posture, endpoints, vulnerabilities, compliance, alerts, changes and the audit log. There is nothing to install, and it works with no internet. Make a key under My account → API access. By default it can only look. A second key made with Allow AI writes can scan, apply safe fixes, cancel, stop or revert a Change, release or abort a canary, restart a service, tag endpoints and approve or reject a waiting computer, always within the key's role and groups. Revealing a stored credential, deleting an endpoint, managing users, Organizations or API keys, and security settings are never offered to an AI client. The guide is Connect an AI client.
- **Most console actions now have a documented API route.** Device actions, reverting or stopping a Change, enrollment approvals, groups and proxies, policies and maintenance windows, patch baselines, custom apps, the app catalog's icons and bulk enable, tags, property definitions, the script library and its approvals, alert rules, monitors, notification channels, messages, invitations, reports, network discovery, Bastion settings, license sync, install keys, user permissions, stored credential rotation, scoring, retention and brand settings, and Organization delete can all be driven by a key. Creating a Change takes an `Idempotency-Key`, so a retried call never dispatches twice. Every key call now records its outcome (succeeded, refused or failed) in the audit log, and a refusal says why. Security settings stay in the console. Anything that runs code on your endpoints, such as scripts and installer uploads, is never offered to an AI client either.
- **Posture scores show their working.** Each pillar's coverage sits beside its score, and a line on the dashboard says how the score is built. Prevention weighs checks by severity (high 50%, medium 35%, low 15%). Patching and Performance count each fact once, with partial credit where a measurement has several thresholds, so one problem no longer fails several rules. A CVE with no fix is labelled "No fix available". The letter grade is gone from the console.
- **See and fix end-of-life apps on a device.** The device's Patching tab lists every end-of-life app with its end date, the supported line, whether that line is already installed, what the rule costs the device in Patching points, and Install or Uninstall buttons.
- **A tray portal that matches the console.** It uses the dashboard's score card, buttons and tables, draws a 7-day posture trend and shows each app's own icon on update rows. Check in, Run scan and Restart agent say what happened ("Checked in 20:41", "Just ran. Try again at 20:43"). When an update had to wait for a program you closed, the toast says it is installing, and the Updated toast offers Reopen for that program.
- **The server's certificate renews itself.** The generated certificate is checked daily and replaced, with the same CA and no restart, once fewer than 60 days remain, so an install left running for years never goes dark. Agents notice nothing. If you brought your own certificate, a banner warns Super Admins in the last 30 days.
- **A smoother first install.** A keyless endpoint waiting for approval now shows on Endpoints, the dashboard and the Install page, and notices approval in about 20 seconds instead of up to 5 minutes. The first feed sync starts at once and brings the compliance content first, so Prevention no longer waits behind the vulnerability data. The first-run button installs the first endpoint, a Linux endpoint shows its real distribution while it waits, and the Windows installer script checks Docker Desktop's memory and turns on start-at-sign-in.
- **New app versions reach the feed within the hour.** Winget updates are collected hourly instead of nightly. Your Bastion's sync interval decides when they reach you.

### Fixed

- **A second, different script sent to the same device within seconds was silently dropped**, while you were told it was queued. Tasks are now told apart by what they carry, so a different script or different reboot arguments is queued, and a double click still yields one task.
- **The Bastion's "Auto pre-cache" switch did nothing.** Turned off, the Bastion stops pre-caching recommended apps automatically and keeps the cache as it is, instead of letting it age out a week later. Allow again, Retry all pending and the apps a deploy needs still fetch. The switch is on the API too.
- **Schedules created on the Schedules tab never ran.** They run now, and schedules already stored with no next run are given their next occurrence on upgrade, without all firing at once.
- **A group-limited account could reach beyond its groups.** Approving an enrollment, moving an endpoint, approving a reinstall and sending a message to "all" now stay inside the groups the person is assigned to, and the refusal says so.
- **A renamed or moved group kept its old path, and a group switched to static could refill itself.** The path and everything under it update with the change, and a late evaluation no longer adds members.
- **A new endpoint raised dozens of critical-vulnerability alerts within a minute.** Its first scan is now one alert, "N critical CVEs, K on KEV", linking to that endpoint's Critical vulnerabilities. Later CVEs still alert one by one.
- **An endpoint nothing had measured counted as fine.** It reads "Not yet measured", and the dashboard's empty score spread names what it is waiting for.
- **Windows 10 and 11 PCs were scored on checks written for servers, and a fully scanned PC could read about 21% coverage.** Prevention counts only checks for the endpoint's own platform.
- **A third-party app on an older release line read as outdated.** Java 17 is compared with the newest Java 17, and a .NET 8 install that is end of life no longer fails twice.
- **Pinned per-user app copies were counted current while the device listed them behind.** The baseline view and the device now agree.
- **A stopped Windows Time service on a standalone PC failed the time rule.** A trigger-start service that synced recently is healthy.
- **Stopping the Windows agent logged an error and reported a failed exit.** Stop always finishes its drain and exits cleanly, and a reboot gets the same grace.
- **The Windows agent fetched its offline Windows Update catalog (about 680 MB) again every day.** It is kept and reused, and an upgrade keeps the copy an older agent left.
- **A failed Windows features query wiped the device's feature list**, and feature-policy drift read Unknown until the next good collection. The last list is kept.
- **The agent log was noisy and unhelpful.** Probing the control pipe and a long outage no longer flood it, an announced restart is not a warning, and it says when the live connection is up, down or restored and what a deferred task is waiting for. Each signed-in user's tray logs to its own file.
- **`msiexec /x` failed on an agent with tamper protection off**, and an agent moved to a new server could be refused for good because of the old server's install key. Both work now, on Windows and Linux.
- **Message counts lost people as they answered, and pressing OK was not counted.** Recipients, Delivered, Dismissed and Clicked now read as a funnel.
- **Scores were printed on different scales.** The All Organizations leaderboard and the evidence pack print out of 100, and every score surface uses the same bands and rounding.
- **Large fleets were slow on the Vulnerabilities, Software, Changes and report pages.** They load faster.

### Worth knowing

- **Scores can move on upgrade without anything changing on your fleet.** The scoring model changed. Trend lines and 7-day changes that cross the change are withheld, and say so ("Scoring model updated to v10 on a date"). The coverage figure beside each pillar score on the Endpoints list is gone. It remains on the dashboard, the pillar pages and a device's own page.
- **Only Super Admins can change scoring weights, health bands and the self-service opt-in.** A group-limited Admin's Save is greyed out with the reason, in the console and over the API.
- **A group-limited Admin can no longer change network discovery.** Scan configurations and discovered devices cover the whole Organization, so creating, editing, deleting and scanning need an Admin who is not limited to groups. Helpdesk users see only network devices whose probe is in their groups.
- **A scheduled report runs with its owner's access as it is now.** If the owner was removed or disabled, it sends nothing and shows Failed with the reason. If the owner was demoted to Helpdesk, it covers only what that person can read. Create the report again under an account that should own it.
- **Optional: strict clients and an existing certificate.** A certificate this install generated before this release lacks an identifier that Python 3.13 and newer require, so those clients refuse it even with the CA trusted. A new install has it, and so does any certificate minted from now on. To re-mint yours now, follow "Reissuing the generated certificate" in the configuration guide. Enrolled agents keep working. Skip it if no strict client connects.
- **A Windows PC is for trying PostureRMM.** The server runs only while someone is signed in with Docker Desktop running. Put a server you leave unattended on Linux, or in a small Linux VM on Hyper-V.
- **Several features need the agent on this version:** the tray portal changes, the clean Windows stop, the kept catalog, the repaired feature list and the improved Windows Time verdict. Until then the device behaves as before.

<a id="v1.31.0"></a>

## Version 1.31.0

Sign in with your directory, publish your own apps and certificates, keep devices on patch baselines, watch installs as they run, see a scorecard per benchmark, and use a cleaner, more consistent interface.

### Upgrading

Upgrade with the [current upgrade steps](quickstart.md#upgrade).

The first start can take a few minutes on a large history. Duplicate open alerts are merged into the oldest (marked cleared, not deleted). If a sign-in method was deleted, people who used it are re-linked by verified email at their next sign-in.

Agents upgrade through your upgrade policy, and nothing needs forcing. Upgrade your agents promptly: certificates and tamper protection need an agent on this version, and agents older than 1.31.0 don't verify release signatures until they've upgraded once.

### New

- **Sign in with Active Directory or LDAP.** Settings → Directory sign-in connects your directory over LDAPS or StartTLS. People sign in with their account name, UPN or `DOMAIN\name`, nested groups map to roles as they do for single sign-on, and a Test connection button checks the setup. The sign-in page offers local, single sign-on and directory sign-in.
- **Provision users from Entra ID or Okta.** SCIM 2.0 creates and updates users and groups before anyone signs in, deactivates leavers, and sets role and add-on permissions from group membership. Each Organization gets its own token, shown once.
- **Publish your own apps and keep them updated.** Software now has three tabs: Installed, Custom apps and Catalog. A custom app has versions you can retire, an uninstall command and a detection rule. Upload a newer version and every device holding an older copy is offered it on its Updates tab, in Software → Updates and in the Deploy wizard. Nothing is downgraded. An Admin can give a user, or a single sign-on group, the Publish apps permission to manage their own apps. Publishing never includes deploying, and every action is audited.
- **See, deploy and remove certificates.** Each device lists the certificates in its machine stores on a Certificates tab, and Settings → Automation → Certificates lists them fleet-wide. A Certificate expiring alert fires per certificate, 30 days ahead by default. Upload a public certificate (private keys are refused), deploy it to Windows or Linux trust stores from the Deploy wizard, and remove one by thumbprint from one device or many.
- **A scorecard per benchmark.** Prevention → Benchmarks lists each benchmark that applies to your fleet with a plain result such as "Passes · 211 of 211 automated rules" and how many devices pass, have gaps or aren't measured yet. Every count opens the list it counted. STIG rules that no scanner can check are counted as needing a person and linked. Fix gaps previews what it would change and applies safe changes by default. Unsafe changes are added only when you opt in and type the device count, and they go to canary devices first.
- **Assign benchmarks and keep them fixed.** Assign a benchmark to the whole Organization, to groups or to single endpoints. When a rule that passed on an assigned device fails again, an assignment set to fix automatically re-applies safe settings. Anything else, including unsafe settings and two benchmarks wanting different values, raises a Benchmark drift alert. An accepted risk silences both.
- **Patch baselines.** A baseline is a reusable list of OS update families and apps that tracks the latest release. Its apps can come from the catalog or be your own published apps. Pin an app to hold it at a version: a pin is a ceiling, and nothing is downgraded. A policy's Apply baseline rule keeps its devices on the baseline. Each device and each baseline shows "N of M lines current", and which lines are behind, held by a release-age hold, ahead of a pin or in conflict with another baseline. Every count opens the rows it counted.
- **Know what a deploy will do before you approve it.** Review asks each Linux device's own apt or dnf what it would install, and lists Windows updates in the order they will install. Servicing stack updates always install first.
- **Watch installs as they run, and stop them honestly.** The Change page streams the output of apt, dnf and Windows Installer while an install runs, with a Stop button from the moment it starts. Stop says exactly what it did. Stopped before installing means nothing was installed, and an install already under way finishes and reports what it installed.
- **Alerts in Slack, Teams, Discord, Mattermost and ntfy.** Each is a notification channel next to email and webhooks.
- **Tamper protection is back.** Settings → Deployment sets one password that guards stopping the Windows agent, changing its server settings and uninstalling it, even for an administrator. Wrong attempts are audited against the device.
- **A Bastion page that answers the first questions.** It shows whether the Bastion is working, the last and next sync, how often it syncs (15 minutes, 1, 6, 12 or 24 hours; hourly by default) and the package cache. Remove a recommended app and the Bastion stops pre-caching it. A deploy that needs it still fetches it, and Allow again undoes the removal. Signatures, streams and the queue are one click away on Diagnostics.
- **Clearer alerts and a dashboard that leads with vulnerabilities.** A triggered alert names its endpoint, device, CVE or installation and links to it. Vulnerability age and Severity trend come first on the dashboard, and the page follows one range: 7 days, 30 days (default), 90 days or 1 year. CPU, memory and volume meters use the limits of your performance rules, and Live → Processes sorts by every column.
- **A cleaner, more consistent interface.** Dates read like `7 Nov 2026, 13:42 UTC` everywhere, numbers carry thousands separators, and from 1700px wide, pages use the extra space instead of leaving it empty. The agent's tray portal matches.

### Fixed

- **The same open alert was listed again each time its cooldown passed.** A condition that keeps holding now updates its open alert instead of adding a row, a notification and an audit entry. The cooldown only applies after the alert clears.
- **Someone who signed in by both single sign-on and LDAP was re-linked on every sign-in.** Each sign-in method now keeps its own link.
- **The tamper protection switch could not be turned on, and the right password still did not stop the agent.** Both work now, and `msiexec /x` on a protected agent asks for the password.
- **A reinstalled Windows agent refused to run an uninstall with "cannot prepare ...\hive".** It now creates the folder it was missing.
- **Updates for a custom app were missing from the device list's pending-update count, the Software page and the Deploy wizard.** They now count everywhere the device's Updates tab shows them.
- **A Linux install waited for the device's next check-in.** It is sent to the device as soon as it is created, or as soon as its files reach the server.
- **Custom app updates were missing from the update notification on the device and from the Patch Status report.** Both include them now.
- **Tables opened in no particular order, and rows could repeat or go missing between pages.** Lists open by name A to Z, with vulnerability, update and compliance lists worst first and history newest first. The sorted column shows its arrow, and paging never repeats or skips a row.
- **A bulk agent upgrade could choose an older release as the newest.** After the server indexed several agent releases at once, the bulk upgrade, the endpoints page and the drift count could pick the oldest one. They now always pick the highest version.
- **Package versions were listed out of order, with 9.9.9 above 10.0.0.** They are ordered by version now.
- **The dashboard took about a second to draw the 1-year trend.** It loads quickly now.
- **Score bands disagreed between pages.** Healthy, At risk and Critical, with a default of 80 and 60, are used everywhere.
- **Smoother pages.** A tall dialog's Create button stays in view, a New dialog opened by its address lands on the page that owns it, the Bastion page no longer jumps as it loads, phones use the full width, and a column you tick in a table shows at any width.

### Worth knowing

- **CSV and JSON report exports write dates as RFC 3339** (`2026-09-20T10:00:00Z`) rather than `2026-09-20 10:00:00 UTC`, so check anything that reads them.
- **Two pages are gone and return 404.** `/admin/app-catalogue` moved to Software → Custom apps and Catalog, and the Prevention baseline changelog page was removed. The top of the Prevention page still says when the baseline moved.
- **Wording changed.** "Fires" is now "Triggered alerts", the interface spells "catalog" the American way, and the risk register's "Operations" category is "Coverage". A fresh install seeds a leaner set of default alert rules; existing rules are untouched.
- **The access log is also written to the data volume** as one JSON line per request, in `logs/access.<date>.jsonl`, kept for 90 days or 500 MB, so it survives recreating the container. `POSTURERMM_LOGGING__ACCESS_LOG_RETENTION_DAYS` and `POSTURERMM_LOGGING__ACCESS_LOG_MAX_MB` tune it, and `0` for either turns the file off; the container log keeps the lines. The lines hold client IPs and user emails.
- **Releases are signed.** A release whose signature is missing or wrong is no longer published, and agents verify it.
- **Moving agents to a new server or proxy is simpler.** An agent given the new server's certificate pin switches to it at its next start, and keeps trying every five minutes if the new server is down then. It never trusts a certificate the pin does not name. The production guide has a table of what to set for each move.
- **Release notes for every version are on one page.** The update notice in the app links to it, so after skipping versions you can read everything that changed since yours.
- **Several features need a device's agent on this version:** certificate inventory, deploy and removal (Windows and Linux), live install output and Stop, the Linux dry run in Review, and tamper protection (Windows only). Until then the device shows them as not reported or refuses the task with the reason.

<a id="v1.30.0"></a>

## Version 1.30.0

- **See who is signed in to a device and when they were last active.** Windows devices now report each signed-in account and when it last used keyboard or mouse. The Endpoints list has an Activity column showing the last active time, green within the last ten minutes and yellow after that. The device Overview lists each account with its status: Active, Away, Locked, Disconnected or Signed out. Input through PostureRMM's own Remote Desktop doesn't count. A device shows this once its agent is on this version; Linux doesn't report it.
- **User column on wider screens.** To make room for Activity, the Endpoints list shows User from 1728px wide. The account is still in the row's slide-over and on the device page.
- **Settings tree, finished.** The category tree stays in view as you scroll, a hub's lit row lists that hub's pages, and group headings no longer look like links. Lists are tree rows, and adding, editing or deleting an item leaves you on the refreshed list. Card headers state what is set, with their actions beside them.
- **Notification channels open inside Settings.** Channels and a channel's delivery health render in the Settings tree, and the Alerts page links there.
- **System health fixes.** "All N binaries" opens a real list, half-width Bastion tables fit, and pages with tabs name their sibling pages in the page head.
- **Smaller fixes.** A rejected license code comes back as you typed it, and one Settings section's request no longer discards another's. The People & access card lists the first ten users of the Users page rather than the newest. Dependency updates, including one for a library release that was withdrawn.

Upgrading: no manual steps. Back up, then follow the upgrade steps; agents follow through your upgrade policy.

<a id="v1.29.0"></a>

## Version 1.29.0

- **Settings, redesigned.** Settings is now five long pages (Personal, Access, Fleet, Automation, System) under a category tree inside the page, and nothing is hidden behind a fold-out. People & access shows Users, Organizations and SSO together. Fleet setup puts enrollment keys, groups, tags and custom properties on one page, with a link to endpoints waiting for approval. Each section's actions sit in its header. Old settings links redirect.
- **System health has its own sidebar entry.** Feed status, Bastion and Scheduler health are tabs under it, and each role sees only the tabs it can use. Long ledgers like feed hydration and the reconciliation log show the latest 10 entries, with a link to the full list.
- **License in one place.** Your license, installation ID and deactivation now live in Settings › Deployment, beside the catalog age warning. Feed sync health shows the license as a reading.
- **Vulnerability age and trend.** The dashboard and the fleet report show a vulnerability age × severity matrix beside a severity trend, with a strip of affected endpoints. The report adds CVE age and trend tables before the findings list.
- **One Patch-all for a CVE on Windows and Linux.** A CVE fixed on both platforms gets one Patch-all and one Deploy, which files a deployment per platform. Its count includes Linux distribution fixes. The CVE link opens exactly the endpoints the count included, and no Windows machine is offered a Linux package.
- **RHEL 10 compliance.** RHEL 10 is imported from DISA's released V1R1 STIG, and PostureRMM Recommended scores the same 46 requirements on RHEL 10 as on RHEL 9. A missing `grub.cfg` now reads not applicable on RHEL 9/10 and Debian 12/13.
- **Group-scoped users see only their groups' findings.** A user limited to some groups no longer sees vulnerability findings or trends from endpoints outside those groups.
- **Smaller fixes.** .NET 10 runtimes are listed once and matched to their CVEs, and a removed .NET runtime leaves no inventory row. The DISA STIG download reads DISA's current catalog page. Webhook delivery holds no idle connections. App catalog no longer has saved views. The audit log always shows who did each action.

Upgrading: no manual steps. Back up, then follow the upgrade steps; agents follow through your upgrade policy.

<a id="v1.28.1"></a>

## Version 1.28.1

- **Agent version on the Endpoints list.** A new Agent column shows each endpoint's agent version, sorts oldest first in version order (1.9 before 1.10), and marks an agent that is behind the current stable release. On a 1280px screen the IP column now appears from 1536px to make room.
- **You can see which version you are running.** Every signed-in user sees the version beside their email. Super admins get a notice on every page when a newer release is out, with a link to the upgrade steps.
- **Move two-factor authentication to a new phone yourself.** My account now lets you re-enroll your authenticator and regenerate your backup codes without an administrator. My account itself has a calmer layout and a more compact API key list.
- **Updates that are blocked by an open app ask instead of failing.** When an app update needs an app closed, the agent asks the user to close it and postpones; installers that are blocked wait rather than fail. The tray's progress notification stays on screen until the operation ends, names the app, and says what happened.
- **Clearer Bastion status.** When a content source cannot be reached, the egress card and its tooltip say "source unavailable" rather than counting it as a permanent refusal, and after a Bastion restart they say "not checked yet".
- **PostureRMM is in beta.** It is free for up to 50 endpoints, with every feature. Paid plans are not available yet. The license page and documentation now say this and offer nothing for sale.
- **Smaller fixes.** Each page request uses far less memory, bulk actions announce their result reliably to screen readers, rows on a live list flash once when their state changes even while the page loads other content, preflight re-runs pass on a near-full disk, and the release page keeps only the latest release.

Upgrading: no manual steps. Back up, then follow the upgrade steps; agents follow through your upgrade policy.

<a id="v1.28.0"></a>

## Version 1.28.0

- **Agent version on the Endpoints list.** A new Agent column shows each endpoint's agent version, sorts oldest first in version order (1.9 before 1.10), and marks an agent that is behind the current stable release. On a 1280px screen the IP column now appears from 1536px to make room.
- **You can see which version you are running.** Every signed-in user sees the version beside their email. Super admins get a notice on every page when a newer release is out, with a link to the upgrade steps.
- **Move two-factor authentication to a new phone yourself.** My account now lets you re-enroll your authenticator and regenerate your backup codes without an administrator. My account itself has a calmer layout and a more compact API key list.
- **Updates that are blocked by an open app ask instead of failing.** When an app update needs an app closed, the agent asks the user to close it and postpones; installers that are blocked wait rather than fail. The tray's progress notification stays on screen until the operation ends, names the app, and says what happened.
- **Clearer Bastion status.** When a content source cannot be reached, the egress card and its tooltip say "source unavailable" rather than counting it as a permanent refusal, and after a Bastion restart they say "not checked yet".
- **PostureRMM is in beta.** It is free for up to 50 endpoints, with every feature. Paid plans are not available yet. The license page and documentation now say this and offer nothing for sale.
- **Smaller fixes.** Bulk actions announce their result reliably to screen readers, rows on a live list flash once when their state changes even while the page loads other content, preflight re-runs pass on a near-full disk, and the release page keeps only the latest release.

Upgrading: no manual steps. Back up, then follow the upgrade steps; agents follow through your upgrade policy.
