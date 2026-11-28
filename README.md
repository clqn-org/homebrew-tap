# clqn Homebrew tap

Homebrew distribution for [clqn](https://github.com/clqn-org/clqn), the terminal collaboration platform for teams and their AI coding agents.

## Install

```sh
brew install clqn-org/tap/clqn
```

Homebrew installs Node.js as a dependency. Upgrade with `brew upgrade clqn-org/tap/clqn`.

See [Getting started](https://clqn.org/docs/) for GitHub sign-in, agent setup, and your first session. Report packaging issues in this repository and product issues in [clqn](https://github.com/clqn-org/clqn/issues).

## Updating the formula

The flagship release workflow opens a formula pull request after the stable release is public and the asset matches the tested archive and published SHA-256. Review and merge the PR after the macOS and Linux install checks pass. See [Releasing clqn](https://github.com/clqn-org/clqn/blob/main/RELEASING.md#configure-the-official-homebrew-tap) for GitHub App setup and retry instructions. The legacy tap in the flagship repository follows its existing release process.

### Manual fallback

If the original run lacks the tap job or its CI artifact has expired, check that there is no open formula PR for the release. Use the latest stable release and compare the GitHub archive with the npm archive:

```sh
version=0.4.1 # Set this to the new stable version.
asset="clqn-cli-$version.tgz"
dir=$(mktemp -d)
gh release download "v$version" -R clqn-org/clqn -p "$asset" -D "$dir"
gh release view "v$version" -R clqn-org/clqn --json assets,isDraft,isPrerelease
mkdir "$dir/npm"
npm pack --ignore-scripts --pack-destination "$dir/npm" "clqn-cli@$version"
cmp "$dir/$asset" "$dir/npm/$asset"
shasum -a 256 "$dir/$asset"
```

Confirm the release is stable and the computed SHA-256 matches its asset digest. Use the generated formula from the flagship release tag as the source for [Formula/clqn.rb](Formula/clqn.rb), keeping the tap's header comment. Open a PR with the verified release URL and SHA-256.
