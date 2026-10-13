# Compatibility

This is a manually tested list, not a universal compatibility database. Other
games may work, partially work or fail. Results can change with the game,
backend, runtime and service versions.

Installation, launch, account sign-in, save synchronization, lobby access and a
completed multiplayer match are separate checks.

## Tested games

| Game | Playable | Confirmed | Known limitations / not confirmed |
| --- | --- | --- | --- |
| Gears of War: E-Day | Yes | Playable online | — |
| Deep Rock Galactic | Yes | Playable online | — |
| Minecraft Dungeons II | Yes | Playable online | — |
| No Man's Sky | No | Does not reach gameplay | Stuck at loading |
| Valor Mortis | Yes | Fully playable | — |
| Forza Horizon 6 | Not confirmed | No successful gameplay test | Launch previously failed or hung |

Latest manual reports were confirmed by the project owner on 2026-10-14.
Reports may include local development candidates; use the corresponding
backend/runtime versions when comparing results.

## Anti-cheat and online services

Detecting Easy Anti-Cheat does not mean a title is offline-only. Nexus uses the
game's original launcher and, when installed, Valve's official Proton Easy
Anti-Cheat compatibility runtime. The game developer must still enable a Linux-
compatible deployment. Nexus does not fabricate attestation or bypass integrity
checks.

Gears reaching an online lobby replaces the project's earlier blanket
offline-only warning for that title. It is not evidence that every EAC game or
every EAC configuration is supported.

Xbox APIs and cloud saves are supplied by the shared open-source runtime and can
vary by game. MSIXVC support likewise does not imply support for bundles,
console-only packages or every Microsoft Store format.

## Reporting another game

Include the Store Product ID, game version, launcher/backend/runtime versions,
distribution and GPU/driver, plus the result for launch, sign-in, saves, lobby,
match and normal exit. Explicitly mark skipped checks. Never attach credentials,
raw tokens, game files or saves.
