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
**Latest: [v1.91.6](https://github.com/stoicsoft/1devtool-releases/releases/tag/v1.91.6)**, released December 12, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1DevTool-1-91-6-mac-arm64.dmg`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.6/1DevTool-1-91-6-mac-arm64.dmg) | 163 MB |
| macOS, Intel | [`1DevTool-1-91-6-mac-x64.dmg`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.6/1DevTool-1-91-6-mac-x64.dmg) | 170 MB |
| Windows installer | [`1DevTool-1-91-6-windows-setup.exe`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.6/1DevTool-1-91-6-windows-setup.exe) | 141 MB |
| Windows, portable | [`1DevTool-1-91-6-windows.exe`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.6/1DevTool-1-91-6-windows.exe) | 141 MB |
| Linux, AppImage | [`1DevTool-1-91-6-linux.AppImage`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.6/1DevTool-1-91-6-linux.AppImage) | 161 MB |
| Linux, Debian and Ubuntu (.deb) | [`1DevTool-1-91-6-linux-amd64.deb`](https://github.com/stoicsoft/1devtool-releases/releases/download/v1.91.6/1DevTool-1-91-6-linux-amd64.deb) | 127 MB |
<!-- /release:download -->

On a Mac, pick the `.dmg` for your chip (Apple silicon for M-series Macs). On Windows, the `-setup.exe` installer is the one to use: the portable `.exe` is not in the update feed, so you download each new version yourself. On Debian or Ubuntu, use the `.deb`, which is also what you install to run 1DevTool as a headless server; use the AppImage on other distributions.
Older versions are on the [Releases](https://github.com/stoicsoft/1devtool-releases/releases) page.

<!-- release:notes -->
## What's new in 1.91.6

- **Codex can run full-screen, with its whole status line.** A Codex terminal started with `-c 'tui.alternate_screen="always"'` (or `"auto"`) now runs on Codex's full screen, so a status line of several rows…
- **Tools → MCP says why a group of tools is unavailable.** A group that agents cannot use now reads Unavailable with the reason, such as the HTTP client being off in Settings → Extensions, and a Turn on HTTP…
- **Fixed reader Mode on a Codex terminal reading "Terminal screen" instead of the conversation.** After you resumed a conversation from Codex's `/resume` list rather than typing `codex resume`, the terminal was never linked to it, so Reader Mode…
- **Fixed reader Mode showing Codex's input box and footer as part of the conversation.** When Reader Mode read a Codex terminal's screen, the Prompts rail listed an `Ask Codex to do anything` turn nobody sent, lines such as `1 background…
- **Fixed codex terminals started with an account opening full-screen with one screen to scroll.** A Codex terminal started with an account from Add Terminal or Accounts & Quota skipped the setting that keeps Codex in 1DevTool's scrolling view.
- **Fixed a Codex terminal launched as `command codex …` counting as a Custom AI Agent.** Add Terminal showed no Account row, the terminal was never linked to its session and Agent Changes did not credit Codex.

[Full release notes](https://github.com/stoicsoft/1devtool-releases/releases/tag/v1.91.6)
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

## Screenshots

<p align="center"><img src="images/screenshots/01-main-window.jpg" alt="1DevTool window with four agent terminals (Claude Code, Grok CLI, Codex and Antigravity), the Mission Control map on the right and Agent Input open over the terminals" width="100%"></p>
<p align="center"><sub><b>Main window.</b> Four agents work on one task in their own terminals, Mission Control maps who reports to whom, and Agent Input briefs two of them in one prompt.</sub></p>

### Agents

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/02-add-terminal-agents.jpg" alt="Add Terminal dialog with a grid of built-in AI agents, Mistral Vibe selected and its startup command below" width="380"><br><sub><b>Add Terminal.</b> Pick one of the built-in agents, such as Mistral Vibe, or a custom one, and adjust its startup command.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/03-agent-input.jpg" alt="Agent Input composer with the @ picker open on the Projects tab and an image attached" width="380"><br><sub><b>Agent Input.</b> @mention agents, projects and files, attach images, and let Auto turn the prompt into a team or a pipeline.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/04-mission-control.jpg" alt="Mission Control panel on Activity, with a link request and a confirm send under Needs you and a timeline of messages between agents" width="380"><br><sub><b>Mission Control.</b> What needs you comes first, then every message, reply and run between your agents on one timeline.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/05-orchestration-activity.jpg" alt="Agent Orchestration dashboard on the Activity page, with participants, active links and recent Autopilot decisions" width="380"><br><sub><b>Orchestration dashboard.</b> Teams, the team map, charts, runs and usage sit in one dialog that opens on Activity.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/06-accounts-and-quota.jpg" alt="Accounts &amp; Quota panel showing the account the next terminal starts on and account pools for Claude, Codex, Gemini and Grok with their quota" width="380"><br><sub><b>Accounts &amp; Quota.</b> See each account's 5-hour and weekly usage and which account the next terminal will start on.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/07-account-picker.jpg" alt="Add Terminal with the Claude accounts list, each account with 5-hour and weekly quota bars and its reset time" width="380"><br><sub><b>Account picker.</b> Choose the account a new terminal runs on, or let Auto pick the least used one.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/08-quota-card.jpg" alt="Quota card opened from a terminal's pane header, with 5-hour, weekly and per-model limits and their reset times" width="380"><br><sub><b>Quota in the pane header.</b> Hover a terminal's account to see each limit, when it resets and whether you are ahead of pace.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/09-reader-mode.jpg" alt="Reader Mode showing a Codex session as a transcript, with the prompts list on the left and formulas typeset as math" width="380"><br><sub><b>Reader Mode.</b> Read a long session as a clean transcript, jump between prompts, and see formulas rendered as math.</sub></td>
  </tr>
</table>

### Built-in tools

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/10-browser-mcp.jpg" alt="Claude Code calling browser tools over MCP while a checkout page is open in the Browser panel" width="380"><br><sub><b>Embedded browser.</b> An agent opens your local app, types, clicks and reads the console in the Browser panel through the MCP server.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/11-git-client.jpg" alt="Git client on the Changes tab, listing changed files next to the diff of a new file" width="380"><br><sub><b>Git client.</b> Stage, commit, fetch, pull and push, with Changes, History, Worktrees and Graph tabs.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/12-repo-panel-pipelines.jpg" alt="Repo panel on a Gitea repository, showing checks on HEAD and three ci.yml runs, one of them queued" width="380"><br><sub><b>Repo panel.</b> Pipelines, issues and pull requests for GitHub, GitLab, Gitea and Forgejo, here with Gitea Actions runs.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/13-analytics.jpg" alt="Analytics dialog with a week of agent sessions, prompts, agent time, tokens, estimated spend, prompts per day and agent mix" width="380"><br><sub><b>Analytics.</b> A recap of your sessions, prompts, tokens and agent mix, computed on your computer and never uploaded.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/14-settings-mcp.jpg" alt="Settings MCP page with the bridge status, the MCP entry name set to stoicsoft_1devtool and the StoicSoft gateway option" width="380"><br><sub><b>Settings → MCP.</b> Check the MCP bridge, choose the entry name your agents see, <code>stoicsoft_1devtool</code> or <code>onedevtool</code>, and manage MCP servers.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/15-settings-voice.jpg" alt="Settings Agents Voice page with the voice mode switch, the Built-in and 1AudioTool engines, Whisper model sizes and listening options" width="380"><br><sub><b>Voice mode settings.</b> Pick the speech engine and model, the language and microphone, and how dictation starts; neither engine uploads your audio.</sub></td>
  </tr>
</table>

### Across your machines

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/16-conversations-across-computers.jpg" alt="Conversations page in Agent Orchestration, with Claude on a MacBook Pro and Codex on a Mac mini exchanging turns" width="380"><br><sub><b>Agents on two computers.</b> Claude on this computer and Codex on a paired one take turns until they agree, and each turn is logged on both.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/17-start-a-conversation.jpg" alt="Agent Input addressed to a Codex terminal on a paired Mac mini, with a turn budget and a Start conversation button" width="380"><br><sub><b>Mention a terminal on another computer.</b> @mention an agent on a paired computer, then choose Send once or Converse with a turn budget.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/18-ssh-machine.jpg" alt="A project on an SSH machine named build-server, listing tmux sessions to attach and Claude Code and Codex conversations to resume" width="380"><br><sub><b>SSH machines.</b> A project on an SSH machine opens on the tmux sessions and agent conversations already running there.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/19-resume-on-ssh-machine.jpg" alt="Resume AI Sessions scoped to build-server, with tmux sessions, Attached and Kept shell chips, and conversations to resume" width="380"><br><sub><b>Resume on an SSH machine.</b> Resume AI Sessions lists the machine's tmux sessions and conversations, with Attach or Resume on each row.</sub></td>
  </tr>
</table>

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
