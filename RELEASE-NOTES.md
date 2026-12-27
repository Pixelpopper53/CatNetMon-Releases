# CatNetMon v1.0.0 release notes

Version 1.0.0, 27 December 2026. Mac build 1.0.29 passed bounded acceptance.
Existing network-recognition evidence is accepted as sufficient.

CatNetMon helps you see which devices have appeared on your Home network.
CatNetMon is free. The Mac package supports Apple Silicon; the
Windows 11 x64 public package is still pending. Your working records stay
on your computer, and there is no sign-up or sign-in.

## Scanning and monitoring

- Connect to the network you want to monitor, select **Scan Network** and
  confirm it as **Home** when prompted.
- On later launches, CatNetMon checks your current connection against your
  saved Home network. A match starts an automatic scan. A different or
  unverifiable connection blocks scanning.
- Select **Start** for continuous monitoring and **Pause** to stop further
  scheduled scans. Quitting and reopening the app triggers the Home check
  again, even if monitoring was paused. You can cancel an active scan.

## Reviewing devices and keeping a backup

- Review device names, addresses, manufacturer and local-service clues. Add
  names, locations or notes to help recognise devices later. **Marked
  suspicious** changes the device's review status in CatNetMon. Your router
  and firewall still control network access.
- Saved device presence is **Not yet checked** until a successful scan in
  the current launch. An **Offline** result can also mean a device was
  sleeping, isolated or unresponsive. A **Last known IP** may have been
  reused, and identification clues may be absent or shared by several
  products. See [Capabilities and Practical Limits](KNOWN-ISSUES.md).
- Use **Database Backup** before upgrading and keep a separate copy of the
  backup. JSON exports carry supported device and Security History data.
  CSV exports provide a device list for analysis. Use the database backup
  for full database recovery.

## Downloads and installation

### Mac package

- Public version **1.0.0**, internal build **1.0.29**, Apple Silicon.
- File **CatNetMon-1.0.0-macOS-arm64-build1.0.29.dmg**.
- Size **135,850,769 bytes**.
- SHA-256 `2f93e6323ee54ccc2e0c7b6c6edb89c9dc6edc9c373dfba23e56f2a29e224aae`.

The app is Developer ID signed. The DMG is Apple-notarised and stapled. Gatekeeper
accepted the DMG and mounted app. Package identity and earlier artifacts
are recorded in [package details](PACKAGES.json).

Before upgrading, make a verified Database Backup and retain a separate
copy. Quit CatNetMon normally, open the DMG and copy CatNetMon to
Applications, replacing the existing app when prompted. Open it from
Applications. The updated User Guide, Quick Start and Mac migration guidance accompany this release.

The exact package passed controlled installation, Home startup, one
quit/restart and retention of all 91 original saved device records. Paul
confirmed Home and saved details on both launches and the new **About & Support**
heading on the first. Two automatic startup scans completed; two newly observed
records brought the retained total to 93, with all 93 retained after reopening.
This does not establish complete network discovery.
Automated validation passed 972 distinct application tests, 121 Electron
tests, TypeScript, source-licence checks, production build and 124
dependency-notice checks. The native helper was reused from unchanged
source and build recipe.

### Windows status

The Windows 11 public installer and its final acceptance remain pending.
Paid Windows code signing is deferred. AVG's review of the private build 16
installer remains unresolved. A private extracted-app trial is gathering
compatibility evidence. Windows publication will require its own decision. After the Mac release, Windows 11 release readiness will be reviewed independently of receiving further AVG details; unresolved compatibility limits and exact-package tests remain part of that review.

## Recorded limits and remaining review

A mesh device was missed during a Home startup scan and appeared on the
restart scan. After a reported change to MoCA 2.5 backhaul, the node was
online on both 1.0.29 acceptance launches. The earlier cause remains
unresolved; no software fix is claimed, and this issue alone will not defer
release. Preserve evidence before Ping,
rescanning or restarting if an awake device appears Offline.

A hotel scan attempt left saved Home results intact, and a later manual
scan after returning Home succeeded with the original binding and saved
details. The hotel connection's IPv4 gateway could not be verified, and
travel included sleep/wake. This evidence is accepted as sufficient for
network recognition; no additional different-gateway test is required.
Uninterrupted switching remains unverified and deferred. Home checks sample
the connection; continuous network authentication is not claimed.

Mac 1.0.29 native screenshots and aligned guides/migration instructions accompany this release.

## Privacy and support

Use **Check for Updates** when you want to look for a public release.
CatNetMon checks GitHub when you select the action. You choose whether to
download and install an update.

Open **CatNetMon v1.0.0 — About & Support** in the top panel.
**Email support** in About shows the log filenames and sizes before asking
for approval to save a ZIP and open a draft. Inspect the saved ZIP before
deciding whether to attach and send it. See the [privacy notice](PRIVACY.md)
for details. Report vulnerabilities privately using the project security
policy.
