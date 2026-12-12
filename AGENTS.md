# Edge Icon-Only Favorites standing instructions

## Standing release rules

Follow the [shared release standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md#standing-release-rules) for every release. Where this app ships on Windows, build, validate, sign as required, publish, and verify its Windows release before starting the related README, tour, screenshots, or demo. Required release metadata stays in the release path. For apps without a Windows deliverable, ship the primary deliverable first.

Reduce runner wait, reuse only matching verified results, cache pinned dependencies and compiler outputs where safe, and run independent work in parallel. Aim for 5–8 minutes from release start to verified publication where feasible, without skipping required tests, signing, or platform checks.

Read first: this file, then [docs/REPOSITORY_STANDARDS.md](docs/REPOSITORY_STANDARDS.md) (the shared TechSavage1989 repository standard, identical in every app repo; change it everywhere or nowhere). Where they differ, this file wins.

## What this is
Edge Icon-Only Favorites sets every bookmark directly on a Microsoft Edge profile's favorites bar to Edge's own "Show icon only" (the `show_icon` flag in the profile's `Bookmarks` file), or back to names, for one or all profiles. It backs up the Bookmarks file first. Windows 10/11, .NET Framework 4.8, one portable signed `EdgeIconOnlyFavorites.exe`.

## Layout
- `src/Program.cs` the whole program (WinForms): profile discovery from `%LOCALAPPDATA%\Microsoft\Edge\User Data` (names from `Local State`), the Bookmarks rewrite, closing and reopening Edge, and the main window.
- `.github/workflows/release.yml` builds, signs (Azure Artifact Signing) and publishes.
- `docs/` the shared standard and `docs/images/logo.png` (converted from `src/app.ico`).

## Build
- `dotnet build src/EdgeIconOnly.csproj -c Release` (or `src\build.bat` on Windows).
- Release: Actions > Release > Run workflow with a version such as `1.0.1`. Assets are `EdgeIconOnlyFavorites.exe` and `SHA256SUMS`; don't rename them.

## Rules
- Always back up the Bookmarks file (to `%LOCALAPPDATA%\EdgeIconOnlyFavorites\Backups`) before writing it, and drop the `checksum` field when rewriting (Edge recalculates it).
- Only bookmarks directly on the bar change; folders and their contents are left alone.
- Edge must be closed before writing, because it rewrites Bookmarks when it exits. Ask before closing it, and ask again before forcing it.
- Docs-only changes don't bump the version or publish anything.

## Cloud agent handoffs

For Claude Code and Codex Cloud, follow the [shared handoff standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md). Record approved project scope in the issue or draft PR before editing. Push small, reviewed checkpoints during the work and before long builds; include actual test results, blockers, and the next step. Have one writer per task branch, and preserve this repository’s existing release rules. The GitHub checkpoint captures pushed work only.
