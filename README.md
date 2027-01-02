# LinkHaven

A calm glass dashboard for your browser: links, bookmarks, notes, to-dos, downloads and focus sounds in one place. It opens from the toolbar icon and, if you like, in every new tab.

**Made by [Jeet Ghosh](https://github.com/Jeet-222)**

![LinkHaven home screen](docs/screenshot.jpg)

<sub>All pictures on this page show sample data. Site names and icons belong to their owners, who are not connected with LinkHaven.</sub>

**[Download the newest version](https://github.com/Jeet-222/linkhaven/releases/latest)** · [Install](#install) · [Update](#update) · [Privacy](#privacy)

## The Home screen

| Card | What you can do |
| --- | --- |
| **Search** | Search your links and the web in one box, or type an address. Press `Ctrl K` or `/` to jump to it. |
| **Bookmarks bar** | Your browser's own bookmarks bar, folders included. It follows every change you make in the browser. |
| **Workspaces** | The coloured buttons at the top. One click opens all the pages of a project. |
| **My Links** | Choose which links show here, or let it show the newest ones. |
| **Quick Access** | Large icons for the sites you open most. The one you opened last comes first. You can also drag them. |
| **To Do** | Add tasks, tick them off and see your progress. |
| **Notes** | A stack of cards. Flip through with the arrows, the mouse wheel or the arrow keys. |
| **Downloads** | Your latest files. Click one to open it, or show it in its folder. |
| **Recently Closed** | Bring back a tab you closed by accident. |
| **Extensions** | Switch your other extensions on and off without leaving the page. |
| **Focus** | Calm sounds, or your own music. |
| **Weather** | The weather in the city you choose. |

### Day and night

Switch with the sun button at the top right, or let it follow the clock.

![Home screen at night](docs/night.jpg)

## Every section

The bar on the left opens these.

### Pinned

Everything in Quick Access, with a filter box. Press the star to unpin a link.

![Pinned links](docs/pinned.jpg)

### Recently closed

Click a tab to open it again, or press **+** to save it to your links.

![Recently closed tabs](docs/recent.jpg)

### All links

Every link you saved, sorted into your own categories such as Work, Learning or Design. Filter by name, edit, or star a link to pin it. You can also import all your browser bookmarks at once from Settings.

![All links with categories](docs/links.jpg)

### Workspaces

Put the pages of one project together and press **Open all**. They open as a named, coloured tab group. **Save open tabs** turns the tabs you have open now into a workspace.

![Workspaces](docs/workspaces.jpg)

### Downloads

A longer list of your files with size and time. Open a file, or show it in its folder.

![Downloads](docs/downloads.jpg)

### Notes

All your notes side by side. Click one to edit or delete it.

![Notes](docs/notes.jpg)

### Extensions

See every installed extension, find one by name, switch it on or off, open its options, or remove it.

![Extensions](docs/extensions.jpg)

## More you can do

### Choose links straight from your bookmarks

Press **Edit** on Quick Access or My Links and tick what you want. Your saved links and your browser bookmarks are in the same list.

<img src="docs/choose.jpg" width="440" alt="Choosing links for Quick Access">

### Play sounds or your own music

- **Sounds:** soft rain, lake waves and mountain wind. They are made on your computer, so they work offline.
- **Music:** choose a folder and it starts playing, with shuffle and a playlist. MP3, M4A, FLAC, OGG and WAV work.
- It keeps playing when you close the tab, and any LinkHaven tab can pause it.

<img src="docs/focus.jpg" width="190" alt="Focus card playing from a folder"> <img src="docs/music.jpg" width="440" alt="Playlist">

### Make it yours

Set your name, theme, city and background picture. Choose what shows on Home, turn animations off, or turn LinkHaven off for new tabs. Your data is backed up to `Downloads/LinkHaven` every week, and the newest five backups are kept. Notes, to-dos, links and workspaces are in the backup; music and the background picture are not.

<img src="docs/settings.jpg" width="440" alt="Settings">

### Save pages from anywhere

Right-click a page or a link and choose **Save this page to LinkHaven** or **Save this link to LinkHaven**, or use the keyboard.

| Keys | What they do |
| --- | --- |
| `Alt Shift L` | Open LinkHaven |
| `Alt Shift S` | Save the page you are on |
| `Ctrl K` or `/` | Search |

If a shortcut does nothing, another extension may be using it. Change it at `chrome://extensions/shortcuts`.

## Install

It works in Chrome and Brave, version 116 or later. Other Chromium browsers may work but are untested.

1. Open [Releases](https://github.com/Jeet-222/linkhaven/releases/latest), download the newest `LinkHaven-x.y.z.zip`, and unzip it somewhere permanent.
2. Open `chrome://extensions` (`brave://extensions` in Brave) and turn on **Developer mode**.
3. Press **Load unpacked** and choose the unzipped `LinkHaven` folder.
4. Open a new tab. Keep the folder: the extension runs from it.

A site shows its real icon once you have visited it in this browser. Until then you see its first letter.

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

© 2026-2027 Jeet Ghosh
