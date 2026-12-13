# Set up GitHub Actions

Set up CI for the current project and use Google's Release Please for releases. The maintainer merges the PR when ready.
GitHub Actions builds from that release's commit and publishes the project's deliverables.

## Inspect the project

- Identify the default and release branches, merge method, required checks, and any merge queue. Read existing
  workflows, project manifests, lockfiles, build scripts, tags, and changelog. Extend existing automation where
  possible so each check or release has one owner.
- Identify the project's real test, build and packaging commands, runtime versions, deliverables, and supported
  platforms. For containers, check every build context, Dockerfile, `.dockerignore`, and upstream dependency.
  Reuse the same project commands in CI and releases where practical.
- Configure GitHub Releases and any downloadable assets the project produces. Add registry publication or runtime
  deployment when the project defines a destination or the user requests one. If a requested destination is unspecified,
  complete CI and GitHub Releases and ask for the missing deployment details.

## Run only the checks a change needs

| Change | Work to run |
| --- | --- |
| Verified documentation-only change | Lightweight classification and any existing documentation checks |
| Application, tests, dependencies, packaging or shared inputs | Affected tests and builds, including dependent images |
| Image-only inputs | Affected image builds and checks. Run application checks if their inputs also changed |
| Shared CI or workflow inputs | Validate the workflow and run the jobs it can affect |
| Unknown paths or incomplete diff | Run the potentially affected checks |

- Run CI on `pull_request` targeting the relevant branches. Add `merge_group: checks_requested` when a merge queue uses
  these checks. Add branch `push` checks when needed, such as for direct pushes that can bypass PR CI. Use read-only
  permissions and keep secrets and publishing out of untrusted PR builds.
- Put filtering inside workflows that report required checks. Keep one stable aggregate job that uses `if: always()`
  and checks classification and the results of its dependencies. Succeed when a skipped check was explicitly marked
  unnecessary. Fail when a required job fails, is cancelled or is unexpectedly skipped. GitHub can leave a required
  check pending when the entire workflow is filtered out. [Workflow syntax][workflow-syntax] · [Required checks][checks]
- Classify the complete diff for the event. Use the PR or merge-group base and the commit under test, and the
  before/after SHAs for a branch push. Include both sides of renames and all deletions. Treat docs as skippable only
  when build inputs are unaffected. A README can supply package metadata and Markdown can be embedded in the binary
  or copied into a container. Apply job conditions before allocating runners for the expensive work.

## Prepare releases with Release Please

1. Run `googleapis/release-please-action` on pushes to the release branch. Keep this trigger independent of CI path
   filters so version and changelog changes from a merged release PR reach Release Please.
2. Select the release strategy that updates the project's actual version files. Use `release-please-config.json` and
   `.release-please-manifest.json` when the project needs explicit configuration, including draft releases, additional
   version files or multiple releasable components. Bootstrap from existing tags and versions, preserving the tag
   convention and changelog history. Verify the first proposed version and the changelog range.
   [Release Please configuration][release-config]
3. Enforce Conventional Commits for the commits that land on the release branch. With squash merges, validate PR titles
   on `opened`, `reopened`, `synchronize` and `edited`. If the title check is required in a merge queue, make it report
   on `merge_group` too and verify the resulting squash message. Preserve the validated title and any breaking-change
   footer in the squash message. With other merge methods, validate the commit messages that will land. Document how
   `fix:`, `feat:` and `!` or `BREAKING CHANGE:` map to patch, minor and major in the project's SemVer policy. Preserve
   the generated release PR's expected metadata. [Conventional Commits][conventional-commits] · [SemVer][semver]
4. Give the Release Please job the documented repository permissions. With `GITHUB_TOKEN`, verify that Actions can
   create PRs and that someone with write access can approve workflow runs on the bot PR. If its required checks must
   start automatically, use a repository-scoped GitHub App installation token or an existing appropriately scoped
   credential. Keep the release PR merge in the maintainer's hands.
   [Release Please credentials][release-credentials] · [GitHub event and approval behavior][github-events]

