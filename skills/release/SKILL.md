---
name: release
description: "Release a new version of a repo: choose the version number, make the release commit, tag it, verify what was published and write the GitHub Release changelog. Use for release, publish a version, bump the version, tag, patch/minor/major, release candidate, 發版, 發布, 出版本, 打 tag, 版本號, and for questions about which version number comes next."
---

# release

**Goal:** a version number names exactly one commit, that commit was tested on the default branch before it was tagged, and what users download was made from it.

Every rule below follows from four facts:

1. People and machines pin versions, so a published version never changes. A mistake gets a new version.
2. CI tests a commit, not a version. Tag the commit that passed, not one that looks the same.
3. A version number tells users what to expect from the update. It does not measure how much work went in.
4. Publishing cannot be taken back. Do everything that can fail before pushing the tag.

A repo's own release rules win over this skill. Look for them in its agent instructions, contributing guide and docs before you start.

A request to release covers the release commit, the push to the default branch, the tag and the GitHub Release changelog. It does not cover merging unfinished branches or deploying a service.

## 1. Find the release type

Read `.github/workflows/`. The workflow whose successful run `release.yaml` looks up (`actions/workflows/<gate>.yaml/runs`) is the **gate**, and it decides the type.

| Type | How to recognize it | What the tag does | After the tag |
|---|---|---|---|
| Container | gate is `publish.yaml` | Gives the tested `sha-<short>` image its version tags, without rebuilding. Some repos also attach binaries or publish to PyPI | Services keep running the old version until their manifests change |
| App site: the site is a product people use | gate is `deploy.yaml` | Creates the GitHub Release, and **a stable tag deploys production**. Every branch, the default one included, only gets a preview | Check the live site |
| Package | gate is `checks.yaml` | Builds the binaries, installers, gem or archive and attaches them to the GitHub Release | Installed copies update separately |
| Content site: the repo is the website itself, such as a blog or portfolio | no `release.yaml`; `deploy.yaml` deploys production from the default branch | Nothing: it has no version, tag or GitHub Release. Other branches get previews | **Pushing the default branch updates the live site.** Stop here and check that run and the site |
| Rolling | no `release.yaml`; publishes on push or on a schedule | Nothing: there is no version commit and no `v*` tag | Pushing the default branch publishes. Stop here and check that run |

Do not turn a content site into an app site, or the other way round, unless the owner asks.

If a repo fits none of these, it has no release process. Say so and ask; do not invent one.

## 2. Choose the version

| Kind | Form | Use |
|---|---|---|
| Stable | `vX.Y.Z` | Every normal release |
| Prerelease | `vX.Y.Z-rc.N` (also `alpha`, `beta`) | Trying the real release path before `vX.Y.Z`. Never moves `latest` and never deploys production |
| Rolling | `YYYY.MM.DD-r<run>` or whatever the repo's workflow generates | Base and tool images that follow upstream. CI assigns it |
| Commit build | `sha-<short>` | The image of each default-branch commit. CI assigns it |
| Build label | `vX.Y.Z[-rc.N]+<os>.<arch>.<sha>.r<n>` | Shown inside an app or in a file name, with only the parts it needs. Never a Git tag: `+` is ignored when versions are compared and is not allowed in image tags |

For a stable version, take the first row that matches:

| Bump | When | Examples |
|---|---|---|
| Major | What users were promised changes, or something they rely on stops working | Data now leaves the device; an API, config key or public link format is removed |
| Minor | A new ability under the same promise | A new feature area, a planned milestone |
| Patch | Expectations stay the same | Fixes, dependency updates, a small improvement to an existing feature |

- In `0.x` nothing is promised yet: a breaking change bumps minor.
- Keep an existing scheme such as a single-number `vN`.
- If the owner named a version, use it. If it contradicts the table, say so once and continue with theirs.
- If the owner named none, list the changes since the last tag and choose. Go ahead with a patch; confirm a minor or major first.
- A prerelease carries the number of the version it leads to: `v0.3.0-rc.1`, `v0.3.0-rc.2`, `v0.3.0`.

### When to release 1.0.0

`1.0.0` is the first version that makes a promise: from then on, breaking what users rely on costs a major version. It does not mean that every planned feature is done. Suggest it when all of these hold, and let the owner decide:

