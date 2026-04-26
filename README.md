# Splynek Homebrew tap

Official Splynek tap until the cask meets the
[homebrew/cask notability thresholds](https://github.com/Homebrew/homebrew-cask/blob/HEAD/CONTRIBUTING.md#notable-criteria)
(30+ forks, 30+ watchers, or 75+ stars on the upstream repo).

## Install

```sh
brew install --cask Splynek/splynek/splynek
```

That single command is equivalent to:

```sh
brew tap Splynek/splynek
brew install --cask splynek
```

## Update

```sh
brew upgrade --cask splynek
```

## Uninstall

```sh
brew uninstall --cask splynek
brew uninstall --cask splynek --zap   # also remove ~/Library data
```

## What you get

The latest [Splynek release](https://github.com/Splynek/splynek/releases/latest)
DMG, notarised + stapled by Apple. Same artifact as the direct download
from https://splynek.app — Homebrew just automates the install +
update + uninstall for you.

## Migrating to the official cask

Once Splynek graduates to the upstream `homebrew/cask` repo (when the
upstream repo has the notability metrics), `brew uninstall --cask splynek`
+ `brew untap Splynek/splynek` + `brew install --cask splynek` will
swap to the official tap with no data loss.
