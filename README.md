<p align="center">
  <img src="docs/banner.png" alt="Emojify" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Emojify/releases/latest"><img src="https://img.shields.io/badge/Linux-AppImage_·_.deb_·_.rpm_·_.tar.gz-17161c?style=for-the-badge&labelColor=3b9eda&logo=linux&logoColor=white" alt="Download for Linux"></a>
  <a href="https://github.com/Amariless/Emojify/releases/latest"><img src="https://img.shields.io/badge/Windows-Installer_·_portable-17161c?style=for-the-badge&labelColor=3b9eda" alt="Download for Windows"></a>
  <a href="https://github.com/Amariless/Emojify-source"><img src="https://img.shields.io/badge/Source_code-3b9eda?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Emojify/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Emojify?label=version&color=3b9eda" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Emojify/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Emojify.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/platform-Linux_|_Windows-3d444d" alt="Linux and Windows">
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="The Emojify picker in the light theme on the smileys category and in the dark theme on animals" width="100%">
</p>

## What it is

Press <kbd>Super</kbd>+<kbd>.</kbd>, type a word, press <kbd>Enter</kbd>: the emoji appears in the window where you were typing, whether that is WhatsApp, Discord, the browser or the terminal. No copying and pasting by hand.

The chat never loses focus. While the picker is open, what you type goes to its search box and no key reaches the chat, so adding several emojis in a row never sends the message by mistake.

## Highlights

<table>
<tr>
<td width="33%"><img src="docs/03-search-heart.png" alt="Searching heart shows 62 results, dark theme"></td>
<td width="33%"><img src="docs/04-kaomoji.png" alt="The Kaomoji tab searching love"></td>
<td width="33%"><img src="docs/05-search-party-dark.png" alt="Dark theme, searching party"></td>
</tr>
<tr>
<td valign="top"><b>Search in your languages.</b> Several at once, ignoring case and accents, and forgiving typos.</td>
<td valign="top"><b>More than emojis.</b> Kaomoji, symbols, and a <i>Texts</i> tab for signatures and replies you type often.</td>
<td valign="top"><b>Your look.</b> Light, dark, automatic, or <i>System colors</i> from your desktop.</td>
</tr>
</table>

<p align="center">
  <img src="docs/02-welcome.png" alt="The welcome window: shortcut, skin tone, theme and emoji size" width="80%"><br>
  <sub>The welcome window sets the shortcut, skin tone, theme and size, and lets you try it right away.</sub>
</p>

<details>
<summary><b>Keyboard</b></summary>
<br>

| Key | Action |
|---|---|
| <kbd>Super</kbd>+<kbd>.</kbd> (<kbd>Win</kbd>+<kbd>.</kbd> on Windows) | Open or close the picker. You can change it. |
| Type | Search, no click needed |
| Arrows, <kbd>Page Up</kbd>/<kbd>Page Down</kbd> | Move through the grid, even while typing |
| <kbd>Enter</kbd> or click | Insert the emoji |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | Insert and keep the picker open (or the opposite, depending on your setting) |
| <kbd>Space</kbd> with an empty search | Choose the skin tone of the selected emoji; it is remembered for that emoji |
| <kbd>Ctrl</kbd>+<kbd>D</kbd> or right click | Add to or remove from favorites |
| <kbd>Esc</kbd> | Clear the search, then close |

</details>

<details>
<summary><b>Everything else</b></summary>

- Recent emojis first, and favorites.
- Skin tones, ZWJ sequences and flags. Emojis your font cannot draw are hidden.
- It stays running in the background, so it opens at once.
- Appears above the system tray, centered or at the mouse, and each screen remembers its own spot.
- Works offline. Once a day it looks for new emoji data.

</details>

## Works on your desktop

