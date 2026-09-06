Welcome to the polygot wiki!

```zsh
# Spy less
export PACT_DO_NOT_TRACK=true
export NEXT_TELEMETRY_DISABLED=1
export HOMEBREW_NO_AUTO_UPDATE=1

export EDITOR=vi
export PAGER='less -R -F -X'

# ZSH history tuning
# Increase ZSH command history limits
HISTSIZE=1000000       # Keep 1,000,000 commands in memory
SAVEHIST=1000000       # Save 1,000,000 commands to disk
HISTFILE=~/.zsh_history # Path to history file (default, but explicit is good)

# Optional: Improve history behavior
setopt appendhistory     # Append to history file (instead of overwriting)
setopt sharehistory      # Share history across all terminal sessions
setopt hist_ignore_dups  # Ignore duplicate commands
setopt hist_reduce_blanks # Remove extra spaces from commands

## Ed aliases
# alias code='open -b com.microsoft.VSCode' # if macos

alias reload="source ~/.zshrc"

# enable color support of ls and also add handy aliases
if [[ -x /usr/bin/dircolors ]]; then
  # Load dircolors: use ~/.dircolors if it exists, otherwise use system default
  if [[ -r ~/.dircolors ]]; then
    eval "$(dircolors -b ~/.dircolors)"
  else
    eval "$(dircolors -b)"
  fi

  alias ls='ls --color=auto'
  # alias dir='dir --color=auto'
  # alias vdir='vdir --color=auto'

  alias grep='grep --color=auto'
  alias fgrep='fgrep --color=auto'
  alias egrep='egrep --color=auto'
fi

# Extra GIT
alias gs="git status -sbuall"
alias ga='git add'
alias gc='git commit --verbose'
alias gd='git diff'
alias gds='git diff --staged'

function git_branch_date {
  git branch -vv --color=always | sed s/\*// | while read; do
    # The underscore is because the active branch is preceded by a '*', and
    # for awk I need the columns to line up. The perl call is to strip out
    # ansi colors; if you don't pass --color=always above you can skip this
    local branch=$(echo "$REPLY" | awk '{print $1}' | perl -pe 's/\e\[?.*?[\@-~]//g')
    # git log fails when you pass a detached head as a branch name.
    # Hide the error and get the date of the current head.
    local branch_modified=$(git log -1 --format=%ci "$branch" 2> /dev/null || git log -1 --format=%ci)
    echo -e "$branch_modified $REPLY"
    # cut strips the time and timezone columns, leaving only the date
  done | sort -r | cut -d ' ' -f -1,4-
}

function git_rm_all_gone_branches {
  git for-each-ref --format '%(refname:short) %(upstream:track)' | awk '$2 == "[gone]" {print $1}' | xargs git branch -D
  git_branch_date
}

function _git_default_branch {
  git rev-parse --abbrev-ref origin/HEAD | cut -d '/' -f 2
}

function git_pull_prune {
  git checkout $(_git_default_branch) # git config --get init.defaultBranch gets the future
  git pull
  git fetch --prune
  git_rm_all_gone_branches
}

alias gl="git log --graph --pretty=\"format:%C(yellow)%h%Cblue%d%Creset %s %C(white) %an, %ar%Creset\""
alias ghist="gl --all"
alias gbrmgone=git_rm_all_gone_branches
alias gbs=git_branch_date
alias gpp=git_pull_prune

alias be="bundle exec"

alias gpull='branch=$(git rev-parse --symbolic-full-name --abbrev-ref HEAD) && git fetch && git reset --hard "origin/$branch"'

function _git_authors { # format "shortcut name <email>"
  echo "alias Fname Lname <email@host.tld>
another"
}

function _git_ca { # usage "_git_ca alias alias"  output "co: Fname <email>... Fname2 <email>...
  for author in "$@"; do
    echo "Co-Authored-By: $(_git_authors | grep -i "^$author" | cut -d ' ' -f 2- )"
  done
}

function git_authors { # usage "git_authors" outputs all without shortcuts
  _git_authors | while read line; do
    trimmed_line=$(echo $line | cut -d ' ' -f 2-)
    echo "Co-Authored-By: $trimmed_line"
  done
}

function git_co_author { # usage "git_co_author alias alias" amends your commit with Fname1 + Fname2 and shows it back to you.
  git commit --amend --no-edit -m "$(git log -1 --pretty=%B)

$(_git_ca $@)"
  # git log -1 --pretty=%B # check output
}

# https://github.com/nvm-sh/nvm#zsh
autoload -U add-zsh-hook
load-nvmrc() {
  local nvmrc_path
  nvmrc_path="$(nvm_find_nvmrc)"

  if [ -n "$nvmrc_path" ]; then
    local nvmrc_node_version
    nvmrc_node_version=$(nvm version "$(cat "${nvmrc_path}")")

    if [ "$nvmrc_node_version" = "N/A" ]; then
      nvm install
    elif [ "$nvmrc_node_version" != "$(nvm version)" ]; then
      nvm use
    fi
  elif [ -n "$(PWD=$OLDPWD nvm_find_nvmrc)" ] && [ "$(nvm version)" != "$(nvm version default)" ]; then
    echo "Reverting to nvm default version"
    nvm use default
  fi
}
add-zsh-hook chpwd load-nvmrc
load-nvmrc
# end https://github.com/nvm-sh/nvm#zsh

autoload -Uz compinit
compinit

# from https://github.com/ohmyzsh/ohmyzsh/blob/master/plugins/safe-paste/safe-paste.plugin.zsh
autoload -Uz is-at-least
if is-at-least 5.1; then
  set zle_bracketed_paste  # Explicitly restore this zsh default
  autoload -Uz bracketed-paste-magic
  zle -N bracketed-paste bracketed-paste-magic
  # return  ### The rest of this file is NOT executed on zsh version >= 5.1 ###
fi

# Helper function to source a file from multiple possible locations
function load_first_of {
  local plugin_name=$1
  shift
  local -a dirs=("$@")
  local d

  for d in "${dirs[@]}"; do
    if [[ -f "$d" ]]; then
      source "$d"
      return 0
    fi
  done
  echo "Warning: Could not find plugin $plugin_name in any provided paths."
  return 1
}

load_first_of "autosuggestions" \
  "$(brew --prefix 2>/dev/null)/share/zsh-autosuggestions/zsh-autosuggestions.zsh" \
  "/usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh" \
  "$HOME/.local/share/zsh-autosuggestions/zsh-autosuggestions.zsh"

load_first_of "syntax-highlighting" \
  "$(brew --prefix 2>/dev/null)/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh" \
  "/usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh" \
  "$HOME/.local/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh"

```

