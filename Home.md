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

Stable [Releases](https://github.com/domsvoboda/xodus-nexus/releases) are
published for each component. The launcher discovers backend and runtime
updates on its own from the newest compatible release — current version
**0.2.0**.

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
