<p align="center">
  <a href="https://1devtool.com"><img src="images/banner.png" alt="1DevTool: Run every coding agent like a team." width="100%"></a>
</p>

<h1 align="center">1DevTool</h1>

<p align="center"><strong>Run every coding agent like a team.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1devtool-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1devtool-releases?label=latest&color=1D4E89"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-1D4E89">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1devtool-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1devtool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1devtool.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1devtool-releases/issues">Report an issue</a>
</p>

---

1DevTool is a desktop workspace for developers who work with AI coding agents. It runs Claude Code, Codex, Gemini CLI, Antigravity, Cursor, OpenCode and any other CLI side by side, and puts a browser, database client, HTTP client and git client in the same window. Your agents can drive those tools through 1DevTool's built-in MCP server, and your work can follow you across your computers, an always-on Linux server and your phone.

- **The real CLIs, on your own subscriptions.** No fork, wrapper or proxy. 1DevTool never charges for AI usage.
- **Agents that work as a team.** @mention several agents in one task, and Mission Control shows who is working, who is stuck and who is waiting on you.
- **Pay once.** The Free plan needs no account. Pro is a one-time license, not a subscription.

## Download

<!-- release:download -->
**Latest: [v1.91.1](https://github.com/stoicsoft/1devtool-releases/releases/tag/v1.91.1)**, released December 5, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1DevTool-1-91-1-mac-arm64.dmg`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.1/1DevTool-1-91-1-mac-arm64.dmg) | 163 MB |
| macOS, Intel | [`1DevTool-1-91-1-mac-x64.dmg`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.1/1DevTool-1-91-1-mac-x64.dmg) | 170 MB |
| Windows installer | [`1DevTool-1-91-1-windows-setup.exe`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.1/1DevTool-1-91-1-windows-setup.exe) | 141 MB |
| Windows, portable | [`1DevTool-1-91-1-windows.exe`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.1/1DevTool-1-91-1-windows.exe) | 141 MB |
| Linux, AppImage | [`1DevTool-1-91-1-linux.AppImage`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.1/1DevTool-1-91-1-linux.AppImage) | 161 MB |
| Linux, Debian and Ubuntu (.deb) | [`1DevTool-1-91-1-linux-amd64.deb`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.1/1DevTool-1-91-1-linux-amd64.deb) | 127 MB |
<!-- /release:download -->

On a Mac, pick the `.dmg` for your chip (Apple silicon for M-series Macs). On Windows, the `-setup.exe` installer is the one to use: the portable `.exe` is not in the update feed, so you download each new version yourself. On Debian or Ubuntu, use the `.deb`, which is also what you install to run 1DevTool as a headless server; use the AppImage on other distributions.
Older versions are on the [Releases](https://github.com/stoicsoft/1devtool-releases/releases) page.

<!-- release:notes -->
## What's new in 1.91.1

- **Mistral Vibe is a built-in agent.** It has its own card in Add Terminal, and 1DevTool knows when it is ready, resumes its sessions, offers its models and can hand it work.
- **DeepSeek Harness as a delegate.** Send `dsh` tasks with `1devtool-agent run --to=dsh`, route goals to it, and use it for Draw, commit messages and Task AI.
- **The MCP server is now `stoicsoft_1devtool`.** 1DevTool moves the entries it wrote in your agents' configs to the new name, backing up each file first. Settings → MCP can put them back under `onedevtool`.
- **Minimize the Git client to the status bar.** A fetch keeps running in a chip that shows when it is done or has failed.
- **Fixes:** no more closing after very long agent sessions; the Linux packages run on Ubuntu 22.04 and later, and the `.deb` starts on a clean Ubuntu 24.04; Windows no longer installs an older version as an update; OpenCode 2.x logins are detected in Accounts & Quota.

[Full release notes](https://github.com/stoicsoft/1devtool-releases/releases/tag/v1.91.1)
<!-- /release:notes -->

## Features

### Agents

- **Multi-agent terminals.** Run Claude Code, Codex, Gemini CLI, Antigravity, Cursor, OpenCode, Cline, GitHub Copilot CLI, Aider, Mistral Vibe or any shell command in their own terminals, side by side. Terminals survive restarts and resume where they stopped.
- **Agent Input.** A real text box that types into any agent: @mention files, agents, open terminals, skills and projects, attach screenshots, queue scheduled prompts, or dictate with voice mode, which turns speech into text on your computer.
- **Orchestration.** Brief several agents on one task, save teams, pipelines and hierarchies as reusable charts, and let agents hand work to each other with `1devtool-agent`.
- **Accounts & Quota.** Sign in to several Claude, Codex, Gemini and Grok accounts, choose the account each terminal runs on, and see every account's 5-hour and weekly quota.
- **Resume, Reader Mode and Conversation view.** Reopen past conversations from Claude Code, Codex and other supported agents, and read a long session as a clean transcript instead of terminal output.

### Built-in tools

- **Browser, database and HTTP client.** An embedded browser your agents can click, fill and read, a database client for 23 engines, and an HTTP client with saved requests, all reachable by agents through the MCP server.
- **Git client and Repo panel.** Stage, commit, branch, use worktrees and review AI diffs per hunk; see pipelines, issues and pull requests for GitHub, GitLab, Gitea and Forgejo.
- **Workspace.** Multiple projects with a file explorer and editor, a Docker manager, and a Mobile panel that mirrors the iOS Simulator, an Android emulator or a real Android phone over adb.

### Across your machines

- **Paired computers.** Open another computer's projects, files and git, watch and type into its terminals, start agents on it, and push here, then pull there, in one click.
- **Server mode.** Install the `.deb` on a Linux machine, run `sudo 1devtool-server setup`, and give its team goals that keep running while every laptop is closed.
- **SSH machines.** Open projects over SSH and attach to the tmux sessions and Claude Code or Codex conversations already running there.
- **Phone app.** The 1DevTool app for iPhone, iPad and Android lets you follow agents, answer their questions and steer teams, with end-to-end encrypted alerts.

## Updates

1DevTool updates itself with [electron-updater](https://www.electron.build/docs/features/auto-update). Each release carries three update files, `latest-mac.yml`, `latest-windows.yml` and `latest-linux.yml`, which list the files for that platform with their size and SHA-512 hash; the app checks the hash before it installs an update. `latest-mac.yml` lists the macOS `.zip` and `.dmg` files, `latest-windows.yml` the `-setup.exe` installer, and `latest-linux.yml` the AppImage and `.deb`. Only published releases are served as updates, drafts are not.

## System requirements

| Platform | Requirement |
|---|---|
| macOS | macOS 13 Ventura or later, Apple silicon or Intel |
| Windows | Windows 10 or 11 |
| Linux | Ubuntu 22.04 or later; `.deb` for amd64 Debian/Ubuntu, AppImage for other distributions |

## Pricing

| | Free | Pro |
|---|---|---|
| Price | $0, no account required | One-time: $29 for 1 device, $59 for 3, $89 for 5 |
| Projects | 1 | Unlimited |
| Terminals per project | 4 | Unlimited |
| Embedded browser tabs | 1 | Unlimited |
| Database connections | 1 | Unlimited |
| Saved HTTP requests | 5 | Unlimited |
| Git worktrees | 1 | Unlimited |
| AI diffs | 5 per day | Unlimited |
| Prompt history, resume and memory | 7 days | Unlimited |

Both plans include unlimited prompts to AI terminals and agent @mention orchestration. Pro also unlocks project settings and groups, custom layouts, themes and shortcuts, config export and import, deploy, remote and mobile access, and priority support. Every Pro license includes 12 months of updates; after that the app keeps working on the last version you received, and renewing re-enables updates. There is a 7-day money-back guarantee. See [1devtool.com/pricing](https://1devtool.com/pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1devtool-releases/issues)
- **Email:** hello@stoicsoft.com

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
