<h1><img src="assets/app-icon.png" alt="" width="48" height="48" align="absmiddle"> WP Pulse</h1>

**See which of your WordPress sites have updates waiting, from your Mac's menu bar.** WP Pulse checks each site and lists the WordPress, plugin and theme updates that are waiting. It only looks: it never installs updates, or changes a site's content or settings. No account, no subscription.

### [Download WP Pulse 1.2.0 (free)](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.2.0/WP-Pulse.dmg)

For Apple silicon Macs (M1 or later), macOS 15 or later · by [Tech Reality](https://tech-reality.co.uk)

![The WP Pulse window listing three websites and the updates waiting on each. The websites are made-up examples.](assets/app.png)

## Security notice, 31 December 2026: update the plugin on your sites

**If a site uses LiteSpeed Cache, please update WP Pulse Read-Only to version 1.1.3 now.** On other sites, update it when convenient.

LiteSpeed Cache versions before 7.9.2 could keep a copy of a site's WP Pulse report and give it to someone who had not signed in. The report lists the site's WordPress and PHP versions, and its plugins and themes with their versions and waiting updates. It holds no passwords, customer details or content.

1. In WordPress, open **Dashboard > Updates** and install WP Pulse Read-Only 1.1.3. If it is not listed, click **Check again**.
2. If the site uses LiteSpeed Cache, choose **LiteSpeed Cache > Toolbox > Purge > Purge All - LSCache**, so no earlier copy is left. Version 1.1.3 also does this for these reports, the next time WordPress looks for updates.
3. Update LiteSpeed Cache too, to 7.9.2 or later. The same fault affected some of WordPress's own private replies.

The app itself does not need replacing. Version 1.2.0 of the app comes with plugin 1.1.2, so after adding a new site, check its Updates page for 1.1.3. On WordPress older than 5.8, [download the plugin](companion-plugin/wp-pulse-readonly-1.1.3.zip) and upload it under Plugins > Add New.

## What it does

- **All your sites in one list,** grouped by site or by type of update.
- **Checks by itself** when it opens and every 12 hours, or as often as you choose. It can only check while it is running, and it can open when you log in.
- **Notifications** for new updates, if you want them.
- **Active or Inactive** beside each plugin or theme, and a list of everything installed on each site.
- **Security warnings** when a plugin, a theme or WordPress itself has a published security problem, and which version fixes it. There is nothing to set up, and you can turn them off.
- **Open** beside an update takes you to that site's own Updates page, where you install it yourself.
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

1. [Download `WP-Pulse.dmg`](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.2.0/WP-Pulse.dmg), open it, and drag WP Pulse onto Applications.
2. In Applications, double-click WP Pulse. macOS stops it the first time, because it has not been through Apple's paid notarisation. Click **Done**, not Move to Bin.
3. Open **System Settings > Privacy & Security**, scroll down to Security and click **Open Anyway**. Click **Open Anyway** once more, then enter your Mac password or use Touch ID.

The [How to Open guide](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.2.0/How-to-Open-WP-Pulse.pdf) shows each click. You approve each version once. If there is no Open Anyway button, double-click the app again first. Only do this if you downloaded it from this page, and please don't turn off Gatekeeper.

**Updating:** quit WP Pulse before you replace it. The first time you open the new version, macOS asks once whether it may read your saved sign-ins. Enter your Mac login password and choose **Always Allow**.

**The plugin on your sites:** a new version of the app does not change it, and the old one keeps showing updates. If yours is older than 1.1.2, replace it once on each site: click **Update the Plugin** beside the site in WP Pulse, repeat step 3 of How to use it, and let WordPress replace the old copy. After that, WordPress offers newer copies like any other plugin, if the site has WordPress 5.8 or later. On an older WordPress, keep replacing it by hand.

To check the download is untouched, compare `shasum -a 256 WP-Pulse.dmg` with [the checksum file](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.2.0/WP-Pulse.dmg.sha256.txt).

## Privacy

WP Pulse contacts the websites you add, and GitHub: about twice a day while it is open, to download the list of security problems, and when you choose Check for WP Pulse Updates. GitHub sees your internet address, as with any download. Nothing is sent to Tech Reality.

When a website looks for its own updates, the companion plugin reads one small file from this page to see if there is a newer copy of itself. GitHub sees that website's server address, but is not told its name.

The security list is always the whole list, compared with your sites on your Mac. So nobody is told which sites, plugins or themes you have.

Usernames and Application Passwords are kept in your Mac's Keychain. Each is sent only to the website you entered it for, and only over https. An Application Password carries the full access of the administrator who made it, so revoke it in WordPress, under Users > Profile, if your Mac is lost or stolen.

## Limits

- WP Pulse reports what WordPress already knows. WordPress looks for updates about twice a day, so a new one can take around 12 hours to appear.
- Some premium plugins only announce updates while someone is in WordPress's admin pages, so those can be missed. Don't rely on WP Pulse as your only check.
- No list of security problems has everything, so no warnings does not prove that a site is safe. Security warnings need version 1.1.0 or later of the companion plugin.
- It has not been tested on WordPress multisite networks.
- Sites behind an extra server password, as some staging sites are, may not work.
- There is no Intel, Windows, iPhone or Linux version.

## Licence and help

The app is free to use, but not open source: please share this page rather than the file. The WordPress plugin is open source, under GPL version 2 or later. [Licence](https://github.com/tech-reality/WP-Pulse-releases/releases/download/v1.2.0/WP-Pulse-Licence.txt) · Help: support@tech-reality.co.uk · [Buy me a coffee](https://buymeacoffee.com/emq5t8mlml), if you like

Security information comes from [Wordfence Intelligence](https://www.wordfence.com/threat-intel/), Copyright 2012-2026 Defiant Inc., and includes CVE information, Copyright 1999-2026 The MITRE Corporation. The [shared copy of the list](https://github.com/tech-reality/WP-Pulse-security-list) holds the full notices.

Not affiliated with or endorsed by the WordPress Foundation, Wordfence or MITRE.

This repository holds only the downloads. The app's source code is kept privately.
