# Parmesian 🧀

**The lazy guy's admin edition** – a slim, headless Debian derivative for Linux admins and system operators.

Parmesian is 100% Debian-compatible. It ships only what is needed to set up and maintain infrastructure and deliberately comes without a graphical user interface. Boot it, log in, get things done.

More information: [www.parmesian.org](https://www.parmesian.org)

> **Note**
> This repository is a public mirror of a privately maintained project and exists for public releases only.
> Feel free to [open an issue](https://github.com/jagottsicher/parmesian/issues) here.

## Download

Images are published with every [release](https://github.com/jagottsicher/parmesian/releases/latest). Every image is hosted at `downloads.parmesian.org`.

| Edition | Purpose | Architectures |
|---|---|---|
| **Live** (`min.live.iso`) | Boot from it and try whether Parmesian fits your needs | `amd64`, `armhf`, `arm64` |
| **Netinst** (`netinst.iso`) | Install Parmesian to disk with the Debian installer | `amd64` |

## What you get

- Based on the current Debian stable release; the version number follows Debian (e.g. `13.8.0`)
- Terminal-only system, no desktop packages
- Admin basics preinstalled: `mc`, `tmux`, `nano`, `vim`, `htop`, `curl`, `wget`, `bash-completion`
- Sensible defaults: shared `tmux` configuration, `.bashrc`, `.nanorc` for new users and root
- Parmesian branding: hostname, `os-release`, `motd`, boot menu and splash screen
- Netinst: graphical installer entries removed, `openssh-server` installed by default

Release identifiers look like `13.8.0x322`: the Debian version followed by the hexadecimal build number.

## Naming

- **Name:** Parmesian, as we are not in Universe C-137.
- **Releases:** named after the Rick and Morty universe (Debian *sid* becomes *poopybutthole*).
- **Maturity grades** (planned), after the cheese:
  - 12 months, *Fresco*: mild and fresh
  - 24 months, *Vecchio*: classic, balanced
  - 36 months, *Stravecchio*: intense, full of umami
  - 48 months and more, *Riserva*: dry, with salt crystals and complex aromas

## Roadmap

Ideas that are not part of the images yet:

- Variants: *control desk*, *remote server*, and developer images (Go, Python, Java, C++, PHP, Rust, Node.js with neovim)
- More tools: `ansible`, `git`, `aerc`, `w3m`
- Optional cloud tooling: Google Cloud, AWS, Azure, Aliyun

## License

[Apache License 2.0](LICENSE)
