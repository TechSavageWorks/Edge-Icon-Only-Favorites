<p align="center">
  <img src="docs/images/logo.png" width="112" alt="Edge Icon-Only Favorites logo: a gold star above a bar of small square icons on a dark tile">
</p>

<h1 align="center">Edge Icon-Only Favorites</h1>

<p align="center"><b>Set every bookmark on a Microsoft Edge favorites bar to "Show icon only", or back to names, for one profile or all of them at once.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/Edge-Icon-Only-Favorites/releases/latest"><img src="https://img.shields.io/github/v/release/TechSavageWorks/Edge-Icon-Only-Favorites?label=latest&color=1765c5" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b1f43" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/.NET%20Framework-4.8-0b1f43" alt=".NET Framework 4.8">
  <img src="https://img.shields.io/badge/code-signed-08b9f2" alt="Code-signed">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

## Features

Edge Icon-Only Favorites is for anyone who wants a compact, icon-only favorites bar in Edge without right-clicking every bookmark and picking "Show icon only" one at a time.

<table>
  <tr>
    <td width="33%" valign="top"><h3>⭐ Icons only</h3>Turns on Edge's own "Show icon only" for every bookmark on the bar in one click.</td>
    <td width="33%" valign="top"><h3>🔤 Back to names</h3><b>Show names</b> puts the names back just as quickly.</td>
    <td width="33%" valign="top"><h3>👥 Every profile</h3>Lists all your Edge profiles; tick the ones to change.</td>
  </tr>
  <tr>
    <td valign="top"><h3>💾 Backs up first</h3>Saves a copy of the profile's bookmarks before changing anything.</td>
    <td valign="top"><h3>🔁 Handles Edge for you</h3>Closes Edge (after asking) so the change sticks, then reopens it.</td>
    <td valign="top"><h3>📦 Portable and signed</h3>One signed <code>EdgeIconOnlyFavorites.exe</code>, no installer, no admin rights.</td>
  </tr>
</table>

### What it changes

- **Only the bar itself:** bookmarks sitting directly on the favorites bar are changed; folders and their contents are left alone.
- **Edge's own setting:** it sets the same "Show icon only" option you'd get by right-clicking a favorite in Edge, so you can still change single bookmarks in Edge afterwards.
- **Nothing when nothing needs it:** a profile that already matches is reported as "nothing to change" and isn't rewritten or backed up.

### The profile list

- **Profile, Account and Folder:** each profile's name and signed-in account as Edge shows them, and its folder under `User Data`.
- **On bar and Icon only:** how many bookmarks are on the bar and how many already show only their icon.
- **Ticked for you:** profiles with bookmarks on the bar start ticked. A profile whose bookmarks can't be read shows "error", with the reason as a tooltip, and is skipped.

## Download

<p>
  <a href="https://github.com/TechSavageWorks/Edge-Icon-Only-Favorites/releases/latest"><b>⬇️ Get the latest release</b></a> · <a href="https://github.com/TechSavageWorks/Edge-Icon-Only-Favorites/releases">All releases</a>
</p>

| File | What it is |
| --- | --- |
| `EdgeIconOnlyFavorites.exe` | The program. Portable: put it anywhere and run it. Signed with Azure Artifact Signing. |
| `SHA256SUMS` | Hash of the program. |

## Requirements

- Windows 10 or 11.
- .NET Framework 4.8 (built into current Windows 10 and Windows 11).
- Microsoft Edge, with its profiles in the usual place (`%LOCALAPPDATA%\Microsoft\Edge\User Data`).

## Getting started

1. Download `EdgeIconOnlyFavorites.exe` and run it. It lists your Edge profiles.
2. Tick the profiles you want to change.
3. Click **Icons only**. If Edge is open, confirm that it may be closed.
4. If Edge was open it reopens with icon-only favorites, and a summary shows what changed and where the backups are.

## How to use

- **Icon-only bar:** tick profiles and click **Icons only**.
- **Names back:** tick profiles and click **Show names**.
- **Leave Edge closed afterwards:** untick **Reopen Edge when finished** before you click.
- **See the current state:** click **Refresh** to re-read every profile's counts.
- **Get a backup back:** click **Open backups** to open the backup folder.

<details>
<summary><b>What happens when Edge is open</b></summary>

Edge rewrites its bookmarks file when it exits, so the change only sticks with Edge closed. When you click **Icons only** or **Show names** with Edge running, the app asks first, then closes Edge's windows politely. If Edge doesn't close within about 15 seconds (for example a "Close all tabs?" prompt is showing), it asks whether to force Edge to close; say no and nothing is changed. Your tabs come back when Edge reopens if Edge is set to continue where you left off.
</details>

<details>
<summary><b>Restoring a backup by hand</b></summary>

Each backup is a copy of a profile's `Bookmarks` file named `<profile folder>-Bookmarks-<yyyyMMdd-HHmmss>`, for example `Default-Bookmarks-20261206-101500`. To restore one, close Edge, copy the backup over `%LOCALAPPDATA%\Microsoft\Edge\User Data\<profile folder>\Bookmarks`, and start Edge again.
</details>

## Updates and settings

Edge Icon-Only Favorites doesn't check for updates or update itself, and keeps no settings. To update, download the new `EdgeIconOnlyFavorites.exe` from the latest release and use it instead of the old one.

| What | Where |
| --- | --- |
| Backups of each Bookmarks file it changed | `%LOCALAPPDATA%\EdgeIconOnlyFavorites\Backups` |
| Edge profiles it reads and changes | `%LOCALAPPDATA%\Microsoft\Edge\User Data\<profile>\Bookmarks` |

## Troubleshooting

- **"No Edge profiles found":** Edge's data isn't in `%LOCALAPPDATA%\Microsoft\Edge\User Data` for this Windows user. Run the app as the same user who uses Edge.
- **"Edge is still running. Nothing was changed.":** Edge didn't close, usually because of a prompt you declined to force. Close Edge yourself and try again.
- **A profile shows "error":** its bookmarks file couldn't be read; point at the row to see why. The other profiles still work.
- **Some favorites still show names:** they're inside a folder on the bar. Only bookmarks directly on the bar are changed.

## Development

Read [AGENTS.md](AGENTS.md) first. The repository standard is in [docs/REPOSITORY_STANDARDS.md](docs/REPOSITORY_STANDARDS.md).

Install the .NET SDK (`winget install Microsoft.DotNet.SDK.8`), then build:

```bat
src\build.bat
```

or

```bash
dotnet build src/EdgeIconOnly.csproj -c Release
```

**Release:** in GitHub, **Actions → Release → Run workflow**, and enter a version such as `1.0.1`. The workflow builds, signs and publishes `EdgeIconOnlyFavorites.exe` and `SHA256SUMS`.
