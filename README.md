# dotfiles

> Largely inspired by https://github.com/ViBiOh/dotfiles

## Installation

```bash
mkdir -p ${HOME}/code/
pushd ${HOME}/code/
git clone https://github.com/simrobin/dotfiles.git
./dotfiles/init
popd
```

### Configuration

`DOTFILES_NO_<NAME>="true"` skips the `install/<name>` script (uppercase filename), for example `DOTFILES_NO_ALACRITTY="true"`. Packages come from the `Brewfile` and are not skipped this way.

## Packages

`install/_packages` installs the `Brewfile` with `brew bundle`, on macOS and on Linux (Bazzite ships Homebrew for command-line tools). A package installed by hand shows up in:

```bash
brew bundle cleanup --file Brewfile
```

## Toolchains

Runtimes come from mise. `install/mise` links `~/.config/mise` to `config/mise/`, the global config used wherever a project pins nothing: node, python and intelephense (the language server of the Claude Code php-lsp plugin). Versions are exact and locked with their checksums in `config/mise/mise.lock`, and a fuzzy version only resolves to a release at least 7 days old (`minimum_release_age`, which applies to every project).

```bash
mise upgrade --bump --global    # move the global tools to their newest eligible release
mise lock --global              # refresh config/mise/mise.lock, then commit both files
```

pnpm and yarn come from `corepack` (Brewfile) in the projects that do not pin them with mise. There, npm (`~/.npmrc`) and pnpm (its global config, set by `install/pnpm`) keep the same 7-day release window.

## tmux session

The first `alacritty` shell attaches to the running `tmux` session, or creates
it from `~/.tmux-session`. Copy `.tmux-session.example` and adjust it, the file
stays out of the repo:

```bash
cp dotfiles/.tmux-session.example ${HOME}/.tmux-session
```

One window per line, `name:path`. `~` is expanded, blank lines and `#` lines
are ignored, and a path that is not a directory falls back on `${HOME}`.
Without that file, a bare session is created.

- `DOTFILES_TMUX_SESSION="dev"` names the session
- `DOTFILES_TMUX_LAYOUT="${HOME}/.tmux-session"` locates the layout file

## SSH

The personal key authenticates to GitHub and gitlab.com, and signs commits (`symlinks/.gitconfig` points `user.signingkey` at it).

```bash
ssh-keygen -t ed25519 -a 100 -C "simon@simrobin.fr" -f ~/.ssh/id_ed25519_perso
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_perso
echo "simon@simrobin.fr namespaces=\"git\" $(cat ~/.ssh/id_ed25519_perso.pub)" >>~/.ssh/allowed_signers
```

Then declare it on each forge, both as an authentication key and as a signing key.

`install/ssh` writes the shared settings to `~/.ssh/config.d/dotfiles` and includes it from the top of `~/.ssh/config`, which stays hand-written for machine-specific hosts. Since OpenSSH keeps the first value it reads, the shared settings win over the local file. They pin the personal key to GitHub and gitlab.com, put the post-quantum key exchanges back ahead of the classical P-256 that macOS favors in `/etc/ssh/crypto.conf`, and add a key to the agent at its first use, with its passphrase read from the Keychain.

The agent is the one macOS starts through launchd for the whole session, apps included. Commit signing reads the key from it, possibly before any connection added it: `sources/_06_ssh` loads the keys whose passphrase is in the Keychain when the first shell opens.

```bash
./init -l ssh install
ssh -v -T git@github.com 2>&1 | grep 'kex: algorithm'    # mlkem768x25519-sha256
```

## Brew

Fix it with following command when it's broken.

```bash
sudo chown -R $(whoami) $(brew --prefix)/*
brew doctor
```
