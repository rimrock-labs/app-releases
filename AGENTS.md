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

## Repository setup

These are administrator recommendations, not permission for agents to change
settings without authorization:

| Setting | Recommendation |
| --- | --- |
| **Settings > General > Danger Zone > Change repository visibility** | Set to **Public** after reviewing existing history for non-public content. Organization policy may require an owner to make this change. |
| **Settings > Collaborators and teams** | Give **Write** access only to trusted publishers; reserve **Admin** for administrators. Public downloads do not require collaborator access. |
| **Settings > General > Releases** | Enable **release immutability** for future releases. Attach and verify all assets in a draft before publishing. |
| **Settings > General > Features** | Disable Issues, Wiki, Discussions, and Projects if unused. |
| **Settings > Actions > General** | Disable Actions here; cross-repository publishing runs in the source repository and uses the destination API. |
| **Settings > Pages** | Leave Pages unconfigured; Releases provides the download pages. |

Keep the repository active, not archived. Commit and push its documentation
before creating the first release; a release needs a destination commit.
Public release downloads need no separate enablement.

See GitHub's documentation on [releases and asset limits](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
and [release immutability](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/prevent-release-changes).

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
scoped to that source repository and cannot publish here, even when both
repositories belong to the same organization. Use a short-lived
GitHub App installation token authorized for this destination, or a fine-grained
personal access token restricted to this destination with **Contents: write**.
Organization approval or policies may also apply. Supply it to `gh` through
`GH_TOKEN` using a source-repository Actions secret or an approved secret store.
Never write tokens to tracked files, release notes, command arguments, or logs.

Publishing uses the destination's API and does not require Actions to be enabled
in this repository. Keep any publishing workflow in the source repository.

For a fine-grained token:

1. In GitHub account settings, open **Developer settings > Personal access tokens >
   Fine-grained tokens > Generate new token**.
2. Choose `rimrock-labs` as the resource owner, select only `app-releases`, and
   grant repository **Contents: Read and write**. Set an expiration. The account
   must already have Write access; organization approval may be required.
3. Save the value in the **source repository's** **Settings > Secrets and variables >
   Actions**, for example as `APP_RELEASES_TOKEN`. An organization Actions secret
   restricted to approved source repositories is another option.
4. Map that secret to `GH_TOKEN` only in the publishing step. Check that it is
   configured before pushing a release tag; never print its value.

Prefer a GitHub App for long-lived organization automation. A personal token
depends on its owner's access and must be replaced when it expires.

## Release tags and provenance

A release tag must point to a commit **in this distribution repository**, not
the source repository's build commit. Resolve the destination's default branch
and commit explicitly. Multiple app releases may legitimately use the same
destination commit.

When creating a draft for a new tag, GitHub can defer creating the Git reference
until the release is published. A draft URL containing `untagged-...` is not
itself a failure. Before publication, verify the draft's `tagName` and
`targetCommitish` against the requested tag and resolved destination commit.
Do not require a new Git reference to exist at this stage. After publication,
verify that `git/ref/tags/<tag>` points to the destination commit.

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
$ErrorActionPreference = 'Stop'

function Invoke-Gh {
    $output = & gh @args
    if ($LASTEXITCODE) { throw "GitHub CLI failed with exit code $LASTEXITCODE." }
    $output
}

$destination = 'rimrock-labs/app-releases'
$tag = 'app-name-v1.2.3'
$branch = Invoke-Gh api "repos/$destination" --jq '.default_branch'
$branch = [uri]::EscapeDataString($branch)
$target = Invoke-Gh api "repos/$destination/commits/$branch" --jq '.sha'

# Use an explicit list of approved assets, not a directory-wide wildcard.
$assets = @(
    '.\dist\app-name-1.2.3-windows-x64.zip',
    '.\dist\SHA256SUMS.txt'
)
$notes = '.\dist\release-notes.md'

Invoke-Gh release create $tag @assets --repo $destination --target $target --title 'App Name 1.2.3' --notes-file $notes --draft --latest=false
$draft = Invoke-Gh release view $tag --repo $destination --json 'tagName,name,body,isDraft,isPrerelease,assets,url,targetCommitish' |
    ConvertFrom-Json
