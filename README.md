<h1><img src="assets/app-icon.png" alt="" width="48" height="48" align="absmiddle"> WP Pulse</h1>

**Look after WordPress sites, and show your clients what you did.** WP Pulse shows which sites have updates waiting, from your Mac's menu bar. When you have installed them, it helps you keep a dated record of the work, and turns it into a report for the client. It never installs updates, or changes a site's content or settings. No account, no subscription.

### [Download WP Pulse 1.4.0 (free)](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.4.0/WP-Pulse.dmg)

For Apple silicon Macs (M1 or later), macOS 15 or later · by [Tech Reality](https://tech-reality.co.uk)

![The WP Pulse window. The sentence at the top says that Corner Bakery has a security problem. That site is first, with its updates listed, then a site that could not be checked, one with an update waiting, and two that are up to date. The websites are made-up examples.](assets/app.png)

## Security notice: update the plugin on your sites

**If a site uses LiteSpeed Cache, please update WP Pulse Read-Only to version 1.2.0,** even if you already have 1.1.3. On some sites, versions before 1.2.0 can let LiteSpeed Cache older than 7.9.2 keep a copy of WP Pulse's report and give it to someone who has not signed in. The report lists the site's WordPress and PHP versions, and its plugins and themes. It holds no passwords, customer details or content.

1. In WordPress, open **Dashboard > Updates** and install WP Pulse Read-Only 1.2.0. If it is not listed, click **Check again**.
2. Choose **LiteSpeed Cache > Toolbox > Purge > Purge All - LSCache**, so no earlier copy is left.
3. Update LiteSpeed Cache too, to 7.9.2 or later.

Sites without LiteSpeed Cache should get plugin 1.2.0 as well, because it limits what WP Pulse's saved password can do (see Privacy).

## Show the work you do

![The Work Record window. WP Pulse has noticed two updates on Corner Bakery and asks whether they were your work. Below are three earlier jobs, with who did them and how long they took. The websites are made-up examples.](assets/work-record.png)

- **A dated record of your update work.** When something on a site has a new version since the last check, WP Pulse asks if that was your work. You add who did it, how long it took and any notes. You can add other work yourself, too.
- **A report for each client,** as a PDF or a spreadsheet, for the dates you choose. It lists the updates installed, the known security problems they fixed, and the days the site was checked, so a quiet month still has something to show.
- **Leave the time off** if a client pays you a fixed amount.
- **Copy for Invoice** gives you a short summary to paste on to an invoice.
- **Yours to keep.** The record stays on your Mac. You can back it up as one file, and restore it on this Mac or another.

<img src="assets/client-report.png" alt="A made-up client report for Corner Bakery, with the time spent, the updates installed, the security problem fixed and the days the site was checked." width="560">

## See what is waiting

- **The most urgent first.** One sentence at the top says what needs you most. Sites with a security problem or a failed check are open at the top, sites with only updates take one line each, and sites that are up to date share a short list.
- **By site or by type.** See everything on one site, or every plugin update together.
- **Checks by itself** when it opens and every 12 hours, or as often as you choose. It can only check while it is running, and it can open when you log in.
- **Notifications** for new updates, if you want them.
- **Active or Inactive** beside each plugin or theme, and a list of everything installed on each site.
- **Security warnings** when a plugin, a theme or WordPress itself has a published security problem, and which version fixes it. There is nothing to set up, and you can turn them off.
- **Open Updates** takes you to that site's own Updates page, where you install them yourself.
- **Site Health** under each site opens that page in WordPress, which explains each point.
- **Points out premium plugins** that have an update but no download, which often means the licence needs renewing.
- **Explains problems in plain English,** such as a refused sign-in or a security plugin in the way, with steps to fix them.

## What each site needs

- WordPress 5.6 or later, PHP 7.4 or later, and an https address.
- An administrator sign-in, using a WordPress **Application Password**. WP Pulse opens the right page for you to create one.
- **WP Pulse Read-Only,** a small free plugin that comes inside the app. WordPress does not share its update list by itself, so the plugin reports it, along with what is installed. It does not install updates, or change the site's content, settings or software. The same file works on every site, and WordPress 5.8 or later offers newer copies of it like any other plugin.

## How to use it

1. Click **+** and enter the website address and your WordPress username.
2. Click **Create an Application Password**, approve WP Pulse in WordPress, and paste in the password it shows.
3. Click **Save the plugin file**, then **Open WordPress's upload page**. Choose the file, click Install Now, then Activate.
4. Click **Test Connection**, then **Save**.

The full walk-through is in the app, under Help > WP Pulse Guide.

## Install

1. [Download `WP-Pulse.dmg`](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.4.0/WP-Pulse.dmg), open it, and drag WP Pulse onto Applications.
2. In Applications, double-click WP Pulse. macOS stops it the first time, because it has not been through Apple's paid notarisation. Click **Done**, not Move to Bin.
3. Open **System Settings > Privacy & Security**, scroll down to Security and click **Open Anyway**. Click **Open Anyway** once more, then enter your Mac password or use Touch ID.

The [How to Open guide](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.4.0/How-to-Open-WP-Pulse.pdf) shows each click. You approve each version once. If there is no Open Anyway button, double-click the app again first. Only do this if you downloaded it from this page, and please don't turn off Gatekeeper.

## If you already use WP Pulse

**You keep your sites, settings and sign-ins.** Quit WP Pulse, then replace the copy in Applications. The first time you open the new version:

1. macOS stops it, as it did the first time. Approve it with **Open Anyway**, as above.
2. macOS asks once whether it may read your saved sign-ins, however many sites you have. Enter your Mac login password and choose **Always Allow**.
3. WP Pulse may ask whether recent updates were your work. Choose **Window > Work Record** to answer, or leave it for later. If you don't want a work record, you can stop it noticing updates in Settings.

If you move from version 1.0.2 or earlier, macOS asks step 2 once for each site, for the last time.

**The plugin on your sites:** if it is version 1.1.2 or 1.1.3, install 1.2.0 from the Updates page in WordPress. If yours is older than 1.1.2, replace it once on each site: click **Update the Plugin** beside the site in WP Pulse, repeat step 3 of How to use it, and let WordPress replace the old copy. After that, WordPress offers newer copies like any other plugin, if the site has WordPress 5.8 or later. On an older WordPress, keep replacing it by hand.

To check the download is untouched, compare `shasum -a 256 WP-Pulse.dmg` with [the checksum file](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.4.0/WP-Pulse.dmg.sha256.txt).

## Privacy

The work record is kept in a file on your Mac, and is not sent anywhere. Backups and reports go only where you save them. They hold no passwords, but they are about your clients, so keep them private.

WP Pulse contacts the websites you add, and GitHub: about twice a day while it is open, to download the list of security problems, and when you choose Check for WP Pulse Updates. GitHub sees your internet address, as with any download. Nothing is sent to Tech Reality.

Each website's icon comes from that website only, and is kept on your Mac. Your sign-in is not sent with that request.

When a website looks for its own updates, the companion plugin reads one small file from this page to see if there is a newer copy of itself. GitHub sees that website's server address, but is not told its name.

The security list is always the whole list, compared with your sites on your Mac. So nobody is told which sites, plugins or themes you have.

Usernames and Application Passwords are kept in your Mac's Keychain. Each is sent only to the website you entered it for, and only over https.

While the companion plugin (version 1.2.0 or later) is active, it holds WP Pulse's Application Password to reading what the app needs, and refuses attempts to change the site with it. The plugin does this, not WordPress, so it has limits:

- If the plugin is switched off, removed or older, the password has the full access of the administrator who made it, like any other Application Password.
- It cannot control other plugins. One that handles a request before WP Pulse's plugin does, or signs people in its own way, could still accept the password. That is unusual.
- The plugin knows the password by its name, WP Pulse, or by a hidden mark that WP Pulse 1.4.0 and later adds. A password with neither is not limited. Any other password you name WP Pulse is.
- On a WordPress network, activate the plugin for the whole network, or only the sites where it is active are covered.

So if your Mac is lost or stolen, revoke the password in WordPress, under Users > Profile.

## Limits

- WP Pulse can see that a version changed between two checks, but not who changed it. WordPress can also update things by itself. So it asks, and you decide what goes in the record.
- It notices updates by itself only while it is running, or the next time it checks. If a plugin was updated twice between checks, it sees one change.
- The work record needs version 1.1.0 or later of the companion plugin on each site.
- It has no link to any invoicing program. Reports show no prices.
- WP Pulse reports what WordPress already knows. WordPress looks for updates about twice a day, so a new one can take around 12 hours to appear.
- Some premium plugins only announce updates while someone is in WordPress's admin pages, so those can be missed. Don't rely on WP Pulse as your only check.
- No list of security problems has everything, so no warnings does not prove that a site is safe. Security warnings need version 1.1.0 or later of the companion plugin.
- It has not been tested on WordPress multisite networks.
- Sites behind an extra server password, as some staging sites are, may not work.
- There is no Intel, Windows, iPhone or Linux version.

## Licence and help

The app is free to use, but not open source: please share this page rather than the file. The WordPress plugin is open source, under GPL version 2 or later. [Licence](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.4.0/WP-Pulse-Licence.txt) · Help: support@tech-reality.co.uk · [Buy me a coffee](https://buymeacoffee.com/emq5t8mlml), if you like

Security information comes from [Wordfence Intelligence](https://www.wordfence.com/threat-intel/), Copyright 2012-2026 Defiant Inc., and includes CVE information, Copyright 1999-2026 The MITRE Corporation. The [shared copy of the list](https://github.com/tech-reality/WP-Pulse-security-list) holds the full notices.

Not affiliated with or endorsed by the WordPress Foundation, Wordfence or MITRE.

This repository holds only the downloads. The app's source code is kept privately.
