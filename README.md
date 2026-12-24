# MinorGlitch Homebrew tap

[Homebrew](https://brew.sh) formulae for MinorGlitch projects.

| Formula | Description |
| --- | --- |
| [`ethernity`](https://github.com/MinorGlitch/ethernity) | Secure, offline-recoverable backups with QR-based recovery documents |

## Install

```sh
brew install minorglitch/tap/<formula>
```

For example, `brew install minorglitch/tap/ethernity`.

The full name matters: it also tells Homebrew that you trust that formula. To install by the short
name instead, trust the formula first:

```sh
brew tap minorglitch/tap
brew trust --formula minorglitch/tap/<formula>
brew install <formula>
```

Bottles are built for Apple silicon Macs on macOS 15 or newer, and for Linux x86-64. Other systems
build from source.

## Update or remove

```sh
brew update && brew upgrade <formula>
brew uninstall <formula>
```

## Problems

Report a problem with a program in its own repository, linked in the table above. Report a problem
with the tap itself in [this repository](https://github.com/MinorGlitch/homebrew-tap/issues).

## Maintaining the tap

### Add or update a formula

1. Open a pull request that changes `Formula/<formula>.rb`. For a new formula,
   `brew create --tap minorglitch/tap <url>` writes a first draft. Add it to the table above too.
2. Wait for `brew test-bot` to pass on the pull request. It builds and tests the bottles.
3. Run the `brew pr-pull` workflow with the pull request number and its head commit SHA. It uploads
   the bottles, adds them to the formula, and closes the pull request.

Do not use the merge button for formula changes. Merging that way skips the bottles, and everyone
builds from source. Pull requests that change no formula can be merged normally.

### Formulae updated by their project

Do not edit these by hand. Their project opens the pull request, so start at step 2.

- `ethernity`: each stable release opens a pull request with a newly generated formula. Its Python
  packages come from the release's `uv.lock`.
