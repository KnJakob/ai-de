# AI-DE

**A read-only desktop app for reviewing code written by AI coding agents.**

![AI-DE live diff view](docs/screenshots/live-diff.png)

## What it is

Coding agents like Claude Code produce a lot of code quickly, and most of a developer's time
shifts from *writing* to *reviewing*. Editors and IDEs are built for the opposite job:
they surround the diff with tooling for typing, refactoring and running code. AI-DE is a
dedicated review surface instead. It shows what an agent changed, while it changes it, and
keeps everything else out of the way.

The name plays on "AI" + "IDE", but the principle is the opposite of an IDE: **AI-DE never
edits code.** No inline edits, no quick fixes. You read, you take notes, you decide.

## What it does

- **Live diff:** follows an agent's working directory and shows the diff against `HEAD` as
  it grows, file by file and hunk by hunk.
- **Pull requests:** lists the open PRs on the repo's GitHub remote, flags the one for your
  current branch, and shows its description, discussion, inline review comments, changed
  files, commits and CI checks.
- **History:** commit log of the open repository, with blame next to it.
- **Private notes:** pin a note to any line of a diff. Notes stay on your machine and are
  never posted anywhere, kept separate from GitHub comments.
- **Keyboard-first:** vim-inspired navigation (`j`/`k` files, `]`/`[` hunks, `/` search,
  `Ctrl+/` / `⌘/` for the full sheet). The shortcut sheet is generated from the same command
  table the key handler uses, so it can't drift out of date.

| Reviewing a pull request | Keyboard shortcuts |
| --- | --- |
| ![Pull request review](docs/screenshots/pr-review.png) | ![Shortcut sheet](docs/screenshots/shortcuts.png) |

## Stack

AI-DE is a [Tauri 2](https://tauri.app) app: a Rust backend plus a web frontend rendered in
the system's native webview. That keeps the binary small and the memory footprint low compared
to Electron, which matters for a tool that sits open next to an agent all day.

The architecture rule is strict: **Rust does all the work, Svelte only renders.** Every Tauri
command returns fully structured JSON (files, hunks, lines with added/removed/context, comments,
check runs). The frontend never parses Git output or computes a diff.

### Backend: Rust (`src-tauri/`)

| Crate | Used for |
| --- | --- |
| [`git2`](https://crates.io/crates/git2) | libgit2 bindings: workdir-vs-HEAD diff, current/default branch, commit log |
| [`octocrab`](https://crates.io/crates/octocrab) | GitHub API: PR list, PR details, comments, review comments, check runs, commits, changed files |
| [`reqwest`](https://crates.io/crates/reqwest) | GitHub OAuth **Device Flow** sign-in (no client secret, so it fits a desktop app) |
| [`notify`](https://crates.io/crates/notify) | Filesystem watching for the live view (one watcher per open project) |
| `serde` / `serde_json` | Typed JSON across the IPC boundary; notes as JSON sidecar files (no database) |

### Frontend: SvelteKit + TypeScript (`src/`)

| Library | Used for |
| --- | --- |
| [Svelte 5](https://svelte.dev) (runes) | UI and reactive state: one `ReviewState` class per open project |
| [SvelteKit](https://kit.svelte.dev) + `adapter-static` | Build as a static SPA that Tauri loads |
| [Tailwind CSS 4](https://tailwindcss.com) + [shadcn-svelte](https://shadcn-svelte.com) / [Bits UI](https://bits-ui.com) | Styling and accessible primitives: tabs, dialogs, dropdowns |
| [PaneForge](https://paneforge.com) | Resizable three-pane layout |
| [Shiki](https://shiki.style) | Syntax highlighting with TextMate grammars (no LSP) |
| [Lucide](https://lucide.dev) | Icons |

### Project layout

```
src-tauri/src/
  git/       diff.rs · branch.rs · log.rs          (git2)
  github/    pr.rs · device_flow.rs · repo_ref.rs  (octocrab, OAuth)
             token_store.rs
src/lib/
  backend.ts          typed wrappers around Tauri commands
  state.svelte.ts     per-project UI state
  keymap/             command table + key handler
  components/review/  file tree, diff view, PR views, side panels
docs/stack.md         detailed stack and architecture notes
```

## Status

Early development. Working today: live diff (polling every 10 s; the `notify` watcher is next),
current branch, commit log, GitHub sign-in, PR list and full PR details including file diffs.
Still placeholder: blame data, and notes aren't persisted to disk yet. See [`TODO.md`](TODO.md).

Deliberately out of scope: editing, Windows, GitLab or other providers, LSP / go-to-definition,
SQL databases.

## Development

Requirements: Rust (stable), Node.js and pnpm. On Linux you also need `webkit2gtk-4.1`.

```sh
pnpm install
pnpm tauri dev
```

For the Pull requests view, sign in to GitHub from inside the app. The token is written to a
gitignored `.env` in the project root (see `.env.example`).

Target platforms: macOS and Linux.
