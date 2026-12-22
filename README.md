# KeyDrop Helper: Depositor Giveaways Sorter

A Chrome extension for KeyDrop users that groups the depositor giveaways list by creator, puts the soonest-ending giveaways first in each group, and clicks "Load more" for you.

[![GitHub stars](https://img.shields.io/github/stars/kubaam/keydrop-giveaways-sorter)](https://github.com/kubaam/keydrop-giveaways-sorter/stargazers)
[![Extension version](https://img.shields.io/github/manifest-json/v/kubaam/keydrop-giveaways-sorter)](manifest.json)
[![Last commit](https://img.shields.io/github/last-commit/kubaam/keydrop-giveaways-sorter)](https://github.com/kubaam/keydrop-giveaways-sorter/commits/main)

<p align="center">
  <img src="gui.png" alt="KeyDrop Helper popup with auto Load more and sort toggles, live card and user counts, and Load once and Sort now buttons" width="315">
</p>

> [!WARNING]
> Unofficial extension. Not affiliated with, endorsed by, or supported by KeyDrop, Valve or Steam.
> It automates clicks, which may break KeyDrop's Terms of Service and could lead to rate limits or action against your account. Read their terms first and use it at your own risk, without warranty. 18+ only. Skin gambling can be addictive; if it stops being fun, stop.

## Quick start

1. Download the zip from the [latest release](https://github.com/kubaam/keydrop-giveaways-sorter/releases/latest) and extract it, or clone the code:

   ```
   git clone https://github.com/kubaam/keydrop-giveaways-sorter.git
   ```

2. Open `chrome://extensions` (`edge://extensions` in Edge, `brave://extensions` in Brave) and turn on **Developer mode**.
3. Click **Load unpacked** and select the `keydrop-giveaways-sorter` folder, the one containing `manifest.json`.
4. Open the depositor giveaways list on `key-drop.com` or `keydrop.com` with the site in English, then click the extension icon and turn on the toggles.

There is no build step and nothing to install besides the extension.

## Features

- Groups cards by creator and re-sorts as new cards load.
- Clicks "Load more" repeatedly, waiting 1 second after each click.
- Shows live counts in the popup: cards, users, and the most frequent creator.
- Backs off for 5 seconds when KeyDrop shows "Something went wrong", and clicks the page's own "Try again" button.
- Pauses sorting and loading while the tab is hidden.
- Works in tabs that were already open when you installed it: opening the popup injects the script if needed.

## Usage

| Control | Default | What it does |
| --- | --- | --- |
| **Auto "Load more"** | Off | Keeps clicking the button while it is on the page. |
| **Sort by frequency + value** | Off | Sorts now and after every list change. |
| **Load once** | - | Clicks "Load more" one time. |
| **Sort now** | - | Sorts the loaded cards one time. |

The controls work only when the active tab is a KeyDrop page. Both toggles are remembered across browser restarts.

## Sort order

Cards are grouped by creator code (`CODE:XXXXX`). Cards without a code are grouped by user ID, then by username.

| Level | Order |
| --- | --- |
| Groups | Most giveaways first, then the highest single Total Value, then the group key A to Z |
| Cards inside a group | Least time left first, then the highest Total Value |

The popup text still describes an older order (username, then value). The table above matches the current code.

## Permissions

| Permission in `manifest.json` | Why it is there |
| --- | --- |
| `storage` | Remember the toggles in `chrome.storage.local`. |
| `tabs` | Read the active tab's address in the popup to check that it is a KeyDrop page. |
| `scripting` | Inject `content.js` into a KeyDrop tab that was opened before the extension was installed. |
| `activeTab` | Access to the current tab when you click the icon. The KeyDrop site access below already covers this. |
| `key-drop.com`, `keydrop.com` and subdomains | Run the content script that reads and reorders the cards. |

## Privacy

- Only settings are stored, in `chrome.storage.local`. Card data and stats stay in memory.
- The extension's code makes no network requests of its own. Clicking "Load more" makes the KeyDrop page load more cards, as a manual click would.
- There is no analytics code and no remote script.

## How it works

`content.js` runs on KeyDrop pages and reads each card's creator, time left and Total Value from the page. It moves only the cards that are out of place. A `MutationObserver` watches the list and triggers a new sort when cards change. `popup.js` sends commands to the page and shows the stats.

## Limits and known issues

- English site only: it looks for text such as "Load more", "Total value", "hr" and "min".
- It sorts only the cards already loaded on the page.
- It depends on KeyDrop's page structure, so a site redesign can break it.
- It does not join giveaways.

## Troubleshooting

**The popup says "Open key-drop.com to enable controls."**
The active tab is not a KeyDrop page. Switch to one and reopen the popup.

**The popup says "Reload the KeyDrop tab to activate."**
The page script is not responding. Reload the tab.

**Auto "Load more" does nothing.**
Check that the site is in English and that the tab is visible. After a site error it waits 5 seconds before trying again.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)
