# MinorGlitch Homebrew tap

Homebrew formula for [Ethernity](https://github.com/MinorGlitch/ethernity).

## Install

```sh
brew install minorglitch/tap/ethernity
```

The full name matters: it also tells Homebrew that you trust this formula. To install by the short
name instead, trust it first:

```sh
brew tap minorglitch/tap
brew trust --formula minorglitch/tap/ethernity
brew install ethernity
```

Bottles are built for Apple silicon Macs on macOS 15 or newer, and for Linux x86-64. Other systems
build from source.

## Update or remove

```sh
brew update && brew upgrade ethernity
brew uninstall ethernity
```

## Publish a new version

Each stable Ethernity release opens a pull request here with the new formula. Do not edit
`Formula/ethernity.rb` by hand: its Python packages come from the release's `uv.lock`.

1. Wait for `brew test-bot` to pass on the pull request. It builds and tests the bottles.
2. Run the `brew pr-pull` workflow with the pull request number and its head commit SHA. It
   uploads the bottles, adds them to the formula, and closes the pull request.

Do not use the merge button. Merging that way skips the bottles, and everyone builds from source.

Report problems in the [Ethernity repository](https://github.com/MinorGlitch/ethernity/issues).