Use `docs:` for documentation-only changes. For an application whose docs are independent of its deliverables, check
whether the selected strategy proposes a version from a docs-only range. If it does, hide the `docs` changelog section
for that component unless the project versions documentation changes. Keep paths that feed deliverables in the relevant
CI triggers. [Changelog section configuration][release-config]

## Build and publish the approved version

- Pass Release Please's `release_created`, `tag_name`, and `sha` outputs to downstream jobs in the same workflow. Use
  `release_created == 'true'` for automatic publication and use per-path outputs in a monorepo. With `GITHUB_TOKEN`,
  a release or tag created by the workflow does not start a separate release or tag workflow.
  [Release Please outputs][release-outputs]
- Check out the release SHA and verify that it matches the release target. Build, validate, and name the expected files
  for the version and supported targets. A Go CLI can produce executables, a Python library can produce a wheel and
  sdist, and a packaged Python CLI can use the project's executable packaging command. Publish each as a GitHub Release
  asset. Use Actions artifacts to transfer files between jobs if needed.
- When the release has assets, create it as a draft, attach and verify all expected files, then publish automatically.
  This works with immutable releases and keeps a broken build out of the public releases list. Verify Release Please's
  draft tag behavior. Set `force-tag-creation` when required to resolve the tag before publication, and use the release
  SHA for checkout. [GitHub draft releases][draft-releases]
- Isolate write permissions in release and publishing jobs. Pin external actions to verified full commit SHAs. Serialize
  publication per tag and leave active publication running when new CI starts. Document how to retry failed jobs or
  resume from a manually dispatched workflow on the trusted release branch. Resolve the existing release and its tag or
  recorded target SHA, verify that it belongs to that branch, reuse matching assets, and fail on conflicts.
  Keep a single release and version through retries.
- For an established deploy target, publish or deploy the version just built. Use the image digest for container
  deployment, scope credentials to the destination, honor any existing GitHub Environment, and run the project's
  post-deploy check. When a deploy fails after release publication, retry the same version.

## Worked example

For a Go CLI at `cmd/tool` with `go.mod`, one Linux amd64 executable, and documentation used only by readers, changes
under `docs/` or to `README.md` can skip `go test ./...` and `go build ./...`. Changes to Go sources, tests, `go.mod`,
`go.sum`, embedded files, or shared build scripts run both. After a maintainer merges the Release Please PR, build from
its release SHA using the version of Go declared by the project.

```bash
mkdir -p dist
GOOS=linux GOARCH=amd64 go build -o dist/tool-linux-amd64 ./cmd/tool
```

Check that the file is executable and smoke-test it on a Linux amd64 runner. Attach `dist/tool-linux-amd64` to the draft
for the emitted release tag, verify the upload, then publish the release.

## Verify the setup

- Run the project's test and build commands and validate workflow YAML with `actionlint` where available.
- Check a pure documentation change, an application or dependency change, and, where applicable, image-only and shared
  changes. For a docs-only change with no pending releasable commits, confirm the expected release behavior. Verify that
  required checks resolve on both normal and release PRs, and in the merge queue when enabled.
- Verify the first release PR's version and `CHANGELOG.md`. After a maintainer merges the release PR, check the tag and
  source commit, downloadable assets, any configured deployment, and the retry path. Report which checks ran locally and
  which need a GitHub run or repository settings.

[workflow-syntax]: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
[checks]:
  https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks
[release-config]: https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md
[conventional-commits]: https://www.conventionalcommits.org/en/v1.0.0/
[semver]: https://semver.org/
[release-credentials]: https://github.com/googleapis/release-please-action#github-credentials
[github-events]: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow
[release-outputs]: https://github.com/googleapis/release-please-action#outputs
[draft-releases]:
  https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository?tool=cli
