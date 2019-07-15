# Things to think about:

Directories that are not in iCloud or backed up:
* Code
* Go
* Downloads

Manual setup:
* Time Machine


Manual Installs 
* Docker

# ==================

### Install your printer

1.  Install the printer software. //tower/Volumes/Software/Drivers
2.  Go ahead and manually install your printer via "System Preferences/Printers & Scanners".
3.  Print a test page.

### Components

- Anything with an extension of `.zsh` in `~/.oh-my-zsh/custom` will get automatically included into your shell.
- Anything in `~/.dotfiles/bin/` is in your `$PATH` and available everywhere.

### Manual Setup:

- Automatically Move Archives After Extraction in macOS
  - In macOS X Finder hit Command+Shift+G to summon “Go To Folder”, enter the following path the box: `/System/Library/CoreServices/Applications`
  - Locate and launch the app named “Archive Utility”
  - Pull down the “Archive Utility” menu and select “Preferences”
  - Choose the menu next to “After Expanding:” and set it to “move archive to…”
- [Install iTerm2 Themes](http://iterm2colorschemes.com/)
  ![Import](https://raw.githubusercontent.com/dstroot/dotfiles/master/img/iTerm2.png)
- If macOS finder runs very slowly: `rm ~/Library/Caches/CloudKit/CloudKitMetadata*;killall cloudd`
- Install docker https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac
- npm install --global pure-prompt