| Desktop | How it works |
|---|---|
| **KDE Plasma** (X11 and Wayland) | Full support. On Wayland it needs a one-time keyboard access rule; `emojify --input-access` explains what it grants before installing it. |
| **Cinnamon, XFCE, MATE, LXQt, GNOME on X11** | Works with no special access. |
| **GNOME on Wayland** | Pastes through GNOME's remote desktop permission, asked once. Until then the emoji is copied and Emojify says so. |
| **Sway, Hyprland, river** | Registers its shortcut and types through Wayland's virtual keyboard. |
| **niri, labwc, Wayfire, COSMIC** | Shows the exact lines to add to your config. |
| **Windows 10 and 11** | <kbd>Win</kbd>+<kbd>.</kbd> opens Emojify instead of the Windows emoji panel. |

<details>
<summary><b>What's new in 1.3</b></summary>
<br>

- Starts a third faster, uses less memory in the background, and the settings open three to five times faster (1.3.5).
- Emojis never go to another window that takes the focus on Windows, and the AppImage opens on more desktops (1.3.4).
- Favorites and settings survive damaged files and a full disk, and what you copy while the picker is open stays on the clipboard (1.3.3).
- The picker closes when another window takes the focus, the screen locks or the computer sleeps (1.3.3).
- The settings and welcome windows fit small screens (1.3.2).
- The packages open on distros that do not include `libxcb-shape`, such as clean installs of Debian, Ubuntu and Fedora (1.3.2).
- Works outside KDE: Cinnamon, XFCE, MATE, LXQt, GNOME, Sway, Hyprland and more.
- New AppImage, `.deb` and `.rpm` packages next to the `.tar.gz`. The AppImage does not need `libfuse2`.
- *Update now* in *Settings → About* installs a new version in place, after checking its SHA-256.
- Runs on older systems: Debian 11, Ubuntu 20.04, RHEL 8, openSUSE Leap 15 and newer.
- The *System colors* theme, and new installs start on *Automatic*.
- Search is about twice as fast while you type.
- Pasting works with Dvorak, Bépo, Colemak and other layouts.
- Fixed blank emojis on Fedora and other distros with the newer Noto Color Emoji font.

</details>

## Download

Open the [latest release](https://github.com/Amariless/Emojify/releases/latest) and pick the file for your system:

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Ubuntu, Debian, Linux Mint** | `emojify_1.3.5_amd64.deb` | `sudo apt install ./emojify_1.3.5_amd64.deb` |
| **Fedora, openSUSE** | `emojify-1.3.5-1.x86_64.rpm` | `sudo dnf install ./emojify-1.3.5-1.x86_64.rpm` or `sudo zypper install --allow-unsigned-rpm ./emojify-1.3.5-1.x86_64.rpm` |
| **Any Linux** | `Emojify-1.3.5-x86_64.AppImage` | Make it executable (`chmod +x`) and open it. It adds itself to the app menu on first run. |
| **Any Linux, installed for your user** | `emojify-1.3.5-linux.tar.gz` | Extract it and run `./install.sh`. `./uninstall.sh` removes it. |
| **Windows 10 or 11** | the `windows-setup.exe` installer, or the portable `.zip` | Run the installer. It installs for your user only, needs no administrator rights and stays in the system tray. |

</div>

Every file has a `.sha256` next to it so you can check it.

**Updates:** *Settings → About → Update now* installs the new version in place: the AppImage replaces itself, `.deb` and `.rpm` go through your package tool, and the `.tar.gz` runs its installer again.

There is no macOS version.

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
<td align="center"><img src="docs/languages/it.png" width="40" alt="Italian"><br><sub>Italiano</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Emojify/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-3b9eda?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Emojify/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-3b9eda?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Emojify/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-3b9eda?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Emojify-source](https://github.com/Amariless/Emojify-source)**, under the MIT license: you can use it, change it and share it, as long as you keep the credit.

Some parts keep their own terms, listed in [THIRD-PARTY-NOTICES.md](https://github.com/Amariless/Emojify-source/blob/main/THIRD-PARTY-NOTICES.md). **The app icon is not MIT:** it is by Sofyan Rofiq on [Flaticon](https://www.flaticon.com/authors/sofyan-rofiq) and is used under the Flaticon license, so it cannot be reused under the MIT license. The emoji data comes from Emojibase and Unicode CLDR, and the emoji fonts are Noto Color Emoji (Linux) and Twemoji (Windows).

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
