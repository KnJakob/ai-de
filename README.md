# AI-DE

A lightweight, **read-only** desktop app for reviewing code written by AI coding agents.
Watch an agent's changes land live, walk through GitHub pull requests, and dig into Git
history, all without an editor in the way.

![Live diff](docs/screenshots/01-live-diff.png)

> AI-DE is deliberately *not* an editor or an IDE replacement. The name plays on "AI" + "IDE",
> but the job is viewing, not editing.

## Features

### Live diff
Follows the working tree while an agent writes. Changed files are grouped by folder with
added/removed counts, and you can pin private notes to any line. Notes are stored locally and
never posted.

### Pull requests
Lists every open PR on the repo's GitHub remote and flags the one for your current branch.
Sign in once with GitHub Device Flow.

| PR list | Conversation |
| --- | --- |
| ![PR list](docs/screenshots/02-pr-list.png) | ![PR conversation](docs/screenshots/03-pr-conversation.png) |

| Files changed | Checks |
| --- | --- |
| ![PR files changed](docs/screenshots/04-pr-files-changed.png) | ![PR checks](docs/screenshots/05-pr-checks.png) |

### History
Commit log for the open repo, with a blame panel next to it (blame still shows placeholder
data, see [`TODO.md`](TODO.md)).

![History](docs/screenshots/06-history.png)

### Keyboard-first
Vim-inspired navigation: `j`/`k` for files, `]`/`[` for hunks, `d`/`u` to scroll, `/` with
`n`/`N` to search the current diff. `Ctrl+/` (`⌘/` on macOS) opens the full shortcut sheet.

| Shortcut sheet | Search in diff |
| --- | --- |
| ![Shortcuts](docs/screenshots/07-shortcuts.png) | ![Search](docs/screenshots/08-search.png) |

## Stack

[Tauri 2](https://tauri.app) + SvelteKit + TypeScript + Tailwind. All Git, GitHub and filesystem
logic lives in Rust (`git2`, `octocrab`, `notify`); the Svelte frontend only renders structured
JSON. Details are in [`docs/stack.md`](docs/stack.md).

Platforms: macOS and Linux.

## Development

```sh
pnpm install
pnpm tauri dev
```

To use the Pull requests view, sign in to GitHub from inside the app. The token is written to a
gitignored `.env` in the project root (see `.env.example`).
