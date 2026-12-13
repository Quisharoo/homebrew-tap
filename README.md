# homebrew-tap

Legacy Homebrew tap that keeps older Office Check-In installs upgrading; new installs use the app's own cask.

## use

New installs come from [the app's own tap](https://github.com/Quisharoo/office-check-In), on Apple silicon with macOS Sonoma or later:

```sh
brew tap quisharoo/office-check-in https://github.com/Quisharoo/office-check-In
brew install --cask quisharoo/office-check-in/office-check-in
```

If you installed from this tap, upgrade with the qualified name:

```sh
brew update
brew upgrade --cask quisharoo/tap/office-check-in
```

## how it works

[Casks/office-check-in.rb](Casks/office-check-in.rb) points at the same release ZIPs as [the app's cask](https://github.com/Quisharoo/office-check-In/blob/master/Casks/office-check-in.rb). The app's cask is the one to change; this copy follows it so existing installs keep getting updates.

## develop

Check the cask, then confirm its `sha256` matches the release ZIP and the app's cask:

```sh
brew audit --cask --strict quisharoo/tap/office-check-in
shasum -a 256 OfficeCheckIn-<version>.zip
```

## license

MIT, see [LICENSE](LICENSE).
