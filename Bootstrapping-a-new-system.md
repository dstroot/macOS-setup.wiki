## Here are the steps

1. **Backup**
    1. Backup the ~/code directory (use ~/.dotfiles/macos/rsync_command.sh)
    1. Backup the ~/go/dstroot directory (use ~/.dotfiles/macos/rsync_command.sh)
    2. Either backup or clear out ~/Downloads
1. **Install macOS** (in case this isn't a brand new system and you are reloading). The Setup Assistant will launch once you turn the computer on. Here you’ll enter your language, time zone, Apple ID, and so on. I choose not to use “Migration Assistant”, and set up my computer from scratch. 
    1. **Updates** The first thing you should do is update macOS to get the latest security updates and patches. Install all updates. Yes, seriously, even on a new system. Also **turn on automatic updates** - you will be prompted to do so on a new system.  NOTE: Strap does this below also.  
    1. **Check disk** Run Diskutil and check disk and repair permissions. Yup, we're anal here.
    1. **Capitalized user account** If you are really OCD and want a capitalized user account here's how to do it:
       - Create a temp user (I used `temp` for both user name and account name). Make sure the temp user is an administrator.
       - Log in using the temp account.
       - Go to System Preferences -> Users & Groups, and click the lock to be able to edit users.
       - Now create the user you actually want (using caps here will work!), and of course make it an admin account
       - Restart. Then log in with your newly created admin account and go through the setup process as normal
       - Go back into System Preferences -> Users & Groups and delete your temp account
    1. **iCloud** As part of the Setup Assistant it should have you sign into iCloud - let everything sync up. This is just part of the first sign on after you install macOS.  Make sure everything is downloaded here before you proceed: ![iCloud](https://github.com/dstroot/macOS-setup/blob/master/media/iCloud_files.png)
1. **Backup:** This is a brand new, fresh system. Do a full, complete backup as your starting point! Time Machine works pretty well. If using Time Machine open it's preferences and manually exclude: ~/Code and ~/Go (already backed up/managed elsewhere). :)
1. **Strap** Use "strap" to bootstrap your system. Strap sets appropriate MacOS security settings, performs MacOS updates, installs [Homebrew](https://brew.sh/), installs Xcode Command Line Tools (for compilers and Unix tools), configures GitHub, and clones your .dotfiles.  
    1. OK, here we go - open a browser window, go to [github.com](https://github.com/) and log into GiHub.
    1. Now go to [Strap](https://github.com/MikeMcQuaid/strap) and follow the directions to download a `strap.sh` that's been customized for you.
    1. Run Strap in Terminal.app with `bash ~/Downloads/strap.sh`. 
    1. After running Strap delete the customized `strap.sh` (it has a GitHub token in it) in Terminal.app with `rm -f ~/Downloads/strap.sh`.