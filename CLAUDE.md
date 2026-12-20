# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal dotfiles repository (inspired by [ViBiOh/dotfiles](https://github.com/ViBiOh/dotfiles)) managing shell configuration, tool installation, and system setup for macOS/Linux.

## Branches

- **`main`** is the canonical branch. Everything of general use lands here.
- **`work`** is `main` plus **exactly one commit** (`feat: work-specific configuration`) carrying what only applies to the work machine: hosts blocklist exclusions, work git identity, corporate tooling, apps already deployed by JAMF.

Rules:

- A change of general use goes on `main`, never on `work`, even when it was noticed while working on `work`.
- A work-specific change amends the single `work` commit. Never stack extra commits on `work`.
- `work` is refreshed by rebasing it onto `main`, then `git push --force-with-lease` (no merge request, and `work` is never merged into `main`).

```bash
git rebase main work        # replay the single commit on top of main
git commit --amend          # fold a new work-specific change into it
```

## Architecture

The repo is organized as follows:

- **`symlinks/`** — Config files (`.bashrc`, `.gitconfig`, etc.) that get symlinked into `$HOME`
- **`sources/env/`** — Environment scripts (PATH, exports) sourced by `.bashrc` in **every** shell, before the interactive guard, so non-interactive login shells (scp, rsync, stdio MCP servers) get them too. They must stay silent: no output on stdout or stderr, no prompt hook, no alias.
- **`sources/`** — Interactive scripts sourced by `.bashrc` after the guard, ordered by numeric prefix (`_01_var` first) then alphabetically. These provide functions, aliases, completions, prompt hooks and the PS1 prompt.
- **`install/`** — Modular install scripts, each defining `install()`, `clean()`, and/or `credentials()` functions. Prefixed scripts (`_clean`, `_hosts`, `_macos`, `_packages`) handle cross-cutting concerns.
- **`Brewfile`**: every Homebrew package, installed by `install/_packages` with `brew bundle` on macOS and Linux.
- **`config/mise/`**: the global mise config and its lockfile. `install/mise` links `~/.config/mise` to it.


## Setup & Commands

```bash
# Full setup (symlinks + clean + install + credentials)
./init

# Run specific stage(s)
./init symlinks
./init install
./init clean
./init credentials

# Limit to a single install script
./init -l mise install
./init -l docker install

# Skip a tool via env var (uppercase filename)
DOTFILES_NO_ALACRITTY="true" ./init
```

```bash
# Checks (shellcheck + bash -n) over the tracked shell scripts
task check
task lint
```

## Key Conventions

- **Install scripts** must define functions (`install`, `clean`, `credentials`) — the `init` script sources each file and calls the functions if they exist.
- **Source scripts** are loaded in sort order by `.bashrc`, `sources/env/` first then `sources/`. Numeric prefixes ensure dependencies load first (e.g., `env/_01_homebrew` sets `BREW_PREFIX` and the brew PATH, `_01_var` provides `var_read`/`var_log` helpers used by everything else).
- **`.bashrc` tiers**: environment (`sources/env/`, `~/.local_envrc`, PATH dedup, `mise activate bash --shims`), then the `PS1` guard, then interactive (`sources/`, `~/.localrc`, `mise activate bash`). A new `export` or PATH entry goes to `sources/env/`; anything that prints, prompts or completes goes to `sources/`.
- **Symlink strategy**: files in `symlinks/` are symlinked to `$HOME` as-is. Old symlinks are removed before re-creating.
- **Shell style**: `set -o nounset -o pipefail -o errexit` in scripts. Helper functions from `sources/_01_var` (`var_read`, `var_color`, `var_log`, `var_info`, `var_warning`, `var_success`, `var_error`) are available in install scripts.
- **Packages and toolchains**: a new CLI or app goes to the `Brewfile`, a new runtime to `config/mise/config.toml` (exact pin, then `mise lock --global`). Its settings (`pin`, `lockfile`, `minimum_release_age = "7d"`) apply to every project. An install script only keeps what brew cannot do: config files, completions, links.

## Clean vs purge

`clean()` removes **only what `install()` can recreate**. Credentials, configs, caches shared with other tools, and container or VM state are user data: they never belong in `clean()`.

Anything destructive beyond that goes behind an opt-in guard, off by default:

```bash
clean() {
  if [[ ${DOTFILES_PURGE:-} == "true" ]]; then
    orbctl reset -y
  fi
}
```

```bash
DOTFILES_PURGE="true" ./init clean    # explicitly wipe user state too
```

Two traps worth remembering:

- A `return 1` inside `install()` aborts the whole `./init` run (`init` runs under `set -e`), so a non-fatal problem uses `var_warning` and continues.
- Files generated into `sources/` must land in `sources/completions/`, which `clean()` sweeps. Hand-written files live directly in `sources/` and must not match a cleaned glob.
