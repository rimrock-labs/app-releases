# Agent instructions

## Repository purpose

`rimrock-labs/app-releases` is a public distribution repository. Keep only
documentation, licensing, and agent instructions in Git. Publish installers,
archives, checksums, and other approved distribution files as GitHub Release
assets. Never copy app source code, build scripts, or workflows into this
repository. Build and test in the app's source repository.

These instructions also apply when publishing here from another repository.
Agents working there should read this file explicitly; instructions in this
repository are not automatically loaded in other repositories.

## Before publishing

- Confirm the requested app, version, source repository and commit, platforms,
  release notes, and whether this is a preview or stable release. Do not invent a
  version or publish publicly without authorization. If publication was not
  requested, stop after preparing and verifying a draft.
- Follow the source repository's instructions to build, test, package, and sign
  the app. Only distribute artifacts that passed its required checks.
- Review every asset and release note for public distribution. Exclude source,
  secrets, signing keys, internal URLs, private repository links, debug dumps,
  and other non-public information. Include the app's applicable license and
  third-party notices; this repository's MIT license does not license the apps.
- Use a unique, app-specific tag such as `app-name-v1.2.3` and a title such as
  `App Name 1.2.3`. Tags share one namespace across all apps.
- Verify the destination is public, active, and has an initial commit. Check
  destination tag rules and release-publisher permissions before making changes.

## Cross-repository authentication

Use GitHub CLI (`gh`) with an authorized account that has Write access to
`rimrock-labs/app-releases`. Always pass `--repo rimrock-labs/app-releases` to
release commands, even when the current checkout is this repository.

For a workflow running in a source repository, its built-in `GITHUB_TOKEN` is
scoped to that source repository and cannot publish here. Use a short-lived
GitHub App installation token authorized for this destination, or a fine-grained
personal access token restricted to this destination with **Contents: write**.
Organization approval or policies may also apply. Supply it to `gh` through
`GH_TOKEN` using a source-repository Actions secret or an approved secret store.
Never write tokens to tracked files, release notes, command arguments, or logs.

Publishing uses the destination's API and does not require Actions to be enabled
in this repository. Keep any publishing workflow in the source repository.

## Release tags and provenance

A release tag must point to a commit **in this distribution repository**, not
the source repository's build commit. Resolve the destination's default branch
and commit explicitly. Multiple app releases may legitimately use the same
destination commit.

Record the source build's version and provenance in approved public release notes
or an attached manifest. Include the source commit identifier only if approved
for public disclosure; do not link a private source repository.

Do not use `--generate-notes`, `--notes-from-tag`, or `--fail-on-no-commits`:
destination commits describe documentation, not app changes. Write notes from
the source app's changes instead.

## Publishing procedure

The following PowerShell example runs from the **source repository**. Replace
the example tag, title, and file paths with the approved release values. Ensure
`gh` is installed and authenticated first. Check each command's exit status and
stop on failure; never continue to publication after a failed upload or check.

```powershell
$destination = 'rimrock-labs/app-releases'
$tag = 'app-name-v1.2.3'
$branch = gh api "repos/$destination" --jq '.default_branch'
$target = gh api "repos/$destination/commits/$branch" --jq '.sha'

# Use an explicit list of approved assets, not a directory-wide wildcard.
$assets = @(
    '.\dist\app-name-1.2.3-windows-x64.zip',
    '.\dist\SHA256SUMS.txt'
)
$notes = '.\dist\release-notes.md'

gh release create $tag @assets --repo $destination --target $target --title 'App Name 1.2.3' --notes-file $notes --draft --latest=false
gh release view $tag --repo $destination --json tagName,name,isDraft,isPrerelease,assets,url
```

Before creating the draft, check whether its release or tag already exists in
the destination. Treat authentication or network errors as failures, not as
evidence that it is absent. If a draft already exists, inspect it and resume only
when it belongs to this exact app, version, and build. Do not move existing tags,
overwrite assets with `--clobber`, or delete releases to make a retry succeed.
If an orphan tag exists, verify its destination commit before using it.

Generate `SHA256SUMS.txt` after packaging and signing, using SHA-256 and the
uploaded filenames (not local absolute paths). Ensure every asset is under
2 GiB, nonempty, and named with its app, version, platform, and architecture
where applicable.

For a preview, add `--prerelease` when creating the draft. Do not mark it as
latest. The repository-wide latest release is not an app-specific update channel;
keep `--latest=false` unless the user explicitly requests otherwise.

Before publishing, inspect the draft's tag, title, notes, preview status, and
complete asset list. Download its assets into a separate temporary directory with
`gh release download $tag --repo $destination --dir <directory>` and compare their
SHA-256 hashes to the local approved files and checksum manifest. Clean up only
the temporary files you created. Stop if anything is missing or differs.

After verification and authorization to publish:

```powershell
gh release edit $tag --repo $destination --draft=false --latest=false
gh release view $tag --repo $destination --json tagName,name,isDraft,isPrerelease,assets,url
```

Confirm `isDraft` is false and test the release page and asset download links
without authentication to verify public availability. Report the release URL,
tag, included assets, and verification results. Do not claim success based only
on creating a draft.

## Immutable releases and failures

Assume published assets and tags are immutable. Attach and verify **all** files
before publishing. Corrections to binaries require a new version and tag;
never replace a published binary or reuse a published tag. Titles and notes may
still be edited where permitted.

If a command fails, inspect the destination state before retrying: a failed
multi-request command may have left a draft or partially uploaded assets.
Report blockers accurately, preserve verified work, and do not change repository
visibility, permissions, immutability, or rulesets to bypass them.
