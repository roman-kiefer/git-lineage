# Changelog

All notable changes to Git Lineage are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [Semantic Versioning](https://semver.org/).

## [0.3.2] - 2026-12-22

### Security

- Updated the transitive Vite development dependency from 8.3.6 to 8.4.4 to address [CVE-2026-140097](https://github.com/advisories/GHSA-p4f5-76q4-ffq7).

## [0.3.1] - 2026-12-09

### Security

- The standalone server uses explicit tokens for browser requests, handles invalid request URLs, and confines working-tree file reads to the selected worktree.

### Fixed

- The uncommitted changes line no longer uses lanes that start further down the graph.

## [0.3.0] - 2026-11-18

### Added

- Gear in the toolbar: opens the settings. VS Code shows its settings filtered to Git Lineage; the Claude Code browser pane a dialog of its own that applies the changes right away and keeps them for the next start (`~/.git-lineage/settings.json`; `--set` still wins for one start).
- **Other refs** checkbox: shows the commits of refs outside branches, remote branches and tags, e.g. the snapshots tools such as Codex keep under `refs/codex/`, with a chip for each (long hashes shortened, full name on hover). It only appears when the repository has such refs. Initial value: setting `gitLineage.showOtherRefs` (default: hidden).
- Setting `gitLineage.authorDisplay`: the author column shows the name (default), avatar and name, or the avatar only (name on hover, narrow column). Avatars show the author's initials on a color of their own. The rows keep their height.
- Setting `gitLineage.avatarSource`: `github` shows the authors' GitHub pictures instead of their initials (for repositories on github.com; initials when there is no picture). It asks GitHub once per author; VS Code uses your GitHub sign-in if there is one, the Claude Code plugin `GITHUB_TOKEN`/`GH_TOKEN` or else the GitHub CLI's sign-in (`gh auth token`). Default `initials`: nothing is sent anywhere.

### Changed

- The graph follows only branches, remote branches, tags and HEAD. Before, internal refs of other tools (e.g. `refs/codex/snapshots/…`) added lanes without any branch name.

## [0.2.0] - 2026-11-17

### Added

- **Forks** checkbox next to **Remotes**: hides the branches of forks, i.e. remotes besides `origin` (without `origin`: besides the remote most local branches track), in the graph and in the branch list. It only appears when the repository has such remotes; the tooltip names them. Initial value: setting `gitLineage.showForkRemotes` (default: shown).

### Fixed

- With **Remotes** unchecked, remote branches still showed up on the commits of local branches (`origin/…`, `origin/HEAD`, the `origin` part of a branch chip) together with the ahead/behind and `gone` badges. Now no remote is shown anywhere.

## [0.1.2] - 2026-11-10

### Added

- Browser pane (Claude Code plugin): Diff and Open in the commit details now work there too, in a read-only view in the page (changed lines with context, or the whole file).
- Claude Code plugin: `/git-lineage:lineage-stop` closes the graph's tab in the browser pane and stops its server; `/git-lineage:lineage-open-vscode` opens the session's current folder in VS Code.

### Changed

- Claude Code plugin: `/git-lineage:git-graph` is now `/git-lineage:lineage-start`. Running it again for the same repository reopens the graph instead of starting a second server.
- Changed files in the commit details: a click on the file name shows the Diff, the icon next to it opens the file (deleted files have none). Each file shows its added and removed lines, e.g. `(+13 | -9)`, also for uncommitted changes; the name is colored by its status. Renamed files are listed under their new name.
- The checked-out branch is easier to spot: its chip shows the name larger and in bold (on a detached HEAD, the HEAD chip).

### Fixed

- VS Code: Diff and Open in the commit details failed with "The editor could not be opened" (on Windows, and for repositories VS Code's Git extension had not opened). The file contents now come from `git show`.
- Diff on a commit now shows that commit's changes (first parent against the commit) instead of comparing the commit with the working tree.

## [0.1.1] - 2026-11-10

### Security

- Local server (Claude Code plugin): the start page now requires the token from the printed URL by default, so other programs and user accounts on the same computer cannot open the graph. `--no-require-token` restores the old behavior.
- Local server: a malformed token (non-ASCII characters) no longer stops the server.
- Local server: other pages can no longer embed the graph or post messages into a window they opened with it.
- Interactive rebase: commit messages with control characters can no longer add lines to the rebase todo list.

## [0.1.0] - 2026-11-09

First public preview, for VS Code and as a Claude Code plugin.

### Added

- Graph view of the Git history in an editor tab (command **Open Git Lineage**, status bar entry), and the same view in the Claude Code browser pane through the plugin (`/git-lineage:git-graph`).
- Own lane layout: branches and merges as curves, lanes move left into freed columns, lane colors stay stable while loading more. Commits load page by page; the graph column scrolls sideways when lanes do not fit.
- Ref chips for local and remote branches, tags, HEAD and stashes; ahead/behind badge for local branches with an upstream.
- "Uncommitted Changes" row with the changed files of the working tree.
- Commit details with changed files, Diff and Open (VS Code), copy hash and message.
- Hover over a commit dot: branches and tags that contain the commit, and whether HEAD does.
- Worktrees: picker in the toolbar, markers on chips and in the graph, a changes row for every other worktree with changes, and worktree actions in the context menu.
- Context menu with forms: tag, branch, worktree, checkout (with fast-forward when the local branch lags behind the remote branch), cherry-pick, revert, merge, rebase, reset, delete branch or remote branch, push and delete tags (with live info whether the tag is on origin), apply, pop and drop stashes.
- Interactive rebase view: reorder, pick, reword, edit, squash, fixup and drop, without a text editor.
- Banner for stopped merges, cherry-picks, reverts and rebases with the conflicted files and Continue, Skip and Abort.
- Search in the loaded commits, branch filter, remote branches on/off, repository picker, automatic refresh, full keyboard control.
- Settings: page size, remote branches, automatic refresh, detached checkout confirmation, git timeout, date format.
