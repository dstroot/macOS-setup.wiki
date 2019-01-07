## Introduction

Dotfiles, so called because the filename begins with a `.` are found in a user's home directory. These files are normally hidden from view and are created/modified as you install and configure your machine. They are basically configuration files.  

Initially people created a directory called `.dotfiles` in their home directory, moved their dotfiles there, and symlinked them back to their original locations. Then they turned this into a git repository so they can save and version changes, back them up to GitHub, and use them across machines. Pretty cool right?

Well there are some downsides to this approach:

- Your configuration is only backed up when you do a commit and a push. If you don't do this often your most recent changes are not saved.
- Since these are your configuration files they could have sensitive information in them like API keys, passwords and such. You can pay for private repositories on GitHub, or go through hoops to make sure your confidential data is not committed. However if it's not committed in a repository where is it? Is it backed up somewhere?
- By focusing on dotfiles there are a number of other things that don't get backed up. You can address them in a similar way - moving the files into your dotfiles folder and symlinking them back but **you** have to be aware of them first. For example which Atom or Visual Studio Code packages do you have installed?

## Enter [Mackup](https://github.com/lra/mackup):

Mackup takes your dotfiles and backs them up to Dropbox or iCloud and then symlinks them back as discussed above. But it's also much more than that - it **understands applications and where they store configuration data** and how to save it.

NOTE: I have moved away from using Dropbox due to [this](http://applehelpwriter.com/2016/08/29/discovering-how-dropbox-hacks-your-mac/). I am now trying to use just iCloud.

Advantages:

- iCloud and Dropbox are private by default (if you trust their security) so you don't have to worry about your private information being committed to a public github repository.
- iCloud and Dropbox sync automatically - so your dotfiles are **automatically and continously** backed up from that point forward.
- Mackup understands applications and where they stash configuration data and **also** backs that up for you.

### What does it do

- Back ups your application settings in a safe directory (e.g. iCloud, Dropbox)
- Syncs your application settings among all your workstations
- Restores your configuration on any fresh install in one command line

### Supported Storage Types

- Dropbox
- Google Drive
- iCloud
- Box
- Anything able to sync a folder (e.g. Git)
