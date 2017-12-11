# Release process

The following describes the release process as of tag 0.3.5 (early Dec 2017).

A release consists of:
* A tag of the git repository ([example](https://github.com/aeternity/epoch/tree/v0.3.5-big-spenders));
* A GitHub release associated to the tag ([example](https://github.com/aeternity/epoch/releases/tag/v0.3.5-big-spenders)), consisting of:
  * Ubuntu binary package - [automatically built and uploaded to GitHub by Travis CI on tag](https://github.com/aeternity/epoch/blob/v0.3.5-big-spenders/.travis.yml#L25-L27);
  * macOS binary package - manually built by devops;
  * Description pointing to the release notes document. The release notes document is not included in the released binary package in order to enable amendment of the release notes after production of the binary.
* A core set of nodes, accessible from the Internet, running the released software (testnet) - [automatically deployed by Travis CI on tag](https://github.com/aeternity/epoch/blob/v0.3.5-big-spenders/.travis.yml#L42-L44).

Releases are sequentials.
The tag is preferably taken from the `master` branch - the same where the ordinary development happens.
If a non-sequential release is needed, e.g. the last release had a bug requiring an urgent fix but unrelated changes already entered master, a branch from the tag can be created and a new tag can be taken from there.

The release activity is also mapped on Pivotal Tracker for planning and management.
As Pivotal’s workflow is sequential, releases need to be sequential in order for each release to be mapped meaningfully on Pivotal.

