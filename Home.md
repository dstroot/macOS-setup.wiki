![Logo](https://raw.githubusercontent.com/dstroot/macOS-setup/master/media/apple-1-150x150.png)

Welcome to the macOS-setup wiki! The place the start is the overview [here](https://dstroot.github.io/macOS-setup/). If you've already read that and want to jump right in start with the section about [bootstrapping](https://github.com/dstroot/macOS-setup/wiki/Bootstrapping) a new system.

The strap script is the main driver. It works like this:

```
Strap -> | Sets some configuration and security settings
             |-> | Disables Java in Safari (for better security)
                 | Enables the macOS screensaver password immediately (for better security)
                 | Enables the macOS application firewall (for better security)
                 | Enables full-disk encryption and saves the FileVault Recovery Key to the Desktop 
                 | Adds a Found this computer? message to the login screen (for machine recovery)
                 | Installs the latest macOS software updates (for better security)
         | Installs Xcode Command Line Tools
             |-> | Installs the Xcode Command Line Tools (for compilers and Unix tools)
                 | Agree to the Xcode license (for using compilers without prompts)
         | Installs Xcode Command Line Tools
             |-> | Installs the Xcode Command Line Tools (for compilers and Unix tools)
                 | Agree to the Xcode license (for using compilers without prompts)
         | Installs Homebrew
             |-> | Installs Homebrew (for installing command-line software)
                 | Installs Homebrew Bundle (for bundler-like Brewfile support)
                 | Installs Homebrew Services (for managing Homebrew-installed services)
                 | Installs Homebrew Cask (for installing graphical software)
         
         | Clones dotfiles from a user's https://github.com/username/dotfiles repository and runs script/setup to configure them. We leverage this to call other scripts.
         | Clones a user's https://github.com/username/homebrew-brewfile repository and installs software specified in the user's Brewfile (or from the .Brewfile in their home directory).
         | Set's up Git = set Git's name, email and GitHub token.
```