- The main job works from start to finish, in real use and not only in tests.
- What others depend on (API, config, stored data, links, commands) has settled: no planned work breaks it, and the latest releases did not.
- Users can upgrade without losing data or repairing things by hand.

A project may start at `1.0.0` when its first public version already meets this. If the repo has a roadmap that says what 1.0 contains, follow the roadmap.

## 3. Prepare

```bash
git fetch origin
git log --merges --oneline origin/<default>..HEAD   # must be empty: history stays linear
git log --oneline <last-tag>..HEAD                  # what this release contains
git grep -nF '<old version>'                        # every place that holds the version
```

- Rebase if the remote moved. Dependency PRs merge on their own.
- Update every place the current version is declared, not only the main one: manifest, lockfile, `VERSION`, app metadata such as `Info.plist`. Leave history and dependencies that happen to share the number. Refresh lockfiles with the package manager, not by hand.
- The files hold the version without `v`: `1.4.0`, not `v1.4.0`.
- If the repo keeps a changelog or `release-notes/<version>/`, write that entry now and commit it before the release commit.
- Draft the GitHub Release changelog (step 6) now, while the list of changes is in front of you.
- Run the repo's own checks.

## 4. Release commit

```text
Release vX.Y.Z
```

- This is the whole message: no summary, body, prefix or trailers. A prerelease uses its full version, `Release v0.3.0-rc.1`.
- It normally changes only the version number and the lockfile, if there is one. Everything else goes in earlier commits, even when it is the reason for the release.
- There is one per version, it is signed, and it is normally the commit that gets the tag (see step 5 for the exception).

## 5. Push, wait, tag

Push the branch and the tag separately. If they go together, the branch can be rejected while the tag still gets through.

```bash
git push --no-follow-tags origin HEAD:<default>
sha=$(git rev-parse HEAD)
gh run list --workflow <gate>.yaml --branch <default> --event push --commit "$sha"
gh run watch <run-id> --exit-status
```

If the gate fails, fix it in a new commit. The version is still unused, so keep the number. The tag must go on a commit whose gate passed; if a fix landed after the release commit, tag the fix and say so.

When the gate has succeeded for that exact commit:

```bash
git tag -s vX.Y.Z -m 'Release vX.Y.Z' "$sha"
git cat-file tag vX.Y.Z | grep 'BEGIN .* SIGNATURE'
git push origin refs/tags/vX.Y.Z
```

## 6. Verify and write the changelog

Watch the `release.yaml` run to the end, then check the result itself, not only the green run:

- **All:** `gh release view vX.Y.Z --json tagName,isDraft,isPrerelease,assets` shows a published release with the right prerelease flag. A stable release is also the latest one.
- **Container:** the image `X.Y.Z` has the same digest as `sha-<short>`.
- **App site:** the production job succeeded and the live site serves the new version.
- **Package:** every expected platform or file is attached.

Every GitHub Release needs a changelog, patches and prereleases included. `--generate-notes` writes only a compare link when a repo does not use PRs, and that link alone does not count. The release is not finished until this is done:

```bash
gh release edit vX.Y.Z --notes-file <file>
```

- English bullets, each starting with a verb (Add, Fix, Rename) and describing one change users can see. Put API names, config keys and commands in backticks.
- Breaking changes come first and say what replaces the old behavior.
- End with anything the user must do to upgrade, such as migrations or new required settings.
- Keep the generated **Full Changelog** link as the last line.

## 7. Deploy a container, only when asked

A container release does not update running services. When the owner asks for it, pin the full `X.Y.Z` in the manifests repo, never `latest` or `X.Y`, and commit it as `Update <Name> to vX.Y.Z`. Include any config changes the version needs. Report it as deployed only after the deploy run succeeded and the service runs the new version.

## When something fails

| Situation | Do |
|---|---|
| `release.yaml` failed for an outside reason (network, billing, runner) | Rerun it for the same tag |
| The tag is on the wrong commit, or the release has a bug, and anything was published | Leave it and release the next patch |
| The tag is wrong and nothing was published: no release, image, package or deployment | Cancel the run, show the evidence, and ask before deleting or moving the tag |

## Report

Give the version and why it is that bump, the release link, what was verified, and what has not happened yet, such as a deployment.
