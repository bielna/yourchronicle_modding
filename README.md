# Your Chronicle Patch

## Setup

By default, the Makefile assumes the game is installed through Steam on Windows and is run from WSL:

```makefile
GAME_FOLDER := /mnt/c/Program Files (x86)/Steam/steamapps/common/YourChronicle/YourChronicle_Data
```

If your game is installed elsewhere, update `GAME_FOLDER` in the Makefile.

When updating to a new game version, update the single version value:

```makefile
VERSION ?= 2.8.1
```

`GAME_VERSION` and `PACKAGE_VERSION` inherit this value unless explicitly overridden.

## Apply patch

Default target:

```bash
make
```

Neutral target:

```bash
make neutral
```

## Apply patch without rewritten events

```bash
make replace-base
```

## Package files

```bash
make package
```

With a custom package version:

```bash
make package PACKAGE_VERSION=2.7.12b
```

## Publish a release

Pushing a version tag automatically creates or updates the matching GitHub release page from
`.github/release-notes.md`:

```bash
git tag "yc-$(make -s print-version)"
git push origin "yc-$(make -s print-version)"
```

The workflow creates the page titled `Patch for YourChronicle <version>`. Package
files are still built locally because they depend on the installed game assets.

To create or update the release page and upload all three local packages in one
command, install and authenticate the [GitHub CLI](https://cli.github.com/), then run:

```bash
gh auth login
make release
```

`make release` rebuilds the ZIP files, creates the release/tag when needed, updates
the release notes when it already exists, and replaces all three uploaded assets.

