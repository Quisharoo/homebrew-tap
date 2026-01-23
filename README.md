# Homebrew Tap

Homebrew formulae and casks for [Quisharoo](https://github.com/Quisharoo) projects.

## Install

```bash
brew tap quisharoo/tap
```

## Available Casks

### Office Check-In

A macOS menubar app for tracking office attendance.

```bash
brew install --cask office-check-in
```

After install, bypass Gatekeeper (app is not notarized):

```bash
xattr -cr /Applications/OfficeCheckIn.app
open /Applications/OfficeCheckIn.app
```

**Upgrade:**

```bash
brew upgrade --cask office-check-in
xattr -cr /Applications/OfficeCheckIn.app
```
