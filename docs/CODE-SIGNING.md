# Code signing policy

## Current status

This policy covers the proposed HoenWorks Windows client built from this RustDesk fork. SignPath Foundation approval is pending a future application. No build is endorsed by SignPath on the basis of this policy. Earlier test packages remain test packages. Do not install a development certificate or disable Windows protections to run them.

The upstream RustDesk project publishes its own releases. Its signatures apply only to its own artifacts.

## Proposed release process

1. The project maintainer identifies the exact public source commit, upstream base, version, dependencies, build scripts and license notices. Review every fork change that affects a release, including changes to automation.
2. Build the Windows client on standard GitHub-hosted runners from the reviewed release ref. The release workflow must build the executable and installer from source. Reject ad hoc binary uploads, unreviewed downloads, embedded credentials and machine-specific enrollment data.
3. Require a trusted human approver for every signing request. Confirm the source commit, workflow, product name, version and file list. Sign only project-owned artifacts under the approved policy. Retain third-party signatures and preserve attribution.
4. Verify Authenticode signatures and timestamps for the client and installer. Compare the executable extracted from the MSI with the reviewed signed executable. Test clean installation, update, revocation and removal before publishing.
5. Publish hashes, corresponding source, expected signer, installation instructions and a link to this policy with each approved release. Withdraw a release if provenance cannot be established.

## Responsibility and disclosure

The [fork owner](https://github.com/mahhph) maintains this repository. Before enabling signing, list the approved committers, reviewers and signing approvers here and require multifactor authentication for repository and signing access. No signing authority is assigned by this draft.

Before release, document the services contacted, data sent, retention and user choices in a privacy notice. Explain enrollment, session permissions, unattended access settings, local indicators, Stop and removal during installation. Disclose system changes before they occur and provide a way to disable optional data transfers.

If the project is accepted, publish the required provider attribution and the verified publisher identity on the project and release pages. See the [SignPath Foundation conditions](https://signpath.org/terms).
