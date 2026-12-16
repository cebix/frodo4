# Arch Linux package

Builds Frodo V4 from the upstream Git repository as the `frodo4-git` package.

## Build

Install the base build tools (if not already present):

```sh
sudo pacman -S --needed base-devel git
```

Build the package:

```sh
cd arch
makepkg -f
```

To build and install it (installing missing dependencies with `pacman`):

```sh
makepkg -si
```

Or install the built package manually:

```sh
sudo pacman -U frodo4-git-*.pkg.tar.zst
```

Generated files (`src/`, `pkg/`, `frodo4-git/`, `*.pkg.tar.zst`) are ignored by Git.
