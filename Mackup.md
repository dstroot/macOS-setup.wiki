## Introduction

[Mackup](https://github.com/lra/mackup) is an open source dotfiles manager. It backs up your dotfiles to a sync'ed or backed up location and symlinks them back to their original places. I prefer a sync'ed location, that way the files are continuously backed up, rather than only when I do a Git commit and push. It also tends to keep me from committing things I shouldn't to Github.  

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