```toml
# ~/.config/starship.toml
# all defaults from starship init
```

```gitconfig
[user]
  name = me
  email = me
  signingkey = /Users/me/.ssh/id_ed25519.pub
[color]
  ui = auto
[alias]
  co = checkout
  ci = commit
  st = status
  br = branch
  ls = ls-files
  wc = whatchanged
  hist = log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short
  type = cat-file -t
  dump = cat-file -p
  last = log -n 1 HEAD
  wdiff = diff --word-diff
  unstage = reset HEAD --
  contributors = shortlog -s -n
  praise = blame
[github]
  organization = me
  user = me
[filter "media"]
  required = true
  clean = git media clean %f
  smudge = git media smudge %f
[diff "gpg"]
  textconv = gpg --quiet --no-tty --decrypt
[color "diff"]
  meta = white bold
[column]
  ui = auto
[branch]
  sort = -committerdate
[tag]
  sort = version:refname
[init]
  defaultBranch = main
[diff]
  wsErrorHighlight = all
  algorithm = histogram
  colorMoved = plain
  mnemonicPrefix = true
  renames = true
[core]
  excludesfile = /Users/me/.global_ignore
[push]
  default = current
[pull]
  rebase = false
[gpg]
  format = ssh
[gpg "ssh"]
  allowedSignersFile = /Users/me/.ssh/allowed_signers
[commit]
  gpgSign = true
[mailmap]
  file = /Users/me/.mailmap
```