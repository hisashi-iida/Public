# Privacy Policy — LinkPalette Connector

_Last updated: 2026-12-08_

## Overview

LinkPalette Connector ("the Extension") connects Chrome or Edge to LinkPalette, a launcher app for Windows, on the same PC. The Extension has no screens of its own. Clicking its toolbar button asks the launcher to show itself.

## Data We Collect

**The Extension does not collect, transmit, or share any personal data with external servers.** It talks only to the LinkPalette app on the same PC, through the browser's native messaging. Nothing is sent over the network.

## What the Extension passes to LinkPalette (same PC only)

When the LinkPalette app is installed and running, the Extension passes it:

| Data | When | What LinkPalette does with it |
|------|------|-------------------------------|
| Your bookmarks (titles, URLs, folders) | On connecting and whenever they change | Keeps a copy so you can search and open them from the launcher |
| Your browsing history (titles, URLs, visit times) | On connecting and as you browse | Keeps a copy, encrypted for your Windows account, so you can search it while the browser is closed |
| Titles and URLs of the tabs in your last-used window | Only when you open the launcher's add menu or search | Shows them; does not store them |
| Website icons | When the launcher asks for the icon of a page | Saves them under a name that does not reveal the page |

The Extension also carries out the requests the launcher makes: opening links in the browser, and the bookmark changes you make from the launcher (create, rename, move, delete), and deleting the history entries you choose to delete on the launcher's history screen (they are removed from both the browser and the launcher).

If LinkPalette is not installed, the Extension checks again once a minute and sends nothing. To stop the connection, remove the launcher, turn off its browser connection in the launcher's tray menu, or remove the Extension. Deleting the launcher's data folder deletes its copies.

## Data Stored by the Extension

| Data | Storage | Purpose |
|------|---------|---------|
| A random ID for this browser profile | `chrome.storage.local` | Lets the launcher tell browser profiles apart |
| Connection status | `chrome.storage.session` | Shows the "!" badge when the launcher is not connected; cleared when the browser closes |

## Permissions Used

| Permission | Reason |
|------------|--------|
| `bookmarks` | Pass your bookmarks to LinkPalette and carry out the bookmark changes you make there |
| `history` | Pass your browsing history to LinkPalette so you can search it from the launcher, and delete the entries you choose to delete there |
| `tabs` | Pass the titles and URLs of open tabs to the launcher's add menu and search, and open links in a new tab |
| `favicon` | Get website icons for the launcher from the browser's own icon store |
| `storage` | Keep the profile ID and connection status above |
| `nativeMessaging` | Connect to LinkPalette on the same PC |

## Third-Party Services

The Extension does not communicate with any third-party servers. Website icons come from the browser's built-in icon store (`chrome-extension://<id>/_favicon/`), which is a local browser API.

## Children's Privacy

The Extension does not knowingly collect any information from children under 13.

## Changes to This Policy

If this policy is updated, the new version will be posted at the same URL with an updated date.

## Contact

For questions about this privacy policy, please open an issue at:
https://github.com/hisashi-iida/Public/issues
