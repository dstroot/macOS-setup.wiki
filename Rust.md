# Installing Rust

[Rust](https://www.rust-lang.org/learn) is a systems programming language that runs blazingly fast, prevents segfaults, and guarantees thread safety.

### Installation

For installation it's advised to use `rustup`.  Rustup can be installed via Homebrew.  It is already in the Brewfile:

```shell
# rust
brew 'rustup-init'
```

Use the command `rustup-init` to install the Rust compiler (rustc) and the Rust package manager (cargo).

### Extend Cargo

run `cargo install cargo-edit` to install the cargo extension

### Rust Path

The Rust path should be set to `$HOME/.cargo/bin`.  It is already setup in the custom Oh My ZSH setup.  See below:

```shell
# Array of Paths
PATHDIRS=(
  $HOME/.dotfiles/bin:      # .dotfiles
  $HOME/.npm/bin:           # npm global dir
  $N_PREFIX/bin:            # n dir
  /usr/local/opt/python/libexec/bin: # Homebrew Python (this location in our path overrides native python)
  /usr/local/opt/ruby/bin:  # homebrew Ruby
  /usr/local/opt/sqlite/bin: # Homebrew Sqlite
  /usr/local/bin:           # Homebrew needs /usr/local/bin *before* usr/bin
  /usr/local/sbin:          # Homebrew needs /usr/local/sbin *before* usr/sbin
  /usr/bin:                 # macOS standard
  /bin:                     # macOS standard
  /usr/sbin:                # macOS standard
  /sbin:                    # macOS standard
  $HOME/.cargo/bin:         # Rust
  $GOPATH/bin:              # For go
  $GOROOT/bin               # For go
)
```

To verify you can run:

`rustc --version`