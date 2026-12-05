# PackageKit

[![Build PackageKit](https://github.com/mastezont/PackageKit/actions/workflows/build-packagekit.yml/badge.svg)](https://github.com/mastezont/PackageKit/actions/workflows/build-packagekit.yml)
[![Latest Release](https://img.shields.io/github/v/release/mastezont/PackageKit)](https://github.com/mastezont/PackageKit/releases)


**PackageKit 1.4.1 `.deb` Builder for Linux Mint 22.x / Ubuntu 24.04 (Noble)**

Automated GitHub Actions workflow to compile upstream PackageKit 1.4.1 from official sources and package it as clean `.deb` packages compatible with Linux Mint 22.x (Wilma / Xia / Zara) and Ubuntu 24.04 LTS (Noble Numbat).

## Why This Exists

Ubuntu 24.04 LTS (and consequently Linux Mint 22.x) ships with an older PackageKit `1.2.8` release, which suffers from a long-standing bug ([PackageKit#452](https://github.com/PackageKit/PackageKit/issues/452)): after package updates, `pk-debconf-helper` enters a tight `poll()` busy-loop on `POLLHUP` descriptors, pinning one CPU core at 100% for 60 seconds until the watchdog timeout expires.

This issue was fixed upstream in PackageKit `1.3.7+` [`fc3a460`](https://github.com/PackageKit/PackageKit/commit/fc3a460). Since Ubuntu LTS releases do not backport non-security feature updates, this repository provides a reproducible CI pipeline to build PackageKit 1.4.1 `.deb` packages using Ubuntu 24.04's native `debian/` packaging metadata.

## What the Workflow Does

The GitHub Actions pipeline (`.github/workflows/build-packagekit.yml`) runs on `ubuntu-24.04` and performs the following steps:

1. Enables `deb-src` repositories and installs standard build dependencies (`apt-get build-dep packagekit`) plus new dependencies required by `1.4.x` (`libjansson-dev`, `docbook-xsl-ns`).
2. Downloads the official `PackageKit-1.4.1.tar.xz` tarball from [Freedesktop.org](https://www.freedesktop.org/software/PackageKit/releases/PackageKit-1.4.1.tar.xz) and verifies its [SHA-256](https://www.freedesktop.org/software/PackageKit/releases/PackageKit-1.4.1.tar.xz.sha256sum) checksum.
3. Fetches the `debian/` packaging directory from the stock Ubuntu 24.04 `packagekit` source package.
4. Adapts the packaging metadata for version `1.4.1`:
   - Removes outdated Ubuntu `1.2.8` patches (`debian/patches`).
   - Drops the obsolete `1.2.8` symbols table (`debian/*.symbols`) so `dpkg-gensymbols` generates an accurate symbol list for `1.4.1`.
   - Updates `packagekit-tools.install` to package the new `pkgcli` binary, man page, and bash-completion script (replacing legacy `pkcon` and `pkmon`).
   - Updates header paths in `libpackagekit-glib2-dev.install`.
5. Builds binary `.deb` packages using `dpkg-buildpackage -us -uc -b` and uploads them to GitHub Actions Artifacts.

## How to Build

1. Fork or clone this repository.
2. Go to the **Actions** tab → select **Build PackageKit 1.4.1 .deb for Linux Mint 22.x** → click **Run workflow**.
3. Once completed, download the `packagekit-1.4.1-debs` archive from the **Artifacts** section at the bottom of the workflow run page.

## Installation (Linux Mint 22.x / Ubuntu 24.04)

Extract the downloaded archive into a temporary directory and install only the runtime packages (skipping `-dev` and `-doc` packages unless needed):

```bash
mkdir ~/pk-1.4.1 && cd ~/pk-1.4.1
unzip /path/to/packagekit-1.4.1-debs.zip
sudo apt install ./packagekit_1.4.1*.deb ./packagekit-tools_1.4.1*.deb ./libpackagekit-glib2-18_1.4.1*.deb ./gir1.2-packagekitglib-1.0_1.4.1*.deb ./gstreamer1.0-packagekit_1.4.1*.deb
```

Restart the daemon and verify the installation:

```bash
sudo systemctl restart packagekit
pkgcli --version
```

*(Optional)* Hold the installed packages to prevent unintended overwrites during `apt` operations:

```bash
sudo apt-mark hold packagekit packagekit-tools libpackagekit-glib2-18 gir1.2-packagekitglib-1.0 gstreamer1.0-packagekit
```

## Important Notes & Caveats

- **CLI Change (`pkcon` → `pkgcli`):** Upstream PackageKit `1.4.x` replaced `pkcon` and `pkmon` with `pkgcli`. If you have custom scripts calling `pkcon`, update them to use `pkgcli`.
- **System Upgrade (`mintupgrade`):** Before upgrading to a future major release of Linux Mint (e.g., Mint 23), unhold and revert these packages to the official repository versions first.

## Rollback to Stock Packages

If you ever need to revert to the official Linux Mint / Ubuntu packages:

```bash
sudo apt-mark unhold packagekit packagekit-tools libpackagekit-glib2-18 gir1.2-packagekitglib-1.0 gstreamer1.0-packagekit
sudo apt install --allow-downgrades -t noble packagekit packagekit-tools libpackagekit-glib2-18 gir1.2-packagekitglib-1.0 gstreamer1.0-packagekit
```

## License

The CI workflow and packaging adaptations in this repository are provided as-is under the MIT License. PackageKit itself is licensed under the GPL-2.0-or-later / LGPL-2.1-or-later.
# PackageKit

**PackageKit 1.4.1 `.deb` Builder for Linux Mint 22.x / Ubuntu 24.04 (Noble)**

Automated GitHub Actions workflow to compile upstream PackageKit 1.4.1 from official sources and package it as clean `.deb` packages compatible with Linux Mint 22.x (Wilma / Xia / Zara) and Ubuntu 24.04 LTS (Noble Numbat).

## Why This Exists

Ubuntu 24.04 LTS (and consequently Linux Mint 22.x) ships with an older PackageKit `1.2.8` release, which suffers from a long-standing bug (`PackageKit/PackageKit#452`): after package updates, `pk-debconf-helper` enters a tight `poll()` busy-loop on `POLLHUP` descriptors, pinning one CPU core at 100% for 60 seconds until the watchdog timeout expires.

This issue was fixed upstream in PackageKit `1.3.7+` (`fc3a460`). Since Ubuntu LTS releases do not backport non-security feature updates, this repository provides a reproducible CI pipeline to build PackageKit 1.4.1 `.deb` packages using Ubuntu 24.04's native `debian/` packaging metadata.

## What the Workflow Does

The GitHub Actions pipeline (`.github/workflows/build-packagekit.yml`) runs on `ubuntu-24.04` and performs the following steps:

1. Enables `deb-src` repositories and installs standard build dependencies (`apt-get build-dep packagekit`) plus new dependencies required by `1.4.x` (`libjansson-dev`, `docbook-xsl-ns`).
2. Downloads the official `PackageKit-1.4.1.tar.xz` tarball from [Freedesktop.org](https://www.freedesktop.org/software/PackageKit/releases/PackageKit-1.4.1.tar.xz) and verifies its [SHA-256](https://www.freedesktop.org/software/PackageKit/releases/PackageKit-1.4.1.tar.xz.sha256sum) checksum.
3. Fetches the `debian/` packaging directory from the stock Ubuntu 24.04 `packagekit` source package.
4. Adapts the packaging metadata for version `1.4.1`:
   - Removes outdated Ubuntu `1.2.8` patches (`debian/patches`).
   - Drops the obsolete `1.2.8` symbols table (`debian/*.symbols`) so `dpkg-gensymbols` generates an accurate symbol list for `1.4.1`.
   - Updates `packagekit-tools.install` to package the new `pkgcli` binary, man page, and bash-completion script (replacing legacy `pkcon` and `pkmon`).
   - Updates header paths in `libpackagekit-glib2-dev.install`.
5. Builds binary `.deb` packages using `dpkg-buildpackage -us -uc -b` and uploads them to GitHub Actions Artifacts.

## How to Build

1. Fork or clone this repository.
2. Go to the **Actions** tab → select **Build PackageKit 1.4.1 .deb for Linux Mint 22.x** → click **Run workflow**.
3. Once completed, download the `packagekit-1.4.1-debs` archive from the **Artifacts** section at the bottom of the workflow run page.

## Installation (Linux Mint 22.x / Ubuntu 24.04)

Extract the downloaded archive into a temporary directory and install only the runtime packages (skipping `-dev` and `-doc` packages unless needed):

```bash
mkdir ~/pk-1.4.1 && cd ~/pk-1.4.1
unzip /path/to/packagekit-1.4.1-debs.zip
sudo apt install ./packagekit_1.4.1*.deb ./packagekit-tools_1.4.1*.deb ./libpackagekit-glib2-18_1.4.1*.deb ./gir1.2-packagekitglib-1.0_1.4.1*.deb ./gstreamer1.0-packagekit_1.4.1*.deb
```

Restart the daemon and verify the installation:

```bash
sudo systemctl restart packagekit
pkgcli --version
```

*(Optional)* Hold the installed packages to prevent unintended overwrites during `apt` operations:

```bash
sudo apt-mark hold packagekit packagekit-tools libpackagekit-glib2-18 gir1.2-packagekitglib-1.0 gstreamer1.0-packagekit
```

## Important Notes & Caveats

- **CLI Change (`pkcon` → `pkgcli`):** Upstream PackageKit `1.4.x` replaced `pkcon` and `pkmon` with `pkgcli`. If you have custom scripts calling `pkcon`, update them to use `pkgcli`.
- **System Upgrade (`mintupgrade`):** Before upgrading to a future major release of Linux Mint (e.g., Mint 23), unhold and revert these packages to the official repository versions first.

## Rollback to Stock Packages

If you ever need to revert to the official Linux Mint / Ubuntu packages:

```bash
sudo apt-mark unhold packagekit packagekit-tools libpackagekit-glib2-18 gir1.2-packagekitglib-1.0 gstreamer1.0-packagekit
sudo apt install --allow-downgrades -t noble packagekit packagekit-tools libpackagekit-glib2-18 gir1.2-packagekitglib-1.0 gstreamer1.0-packagekit
```

## License

The CI workflow and packaging adaptations in this repository are provided as-is under the MIT License. PackageKit itself is licensed under the GPL-2.0-or-later / LGPL-2.1-or-later.
