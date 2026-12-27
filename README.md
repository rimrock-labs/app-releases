# App Releases

Public downloads for apps published by Rimrock Labs.

This repository hosts **release assets and release notes only**. App source code
is maintained elsewhere; no app source code or build pipelines are stored here.

## Download

Visit [Releases](https://github.com/rimrock-labs/app-releases/releases) and select
the app and version you need. Download the installer or archive for your operating
system from the release's **Assets** section, then follow its installation notes.

GitHub also generates "Source code" ZIP and TAR.GZ downloads. These contain only
this repository's files, **not the app source code or installers**.

To receive release notifications, select **Watch > Custom > Releases** on GitHub.

## Publishing a release

For agents publishing from an app's source repository, follow
[the cross-repository publishing instructions](AGENTS.md).

For maintainers with write access:

1. Commit and push this repository's documentation before creating the first
   release. Releases require a Git tag pointing to a commit.
2. Open **Releases > Draft a new release**. Create a unique tag such as
   `app-name-v1.2.3`, targeting the default branch. Use app-specific tags when
   distributing multiple apps.
3. Name the release with the app name and version. Include supported platforms,
   installation instructions, changes, known issues, and applicable license terms.
4. Attach the installers or archives as release assets, not as Git commits.
   Include SHA-256 checksums and sign binaries where supported. Each asset must
   be under 2 GiB.
5. Save a draft and verify all assets and notes. Mark preview builds as
   **pre-releases**, then publish when ready.

With release immutability enabled, all assets must be attached **before**
publication. Publish a new version for corrections instead of replacing files.

GitHub's "latest release" applies to the entire repository, not separately to
each app. Use the full releases list or a specific release link for app downloads.

## Repository setup

Recommended settings for a release-only repository:

| Setting | Recommendation |
| --- | --- |
| **Settings > General > Danger Zone > Change repository visibility** | Set to **Public** so published releases and assets are publicly accessible. Review existing history before changing visibility. Organization policy may require an owner to make this change. |
| **Settings > Collaborators and teams** | Give **Write** access only to trusted release publishers; reserve **Admin** for repository administrators. Public downloads do not require collaborator access. |
| **Settings > General > Releases** | Enable **release immutability** to protect future published assets and tags. Upload everything to a draft first. |
| **Settings > General > Features** | Disable Issues, Wiki, Discussions, and Projects if unused. These features are not required for releases. |
| **Settings > Actions > General** | Disable Actions for manual publishing. If automation is added later, enable only what it needs and use a narrowly scoped credential with **Contents: write** for publishing to this repository. |
| **Settings > Pages** | Leave Pages unconfigured; GitHub Releases already provides download pages. |

Keep the repository active, not archived, while publishing new releases. There
is no separate switch needed to enable public release downloads. Keep private
source, credentials, signing keys, and internal build details out of this
repository and its assets.

See GitHub's documentation on [releases and asset limits](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
and [release immutability](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/prevent-release-changes).

## License

The documentation and other tracked files in this repository are licensed under
the [MIT License](LICENSE).

Downloaded apps and third-party components are governed by the license terms
provided with each app or release. This repository's MIT license does not
automatically license separately distributed app binaries or their source code.
