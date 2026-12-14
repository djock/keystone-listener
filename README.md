# Keystone for Mac

The Mac half of [Keystone](https://keystone.bitflowlabs.dev), the iPhone planner that hands code tasks to your Mac's coding agent. It installs as **Keystone Listener**, a menu-bar app.

Plan your projects in [Keystone on iPhone](https://apps.apple.com/app/id6760302143). When a task is code, choose Claude or Codex and tap Send. Keystone for Mac runs the agent in its own git worktree on a new branch and opens a **draft pull request** with the result. Merge it and the task is done on your phone.

This repository only hosts the signed installers. It contains no source code.

## Download

**[Keystone-Listener.dmg](https://github.com/djock/keystone-listener/releases/latest/download/Keystone-Listener.dmg)**: one universal download for Apple silicon and Intel Macs, macOS 13 or later. An installer package is attached to each [release](https://github.com/djock/keystone-listener/releases/latest) too.

Both are signed with a Developer ID and notarized by Apple. Each release lists its SHA-256 checksum.

## Requirements

- Keystone on your iPhone (iOS 17 or later)
- A Mac running macOS 13 or later
- Claude Code (`claude`) or Codex (`codex`), installed and signed in. The chat apps alone are not enough
- The project as a Git repository, with a branch that tracks a remote you can push to without a prompt
- The GitHub CLI (`gh`), signed in with `gh auth login`, for pull requests

The app bundles its own runtime. You don't need Node or npm.

## Set up

1. Open the DMG and drag **Keystone Listener** to Applications, then open it. Its window shows a QR code.
2. On your iPhone, open Keystone → Settings → **Coding agents** → **Connect a Mac**, and scan the code.
3. Check that the word on the phone matches the one on the Mac, then tap **Confirm**.
4. Open a project in Keystone, turn on **Runs on**, and choose the Mac and the agent.

Turn on **Open at login** if you want it to start with your Mac. Full guide: [keystone.bitflowlabs.dev/help](https://keystone.bitflowlabs.dev/help).

## How it works

- Each task runs in its own git worktree, on a new branch from the remote's default branch. Your own checkout is never edited. Several projects run at the same time.
- The agent edits and checks the code. Keystone for Mac commits, pushes (never with force) and opens a draft pull request. A run with no code changes sends back a report and no pull request.
- Claude Code may run common build and test tools by default (xcodebuild, swift, npm, pnpm, yarn, node, make, pytest, cargo, go test and go build) plus read-only Git. Codex runs in its workspace-write sandbox.
- Gitignored files listed in a `.worktreeinclude` file at the repository root are copied into each task folder, so a build that needs a local config file still works.
- To ask for changes, comment `/keystone <what to change>` on the pull request as its author. Merging completes the task; closing it withdraws the task.
- The Mac checks for tasks over HTTPS and calls a model only when it runs one, using your own Claude or Codex plan. Your Mac must be awake with the app open. **Pause on battery** and **Pause all projects** stop new work.

## Discord updates

Optionally, post a short card to a Discord channel when a task is ready to review, gets a follow-up, needs you, fails, or its pull request is merged or closed. Create a webhook in the channel's **Edit Channel → Integrations → Webhooks**, then paste its URL under **Advanced** in the app. Task text, summaries and pull request links are visible to everyone in the channel.

## Privacy

Keystone never sees your code: the agent works in your repository on your Mac. Connection details, logs and run reports stay in `~/.config/keystone-listener`, readable only by your user.

## Troubleshooting

- **Waiting for your Mac, and nothing starts:** is the app open, the project not paused and the Mac awake? Does `claude --version` (or `codex --version`) work? Open **Logs** from the project's menu.
- **Needs you:** open **Logs** and the task folder, fix the cause, then **Try again** on the phone.
- **Pushed, but no pull request:** install `gh` and run `gh auth login`.
- **The report says "not pushed":** Git couldn't push in the background. Add an SSH key to the Keychain or run `gh auth setup-git`.

More: [keystone.bitflowlabs.dev/help](https://keystone.bitflowlabs.dev/help).

## Uninstall

Quit the app from its menu, then delete **Keystone Listener** from Applications. To remove its data as well, delete `~/.config/keystone-listener`.
