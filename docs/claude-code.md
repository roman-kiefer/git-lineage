# Git Lineage in Claude Code

The same graph as in VS Code, shown in the built-in browser pane of Claude Code. A small local server takes the place of VS Code; the interface and the Git logic are the same.

## Install

```
/plugin marketplace add roman-kiefer/git-lineage
/plugin install git-lineage@git-lineage
```

Requires Node.js 18 or later on your computer (`node` on the PATH). Nothing else is installed: the plugin brings the server as one prebuilt file.

## Open the graph

Ask Claude to show the git graph (for example "show me the git graph"), or run:

```
/git-lineage:lineage-start [folder or name]
```

Claude starts the server for the current folder (or the folder you name: a path, or the name of a repository folder below the current one, as in `/git-lineage:lineage-start my-api`) and opens it in the browser pane. If the folder holds several repositories, Claude asks which one. The server shows the repository of that folder; in a worktree it shows that worktree, with all other worktrees of the repository in the toolbar.

Running it again for the same repository opens the graph again instead of starting a second server. Several repositories or worktrees can be open at the same time; each gets its own server and port.

## Close the graph

```
/git-lineage:lineage-stop [folder or name]
```

Claude closes the graph's tab in the browser pane and stops the server. Without a folder or name it stops all servers this session started; with one, only the server for that repository. Otherwise the server runs in the background until the session ends.

## Open the folder in VS Code

```
/git-lineage:lineage-open-vscode
```

Claude opens the current working directory of the session (the repository or worktree it is working in) in VS Code, with `code "<folder>"`. This needs the `code` command on the PATH, but not the server.

### Settings

The settings of the VS Code extension apply with their defaults. The gear in the toolbar opens a dialog with all of them; it applies the changes right away and saves them in `~/.git-lineage/settings.json` for the next start. A value can also be set for one start only: ask Claude when opening the graph, for example "open the git graph with ISO dates". Claude passes it to the server as `--set dateFormat=iso` (the setting name without the `gitLineage.` prefix); it wins over the saved value. Available: `pageSize`, `showRemoteBranches`, `showForkRemotes`, `showOtherRefs`, `autoRefresh`, `confirmDetachedCheckout`, `gitTimeoutSeconds`, `dateFormat`, `authorDisplay`, `avatarSource`; see the [README](../README.md#settings).

## What works only in VS Code

- "Show in Terminal" and "Open Worktree in New Window": the status line says so in the browser pane.

Diff (click the file name) and Open (the icon next to it) for changed files work in the browser pane too, in a read-only view of the page itself: Diff shows the changed lines with a few lines around them (a click on "⋯ unchanged lines" shows the rest), Open shows the whole file. Files larger than 2 MB and binary files are not shown. No editor or other program is started.

Everything else works the same: checkout, branches, tags, merge, rebase (also interactive), cherry-pick, revert, reset, stashes, worktrees, with the same confirmation forms. Changes to HEAD, refs and the index show up at once; the working tree is checked every 3 seconds, other worktrees every 10 seconds.

## Security

The server is reachable only from your computer and runs only while it is started. It makes no outgoing connections of its own; Git does, for the remote actions you trigger (push or delete a tag or branch on a remote, the live check whether a tag or branch exists there).

- It listens on `127.0.0.1` only.
- The `Host` header must be `127.0.0.1:<port>` or `localhost:<port>` (protection against DNS rebinding).
- Every start creates a random token (32 bytes). The printed URL supplies it to the start page (`?token=...`). The page keeps the token in memory and sends it only to its own server, in the event stream URL and the authorization header for messages. The server sets no session cookie and sends a `no-referrer` policy with the page.
- Messages are accepted only as POST with `Content-Type: application/json` and the server's own `Origin`; there are no CORS headers, so other web pages can neither read data nor trigger actions.
- Git runs without a shell and never asks for passwords (credential helpers such as Git Credential Manager still work). Names are checked by Git (`git check-ref-format`), and every action that changes the repository, except a plain branch checkout, asks first in the page.
- Other pages can neither embed the graph (`frame-ancestors 'none'`) nor keep a reference to a window they opened with it (`Cross-Origin-Opener-Policy: same-origin`); the page only accepts messages from its own server connection.
- The page icon, scripts and stylesheets are served without the token. They contain no repository data. The working-tree file viewer resolves links and restricts reads to the selected worktree.

`--no-require-token` lets the start page provide the token without `?token=...`. Use this only for setups that require the plain URL, since it lets any program on the computer open the graph.
