# LinkHaven

A calm glass dashboard for your browser: links, bookmarks, notes, to-dos, downloads and focus sounds in one place. It opens from the toolbar icon and, if you like, in every new tab.

![LinkHaven home screen](docs/screenshot.jpg)

## What it does

- **Quick Access and My Links**: pick from your browser bookmarks, and drag to reorder.
- **Workspaces**: open all the pages of a project as one tab group, or save the tabs you have open.
- **Notes and to-dos**: notes sit in a stack you can flip through.
- **Focus**: built-in rain, waves and wind, or your own music folder. It keeps playing when you close the tab.
- **Extensions**: switch your installed extensions on and off.
- **Downloads and recently closed tabs**, search, weather, day and night themes, and your own background picture.
- **Weekly backup** to `Downloads/LinkHaven`.

## Install

It works in Chrome and Brave, version 116 or later. Other Chromium browsers may work but are untested.

1. Open **Releases** on this page, download the newest `LinkHaven-x.y.z.zip`, and unzip it somewhere permanent.
2. Open `chrome://extensions` (`brave://extensions` in Brave) and turn on **Developer mode**.
3. Press **Load unpacked** and choose the unzipped `LinkHaven` folder.

## Update

Browsers do not update an extension loaded this way by themselves.

1. Download the new ZIP from **Releases** and copy its files over the old ones, **in the same folder**.
2. Press reload (↻) on LinkHaven in `chrome://extensions`.

Your links and notes stay. Do not press **Remove** to update: that deletes your data. Make a backup in Settings first if you are unsure.

## Privacy

There is no account, no tracking and no server. Your data stays in the browser on your computer. The extension contacts the internet by itself only for the weather, and only after you choose a city: the city name and its rounded position go to [Open-Meteo](https://open-meteo.com/). Music you choose is copied into the browser's own storage and is never uploaded.

| Permission | Used for |
| --- | --- |
| `storage`, `unlimitedStorage` | Your links, notes, background picture and music |
| `bookmarks` | The bookmarks bar and the link pickers |
| `tabs`, `tabGroups`, `sessions` | Workspaces and recently closed tabs |
| `downloads`, `downloads.open` | The download list and the weekly backup |
| `management` | Switching extensions on and off |
| `favicon`, `search`, `contextMenus` | Site icons, web search, and "Save to LinkHaven" on right-click |
| `alarms`, `offscreen` | The weekly backup, and sound that outlives a tab |

## What changed

See [CHANGELOG.md](CHANGELOG.md).

## License

Free to use, at home or at work. Selling LinkHaven, or sharing changed versions of it, is not allowed. See [LICENSE](LICENSE). This page offers the finished extension; it is not an open-source project.
