# Privacy Policy: Inventory Manager for Upland

Last updated: 2 December 2026
Developer: Achini Metaventures (Charles_FR)
Support: Discord server https://discord.gg/fVH2jnH9c7 or AchiniMetaventures@gmail.com

Inventory Manager for Upland ("the extension") is a Chrome extension that helps Upland players manage their showrooms, prices, stock and listings. This project is independent and not affiliated with Uplandme, Inc.

## Summary

- Everything the extension reads or saves stays in your browser, unless you turn on the optional "Back up across devices" (see below).
- The developer receives nothing: no account, no analytics, no tracking, no remote logging.
- Nothing is sold, shared or used for advertising.

## What the extension accesses

When you use the extension on https://play.upland.me, it accesses:

1. Your in-game username, shown in the game page.
2. Your own inventory (structure ornaments, map assets, vehicles, seeds), your properties (addresses, cities), your showrooms, nurseries and factories, and their current listings and production queues. This information is read from Upland's own service (https://api.prod.upland.me) or from the game page.
3. Your session token. The game keeps it in the page session. The extension reads it only to call Upland's service on your behalf, the same way the game does. It is kept in memory, never saved by the extension and never sent anywhere except to Upland's service.
4. The prices, targets, tags, themes and options you type into the extension.

## Where the data is stored

All of this is saved locally in your browser with chrome.storage.local. It is not sent to the developer or to any third party. You can export it to a file (Settings, General, Backup) and import it again. You can erase it at any time by removing the extension, or from the browser's extension settings.

## Back up across devices (optional)

This feature is off until you turn it on in Settings, General. When it is on, Chrome keeps a copy of what you typed yourself (your prices, "mine or not" choices, tags, targets, showroom rules, storage properties and Contributor code) in your own Google account, using Chrome Sync (chrome.storage.sync), so that it follows you on every Chrome signed in with the same account. Chrome and Google handle that copy under their own terms and privacy policy. It is not sent to the developer or to any other third party. What Upland provides (properties, assets, factories, stock) and your session token are never saved there. You can turn the feature off and delete the cloud copy at any time with "Turn off and delete cloud data".

## Network requests

The extension makes only these requests:

- To https://api.prod.upland.me (Upland): to read your inventory, showrooms, factories and properties, and, when you click and confirm the corresponding button, to send a production request to one of your factories or to remove waiting items from a factory's production queue. Listings and delistings are made by operating the Upland page you have open, after you confirm a plan in the panel.
- To https://raw.githubusercontent.com (GitHub, public repository AchiniMetaventures/Inventory-Manager-for-Upland): to read one small public file (info.json) about every 12 hours, which may contain a short news message and a link. No data about you is sent. Like any web request, GitHub can see your IP address according to its own policy. The file contains text only; it is never run as code, and links must use https. You can switch the news message off for good in Settings, General, News message.
- To https://static.upland.me (Upland): the side panel displays a few public pictures of Upland buildings (showrooms and nurseries), like the game does. No data about you is sent.

The extension does not use analytics, advertising, cookies of its own, or remote code.

## Sharing

The extension does not sell, rent or share your data. The only things that leave your browser are a file you choose to export yourself (backup, Excel price list, support snapshot), and, only if you turn it on, the optional backup kept by Chrome in your own Google account. You decide whom to send a file to.

## Permissions

- storage and unlimitedStorage: save your settings, catalog and scans locally, and, only if you turn on Back up across devices, the data described above in Chrome Sync.
- sidePanel: show the extension in Chrome's side panel on Upland tabs.
- scripting: re-attach the extension's own page script to a play.upland.me tab opened before the extension was installed or updated, so you do not have to refresh the game.
- Access to https://play.upland.me and https://api.prod.upland.me: read the game page and Upland's service as described above.

## Children

The extension is a tool for Upland players and is not directed at children under 13.

## Changes

If this policy changes, the date above is updated and the new text is published at the same address.

## Contact

Questions: Discord server https://discord.gg/fVH2jnH9c7 or AchiniMetaventures@gmail.com.
