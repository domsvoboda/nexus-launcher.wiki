# Troubleshooting

## Nexus won't open

- If the AppImage reports a FUSE or mount error, follow the [manual AppImage instructions](https://github.com/domsvoboda/nexus-launcher#manual-download).
- If Nexus Backend won't install, compare the error with the [known issues](https://github.com/domsvoboda/nexus-launcher#known-issues).

## I can't sign in or install a game

- Finish Microsoft sign-in in the browser and return to Nexus. On Steam Deck, try signing in from Desktop Mode.
- Check that your Microsoft account owns the PC edition or has an active subscription that includes it. If Nexus cannot verify the license, check **Settings → Advanced → Store region** against [the region guide](https://github.com/domsvoboda/nexus-launcher#store-license-could-not-be-verified).
- If a download stops, open **Install Queue** and note the error shown there.

## A game won't start

Check that the runtime selected for the game is installed in **Settings**, and look up the game in [Compatibility](https://github.com/domsvoboda/nexus-launcher/wiki/Compatibility). If the error mentions a missing library, check the [known issues](https://github.com/domsvoboda/nexus-launcher#known-issues).

## Report a problem

[Choose an issue form](https://github.com/domsvoboda/nexus-launcher/issues/new/choose) and include the exact error. Use **Anti-Cheat Issue** if the error specifically points to anti-cheat.

If Nexus opens, in **Settings** scroll to **Advanced** and choose **Export report** under **Diagnostic report**. Select the affected game first if there is one. Review the report for private information before attaching it. If Nexus won't open, you can still submit a **Launcher Bug** without logs.
