# Compatibility architecture

Nexus Launcher uses [Xodus](https://github.com/xodus-gaming/xodus) for Microsoft
Store authentication and installation, with a shared runtime built on
[Xodus Wine](https://github.com/xodus-gaming/wine),
[Xodus XGameRuntime](https://github.com/xodus-gaming/xgameruntime) and
[Xodus Proton](https://github.com/xodus-gaming/Proton).

## Backend

The backend provides account authentication, license checks, package downloads
and launch preparation. Sign-in pages are hosted in an isolated launcher window;
credentials are stored in the desktop keyring.

Downloads support progress reporting, pause, resume and checkpoint recovery.
Launch preparation resolves executable paths and creates temporary launch views
without rewriting the original game installation.

The [backend source lock](https://github.com/domsvoboda/nexus-launcher/blob/main/assets/backend-source.lock.json)
lists the pinned source and active patches.
[Backend API and build reference](https://github.com/domsvoboda/nexus-launcher/blob/main/scripts/BACKEND.md)

## Runtime

All games use the same active Nexus Runtime. Its compatibility APIs cover
account and token handling, networking, Store licensing, package content,
task queues and save integration. Individual APIs and games can remain unsupported.

The [runtime source lock](https://github.com/domsvoboda/nexus-launcher/blob/main/scripts/runtime-patches.lock.json)
lists the active patches and source pins.
[Runtime build reference](https://github.com/domsvoboda/nexus-launcher/blob/main/scripts/SHARED_RUNTIME.md)

## Licenses and limits

The launcher is MIT-licensed. Backend releases include corresponding GPL source.
Runtime releases include component licenses and corresponding source.

A title appearing in the catalog or using a supported API does not guarantee
that it runs. See [[Compatibility]] for game results.
