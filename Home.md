# Xodus Nexus documentation

Xodus Nexus is an independent Microsoft Store PC game launcher for Linux,
built on [Xodus](https://github.com/xodus-gaming/xodus). It provides Store
browsing, entitlement-aware installs, a game library and a common launch path
for supported Windows.Desktop MSIXVC games.

The project uses two separately downloaded components:

- **Nexus backend** — a pinned, patched build of Xodus for authentication,
  entitlement checks, downloads and launch preparation.
- **Nexus runtime** — one shared runtime built on
  [Xodus Proton](https://github.com/xodus-gaming/Proton) and
  [Xodus XGameRuntime](https://github.com/xodus-gaming/xgameruntime), with
  additional Nexus compatibility patches.

The source for version **0.1.0** is public. Stable binary downloads will appear
on the [Releases page](https://github.com/domsvoboda/xodus-nexus/releases) after
the exact CI-built candidates complete release validation.

## Guides

- [[Getting started]] — installation, sign-in and game management
- [[Compatibility]] — manually tested titles and known limitations
- [[Development]] — building and contributing
- [[Releases]] — candidate verification and stable promotion
- [[Compatibility patches]] — backend and runtime architecture

## UI preview

![Xodus Nexus demo](https://raw.githubusercontent.com/domsvoboda/xodus-nexus/main/docs/screenshots/demo.gif)

The preview uses sample data. Store artwork and a title appearing in the UI are
not compatibility claims.

Xodus Nexus is not affiliated with Microsoft or Xbox. A valid entitlement is
required to download a game.
