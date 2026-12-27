# CatNetMon v1 Privacy and Local Data

Version 1.0.0, Mac build 1.0.29, 27 December 2026.

CatNetMon runs on your computer. There’s no sign-up or sign-in. It observes devices on the network you choose as Home and stores its working records locally. A scan can record local IP and MAC addresses, hostnames, advertised services, manufacturer clues, online/offline observations and scan times. You may add friendly names, locations, notes and review decisions. These details can identify people, devices or activity in a household, so treat the database, logs and exported files as private.

## Why the app uses network access

Local network access is used to discover and monitor devices on the connected Home network, obtain bounded local identification clues, and show network status. CatNetMon does not treat a discovered name or manufacturer as proof of identity or safety. Marking a device suspicious changes the app record only; **it does not block the device at the router or firewall.**

CatNetMon's current identification assistance uses local observations and a bundled offline manufacturer registry. It does not automatically submit device details to an external identification service. The app's own interface talks to its backend on the same computer. Local network scans and operating-system network commands may contact devices on your Home network. First-time Home setup requires your confirmation. On later app launches, CatNetMon checks the current connection against the saved Home and automatically starts a scan when it matches. A different or unverifiable connection blocks scanning. Continuous monitoring starts separately when you select Start.

## Where information is kept

The working device and history authority is a local SQLite database in CatNetMon's application data. Diagnostic logs and managed database backups are also local. The operating system determines the default application-data location for your user account. The app may retain history that is useful for recognising devices over time. Pausing monitoring stops further scheduled monitoring scans; it does not erase previously recorded data. If you quit and reopen CatNetMon, it checks your connection against the saved Home network and starts a scan if they match, even if monitoring was paused. You can cancel an active scan.

**Database Backup** creates verified local database backups. A JSON Export carries supported device and Security History interchange data but is not a full copy of all SQLite observation and identification history. CSV Export is a device list for analysis and is not a restore backup. You choose where to save exports and support ZIPs; protect them like other private files. Import shows a preview before you confirm changes.

Clearing Security History removes recorded security events without deleting device records. Removing the learned Home network is a separate confirmed action with a recovery snapshot. Read its confirmation carefully and preserve an independent backup before using it. These controls are not a promise that copies saved elsewhere have been deleted.

## Sharing information for support

**Email support** is optional. Before saving, CatNetMon lists the log filenames and sizes. The list shows which files will be included. Read the warning about private network details, then approve saving the ZIP and opening an email draft if you wish to proceed. The ZIP contains diagnostic logs and excludes the database and device exports.

After you choose where to save the ZIP, CatNetMon opens a draft addressed to `catnetmon@gmail.com` in your email app. Open the saved ZIP to inspect the log contents. If you decide to share them, attach the ZIP, review the message and send it yourself. If the system opens an unsuitable mail app or no draft appears, use your preferred webmail and attach the saved ZIP manually. Nothing is sent automatically. Your email provider's privacy terms apply if you send a message.

Do not send passwords, router administration details, unredacted private screenshots or personal information you do not want support to receive. The support ZIP is not automatically redacted, so the review step matters.

## External support link

The optional **Buy me a coffee** action opens `https://buymeacoffee.com/pixelsapps` in your system browser. CatNetMon does not embed payment, collect card details or send diagnostic logs to that page. If you visit or pay there, Buy Me a Coffee and its payment provider handle the information you choose to provide under their own terms and privacy notices. Payment does not change CatNetMon features or device-review decisions.

## Your choices

You can cancel Home confirmation or a scan, pause monitoring, review/edit device decisions, export supported records, save database backups, clear Security History and remove the learned Home network through the app's separate confirmed action. You can use CatNetMon without opening the optional support link or sending a support email. On macOS, you can review Local Network permission in system settings. Back up information you want to keep before replacing an app or changing a data folder.

This page describes CatNetMon itself. The operating system, email program, GitHub download service and Buy Me a Coffee have separate privacy practices when you use them.

## Optional manual update checks

Selecting **Check for Updates…** requests public stable-release information from the official CatNetMon GitHub repository. GitHub receives the connection request and normal connection information, including the public IP address. CatNetMon sends no device records, logs or backups with this request. Checks run only when selected; no automatic download or installation occurs. Opening the release page uses your browser and GitHub's privacy practices.
