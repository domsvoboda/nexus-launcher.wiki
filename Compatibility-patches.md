# Compatibility patches

Xodus Nexus builds on upstream
[Xodus](https://github.com/xodus-gaming/xodus),
[Xodus Wine](https://github.com/xodus-gaming/wine),
[Xodus XGameRuntime](https://github.com/xodus-gaming/xgameruntime) and
[Xodus Proton](https://github.com/xodus-gaming/Proton). Nexus maintains a pinned,
reviewable patch line while keeping one backend and one runtime for all games.
There are no game-name or Store-ID runtime forks.

All patches are developed with upstream contribution in mind. Where an
upstream issue or PR exists it is linked below. Managed builds never modify
the user's upstream checkout; the launcher records which patches (and upstream
commits) each managed build contains.

## Patch overview

The locked line applies to two components:

| Patch | Component | Fixes |
|---|---|---|
| [`xodus-linux-run.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-linux-run.patch) | Xodus CLI | `run` does not support Unix launches |
| [`xodus-offline-mirror.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-offline-mirror.patch) | Xodus CLI | Offline launches need a writable, temporary launch view |
| [`xodus-account-status.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-account-status.patch) | Xodus CLI | GUI cannot show the stored account name |
| [`xodus-streaming-cache-flush.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-streaming-cache-flush.patch) | Xodus CLI | Race in the streaming cache panics large installs |
| [`xodus-launch-chain.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-launch-chain.patch) | Xodus CLI | Nested/child executables cannot start |
| [`xodus-memfd-path.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-memfd-path.patch) | Xodus CLI | Exe map entries need Unix names; signal exits reported as `0` |
| [`xodus-real-launch-images.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-real-launch-images.patch) | Xodus CLI | Protected launchers need the real materialized executable image |
| [`xodus-store-license.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xodus-store-license.patch) | Xodus CLI | `XStoreQueryLicenseTokenAsync` needs real Store license receipts |
| [`xgameruntime-shared-foundation.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xgameruntime-shared-foundation.patch) | XGameRuntime | Full PR #28 + account/token/Store/package/event/cloud-save line |
| [`xgameruntime-taskqueue-lifecycle-experimental.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xgameruntime-taskqueue-lifecycle-experimental.patch) | XGameRuntime | Queue termination announced before callbacks drain |
| [`xgameruntime-async-provider-experimental.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/xgameruntime-async-provider-experimental.patch) | XGameRuntime | Async provider completion/lifetime handling |
| [`wine-winhttp-http2.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/wine-winhttp-http2.patch) | Wine | WinHTTP lacks HTTP/2; title services negotiate it |
| [`wine-winhttp-private-diagnostics-disabled.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/wine-winhttp-private-diagnostics-disabled.patch) | Wine | Historical body-fragment logger can leak tokens |
| [`wine-mscoree-mono-path-bounds.patch`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/wine-mscoree-mono-path-bounds.patch) | Wine | Stack overflow in Mono discovery path concatenation |

Exact upstream commits, ordered patch hashes, toolchain versions and source
locks are recorded in
[`assets/backend-source.lock.json`](https://github.com/domsvoboda/xodus-nexus/blob/main/assets/backend-source.lock.json)
and
[`scripts/runtime-patches.lock.json`](https://github.com/domsvoboda/xodus-nexus/blob/main/scripts/runtime-patches.lock.json).

## Nexus backend

The backend uses a fixed upstream Xodus commit (patch line `linux-run-v9`)
and the eight ordered, SHA-256-verified patches above. The original game
installation is never rewritten; launch views are temporary and removed after
Wine exits.

### `xodus-linux-run.patch`

Implements launching on Unix. The CLI stages a small launch stub, hands the
decrypted executable to Wine through the `WINE_DLL_FILE_MAP` memfd mapping and
execs the Wine binary directly — a wrapper process would close the inherited
memfd descriptors before Wine could read them. A PlayFab authorization header
is injected when available, and the target market is passed through.

### `xodus-offline-mirror.patch`

Creates a temporary mirrored directory tree for offline launches, materializes
the target under its original filename, maps encrypted sibling PE files to
their decrypted memfds, launches the target and removes the mirror after Wine
exits. The route is metadata-driven and contains no game title or Store ID.

### `xodus-account-status.patch`

Adds a read-only subcommand that reports whether Xodus has stored credentials
and the stored username. It lets the launcher restore the account label after
an application restart without touching tokens or the keychain.

### `xodus-streaming-cache-flush.patch`

Upstream `PrefixCacheFile` could publish `cached_len` after Tokio queued a
file write but before a separate reader could see those bytes, so large
streaming installs panicked with `cache ended before cached_len`. The patch
flushes each pending chunk before publishing its cached length.

### `xodus-launch-chain.patch`

Titles frequently start child executables (launchers, anti-cheat setup, crash
reporters) from inside the package. With encrypted siblings these children
cannot be found or decrypted on demand. The patch materializes the whole
launch chain: it builds a temporary launch view for the nested executables,
rejects path components that would escape the package (`../`), and removes
the view after the game exits.

### `xodus-memfd-path.patch`

Aligns the CLI's exe map with the Wine-side memfd naming: entries carry Unix
paths, which is what the wineserver file map matches against. It also
preserves conventional shell exit status — a signal termination no longer
reports success (`0`) to the launcher.

### `xodus-real-launch-images.patch`

Generic protected launchers verify the executable image they are about to
run. The patch materializes the actual game executable in the temporary
launch view under its original name instead of redirecting it to a stub,
while keeping the original encrypted sibling DLL mappings intact. The game's
genuine launcher and anti-cheat setup are never bypassed or rewritten.

### `xodus-store-license.patch`

`xodus-service` gains a dedicated `store_license` dispatcher. The game's
`XStoreQueryLicenseTokenAsync` request — answered by the runtime provider from
the shared-foundation patch — is fulfilled by exchanging genuine MSA
device/user tokens with `licensing.mp.microsoft.com/v8.0/licenseToken` and
returning Microsoft's signed receipt unchanged. No locally generated tokens
or entitlement grants; requests are validated and bounded (timeouts and
response caps). Titles that gate their identity or session flow on a Store
license receipt need this — without it the title identity service rejects
the session.

## Nexus runtime

The runtime clean-build line combines the six locked patches above against
pinned
[Wine](https://github.com/xodus-gaming/wine) and
[XGameRuntime](https://github.com/xodus-gaming/xgameruntime) commits, with
pinned [nghttp2](https://github.com/nghttp2/nghttp2) 1.70.0. The full recipe,
source locks, checksums, licenses, limitations and native test counts are
documented in
[`scripts/SHARED_RUNTIME.md`](https://github.com/domsvoboda/xodus-nexus/blob/main/scripts/SHARED_RUNTIME.md).

### `xgameruntime-shared-foundation.patch`

Exports the full upstream
[PR #28](https://github.com/xodus-gaming/xgameruntime/pull/28) line plus the
subsequent development increments against pinned xgameruntime `64aebcab`,
including:

- `XNetworking` connectivity hints — previously `E_NOTIMPL`, which made Unreal
  GDK titles stop at `Could not initialize libcurl (result=2)`
  ([upstream issue #25](https://github.com/xodus-gaming/xgameruntime/issues/25));
- the offline `XTaskQueue`/`XAsync` implementation with blocking dispatch and
  termination wakeup ([upstream issues #21](https://github.com/xodus-gaming/xgameruntime/issues/21),
  [#12](https://github.com/xodus-gaming/xgameruntime/issues/12));
- the corrected `XUserAdd`/handle contract — out handles always initialized,
  `SignedIn` describing platform identity, initial sign-in reported through
  `XUserAddResult`, no fabricated account-change events;
- an authenticated loopback TCP bridge to `xodus-service` (Wine's Winsock
  returns `WSAEAFNOSUPPORT` for the PR #28 `AF_UNIX` socket), started with a
  per-launch socket directory and a random-key-protected local bridge that
  stops with the game;
- an endpoint fallback that resolves tokens for unlisted Xbox services (for
  example the Real-Time Activity websocket) through the same XSTS flow;
- `XPackageGetUserLocale` from the per-title `XODUS_PACKAGE_LOCALE`;
- account, token, Store, package, event, system and cloud-save API support.

The source lock verifies all 23 changed or added XGameRuntime files after
applying the increments below.

### `xgameruntime-taskqueue-lifecycle-experimental.patch`

Prevents composite queue termination from announcing completion before
callbacks drain, retains queues while callbacks are pending, protects
shared-port lists and corrects submission/termination monitor notifications.
Included in the clean shared-runtime recipe; applied after the foundation and
before the XAsync provider increment.

### `xgameruntime-async-provider-experimental.patch`

Experimental provider error/completion handling and runtime-owned blocks,
with focused native ABI regressions. Requires the queue increment above.
Complete XAsync cancellation and resource reclamation remain unfinished.

### `wine-winhttp-http2.patch`

A native HTTP/2 implementation for Wine's `winhttp`, developed and tested
against the real title services (regression suite: 14 checks) with a portable
pinned nghttp2 dependency. Remaining transport gaps include chunked uploads,
multiplexing (single HTTP/2 stream per connection), proxy and client
certificate support.

### `wine-winhttp-private-diagnostics-disabled.patch`

Disables the historical WinHTTP body-fragment logger so request bodies —
which can contain authorization tokens — are not written to diagnostics.

### `wine-mscoree-mono-path-bounds.patch`

`mscoree`'s Mono discovery writes `path + "\bin\libmono-2.0-*.dll"` into a
`MAX_PATH` buffer supplied by the caller. With a managed runtime installed
under a long release directory the concatenation ran past the buffer and
corrupted the stack. The patch fails discovery cleanly when the composed
path would not fit.

### `windows.web.dll`

`windows.web.dll` is rebuilt from the pinned Wine sources because the stock
JSON stub can return `E_NOTIMPL` after a successful HTTP response, breaking
sign-in and cloud-save handling.

### Research-only patches

`xgameruntime-xuser-state.patch` and `xgameruntime-xuser-guest.patch`
(`XUserGetState`, `XUserGetIsGuest`) are retained for upstream discussion
only and are **not part of shipped runtime builds**; the state patch crashed
a tested title at its in-game offline choice.

## Easy Anti-Cheat

Nexus keeps the game's genuine launcher and discovers Valve's official Proton
Easy Anti-Cheat compatibility component when installed. It does not
redistribute EAC, enable a null client, patch a game's executable or fabricate
server attestation. Support still depends on the title's Linux-compatible EAC
deployment. See [[Compatibility]] for observed results.

## Boundaries

Automated ABI and transport tests do not prove that a game signs in, retrieves
saves or completes an online match. Partial GDK API implementations are
described as partial, and every stable runtime/backend candidate must be
tested as the exact artifact that will be promoted.
