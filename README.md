# Office Check-In for Homebrew

This tap keeps older installations of [Office Check-In](https://github.com/Quisharoo/office-check-In) working. The app now ships [its own cask](https://github.com/Quisharoo/office-check-In/blob/master/Casks/office-check-in.rb). Use that tap for a new installation on Apple silicon with macOS Sonoma or later.

```sh
brew tap quisharoo/office-check-in https://github.com/Quisharoo/office-check-In
brew install --cask quisharoo/office-check-in/office-check-in
```

If you installed from this tap, use the qualified name to upgrade the existing copy.

```sh
brew update
brew upgrade --cask quisharoo/tap/office-check-in
```

## Verify an update

Compare [the cask here](Casks/office-check-in.rb) with the app's cask, including the minimum system requirements. Download the matching ZIP from [Releases](https://github.com/Quisharoo/office-check-In/releases) and run `shasum -a 256` on it. The result should match both the release digest and the cask's `sha256`.
