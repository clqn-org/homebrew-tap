# clqn Homebrew tap

Homebrew distribution for [clqn](https://github.com/clqn-org/clqn), the terminal collaboration platform for teams and their AI coding agents.

## Install

```sh
brew install clqn-org/tap/clqn
```

Homebrew installs Node.js as a dependency. Upgrade with `brew upgrade clqn-org/tap/clqn`.

See [Getting started](https://clqn.org/docs/) for GitHub sign-in, agent setup, and your first session. Report packaging issues in this repository and product issues in [clqn](https://github.com/clqn-org/clqn/issues).

## Updating the formula

After the flagship release is public and the same version is available on npm, compare the release archive with the npm archive and check its digest:

```sh
version=0.4.0 # Set this to the new stable version.
asset="clqn-cli-$version.tgz"
dir=$(mktemp -d)
gh release download "v$version" -R clqn-org/clqn -p "$asset" -D "$dir"
gh release view "v$version" -R clqn-org/clqn --json assets,isDraft,isPrerelease
mkdir "$dir/npm"
npm pack --ignore-scripts --pack-destination "$dir/npm" "clqn-cli@$version"
cmp "$dir/$asset" "$dir/npm/$asset"
shasum -a 256 "$dir/$asset"
```

Confirm the release is stable and the computed SHA-256 matches its asset digest. Update the version in the release URL and the SHA-256 in [Formula/clqn.rb](Formula/clqn.rb) in a pull request. The formula installs the bundled CLI from the published GitHub asset. Its CI installs and tests the proposed formula on macOS and Linux. The legacy formula in the flagship repository ships through its existing release process.
