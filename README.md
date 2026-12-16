# action-gocd-jsonnet
An action to check jsonnet files up-to-date, rendering correctly and are formatted and linting well.

The action installs go-jsonnet, jsonnet-bundler, and yq at the versions in `mise.toml`, checked against the checksums in `mise.lock`. It runs on Linux x64 and arm64 runners.

## Development

`mise run setup` installs the pinned tools. `bin/gocd-jsonnet` holds the steps that `action.yml` runs. The Self Test workflow runs the action against `testdata/`.

## Publishing new version

Go to the publish workflow and run the workflow manually, passing in the
version number for the release.

The workflow will update each version accordingly.

v1.2.3 would release v1, v1.2 and v1.2.3.
