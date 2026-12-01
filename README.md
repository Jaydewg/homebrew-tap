# Jaydewg/homebrew-tap

Homebrew tap for [CardReflex](https://github.com/Jaydewg/cardmirror).

```sh
brew install --cask jaydewg/tap/cardreflex
```

CardReflex updates itself in the background, so `brew upgrade` skips it unless you pass `--greedy`.
The app isn't notarized; the cask clears the quarantine flag after install so Gatekeeper doesn't block the first launch.

Uninstall: `brew uninstall --cask cardreflex`. Add `--zap` to also remove settings and app data.
