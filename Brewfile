# Installed by install/_packages (`brew bundle`), on macOS and on Linux (Bazzite
# ships Homebrew for command-line tools). Runtimes (node, python) come from mise,
# see config/mise/config.toml.
#
#   brew bundle check --file Brewfile      # is everything installed?
#   brew bundle cleanup --file Brewfile    # what is installed but not listed here

# Shell
brew "bash"
brew "bash-completion@2"
brew "tmux"
brew "fzf"
brew "zoxide"
brew "direnv"

# Everyday command-line tools
brew "make"
brew "openssl@3"
brew "curl"
brew "jq"
brew "yq"
brew "eza"
brew "bat"
brew "fd"
brew "ripgrep"
brew "shellcheck"
brew "go-task"

# Media: video and image conversion
brew "ffmpeg"
brew "imagemagick"

# Git and forges
brew "git"
brew "git-delta"
brew "gh"

# Secrets
brew "gnupg"
brew "pass"
brew "pass-otp"

# Toolchains and package managers
brew "mise"
# pnpm and yarn for the projects that do not pin them with mise
brew "corepack"
brew "ni"

# Claude Code: token-saving proxy, browser automation, TypeScript LSP plugin
brew "rtk"
brew "agent-browser"
brew "typescript-language-server"

if OS.mac?
  brew "mole"

  cask "orbstack"
  cask "raycast"
  cask "ghostty"
  cask "zed"
  cask "zen"
  cask "google-chrome"
  cask "slack"
  cask "notion"
  cask "figma"
  cask "iina"
  cask "handy"
  cask "appcleaner"
  cask "unnaturalscrollwheels"
end
