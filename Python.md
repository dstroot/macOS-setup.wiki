## Introduction

The latest version of MacOS, Mojave, comes with Python 2.7.10 out of the box. You do not need to install or configure anything else to use Python 2.

The version of Python that ships with MacOS is great for learning, but it’s not good for development. The version shipped with MaxOS may be out of date from the official current Python release, which is considered the stable production version.

### Doing it Right

Let’s install a real version of Python.

Before installing Python, you’ll need to install the Xcode Command Line Tools. These would have been installed for your by `strap`. However with Mojave I found I had to install the additional SDK headers. [More info](https://developer.apple.com/documentation/xcode_release_notes/xcode_10_release_notes#3035624)

This will all be scripted for us but here are the manual steps just in case:

XCode command line tools:

```sh
xcode-select --install
```

When running Mojave or higher (10.14+) you will also need to install the additional SDK headers:

```sh
sudo installer -pkg /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg -target /
```

### Pyenv

pyenv does not play well with Homebrew. Homebrew complains...

Here's how to fix that.
https://github.com/pyenv/pyenv/issues/106

Mainly we want Homebrew to install Python apps using the system install of Python. And then we can safely ignore the Homebrew warnings.

We do that with a special shell script called `brew` that wraps the real brew command in our '.dofiles/bin' directory. This is all built in already but documented here:

```sh
#!/bin/sh
# check if pyenv is available
# https://github.com/pyenv/pyenv/issues/106

if which pyenv > /dev/null 2>&1; then
  # assumes default location of brew in `/usr/local/bin/brew`
  /usr/bin/env PATH="${PATH//$(pyenv root)\/shims:/}" /usr/local/bin/brew "$@"
else
  /usr/local/bin/brew "$@"
fi
```

#### References

- [The Hitchhiker’s Guide to Python](https://docs.python-guide.org/)
