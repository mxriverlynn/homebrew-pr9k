# homebrew-pr9k

Homebrew tap for [pr9k (Power-Ralph.9000)](https://github.com/mxriverlynn/pr9k).

## Install

```bash
brew tap mxriverlynn/pr9k
brew install pr9k
```

pr9k requires [Docker](https://docs.docker.com/get-docker/) at runtime. Once installed, initialize the claude sandbox image:

```bash
pr9k sandbox create
pr9k sandbox login
```

See the [pr9k README](https://github.com/mxriverlynn/pr9k#readme) and [Getting Started guide](https://github.com/mxriverlynn/pr9k/blob/main/docs/how-to/getting-started.md) for usage.

## About this repo

`Formula/pr9k.rb` is generated and pushed automatically by [goreleaser](https://goreleaser.com/) on each `v*` tag in the pr9k source repo. Manual edits will be overwritten.

## License

Apache License 2.0 — see [LICENSE](./LICENSE). Mirrors the license of pr9k itself.
