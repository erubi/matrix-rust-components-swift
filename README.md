# Our build of the Matrix Rust SDK for Swift

This package distributes [our fork of the Matrix Rust SDK](https://github.com/erubi/matrix-rust-sdk) to our iOS app. It started from [Element's package](https://github.com/element-hq/matrix-rust-components-swift), and it only supports iOS and the iOS simulator. For more Apple platforms and documentation, use [the official package](https://github.com/matrix-org/matrix-rust-components-swift).

[`FORK.md`](https://github.com/erubi/matrix-rust-sdk/blob/fork/26.12.22/FORK.md) in the SDK fork lists what we changed and explains how we update.

## Maintaining this fork

- The bindings in `Sources` are generated. Change the SDK instead of editing them.
- We don't sync with Element's package. Its releases contain Element's build of the SDK, and merging one conflicts with ours. Copy a change to its release tool by hand if we need it.
- Keep old releases, since the app pins an exact one.

## Releasing

1. In `matrix-rust-sdk`, check out the `fork/<version>` branch to release, with everything pushed.
2. Create a branch here from `main`.
3. Build the release from `Tools/Release` with the [release script](Tools/Release/README.md). The number after `fork.` goes up with each release:

   ```shell
   swift run release --local-only --custom-version 26.12.22-fork.3
   ```

   Always pass `--local-only`. Without it, the script tags `main` instead of the commit it just made.

4. Push the branch and publish the release from the root of this repository:

   ```shell
   git push -u origin HEAD
   gh release create 26.12.22-fork.3 MatrixSDKFFI.xcframework.zip \
     -R erubi/matrix-rust-components-swift \
     --target "$(git rev-parse HEAD)" \
     --title 26.12.22-fork.3 \
     --notes "Built from https://github.com/erubi/matrix-rust-sdk/tree/<commit>"
   ```

5. Open a pull request to bring the branch into `main`.
