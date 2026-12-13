# homebrew-tap

Retired Homebrew tap for Office Check-In; the app now ships from its own tap.

## use

Don't install from here. If you did, switch to the app's own tap:

```sh
brew uninstall --cask quisharoo/tap/office-check-in
brew untap quisharoo/tap
brew tap quisharoo/office-check-in https://github.com/Quisharoo/office-check-In
brew install --cask quisharoo/office-check-in/office-check-in
```

## how it works

The cask here is frozen at 0.3.5 and marked deprecated, so `brew upgrade` prints the commands above. The repo is archived. The live cask is owned by [office-check-In](https://github.com/Quisharoo/office-check-In), so there is one copy to release.

## develop

Nothing to develop. To check the frozen cask still parses:

```sh
ruby -c Casks/office-check-in.rb
```

## license

MIT, see [LICENSE](LICENSE).
