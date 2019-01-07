## Introduction

Install the [Homebrew](https://brew.sh/) package manager. This will allow you to install almost any app from the command line.

Since we are smarter than the average bear we know that Mike McQuaid, who is a maintainer for Homebrew, also created [strap](https://github.com/MikeMcQuaid/strap). Strap is used by Github employees themselves to configure their machines. Strap is like installing Homebrew on steriods. It sets security settings, installs Homebrew and most importantly also:

- Installs dotfiles from a user's https://github.com/username/dotfiles repository and runs script/setup to configure them.
- Installs software from a user's Brewfile in their https://github.com/username/homebrew-brewfile repository or .Brewfile in their home directory.

Strap is the main foundation of our automated installation and configuration.

### brewfile

### Mac App Store

The Mac App Store command line interface, or [mas-cli](https://github.com/mas-cli/mas), will allow you to install and manage apps from the Mac App Store. This is really powerful.

If you’re setting up for the first time, you’ll have to install App Store software through the App Store itself, but if you’ve installed them before, you’ll be able to use Homebrew and Mas to install all your programs from the command line.

### Brewfile issues

1.  Delve does not install. https://github.com/go-delve/homebrew-delve/issues/17 Fix this by manually installing the cert (unzip the cached .tar.gz, run gencert which lives in scripts):

```sh
$ cd ~/Library/Caches/Homebrew
$ tar -zxvf delve-1.0.0-rc.1.tar.gz
$ cd delve-1.0.0-rc.1/scripts
$ ./gencert.sh
Password:
$ brew install go-delve/delve/delve
```

2.  Virtualbox does not install. https://github.com/caskroom/homebrew-cask/issues/39369 has a solution - follow the instructions [here](https://developer.apple.com/library/content/technotes/tn2459/_index.html) to enable the virtualbox kext. Then run: `brew cask reinstall --force virtualbox`
3.  Minikube does not install because it depends on Virtualbox...
