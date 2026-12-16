# JED Checker playground

[Launch JED Checker](https://jedchecker.leading.name/) to open the administrator component on Joomla 6 with PHP 8.4. Each browser runs its own copy.

## Try it

1. Choose **Site** and download the [greeting module](assets/mod_greeting.zip). Choose **Open JED Checker** in the article.
2. Select the ZIP, press **Submit**, then choose **Check** in the toolbar.
3. Open **Update Server Requirement**. The sample intentionally omits the `<updateservers>` section in its manifest so the report points to `mod_greeting.xml`.
4. Choose **Clear** to remove the sample before checking your own archive. Scanning the file does not install it or submit it to the Joomla Extensions Directory.

The [sample source](sample/) is licensed under GPL-2.0-or-later. To repack the exercise from the repository root, run

```sh
(cd site/sample && zip -X ../assets/mod_greeting.zip mod_greeting.php mod_greeting.xml)
```

**Reset site** beside **Admin** replaces this browser's local demo with a fresh copy. After an update, use a new session or reset if you want the new installation and can discard local changes.

## Updates

This fork keeps its configuration in `site/`. With GitHub Actions as the Pages source and `PLAYGROUND_FORK_PAGES=true`, **Refresh fork extensions** checks [the publisher's latest stable release](https://github.com/joomla-extensions/jedchecker/releases/latest) daily at 03:23 UTC. It selects `jedchecker-*.zip`, verifies the release checksum and tests a restored Joomla installation, Site navigation and Reset before promoting the update on `main`. A failed candidate leaves the previous release in place.

[The recipe](deploys/jedchecker.json) records the installer URL and SHA-256. The matching ZIP in `site/packages/` is an unmodified copy from [the upstream project](https://github.com/joomla-extensions/jedchecker) under its GPL licence. [The update configuration](updates.json) also enables upstream fork sync. The [fork guide](../docs/fork-playground.md) covers publication, rollback and workflow permissions.

The animated Joomla loader follows the [Leading.name starter](https://joomengine.leading.name/guide). This is an independent demonstration.
