## Build dependencies

The pipeline installs `pnpm@latest-8` and the locked npm dependencies from the `vscode` Azure Artifacts feed in the Monaco project. **Feed Reader** is sufficient if the feed already contains the pnpm version selected by `latest-8` and every required dependency version. To let the build save missing versions from an upstream source, the build identity needs the [Feed and Upstream Reader (Collaborator) role](https://learn.microsoft.com/en-us/azure/devops/artifacts/feeds/feed-permissions?view=azure-devops#feed-roles-and-permissions).

## Publishing

Create a tag locally and push it to the remote. The build pipeline will automatically publish the artifacts to the Github release.
E.g. the remote tag `v6.0.0-beta.16` will be used to clone the zeromq.js repo and build the binaries, and the artifacts will be published to the Github release `v6.0.0-beta.16.1` or `v6.0.0-beta.16.2`.
