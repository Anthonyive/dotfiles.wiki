Backup/sync dotfiles in my main computer using [Git Bare Repository](https://antelo.medium.com/how-to-manage-your-dotfiles-with-git-f7aeed8adf8b). In case of the post is not accessible, I will just copy its content below for future reference.

## Getting started

1. Create a `.dotfiles` folder in `$HOME`, which we'll use to track your dotfiles

```bash
git init --bare $HOME/.dotfiles
```

2. Create an alias called `dotfiles`

```bash
alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
```

3. Set git status to hide untracked files

```bash
dotfiles config --local status.showUntrackedFiles no
```

4. Add the alias to .bashrc (or .zshrc) so you can use it later

```bash
echo "alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'" >> $HOME/.bashrc
```

## Basic Usage

Now you can use regular git commands such as:

```bash
dotfiles status
dotfiles add .vimrc
dotfiles commit -m "Add vimrc"
dotfiles commit -am "<commit-message>" # equivalent to `-a -m`
dotfiles push
```

Note that `dotfiles` command should be used in `$HOME` like `~`.

## More improvements

Typing `dotfiles` commands every time is not fun. Also you may miss the convenient `git` commands `oh-my-zsh` provides. Add below aliases and function to `.zshrc` to convert commands like `dotfiles status` to `d gst`

```zsh
# Dotfiles backup aliases
alias dotfiles='git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
alias d='dotfiles'
# remap git aliases `g*` to `d g*` for dotfiles
# e.g. `gst` -> `d gst`
alias d='d ' # expand aliases after d
function d {
  if [[ $1 == "git" ]]; then shift; fi
  dotfiles "$@"
}
```

## Usage

Now you can use commands that start with `d` and combine with `git` aliases from [here](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git)

```bash
d status
d gst
d add .vimrc
d commit -m "Add vimrc"
d commit -am "<commit-message>" # equivalent to `-a -m`
d glola
d push
```
