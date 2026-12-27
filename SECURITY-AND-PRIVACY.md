# CatNetMon security and privacy in plain English

CatNetMon helps you see which devices have appeared on your Home network.
CatNetMon runs on your computer. There’s no sign-up or sign-in.

## What stays on this computer?

CatNetMon stores its working records, diagnostic logs and managed backups on
your computer. Records can include device names, network addresses, when
devices were seen, and any notes or labels you add. Exports and support ZIPs
are separate copies you control. Treat them as private.

## What does CatNetMon scan?

You confirm which network is **Home**. On later launches, CatNetMon checks
your connection and scans automatically when it matches. You choose **Start**
if you want continuous monitoring, and **Pause** to stop further scheduled
scans. The app's interface and background service communicate on your computer.
The service checks requests from the app before accepting them.

## When does the app contact an online service?

- **Check for Updates** asks GitHub for the latest public release when you
  select it. GitHub receives normal connection information, such as your
  public IP address. The request carries no device records or logs. You
  choose whether to download and install an update.
- **Email support** lists the filenames and sizes of diagnostic logs. If
  you approve, CatNetMon saves the ZIP where you choose and opens a draft in
  your email app. Inspect the saved logs first. They can contain private
  network details and are not automatically redacted. You choose whether
  to attach the ZIP and send the email.
- **Buy me a coffee** opens an optional contribution page in your browser.
  The payment service handles any information you choose to provide there.

## What can CatNetMon tell me about a device?

A name or manufacturer is a clue. Some devices may appear unnamed or be missed
during a scan. **Marked suspicious** is a note for your review in CatNetMon.
It changes only the device's review status in the app. Your router and
firewall still control network access.

Read the [full privacy notice](PRIVACY.md) for details about stored data and
your choices. See the [security policy](SECURITY.md) for private
vulnerability reporting.
