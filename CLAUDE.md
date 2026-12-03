# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A setup repo, not an app. It defines a clean Ubuntu dev container (`.devcontainer/`) for recording "build from zero" YouTube videos with Claude Code. There is no application code, no build step, no lint config, and no test suite. Don't invent one.

## Why the container is erasable

The creator films on a machine where most tools are already installed, so viewers would miss the install steps. The container is a blank box where tools can be installed on camera, shown from zero, and then wiped for the next take. Keep it that way:

- Don't add tools to the image or to `postCreateCommand` unless the user asks. Every tool baked in is a step viewers never see.
- Nothing from the host machine should leak in. Don't add host mounts or copy host config (dotfiles, shell history, SSH keys, env files) into the container.
- Resetting between takes is the normal workflow (`reset.sh`, or rebuild for a full wipe). Don't build features that make state persist beyond the Claude login.
- The one intentional persistent item is the Claude login volume, so the creator doesn't log in on every take.

## Commands

- `bash scripts/check.sh`: prints which tools are installed (claude, node, python3, uv, yt-dlp, ffmpeg, git). Runs automatically as the container's `postCreateCommand`.
- `bash scripts/reset.sh`: wipes everything in `projects/` plus Claude session history (`~/.claude/projects`, `todos`, `shell-snapshots`). Prompts for `yes`. Login is kept.
- `bash scripts/reset.sh <name>`: wipes only `projects/<name>`.
- Rebuild the container: VS Code → **Dev Containers: Rebuild Container**.

## Layout and conventions

- `projects/` is the sandbox for user-built projects. It is gitignored (`projects/*`, except `.gitkeep`). Don't commit anything made there, and don't treat it as part of this repo's code.
- Media files (`*.mp4`, `*.mov`, `*.wav`, `*.mp3`) and `.env` are gitignored. Keep them out of commits.
- `.devcontainer/Dockerfile` is a bare `devcontainers/base:ubuntu-24.04` image plus the bash prompt tweak. Nothing else is installed. Claude Code is installed on camera with `curl -fsSL https://claude.ai/install.sh | bash`, which the README documents. The `INSTALL_CLAUDE` build arg exists but defaults to `"false"`; leave it that way unless the user asks.
- No devcontainer features are used (the Node feature and its lock file were removed). Don't re-add them without asking.
- A Claude login persists across rebuilds through the named volume `build-with-me-claude` mounted at `/home/vscode/.claude`. Rebuilding the image does not reset it.
- The container's `workspaceFolder` is `/workspaces/build-with-me`. The terminal starts in `projects/`.

## Editing this repo

- Changes to `.devcontainer/` only take effect after **Dev Containers: Rebuild Container**.
- The README is the user-facing doc for both run options (Codespaces, Docker + VS Code). Keep it in sync when setup steps change.
- To test a new Dockerfile or devcontainer change, rebuild the container and run `bash scripts/check.sh`.
