# Scripts

## Release
Builds a release from a matrix-rust-sdk repository. The [main README](../../README.md#releasing) has the full steps.

Usage:
```
swift run release --local-only --custom-version 26.12.22-fork.3
```

For help: `swift run release --help`

## Requirements

To make the release you will need the following installed:
1. A GitHub token, from `GITHUB_TOKEN` or the `api.github.com` entry in your .netrc file. The script needs one even with `--local-only`. If you're signed in with `gh`, put `GITHUB_TOKEN=$(gh auth token)` before the command
2. cargo + rustup https://www.rust-lang.org/tools/install
3. matrix-rust-sdk cloned next to this repo `git clone https://github.com/erubi/matrix-rust-sdk`
4. Check out the `fork/<version>` branch of the SDK to release from.
5. Any dependencies required to build the matrix-rust-sdk as mentioned in the [Apple platforms readme](https://github.com/matrix-org/matrix-rust-sdk/blob/main/bindings/apple/README.md).
