# Getting started

## Install the launcher

Stable builds are published on
[GitHub Releases](https://github.com/domsvoboda/xodus-nexus/releases). When a
launcher release is available, the supported x86_64 installer is:

```sh
curl -fsSL https://raw.githubusercontent.com/domsvoboda/xodus-nexus/main/scripts/install.sh | bash
```

The installer adds the AppImage and its desktop entry. The AppImage intentionally
does not bundle the backend or Wine/Proton. Until the first stable binary release
is published, the public repository contains source and CI candidates only.

GTK 3, WebKitGTK 4.1 and a desktop secret service are required. The installer
handles the known packages on Arch-based, Debian/Ubuntu and Fedora systems.

## Install the backend and runtime

On first launch, open **Settings** and install:

1. **Nexus backend** — a checksum-verified, precompiled patched Xodus package.
2. **Nexus runtime** — the single shared runtime used by every game.

Normal installation does not require Rust, Cargo, Git or `protoc`. Both packages
are downloaded from Nexus Releases and validated before activation. Older
versioned packages remain available locally for rollback. Source-build controls
are available under **Advanced / Diagnostics** for developers.

## Sign in and install a game

Use **Sign in via Xodus**. The launcher can display the stored account name on
later starts, but that label alone is not a fresh online-token validation.

Search the **Store** and select **Install**. The backend checks the account's
actual purchase or subscription entitlement. Store listings can include bundles,
add-ons, console products or unsupported package formats; being listed does not
guarantee that a directly installable Windows.Desktop package exists.

The **Install Queue** shows full-game progress and errors. Finished or failed
entries can be removed without deleting downloaded game files. Existing
installations can also be imported into **My Library**.

## Play and manage games

Use **Play** in the library. Every title follows the same generic manifest-based
launch path and the same active runtime; there are no per-game runtime forks.
Each game keeps a separate compatibility prefix.

Right-click a library item to browse files, open custom settings, install or
update the VC++ prerequisite, or remove the game. Removal asks whether the files
should be kept. Verbose game logging is under **Settings → Advanced /
Diagnostics** and should normally remain disabled.

Xbox sign-in, cloud saves, anti-cheat and online services remain title-dependent.
See [[Compatibility]] for what was actually tested.

Default locations are:

```text
~/Games/Xodus Nexus/                    game installations
~/.local/share/xodus-nexus/runtimes/    runtime releases
~/.local/share/xodus-nexus/compatdata/  per-game prefixes
~/.local/share/xodus-nexus/logs/        launch logs
```

These locations can be changed in **Settings → Storage and launch paths**.
Redact account identifiers, tokens and private paths before sharing diagnostics.
