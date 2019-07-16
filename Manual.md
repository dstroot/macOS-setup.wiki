### Before wiping a machine: directories that are not in iCloud or backed up:
* Code
* Go
* Downloads

### Manual Installs 
* We have to manually install Docker. [Docker](https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac)

### Install your printer
1.  Install the printer software. //tower/Volumes/Software/Drivers or [HP Drivers](https://support.hp.com/us-en/drivers/selfservice/hp-color-laserjet-pro-m452-series/7326532/model/7326533)
2.  Go ahead and manually install your printer via "System Preferences/Printers & Scanners".
3.  Print a test page.

### Manual Setup:
* Time Machine
  * Encrypt backup
  * Exclude ~/Code and ~/Go
- Automatically Move Archives After Extraction in macOS
  - In macOS X Finder hit Command+Shift+G to summon “Go To Folder”, enter the following path the box: `/System/Library/CoreServices/Applications`
  - Locate and launch the app named “Archive Utility”
  - Pull down the “Archive Utility” menu and select “Preferences”
  - Choose the menu next to “After Expanding:” and set it to “move archive to…”
- [Install iTerm2 Themes](http://iterm2colorschemes.com/)
  ![Import](https://raw.githubusercontent.com/dstroot/dotfiles/master/img/iTerm2.png)

### Troubleshooting
- If macOS finder runs very slowly: `rm ~/Library/Caches/CloudKit/CloudKitMetadata*;killall cloudd`


