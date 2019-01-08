## Introduction

The script I run on really regular basis (every few days) is called `dot`. I think that name originally came from Zach Holman. It's easy to remember and I have used it for so many years its burned into me now.  This script keeps everything installed updated, tracks what is installed and it creates and pushes a git commit for your three key repos discussed in the overview:
- **[dotfiles](https://github.com/dstroot/dotfiles)** 
- **[homebrew-brewfile](https://github.com/dstroot/homebrew-brewfile)** 
- **[.macos](https://github.com/dstroot/.macos)** 

The other script is only run when setting up a new machine. It is called [setup](https://github.com/dstroot/dotfiles/blob/master/script/setup) (naturally) and it is called automatically by [Strap](https://github.com/MikeMcQuaid/strap). The steps in the script are explained below.  

### Maintenance script ([dot](https://github.com/dstroot/dotfiles/blob/master/bin/dot)):

`dot` is a simple script that keeps everything tip top. Occasionally run `dot` from time to time to keep your environment fresh and up-to-date. You can find this script in `~/.dotfiles/bin/`.

### Setup script ([setup](https://github.com/dstroot/dotfiles/blob/master/script/setup))

1. Installs .oh-my-zsh
1. Installs Google Fonts (may get rid of this as I don't use too many exotic fonts) 
1. Sets up Autofs - this is to map volumes on my NAS.  
1. Installs and uses Mackup to restore my .dotfiles. 
1. Installs the .macos repo and sets up my configuration
1. Installs Atom packages
1. Installs NPM global packages
1. Installs Ruby/Ruby Gems (managed by rbenv)
1. Installs Python (PIP) Stuff
1. Clones my favorite code repos

### Key Scripts called by [setup](https://github.com/dstroot/dotfiles/blob/master/script/setup)

- `~/.dofiles/npm/npm.sh` - installs node, npm and npm global modules
- `~/.dotfiles/ruby/gems.sh` - installs Ruby Gems.
- `~/.dotfiles/pip/pip.sh` - installs python pip modules.
- `~/.dotfiles/repos/repos.sh` - clones favorite repos
- `~/.macos/macos_defaults.sh` - sets all OSX defaults just the way I like 'em. ;)
  - Here is a good reference [OSX Default Values Command Reference](https://github.com/kevinSuttle/osxdefaults/blob/master/REFERENCE.md)

### Components

- Anything with an extension of `.zsh` in `~/.oh-my-zsh/custom` will get automatically included into your shell.
- Anything in `~/.dotfiles/bin/` is in your `$PATH` and available everywhere.




