# Release process

The following describes the release process planned to be used for tag v2.2.0 (mid Mar 2019).

## Concepts

A release consists of:
* A tag of the `aeternity/aeternity` git repository ([example](https://github.com/aeternity/aeternity/tree/v2.1.0)).
* A tag of the `aeternity/protocol` git repository ([example](https://github.com/aeternity/protocol/tree/aeternity-node-v2.1.0)).
* A GitHub release associated to the `aeternity/aeternity` tag ([example](https://github.com/aeternity/aeternity/releases/tag/v2.1.0), consisting of:
  * Ubuntu binary package - [automatically built and uploaded to GitHub by CircleCI on tag](https://github.com/aeternity/aeternity/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L404-L412) ([but needs manual approval](https://github.com/aeternity/aeternity/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L407)) using `GITHUB_API_TOKEN` configured in CircleCI environment variables.
  * macOS binary package - automatically built and [uploaded to GitHub by CircleCI on tag](https://github.com/aeternity/aeternity/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L414-L422) ([but needs manual approval](https://github.com/aeternity/aeternity/blob/c945faa5cf11e24ed14d1043ffb42eca3c7e49f6/.circleci/config.yml#L417)) as well.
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

* Ensure there is a Pivotal story of type “release” in the “current iteration”.
* Propose pull request with skeleton of release notes ([example](https://github.com/aeternity/aeternity/pull/2231/files)).

### A couple of days before tagging the release

* Clarify scope of release.
* Ensure needed pull requests are (reviewed and) merged. This includes not only code but also documentation and deployment scripts.

### 24 hours before tagging the release

* Announce to developers code freeze on `master` branch, i.e. no changes allowed in the `master` branch unless strictly needed by the release;
* Ensure that the deployment scripts for deployment of testnet by CI are up-to-date. ([These are in the `stable` (not `latest`) tag of the related Docker image](https://github.com/aeternity/aeternity/blob/971dc800b1abd9540e140d0474516afcf1b15fa8/.circleci/config.yml#L8).)
* Double check ability to start from persisted database. Review the [`deployment/DB_VERSION` file](https://github.com/aeternity/aeternity/blob/v2.1.0/deployment/DB_VERSION), the deployment scripts, the release notes. They MUST be kept in sync during the development.
* Ensure Swagger UI for [master Swagger schema](https://aeternity.github.io/api-docs/?config=https://raw.githubusercontent.com/aeternity/aeternity/master/apps/aehttp/priv/swagger.json) displays no errors.
* Double check no unintended backward incompatibilities in user API.
* Ensure release notes document e.g. `RELEASE-NOTES-2.2.0.md` is up-to-date. It MUST be kept in sync during the development e.g. outline, focus, backwards incompatibilities, content;
* (Optional) Ensure documents relating to the release notes are up-to-date e.g. [where file names are mentioned](https://github.com/aeternity/aeternity/blob/v2.1.0/docs/installation.md#deploy-node);
* Propose **release pull request** e.g.:
  * Move release notes to the release notes file [from the `/docs/release-notes/next/PT-*.md` files](https://github.com/aeternity/aeternity/pull/2256/files).
  * Ensure the dynamic release package version in file `VERSION` is bumped;
  * Ensure the API version in `swagger.yaml` (and `swagger.json` - see `make swagger`) is bumped to match the package version ([example](https://github.com/aeternity/aeternity/pull/2231/files));
  * Ensure any hardcoded package version numbers in release notes document `RELEASE-NOTES-*.md` are adapted - both version to-be-released and previous versions;
  * Review notes on backward compatibilty (e.g. consensus, persisted chain).
  * Review [hardcoded package version number in Windows CI](https://github.com/aeternity/aeternity/blob/v2.1.0/ci/appveyor/package.cfg#L11).
* Test locally the user documentation (including the changes in the release pull request) using release binary as user would do:
  * [Build release binary from source](https://github.com/aeternity/aeternity/blob/v2.1.0/.circleci/config.yml#L137) - so to simulate preview of binary user would download from GitHub after tag;
  * Follow release notes:
    * [Install node](https://github.com/aeternity/aeternity/blob/v2.1.0/docs/release-notes/RELEASE-NOTES-2.1.0.md#install-node);
    * [Configure your node](https://github.com/aeternity/aeternity/blob/v2.1.0/docs/release-notes/RELEASE-NOTES-2.1.0.md#setup-your-node);
    * [Start your node and verify it works as expected](https://github.com/aeternity/aeternity/blob/v2.1.0/docs/release-notes/RELEASE-NOTES-2.1.0.md#setup-your-node).
* Ensure release pull request is reviewed and merged;
* Ensure that the quick install instructions - especially the tag of the installer - are the same across the docs e.g. [in `installation.md`](https://github.com/aeternity/aeternity/blob/v2.5.0/docs/installation.md#quick-install) and [in `README.md`](https://github.com/aeternity/aeternity/blob/v2.5.0/README.md#quick-start).
* Verify on at least one of the core testnet nodes that the version of the software running is the expected one (pre-tag);
* (Optional) Verify on at least one of the core testnet nodes that the folder of the persisted chain is the expected one;

### When actually tagging the release

* Tag `aeternity/protocol` repo (e.g. - to-be-tagged at the time of writing - `git tag aeternity-node-v2.2.0` then `git push origin aeternity-node-v2.2.0` - assuming the remote `origin` tracks the `aeternity/protocol` repo);
* Check links in release notes pointing to `aeternity/protocol` repo;
* Perform basic health check on core testnet nodes (pre-tag) e.g.:
  * Check that a couple of testnet nodes respond to the public API in a meaningful manner;
  * Check that the testnet seed nodes (also linked in release notes) respond to the public API in a meaningful manner.
* Tag `aeternity/aeternity` repo (e.g. `git tag v2.2.0` then `git push origin v2.2.0` - assuming the remote `origin` tracks the `aeternity/aeternity` repo);
* Mark the [GitHub release](https://github.com/aeternity/aeternity/releases) as pre-release (draft won't work);
* Verify that Circle CI workflow for tag is [triggered](https://circleci.com/gh/aeternity/workflows/aeternity);
* For Windows
  * Manually download the `.zip` file from the tagged build [from Appveyor](https://ci.appveyor.com/project/aeternity/aeternity/history). Select the version using OTP 20.3;
  * Rename the file to `aeternity-VERSION-windows-x86_64-experimental.zip`
  * Upload the file to the Github release
  * (After [CI prints checksum of file](https://www.pivotaltracker.com/story/show/165595075), re-download the file from GitHub release and verify its checksum.)
* Unhold `hodl_artefact_upload` in Circle CI workflow.
* Verify that CI uploads Ubuntu binary package;
* Verify that CI uploads macOS binary package;
* Verify that CI [publishes](https://hub.docker.com/r/aeternity/aeternity/tags/) Docker image with corresponding tag.
* Test on a supported version of macOS or Ubuntu:
  * Quick installation using the installer's tag referred to in the just tagged `installation.md` ([example](https://github.com/aeternity/aeternity/blob/v2.5.0/docs/installation.md#quick-install)) **though passing the version (as latest not uploaded yet)** - [example](https://github.com/aeternity/installer/blame/v2.0.0/README.md#L10).
  * Inspection of node top via user HTTP API.
* Unhold blue testnet `hodl_blue` in Circle CI workflow.
* Verify that CI deploys just released software on core testnet nodes;
* Verify on at least one of the core testnet nodes that the version of the software running is the expected one (post-tag);
* Unhold green testnet `hodl_green` in Circle CI workflow.
* Perform basic health check on core testnet nodes (post-tag) e.g.:
  * Check that a couple of testnet nodes respond to the public API in a meaningful manner;
  * Check that the testnet seed nodes (also linked in release notes) respond to the public API in a meaningful manner.
* Test on the Docker image:
  * Ensure configuration syncs from testnet.
  * Inspection of node top via user HTTP API.
* Test on the Docker image:
  * Ensure configuration syncs from mainnet.
  * Inspection of node top via user HTTP API.
* (If not pre-release.) Deploy mainnet.
* (If not pre-release.) Check that mainnet nodes are in sync.
* (If not pre-release.) Unhold `hodl_latest` in Circle CI workflow.
* (If not pre-release.) Verify that CI [publishes](https://hub.docker.com/r/aeternity/aeternity/tags/) Docker image `latest` equal to the already pushed one for the tag.
* (If not pre-release.) Test on a supported version of macOS or Ubuntu:
  * Quick installation **using the instructions in the just tagged `installation.md`** ([example](https://github.com/aeternity/aeternity/blob/v2.5.0/docs/installation.md#quick-install)).
  * Inspection of node top via user HTTP API.

### Shortly after tagging the release

* Publish GitHub release `aeternity/protocol` as latest release;
* Ensure that GitHub release `aeternity/aeternity` description points to the release notes;
* Publish GitHub release `aeternity/aeternity` as latest release;
* Verify that the swagger.json was uploaded to https://github.com/aeternity/api-docs ;
* Update Pivotal;
* Notify management of completion of technical release.

### Finally

* Wait for a couple of hours before lifting code freeze on `master` branch, in order to ease tagging a new bug-fix release if needed;
* Announce to developers lift of code freeze from `master` branch.

# Notes on repo branch management and versioning

## Stable releases

The following describes the repo branch management and the software versioning used from tag v1.0.0 (end Nov 2018).

* The package versioning scheme follows [Semantic Versioning](https://semver.org).
  The public API is the ["User API" (HTTP and WebSocket)](https://github.com/aeternity/protocol/blob/master/node/api/README.md).
  * The `info > version` field of the Swagger schema is meant to be equal to the package version.
  * The package version may (though not necessarily does, and in general does not) increase because of changes in any of the following items:
    * Packaged operator utilities (e.g. `bin/aeternity` formerly `bin/epoch`, miner executables).
    * Format of persisted database.
    * Schema (i.e. `aeternity_config_schema.json` formerly `epoch_config_schema.json`) and default values of user configuration.
    * Content and format of log files.
    * Consensus protocol.
    * Peer-to-peer network protocol.
* Branch `master` is meant to continue from tag `v1.0.0`.
* Branch `master` is meant to contain the developments _during_ the (2-week?) iteration.
  The release at the end of each iteration is meant to be tagged off the `master` branch.
  The release at the end of an iteration may (exceptionally) be consensus breaking.
* Hotfix releases (usually non-consensus breaking) that cannot be branched directly from the latest commit on `master`, because of unwanted commits in the `master` branch, are meant to be branched starting from the latest tag, then tagged, then merged back to `master` branch as soon as possible.
* Users accessing the default GitHub branch see branch `master`.

## Developments for the next major protocol change

The following describes the repo branch management used for the next major protocol change from tag v2.0.0 (end Feb 2019).

* Developments for the next major protocol change are meant to be tracked in branch `master` i.e. the same branch of stable releases.