if (-not $draft.isDraft -or $draft.tagName -ne $tag -or $draft.targetCommitish -ne $target) {
    throw 'The draft does not match the requested tag and destination commit.'
}
```

**PowerShell argument pitfall:** quote comma-separated `--json` fields as one
string. Unquoted `--json tagName,name,isDraft` becomes a PowerShell array, which
can reach the native CLI as several arguments and fail with
`accepts at most 1 arg(s)`. A helper using `& gh @args` does not fix an array that
was already created by the caller. Test argument handling with the real `gh`
executable, not only a mocked PowerShell function.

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
`Invoke-Gh release download $tag --repo $destination --dir <directory>` and compare their
SHA-256 hashes to the local approved files and checksum manifest. Clean up only
the temporary files you created. Stop if anything is missing or differs.

After verification and authorization to publish:

```powershell
Invoke-Gh release edit $tag --repo $destination --draft=false --latest=false
$published = Invoke-Gh release view $tag --repo $destination --json 'tagName,name,isDraft,isPrerelease,assets,url' |
    ConvertFrom-Json
if ($published.isDraft -or $published.tagName -ne $tag) {
    throw 'The release was not published as requested.'
}
$publicTag = Invoke-Gh api "repos/$destination/git/ref/tags/$tag" | ConvertFrom-Json
if ($publicTag.object.type -ne 'commit' -or $publicTag.object.sha -ne $target) {
    throw 'The published lightweight tag does not point to the destination commit.'
}
```

The example expects GitHub to create a lightweight tag. If an approved existing
tag is annotated, resolve its tag object to the underlying commit before comparing.

Confirm `isDraft` is false and test the release page and asset download links
without authentication to verify public availability. Report the release URL,
tag, included assets, and verification results. Do not claim success based only
on creating a draft.

## Source workflow checklist

- Keep source and public tags separate: a source tag such as `v1.2.3` can trigger
  publication of `app-name-v1.2.3` here. Check that the source tag matches the
  app's version manifest before building.
- Run the app's required tests and packaging checks before publishing. Transfer
  only the approved build artifacts to the publishing job, and enumerate the
  exact asset paths when uploading to the release.
- Keep source-repository permissions at `contents: read` unless another step
  needs more. The destination credential, not a source `contents: write` grant,
  authorizes publication.
- If manual workflow runs are intended to build only, gate the publishing job
  on both a push event and a tag reference. Checking only the reference type can
  accidentally publish a manual run selected on a tag.
- Serialize publishing runs for the same app/version without canceling an
  in-flight publisher. Preserve the checks for existing destination releases
  and tags; concurrency alone does not make retries safe.
- Match preview status to the approved version, and use `--latest=false` for
  both draft creation and publication. Do not generate notes from this repo.
- Verify draft title, notes, tag, target commit, preview status, and the complete
  asset list. Compare downloaded bytes with the approved build and checksum
  manifest before publishing.
- Validate workflow syntax, script syntax, and failure paths. Include real CLI
  argument checks and the case where a draft has no Git reference yet. Mocks
  can miss native argument conversion and GitHub's draft lifecycle.
- Follow the workflow through completion. A successful build or uploaded Actions
  artifact is not a successful release. Check the publishing job, then verify
  the public page, exact assets, and checksum manifest without authentication.
  Compare against the workflow-built artifact or its verified manifest; a local
  rebuild can differ when the runner uses a different toolchain.

## Immutable releases and failures

Assume published assets and tags are immutable. Attach and verify **all** files
before publishing. Corrections to binaries require a new version and tag;
never replace a published binary or reuse a published tag. Titles and notes may
still be edited where permitted.

If a command fails, inspect the destination state before retrying: a failed
multi-request command may have left a draft or partially uploaded assets.
Inspect drafts with authentication: absence from the public releases page does
not prove that no draft exists. A failed verification command after a successful
create can leave all assets uploaded but nothing published. If a source workflow
needs a fix, follow that source repository's versioning rules; rerunning an old
tag still uses its old commit and does not pick up a later fix. Never move or
delete a pushed source tag without explicit approval.
Report blockers accurately, preserve verified work, and do not change repository
visibility, permissions, immutability, or rulesets to bypass them.
