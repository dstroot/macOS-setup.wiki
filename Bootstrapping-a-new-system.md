## Here are the steps

1. **Install macOS** (in case this isn't a brand new system and you are reloading). The Setup Assistant will launch once you turn the computer on. Here you’ll enter your language, time zone, Apple ID, and so on. I choose not to use “Migration Assistant”, and set up my computer from scratch. 
    1. **Updates** The first thing you should do is update macOS to get the latest security updates and patches. Install all updates. Yes, seriously, even on a new system. 
    1. Also **turn on all automatic updates**. 
    1. **Check disk** Run Diskutil and check the disk. Yup, we're anal here.
    1. **Capitalized user account** If you are really OCD and want a capitalized user account here's how to do it:
       - Create a temp user (I used `temp` for both user name and account name). Make sure the temp user is an administrator.
       - Log in using the temp account.
       - Go to System Preferences -> Users & Groups, and click the lock to be able to edit users.
       - Now create the user you actually want (using caps here will work!), and of course make it an admin account
       - Restart. Then log in with your newly created admin account and go through the setup process as normal
       - Go back into System Preferences -> Users & Groups and delete your temp account
    1. **iCloud** As part of the Setup Assistant it should have you sign into iCloud - let everything sync up. This is just part of the first sign on after you install macOS.  Make sure everything is downloaded here before you proceed: ![iCloud](https://github.com/dstroot/macOS-setup/blob/master/media/iCloud_files.png)
1. **Backup:** This is a brand new, fresh system. Do a full, complete backup as your starting point! If using Time Machine open its preferences and manually exclude: ~/Code, ~/Go, usr/local/Caskroom, and usr/local/Cellar (already backed up/managed elsewhere). :)
1. **Strap** Use "strap" to bootstrap your system. Strap sets appropriate MacOS security settings, performs MacOS updates, installs [Homebrew](https://brew.sh/), installs Xcode Command Line Tools (for compilers and Unix tools), configures GitHub, and clones your .dotfiles.  
    1. OK, here we go - open a browser window, go to [github.com](https://github.com/) and log into GitHub.
    1. Now go to [Strap](https://github.com/MikeMcQuaid/strap) and follow the directions to download a `strap.sh` that's been customized for you.
    1. Run Strap in Terminal.app with `bash ~/Downloads/strap.sh`. 
    1. After running Strap delete the customized `strap.sh` (it has a GitHub token in it) in Terminal.app with `rm -f ~/Downloads/strap.sh`.
1. Use the GitHub CLI to authenticate to GitHub: "gh auth login"                                                                                                   
    ? What account do you want to log into? GitHub.com
    ? What is your preferred protocol for Git operations on this host? HTTPS
    ? Authenticate Git with your GitHub credentials? Yes
    ? How would you like to authenticate GitHub CLI? Login with a web browser

    ! First copy your one-time code: 1EA8-A99A
    Press Enter to open github.com in your browser...
    ✓ Authentication complete.
    - gh config set -h github.com git_protocol https
    ✓ Configured git protocol
    ✓ Logged in as dstroot
1. You will likely need to run "p10k configure" in iTerm2 to configure your prompt