# Scoop Bucket

Personal [Scoop](https://scoop.sh) bucket for Windows apps.

## Install

```
scoop bucket add luestr https://github.com/luestr/scoop-manifest
scoop install luestr/<app>
```

## Apps

| Manifest | Description |
|---|---|
| `abacus-cli` | Terminal-based coding agent that reads code, edits files and runs commands in your repository |
| `adguard` | System-wide ad blocker, tracker filter and privacy guard for Windows |
| `argus` | Task manager with per-process performance graphs, startup app control and a Task Manager replacement |
| `cherry-studio` | Desktop AI workspace for chatting with multiple model providers, running agents and managing a local knowledge base |
| `clippi` | Lightweight clipboard manager built with Rust and GPUI |
| `deckle` | Fast native Markdown editor and notes workspace |
| `finch` | An agent client for local execution, memory and desktop workflows |
| `flectar-mail` | A fast native mail client with instant startup and a small memory footprint |
| `git-agent` | A native desktop Git client for reviewing changes, browsing history and resolving conflicts |
| `github-stars-manager` | AI-powered manager for GitHub starred repositories with semantic search, auto-categorization and release tracking |
| `grit` | Reimplementing Git in Rust. Like a boss |
| `grok2-cli` | Grok Build terminal coding agent that runs as the 'grok' command and supports the Agent Client Protocol (ACP) |
| `hop` | Native proxy client for mihomo (Clash.Meta) with TUN, rules and subscriptions |
| `jcode-desktop` | Native spatial desktop client for Jcode, a coding agent driven by Claude or ChatGPT subscriptions |
| `kitter` | Native desktop app and CLI for managing Agent Skills across projects |
| `motty` | SSH client with terminal, SFTP, port forwarding and an AI assistant |
| `mygo-music` | Native music player for local files and streaming services, extended with plugins |
| `pulse-task-manager` | Live system monitor for processes, CPU, GPU, memory, disks, network and energy |
| `pulse` | A modern file manager for Windows with tabs, search, previews and shell integration |
| `rclone-drive` | Mount cloud storage as a local drive through rclone |
| `sniffy` | Traffic capture and debugging proxy for HTTP(S), WebSocket, gRPC and SSE with breakpoints, mock rules and JS plugins |
| `tty7` | A terminal workbench in pure Rust: shells, persistent sessions, SSH and coding agents |
| `unblock` | Find and unlock files stuck in 'File in Use' or 'Access Denied' on Windows |
| `wu-desktop` | The fast, native code editor and agent workspace |
| `yapfast` | A Discord client without the web browser, native and written in Rust |
| `zen-desktop` | System-wide ad-blocker and privacy guard for Windows, macOS and Linux |

## Keeping manifests up to date

This repository holds manifests and the `bin/` wrappers. The updater lives in a
separate project, [scoop-manifest-tool](https://github.com/luestr/scoop-manifest-tool):
a stdlib-only Python 3.11+ tool that updates the canonical manifests in its
`seed/manifests/` directory, resolves each newest upstream version through its
`checkver` block, rewrites `version`, `url`, `hash` and version-dependent fields
such as `extract_dir`, `notes` and `psmodule` from the `autoupdate` block, then
mirrors the seed into this checkout and commits and pushes the result.
The GitHub-specific lookup rules (latest tag, explicit tag, asset URLs and
SHA-256 sources) are documented in that project's `docs/github-release.md`.

Clone the tool next to this repository and point its `scoop_maintainer.toml` at
this checkout:

```pwsh
python ../scoop-manifest-tool/scoop_maintainer.py      # update, commit, push
```

The script takes no arguments; repositories, tokens and behaviour come from
`scoop_maintainer.toml`. When `force_push` is enabled (the default), the local
branch is authoritative: every push uses `--force` and replaces the remote
branch, regardless of its contents or whether it exists. The tool squashes
unpublished commits, so work from a fresh checkout and expect local commit
history to be rewritten.

`bin/` carries the usual BucketTemplate wrappers, so Scoop's upstream tooling
keeps working too:

```pwsh
.\bin\checkver.ps1 -u          # Scoop's own checkver/autoupdate
.\bin\checkhashes.ps1 -Update  # repair hashes only
.\bin\formatjson.ps1           # normalize JSON formatting
```

## Contributing

Read the [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md)
and the [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) wiki page.
