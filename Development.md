# Development

Use Node.js 22+:

```sh
npm ci
npm run dev
```

Run checks before submitting a change:

```sh
npm run typecheck
npm run test
npm run test:runtime-tools
npm run test:ci-tools
```

Use a feature or fix branch and open a PR against develop. Integration into main
uses a separate PR. Develop and PRs run source checks; distribution candidates
are built only on main. Promotion reuses those files without rebuilding.

## Backend and runtime

The [backend reference](https://github.com/domsvoboda/nexus-launcher/blob/main/scripts/BACKEND.md)
and [runtime reference](https://github.com/domsvoboda/nexus-launcher/blob/main/scripts/SHARED_RUNTIME.md)
contain build dependencies, commands and source locks.

Use isolated build directories and test profiles. Do not modify active game
installations, original executables or personal saves. CI must not use real
Microsoft accounts or game saves.

See [CONTRIBUTING](https://github.com/domsvoboda/nexus-launcher/blob/main/CONTRIBUTING.md)
for contribution requirements.
