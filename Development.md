# Development

Nexus Launcher is built with Rust and Slint. For a reproducible AppImage build, follow [Build from source](https://github.com/domsvoboda/nexus-launcher#build-from-source). It uses rootless Podman and the pinned Debian builder.

Open changes against `develop`. Pushes and pull requests run [source checks](https://github.com/domsvoboda/nexus-launcher/actions/workflows/native-ci.yml); distribution builds are started separately on `main`.

Use isolated test profiles and keep real accounts, installed games, and saves out of tests. See [Compatibility architecture](https://github.com/domsvoboda/nexus-launcher/wiki/Compatibility-patches) for the backend and runtime repositories.
