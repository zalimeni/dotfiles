# Dotfiles

Personal dotfiles for macOS. Shell functions, aliases, git config, terminal setup, and helper scripts.

## Structure

```
bat/              bat config + everforest theme
bin/              custom scripts (tmux-sessionizer, git helpers, etc.)
git/              shared git config (.gitconfig, included globally)
system/           shell aliases (.alias) and functions (.function)
vim/              minimal .vimrc
zsh/              zsh4humans setup: .zshrc, .zshrc_custom (personal), .zprofile, .zshenv, .p10k.zsh (see zsh/README.md)
wallpaper/        desktop wallpapers
everforest_colors terminal color palette reference

.config/
  claude/         Claude Code config (CLAUDE.md, settings.json, skills, agents)
  opencode/       OpenCode config (opencode.json, generated AGENTS.md, translated agents)
  ghostty/        Ghostty terminal config
  git/            global git ignore
  karabiner/      Karabiner-Elements key remaps
  k9s/            Kubernetes TUI config
  mise/           mise runtime/tool version manager
  ranger/         ranger file manager
  tmux/           tmux config
```

## Setup

> **WARNING:** Before installing, verify you're ok with the files that will be overwritten, or save a backup!

Clone the repo and run the installer:

```sh
git clone git@github.com:zalimeni/dotfiles.git ~/dotfiles
cd ~/dotfiles && ./install.sh
```

The installer detects macOS vs Linux and sets up Claude Code config, OpenCode config,
git identity, shell config, etc. It's idempotent — safe to re-run.

For local work sessions, `system/.work_env` can be used. It's git-ignored but acts the same as `system/.env`. Similar analogies exist for `system/.alias` and `system/.function`

For Claude Code online sandboxes, see [Sandbox setup](#sandbox-setup).

### Claude vs. OpenCode

The installer manages subtle config, frontmatter, and other differences between these files by preferring a symlink to the Claude version in this repo, but actively translating when a clone isn't sufficient or compatible. For example, the OpenCode configured agents differ from Claude Code, and assume sourcing from GitHub Copilot (what I use at work).

### Sandbox setup

Use a personal cloud environment (shared organization environments cannot run your setup script). In its settings, set:

- **Setup script**:

  ```sh
  [ -d ~/dotfiles ] || git clone --depth 1 https://github.com/zalimeni/dotfiles.git ~/dotfiles
  ~/dotfiles/install.sh || true
  ```

  `|| true` keeps a failed download from blocking session start.
- **Environment variables**: `CONTEXT7_KEY`, plus any secrets from `system/.private_env`

Remote skills (`.config/claude/skills/remote-skills.manifest`) download with a shallow `git clone`, not the GitHub REST API. The cloud sandbox proxy blocks the API for repositories that are not attached to the session.

Use `tmux-agent-worktree` for new delegated agent worktrees; harness selection comes
from `AGENT_HARNESS` instead of a Claude-specific launcher name.

## Tools

- **Shell**: zsh + zsh4humans (powerlevel10k prompt, oh-my-zsh libs)
- **Terminal**: Ghostty + tmux
- **Editor**: neovim
- **Go**: go, golangci-lint, staticcheck
- **Utilities**: bat, eza, fzf, ranger, ripgrep, fd, delta
- **Infra**: k9s, mise, gh

## Credits

The [dotfiles community](https://dotfiles.github.io)
