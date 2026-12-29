# Jon Phenow's dotfiles

zsh (oh-my-zsh + starship), tmux (oh-my-tmux), ssh config, a few ruby/git
files, and scripts in `bin/`. Mostly macOS, but a shell should still start
cleanly on a Linux box that has none of the extras installed.

## Install

New machine:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/jphenow/dotfiles/main/script/bootstrap)"
```

That clones this repo to `~/.dotfiles` and runs `script/install`. Run it again any time
to bring a machine up to date:

```bash
~/.dotfiles/script/install --dry-run   # show what would change
~/.dotfiles/script/install             # apply; a second run says "Nothing to change"
~/.dotfiles/script/install --extras    # also the apps and dev libs in Brewfile.extras
```

Each step checks first and only acts when something is missing:

- **packages**: `brew bundle` with `Brewfile` on macOS (installs Homebrew if needed),
  or a short apt list plus a few upstream releases on Debian/Ubuntu (see below). Never
  upgrades.
- **shell**: zsh as login shell (skip with `--skip-chsh`), oh-my-zsh, and
  zsh-autosuggestions (cloned, then kept up to date).
- **links**: every `<topic>/<name>.symlink` to `~/.<name>`, every `<topic>/<name>.config`
  directory to `~/.config/<name>`. Anything in the way moves to
  `~/.dotfiles-backup/<timestamp>/`. `~/.ssh` stays a real directory with only the tracked
  `config` linked in; `~/.claude` likewise gets only `claude/claude.symlink`'s tracked
  entries (`CLAUDE.md`, `settings.json`, the status line script, and the `commands/` and
  `skills/` directories, linked whole). Broken links into this repo are removed.
- **config**: `~/.gitconfig` from `git/gitconfig.symlink.example` and the starship preset,
  only when missing. Fill in your name and email in `~/.gitconfig`.
- **nvim**: when nvim has no plugins yet, installs them at the commits in
  `lazy-lock.json`.

It doesn't `git pull` this repo; do that yourself before re-running.

`--skip-link PATH` (repeatable) leaves `~/PATH` alone. Skills already in
`~/.claude/skills` that this repo doesn't have, such as ones other tools installed, are
copied into `skills/` here when it becomes a link.

### On sprites

[sp](https://github.com/jphenow/sp) can clone this repo to each sprite, install it once
and pull it on every connect. In `~/.config/sprite/setup.conf` on the machine running `sp`:

```ini
[dotfiles]
repo = jphenow/dotfiles
install = script/install --skip-link .bashrc --skip-link .bash_profile --skip-link .claude/settings.json
```

The skipped files are ones the sprite needs its own copy of: its bash setup is fuller than
the one here, and `sp` writes sprite-only settings into `settings.json`. After a pull that
adds a new link or package, run `~/.dotfiles/script/install` with the same flags there.

On Ubuntu/Debian, apt covers most of the core tools and `build-essential` (treesitter
compiles its parsers with `cc`) (packages a release lacks, like `eza`
on 22.04, are skipped with a warning). Neovim (apt's is too old for LazyVim), starship,
mise and carapace come from their upstream releases or install scripts into `~/.local/bin`
instead, only when missing; delete one there to get the current release on the next run.
Karabiner and the iTerm files are macOS-only and aren't linked elsewhere.

## Optional tools

The shell checks for each of these and skips it when missing:

| Tool | Used for |
| --- | --- |
| [starship](https://starship.rs/) | prompt (without it you get zsh's default) |
| direnv | per-directory env |
| mise | language versions (shims on `PATH`) |
| carapace | completions for commands it has specs for |
| eza, bat, ripgrep | `ls`, `cat`, and `grep`/`ack`/`ag` aliases |
| neovim | `vim` alias |
| grc | colorized command output |
| cursor | `code` alias |
| [Claude Code](https://claude.com/claude-code) | Ctrl-Z command suggestion (`zsh/copilot.zsh`), `git aicm` commit messages, `claude` wrapper (`zsh/claude.zsh`) |
| gh | `gpo` (push and open the PR) |
| python3 | `tmux-snap` (save a tmux session under a label, restore it after a reboot) |

Delta as git's pager (not in the example gitconfig):

```bash
git config --global core.pager delta
git config --global interactive.diffFilter 'delta --color-only'
git config --global delta.navigate true
git config --global merge.conflictStyle zdiff3
```

Docker comes from docker.com.

## Machine-specific config (not in this repo)

The repo is public, so anything tied to work or home hosts lives in untracked
files that are picked up when present:

- `~/.zshrc.local`: sourced at the end of `.zshrc` (work helpers, project aliases)
- `~/.ssh/config.local`: `Include`d by the ssh config (LAN hosts)
- `~/.gitconfig`: copied from the example above
- `tmux.boot.sh`: gitignored work tmux layout
- Claude Code skills: global ones are tracked in `claude/claude.symlink/skills/`.
  Workspace ones go in `<workspace>/.claude/skills/` (e.g. a folder of work repos) and
  private global ones in `~/.claude/local/.claude/skills/`; the `claude` wrapper passes
  both with `--add-dir`, since Claude Code stops looking for skills at the repo root.

Private keys stay in `~/.ssh`, never in `ssh/ssh.symlink/`. Only `config` is tracked
there and `.gitignore` excludes everything else, but keep keys out of the repo anyway.

## Terminal

- iTerm: load `Default iTerm2 Profile.json` and `iTermKeyMap.itermkeymap` from this
  folder. Colors are tweaked from <https://www.iterm2material.design/>.
- Ghostty: its config isn't in this repo. The tmux sp-paste binding expects
  Cmd-Shift-V to send `M-C-v`.
- Font: `Menlo-Powerline.otf`.

## Checking changes

`script/test` checks syntax, shellcheck, that nothing private is tracked, the
installer's symlinking, and that zsh/tmux/ssh start cleanly on a bare machine.
CI runs it on Linux and macOS.

## Neovim

`nvim/nvim.config` is a [LazyVim](https://www.lazyvim.org/) config, linked to
`~/.config/nvim`. `lazy-lock.json` pins the plugins, so commit it after `:Lazy update`.
`script/install` installs them at those commits. If plugins were installed some other
way (just launching nvim takes most at their latest commit), run `:Lazy restore`.
nvim-treesitter is held on its `master` branch for the pinned LazyVim; drop
`lua/plugins/treesitter.lua` when upgrading LazyVim.

- Go support (gopls, gofumpt/goimports, Go tests) loads only when `go` is on `PATH`.
  Mason builds the Go tools with it.
- Tests via neotest: `<leader>tt` runs the file, `<leader>tr` the nearest test.
- Kept from the old vim config: `;` for `:`, `jj`/`kk` to escape, `Q` to reflow,
  `:RenameFile`, and `:PromoteToLet` (`<leader>p`). Leader is Space, LazyVim's default.

## Karabiner

`karabiner/karabiner.config` is linked to `~/.config/karabiner` (Karabiner wants the
directory linked, not the file). To use it:

```bash
brew install --cask karabiner-elements
open -a Karabiner-Elements   # then allow its driver and Input Monitoring when macOS asks
```

What it does: Caps Lock → Escape on every keyboard; Cmd⇄Option swapped on one
external keyboard (matched by its USB vendor/product ID); ⌘Q, ⌘H, ⌘M and ⌘Y
disabled; and Meh (⌃⌥⇧) + a key opens an app (T iTerm, A Chrome, S Slack, C Cursor,
B Messages, E Calendar, M Mail, Y Spotify). macOS can do the first two by itself
(System Settings → Keyboard → Keyboard Shortcuts → Modifier Keys), so Karabiner is
only needed for the rest. Karabiner writes its edits back here; its
`automatic_backups/` are gitignored.

## Not managed here

- `vim/init.vim` is the old vim-plug config, kept for reference; nothing links it.
- `bash/` holds older bash config; the zsh setup doesn't use it.

## Other useful tools

- [k9s](https://k9scli.io/)
- key-repeat for VS Code vim: https://vimforvscode.com/enable-key-repeat-vim
- shell history: https://atuin.sh/docs/advanced-install

## Inspo

- https://zaiste.net/posts/shell-commands-rust/
