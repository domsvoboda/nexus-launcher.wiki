# Development

## Launcher

Use Node.js 22+ and a clean checkout:

```sh
npm ci
npm run build
npm run test:runtime-tools
npm run test:ci-tools
npm run dev
```

`npm run dist` builds the launcher-only AppImage. It does not embed the backend
or Nexus runtime.

Work on `feature/*` or `fix/*` branches and open a PR against `develop`.
Reviewed integration goes from `develop` to `main` in a separate PR. Green CI
creates candidates; it does not publish a stable release.

## Backend and runtime

The backend build is pinned by
[`assets/backend-source.lock.json`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/backend-source.lock.json).
It records the upstream Xodus commit, Rust version, Cargo lock hash, ordered
patches and patch hashes. The backend workflow builds the CLI and service plus
corresponding GPL source. Normal users download this precompiled package; local
source compilation is an advanced option.

The single Nexus runtime is reconstructed from pinned Xodus Wine, XGameRuntime,
nghttp2 and Xodus Proton sources. The complete clean-build recipe, patch order,
dependencies and test commands are in
[`scripts/SHARED_RUNTIME.md`](https://github.com/domsvoboda/xodus-nexus/blob/main/scripts/SHARED_RUNTIME.md).

Do not develop against an active game installation, personal saves or a user's
upstream Xodus checkout. Use clean build directories and isolated prefixes. CI
must not use a real Microsoft account or game saves.

## Demo screenshots

The renderer supports an account-free demo tour:

```sh
XODUS_DEMO=1 \
XODUS_DEMO_TOUR=1 \
XODUS_DEMO_CAPTURE_DIR=/absolute/output/path \
npm run dev
```

Use isolated `XDG_CONFIG_HOME` and `XDG_CACHE_HOME`. The five generated pages
contain sample state and are presentation assets, not gameplay evidence.

See [[Releases]] for exact-candidate validation and [[Compatibility patches]]
for the high-level patch architecture.
