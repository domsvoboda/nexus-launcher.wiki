# Compatibility architecture

- **Launcher:** The desktop app for the Store, library, downloads, and launching games.
- [**Nexus Backend**](https://github.com/domsvoboda/nexus-backend): Handles Microsoft sign-in, licenses, and downloads. Nexus installs it when needed.
- [**Standard Runtime**](https://github.com/domsvoboda/nexus-runtime) and [**CachyOS Runtime**](https://github.com/domsvoboda/nexus-runtime-cachyos): Run supported games. Standard is the default choice. CachyOS is optional and can be selected per game. Install runtimes from Nexus **Settings**, not by downloading their individual components.

See [Compatibility](https://github.com/domsvoboda/nexus-launcher/wiki/Compatibility) for tested games or [Development](https://github.com/domsvoboda/nexus-launcher/wiki/Development) to build the launcher.
