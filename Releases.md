# Releases

Xodus Nexus versions three independently downloaded artifacts:

| Artifact | Contents |
| --- | --- |
| Launcher | AppImage and desktop UI |
| Nexus backend | Patched Xodus CLI/service and corresponding source |
| Nexus runtime | Xodus Proton-based shared compatibility runtime and source |

Pushes and pull requests build temporary CI candidates. They never publish a
stable release automatically. A stable artifact must come from a successful
`main` workflow and carry `candidate.json`, exact commit/run identity, SHA-512
sidecars and corresponding source where required.

## Promotion process

1. Download the exact CI artifact and verify its manifest and checksums.
2. Test those exact bytes. Runtime/backend candidates require real-game checks
   in addition to automated probes.
3. Record the tested run, commit, manifest hash, tester and honest evidence in
   `.github/release-validation.json` through review.
4. Manually run **Promote tested candidate** with explicit release approval.

Promotion reuses the tested files; it does not rebuild them. Expired candidates
must be rebuilt and retested rather than described as equivalent.

The release workflow refuses unapproved candidates, PR merge artifacts and
runtime sources still marked `development`. Unit/native checks are necessary but
do not establish account sign-in, cloud saves, anti-cheat acceptance or online
match stability.

At the current public-source checkpoint, version 0.1.0 source and successful CI
candidates exist, but no stable GitHub Release has been published. The installer
will become usable for new users once an approved launcher release and matching
backend/runtime assets are available.
