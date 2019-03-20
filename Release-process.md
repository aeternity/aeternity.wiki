# Release process

The following describes the release process planned to be used for tag v2.2.0 (mid Mar 2019).

## Concepts

A release consists of:
* A tag of the `aeternity/aeternity` git repository ([example](https://github.com/aeternity/aeternity/tree/v2.1.0)).
* A tag of the `aeternity/protocol` git repository ([example](https://github.com/aeternity/protocol/tree/aeternity-node-v2.1.0)).
* A GitHub release associated to the `aeternity/aeternity` tag ([example](https://github.com/aeternity/aeternity/releases/tag/v2.1.0), consisting of:
  * Ubuntu binary package - [automatically built and uploaded to GitHub by CircleCI on tag](https://github.com/aeternity/epoch/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L404-L412) ([but needs manual approval](https://github.com/aeternity/epoch/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L407)) using `GITHUB_API_TOKEN` configured in CircleCI environment variables.
  * macOS binary package - automatically built and [uploaded to GitHub by CircleCI on tag](https://github.com/aeternity/epoch/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L414-L422) ([but needs manual approval](https://github.com/aeternity/epoch/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L417)) as well.
  * Windows standalone package - automatically built by AppVeyor, but must be manually renamed and uploaded to Github.
  * Description pointing to the release notes document. The release notes document [and the documents linked by it regarding the binary packages](https://github.com/aeternity/aeternity/blob/v2.1.0/rebar.config#L103-L109) are also included in the released binary package.
* Docker image - [automatically built and uploaded to Docker Hub by CircleCI](https://github.com/aeternity/aeternity/blob/v2.1.0/.circleci/config.yml#L605-L606) ([needs manual approval](https://github.com/aeternity/aeternity/blob/v2.1.0/.circleci/config.yml#L1060)).
* The seed nodes of the testnet, running the released software - [automatically deployed by CircleCI on tag](https://github.com/aeternity/aeternity/blob/v2.1.0/.circleci/config.yml#L701-L715) (needs manual approvals - [blue](https://github.com/aeternity/aeternity/blob/v2.1.0/.circleci/config.yml#L1009) and [green](https://github.com/aeternity/aeternity/blob/v2.1.0/.circleci/config.yml#L1019)).
* The seed nodes of the mainnet, running the released software - [manually deployed](https://github.com/aeternity/infrastructure/tree/3848158f26560a60c0703e1ae363ca2b07ca1c91#deploy-to-mainnet).

Releases are sequential.
The tag (e.g. "v2.0.0") is preferably taken from the `master` branch - the same where the ordinary development happens.
If a non-sequential release is needed, e.g. the last release had a bug requiring an urgent fix but unrelated changes already entered master, a branch from the tag can be created (e.g. "2.0.1") and a new tag (e.g. "v2.0.1") can be taken from there.

The release activity is also mapped on Pivotal Tracker for planning and management.
As Pivotal’s workflow is sequential, releases need to be sequential in order for each release to be mapped meaningfully on Pivotal.

Fail fast.
Nodes are deployed with 25% fail tolerance and the deploy stops if the threshold is reached.

Blue/Green deployments.
Testnet node deploys are split in two phases - Blue and Green, both are protected by manual approves. The blue set of nodes is deployed first after manual approve, once the deployment completes the second (green) set of nodes could be approved for deploy. In case of failed deployments if it looks temporary (e.g. connectivity issues) the jobs could be restarted to retry, otherwise the issue must be fixed before a retry.

## Steps

The following describes the steps of the release process in the normal case that a release is the product of a planned iteration hence the tag is taken from the `master` branch.

### At the beginning of the iteration that is meant to produce the release

* Create a Pivotal story of type “release” in the “current iteration”.

### Shortly before tagging the release

* Announce to developers code freeze on `master` branch, i.e. no changes allowed in the `master` branch unless needed by the release;
* Ensure needed pull requests are (reviewed and) merged;
* Double check whether the persisted chain shall be discarded (e.g. for DB format change). If required:
  * Bump in the deployment script the folder used by the core set of nodes ([example](https://github.com/aeternity/epoch/commit/6d0837dc287ffd2ec2d583fb4389d6052e2b38b7#diff-2ad1947fe9b869ffd23a6a86872e65e0R14));
  * Keep track that the release notes have to mention not to reuse persisted chain produced by previous release.
* Verify on at least one of the core testnet nodes that the version of the software running is the expected one (pre-tag);
* (Optional) Verify on at least one of the core testnet nodes that the folder of the persisted chain is the expected one;
* (Optional) Perform health check on non-testnet environment running version of the software to-be-tagged.
* Ensure release notes document e.g. `RELEASE-NOTES-0.9.0.md` is up-to-date. It MUST be kept in sync during the development e.g. outline, focus, [backwards incompatibilities](https://github.com/aeternity/epoch/commit/ff53d73634a37c1efaf915ddd6714b16c0fc317c#diff-76a394b47b8315f130bd150f6b8ad309R9), content;
* (Optional) Ensure documents relating to the release notes are up-to-date e.g. [where file names are mentioned](https://github.com/aeternity/epoch/blob/a23db25d934491779ca5d1cf5a878c5aada2dd92/docs/installation.md#deploy-node);
* Propose **release pull request** e.g.:
  * Move release notes to the release notes file [from the `/docs/release-notes/next/PT-*.md` files](https://github.com/aeternity/epoch/pull/1552).
  * Ensure the dynamic release package version in file `VERSION` ([example](https://github.com/aeternity/epoch/blob/v0.4.1/VERSION)) is bumped;
  * Ensure the API version in `swagger.yaml` (and `swagger.json` - see `make swagger`) is bumped to match the epoch version ([example](https://github.com/aeternity/epoch/commit/18bbde8be8bf014a719cbc1cabb8f83e32c8b64f));
  * Ensure any hardcoded package version numbers in release notes document `RELEASE-NOTES-*.md` are adapted - both version to-be-released and previous versions;
  * Review notes on backward compatibilty (e.g. consensus, persisted chain).
  * Review [hardcoded package version number in Windows CI](https://github.com/aeternity/aeternity/blob/v1.4.0/ci/appveyor/package.cfg#L11).
* Test locally the user documentation (including the changes in the release pull request) using release binary as user would do:
  * [Build release binary from source](https://github.com/aeternity/epoch/blob/v1.1.0/.circleci/config.yml#L117) - so to simulate preview of binary user would download from GitHub after tag;
  * Follow release notes:
    * [Install node](https://github.com/aeternity/epoch/blob/252ddceb41792e022094b813922ceca65d9af7e0/docs/release-notes/RELEASE-NOTES-0.15.0.md#install-node);
    * [Configure your node](https://github.com/aeternity/epoch/blob/252ddceb41792e022094b813922ceca65d9af7e0/docs/release-notes/RELEASE-NOTES-0.15.0.md#setup-your-node);
    * [Start your node and verify it works as expected](https://github.com/aeternity/epoch/blob/252ddceb41792e022094b813922ceca65d9af7e0/docs/release-notes/RELEASE-NOTES-0.15.0.md#setup-your-node).
* Ensure release pull request is reviewed and merged;
* Ensure Swagger UI for [master Swagger schema](https://aeternity.github.io/api-docs/?config=https://raw.githubusercontent.com/aeternity/epoch/master/apps/aehttp/priv/swagger.json) displays no errors.
* Communicate commit candidate for tagging to teams responsible for clients of API.

### When actually tagging the release

* Tag `aeternity/protocol` repo (e.g. - to-be-tagged at the time of writing - `git tag aeternity-node-v1.3.0` then `git push origin aeternity-node-v1.3.0` - assuming the remote `origin` tracks the `aeternity/protocol` repo);
* Check links in release notes pointing to `aeternity/protocol` repo;
* Perform basic health check on core testnet nodes (pre-tag) e.g.:
  * Check that a couple of testnet nodes respond to the public API in a meaningful manner;
  * Check that the testnet seed nodes (also linked in release notes) respond to the public API in a meaningful manner.
* Tag `aeternity/epoch` repo (e.g. `git tag v0.9.0` then `git push origin v0.9.0` - assuming the remote `origin` tracks the `aeternity/epoch` repo);
* Mark the [GitHub release](https://github.com/aeternity/epoch/releases) as pre-release (draft won't work);
* Verify that Circle CI workflow for tag is [triggered](https://circleci.com/gh/aeternity/workflows/aeternity);
* Verify that CI uploads Ubuntu binary package;
* Verify that CI uploads macOS binary package;
* Verify that Docker image with corresponding tag is [published](https://hub.docker.com/r/aeternity/epoch/tags/);
* For Windows
  * Manually download the `.zip` file from the tagged build [from Appveyor](https://ci.appveyor.com/project/aeternity/aeternity/history). Select the version using OTP 20.3;
  * Rename the file to `aeternity-VERSION-windows-x86_64-experimental.zip`
  * Upload the file to the Github release
* Verify that CI deploys just released software on core testnet nodes;
* Verify on at least one of the core testnet nodes that the version of the software running is the expected one (post-tag);
* Test on a supported version of Ubuntu:
  * Installation using just tagged `install.sh` **following the just tagged installation user documentation**.
  * Inspection of node top via user HTTP API.
* Test on a supported version of macOS:
  * Installation using just tagged `install.sh` **following the just tagged installation user documentation**.
  * Inspection of node top via user HTTP API.
* Test on the Docker image:
  * Inspection of node top via user HTTP API.
* Perform basic health check on core testnet nodes (post-tag) e.g.:
  * Check that a couple of testnet nodes respond to the public API in a meaningful manner;
  * Check that the testnet seed nodes (also linked in release notes) respond to the public API in a meaningful manner.
* Test on a supported version of macOS:
  * Ensure configuration syncs from mainnet.
  * Inspection of node top via user HTTP API.
* Test on the Docker image:
  * Ensure configuration syncs from mainnet.
  * Inspection of node top via user HTTP API.
* Check that mainnet nodes are in sync.

### Shortly after tagging the release

* Publish GitHub release `aeternity/protocol` as latest release;
* Amend GitHub release `aeternity/epoch` description to point to the release notes;
* Publish GitHub release `aeternity/epoch` as latest release;
* Verify that the swagger.json was uploaded to https://github.com/aeternity/api-docs ;
* Update Pivotal;
* Notify management of completion of technical release.

### Finally

* Wait for a couple of hours before lifting code freeze on `master` branch, in order to ease tagging a new bug-fix release if needed;
* Propose pull request with skeleton of release notes for next release ([example](https://github.com/aeternity/epoch/pull/1513/files));
* Announce to developers lift of code freeze from `master` branch.

# Notes on future release process

The following describes the release process planned to be used after tag v1.0.0 (end Nov 2018).

## Stable releases

* The package versioning scheme follows [Semantic Versioning](https://semver.org).
  The public API is the ["User API" (HTTP and WebSocket)](https://github.com/aeternity/protocol/blob/master/epoch/api/README.md).
  * The `info > version` field of the Swagger schema is meant to be equal to the package version.
  * The package version may (though not necessarily does, and in general does not) increase because of changes in any of the following items:
    * Packaged operator utilities (e.g. `bin/epoch`, miner executables).
    * Format of persisted database.
    * Schema (i.e. `epoch_config_schema.json`) and default values of user configuration.
    * Content and format of log files.
    * Consensus protocol.
    * Peer-to-peer network protocol.
* Branch `master` is meant to continue from tag `v1.0.0`.
* Branch `master` is meant to contain the developments _during_ the (2-week?) iteration.
  The release at the end of each iteration is meant to be tagged off the `master` branch.
  The release at the end of an iteration may (exceptionally) be consensus breaking.
* Hotfix releases (usually non-consensus breaking) that cannot be branched directly from the latest commit on `master`, because of unwanted commits in the `master` branch, are meant to be branched starting from the latest tag, then tagged, then merged back to `master` branch as soon as possible.
* Users accessing the default GitHub branch will see branch `master`.

## Unstable releases for the next major protocol change

* Developments for the next major protocol change are meant to be tracked in a separate branch `minerva` (placeholder).
  Such branch is meant to be periodically tagged (please see below details for pattern for tag name).
* Branch `master` should be merged back to branch `minerva` as often as suitable for development.
  Such merge should be proposed as a pull request from a branch obtained from merging the current `master` branch into the current `minerva` branch (e.g. replacing `XXX` in the following snippet: `git fetch origin && git checkout origin/minerva && git merge origin/master && git checkout -b PT-XXX-merge-master-to-minerva && git push origin PT-XXX-merge-master-to-minerva`).
  Such pull request should pass the CI checks.
* Once the time of the next major protocol change arrives, branch `minerva` is meant to be merged to branch `master` then deleted.
  Even if such change does not necessarily change the public API, the tag of `master` with such change should bump the major version (first digit).
* Tags taken from the `minerva` branch are meant to be [pre-releases](https://semver.org/#spec-item-9) in [increasing order](https://semver.org/#spec-item-11) with the following additional constraints:
  * The pre-release suffix (i.e. the "hyphen and ... series of dot separated identifiers immediately following the patch version") starts with `minerva`. Sample pre-release suffixes are: `-minerva.0.1.0`, `-minerva.0.2.0`,  `-minerva.0.2.1`.
  * The MAJOR.MINOR.PATCH is `2.0.0` - until the latest stable git tag the `minerva` branch has merged in it has MAJOR `1`. When/if the latest stable git tag the `minerva` branch has merged in it has MAJOR `2` then the MAJOR of the tag taken from the `minerva` branch will become `3`.
  * The first tag taken from the `minerva` branch is meant to be `v2.0.0-minerva.0.1.0`.