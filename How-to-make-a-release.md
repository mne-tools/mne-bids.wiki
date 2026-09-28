# Versioning of MNE-BIDS

MNE-BIDS loosely follows [semver](https://semver.org/):

- Versions consist of strings like `0.11.1`, where the components refer to `major.minor.patch` versions.
- On GitHub releases, the versions are prepended with a `v`, that is, `0.15.0` becomes `v0.15.0`. On PyPI and Conda-Forge, this is not the case.
- While we are in the `0` major version, breaking changes are permitted without incrementing the major version (that is, a minor release is okay).
- The MNE-BIDS documentation is version-tracked only for major and minor versions. Patch releases get merged into the documentation version of the corresponding major/minor version. For example, for `0.15.1`, no new documentation version is created, but the documentation version of `0.15.0` is updated
    - Note that this means that doc version updates from, for example, `0.15.1` will also occur in the doc version for `0.16.0`

## Deviations from "semver"

- Before release `0.15.0`, for versions where the `patch` was `0`, that component was omitted from the version, that is, `0.11.0` was simplified to `0.11`.

# Before making a release

> **NOTE**
>
> The instructions below all refer to a **major** or **minor** release.
For a **patch** release, see [How to make a patch release](#how-to-make-a-patch-release).

- Make sure all [milestones](https://github.com/mne-tools/mne-bids/milestones) are achieved (closed) or migrated to the next version
- Also check the [projects](https://github.com/mne-tools/mne-bids/projects) page for open issues and either finish or migrate them to the next version
- Make sure all CI checks pass on `main`
    - If you are using the "main"/"dev" version for external packages in your CIs (e.g., `mne`, `bids-validator`), you will need to adjust this to point to a specific commit or stable version.
    - Else this will lead to problems in the future, when an old release of `mne-bids` will still use the `main` version in the CIs, for building the docs, etc.
    - Furthermore, PyPI may reject the dist, if for example GitHub repos at specific commits are pinned as dependencies
    - Check the latest commit to make sure it's green: https://github.com/mne-tools/mne-bids/commits/main/
    - Files to look at are:
        - `.github/workflows/tests.yml`
        - `.circleci/config.yml` (the `maint/X.Y` copy of this file is what builds the published stable docs, including for later patch releases)
        - `pyproject.toml`
    - You may also want to check that all tests and building the docs pass locally on your machine

# Start a new PR, preparing a release

- Edit `whats_new.rst` according to the schema that was used for previous releases
    - Make sure you add the correct release date
    - Make sure that the release specific authors section is accurate and up to date
    - Run `git shortlog v0.15.0..HEAD --summary --numbered --email` (replace the version tag to the most recently released version)
      to find contributor names for this release
    - If necessary, update the `.mailmap` file at this point, so that each author/contributor has one identity (name+email), instead of several
    - Manually add authors who have done a lot of work (reviewing, advising, ...) but don't show up in the shortlog because they did not submit PRs
    - Then order the names alphabetically and add to the relevant section of the version-to-be-released's changelog
- Merge the PR into main using SQUASH and merge ... the release PR should be a single commit

# Make the release and push it to PyPI

- Use the GitHub feature "Releases" to [draft a new release](https://github.com/mne-tools/mne-bids/releases/new):
  type the new tag (for example, `v0.15.0`) into "Choose a tag" and pick "Create new tag on publish",
  leave the target as `main`, use `v0.15.0` also for the "Release title" field, and feel free to
  "auto generate" release notes via GitHub. Publishing creates the tag; there is no need to make or push one by hand.
    - this should push the package to PyPI, see [`.github/workflows/release.yml`](https://github.com/mne-tools/mne-bids/actions/workflows/release.yml)
    - once the upload has finished, the same workflow opens an issue on the [conda-forge feedstock](https://github.com/conda-forge/mne-bids-feedstock/issues) asking its bot for the version bump PR (see [Updating the conda package](#updating-the-conda-package))

# Publish the stable docs

The docs are deployed by CircleCI through [docstacks](https://github.com/larsoner/docstacks), see the [wiki entry on docs](https://github.com/mne-tools/mne-bids/wiki/Explanation-of-Documentation-Setup). Nothing on the `gh-pages` branch is edited by hand.

- Wait until the most recent CI runs have completed (those triggered by pushing the tag!), look here:
  - https://github.com/mne-tools/mne-bids/actions/workflows/release.yml
  - https://github.com/mne-tools/mne-bids/actions/workflows/tests.yml
- From main, branch off a `maint/0.15` branch (*or whatever the version-to-be-released is*; NOTE: skip the patch version!)
- On that branch, edit `pyproject.toml` to have `version = "0.15.0"` instead of `dynamic = ["version"]`. Without this, any later commit on the branch gets a version like `0.15.1.dev3`, and docs built from it would be labeled as the development version.
- Commit that change and push the `maint/0.15` branch to upstream. CircleCI then builds the docs from that branch, deploys them to `0.15/`, and because `0.15` is newer than the current stable version, repoints the `stable` symlink and updates the version switcher, all in one commit. The next deploy from `main` relabels the development entry.
- Once the `docs-deploy` job has finished and GitHub Pages has published, check that https://mne.tools/mne-bids/stable/ shows the new version and that the version dropdown lists it as stable. Optionally validate the switcher (the ignored versions were built before the current scheme and cannot match):
  ```console
  $ pip install "docstacks @ git+https://github.com/larsoner/docstacks"
  $ python -m docstacks validate https://mne.tools/mne-bids/versions.json --check-urls --check-match \
      --ignore 0.19 --ignore 0.18 --ignore 0.17 --ignore 0.16 --ignore 0.15 --ignore 0.12 --ignore 0.11 \
      --ignore 0.10 --ignore 0.9 --ignore 0.8 --ignore 0.7 --ignore 0.6 --ignore 0.5 --ignore 0.4 \
      --ignore 0.3 --ignore 0.2 --ignore 0.1
  ```

# Cleaning up

- Close the `v0.15` milestone and project on GitHub ... open new milestone and project for next version, in case you did not do so already
- Move the newest changelog to `whats_new_previous_releases.rst` and edit `whats_new.rst` to reflect a new development cycle
  (it's "unreleased", and the subheadings won't have items)

# How to make a patch release

Please be familiar with the usual release protocol (see above) before proceeding.

- First, checkout the `maint/0.15` (or whatever version was most recently released) branch
- Then use `git cherry-pick <commit>` to add commits from `main` to `maint/0.15`
- Make sure that you only add commits that are bug fixes
- Make sure that the commits you add do not change dependencies or other infrastructure requirements
- You most likely will need to resolve some merge conflicts, in particular with regards to the changelog
    - make a new section in the changelog (`whats_new.rst`): `Version 0.15.1 (YYYY-MM-DD)`
    - list all new changes in that section, and add the following intro sentence:
    - > Version 0.15.1 is a patch release, all changes are listed below. For more complete information on the 0.15.0 version, see changelog below.

Once you have added all commits that you want to release to the branch, continue as follows:

- Bump the version in `pyproject.toml` to `version = "0.15.1"`, commit, and push to `maint/0.15` (the version is static on `maint/*` branches, so the tag alone does not set it)
- Make a GitHub release as for a normal release, with the new tag `v0.15.1` and, importantly, **`maint/0.15` as the target instead of `main`**
    - this will build the distribution and push it to PyPI
- The docs need no manual step: every push to `maint/0.15` makes CircleCI rebuild and redeploy `0.15/` (and with it `stable`, which is a symlink to it)

# Updating the conda package

The [conda-forge](https://conda-forge.org) channel includes a `conda` package of `mne-bids`.
A dedicated [git repository](https://github.com/conda-forge/mne-bids-feedstock),
which is called a `feedstock` in `conda-forge` terms, contains the
recipe describing all steps required to build and test the package; it can be
found at [recipe/meta.yaml](https://github.com/conda-forge/mne-bids-feedstock/blob/master/recipe/meta.yaml).

Whenever a new version of `mne-bids` is published on PyPI, a `conda-forge` bot
will automatically open a Pull Request (PR) to update the following parts of
`meta.yaml` (our release workflow speeds this up by opening an issue titled
"@conda-forge-admin, please update version" on the feedstock; if that issue is
missing, open it by hand with that exact title):

- version number, e.g. `{% set version = "0.3" %}`

- SHA256 hash of the source archive, e.g. `sha256: 187add419562e3607c161eaf04971863c134febad2e70313260a58238e519ba5`

- build number is reset to zero: `number: 0`

Before merging, please check whether the dependencies of `mne-bids` have
changed. If that's the case, you have two options, described below.

## Updating dependencies via GitHub browser interface

This is the most straightforward option:

- using your web browser, navigate to the bot's branch of `mne-bids-feedstock`
  it wants to merge (you can simply follow the link on top of the respective
  PR page)
- navigate to `recipe/meta.yaml`, and click on the edit button
- adjust the package dependencies in the `requirements: run` section
- commit the changes directly to the bot's branch (all recipe maintainers have
  write access)
- wait for CI to successfully finish and merge the PR

## Updating dependencies locally

If you prefer not to use the web interface:

- fork the bot's fork of the `mne-bids-feedstock` repository (or add it as a
  remote)
- checkout the respective branch (it's typically called `vXY`, where `XY` is
  the version number, e.g., `v0.3`)
- adjust the package dependencies in the `requirements: run` section of
  `recipe/meta.yaml`
- commit and push the changes to the bot's branch
- wait for CI to successfully finish and merge the PR

After the changes have been merged and the package is built, it may take up
to 60 minutes to propagate across all `conda-forge` mirrors.

## Other changes to the recipe

Of course, changes to the recipe are not bound to a new upstream release.
You may change any part of the recipe at any time. 

It is important to always work on a branch of your fork of `mne-bids-feedstock`.
Even if you are a recipe maintainer (which provides you with write access
to the `mne-bids-feedstock` repository), _do not_ create branches on that
repository directly (or, even worse, commit to its `master` branch).

- increase the `build` number
- open a a PR
- rerender the feedstock by posting `@conda-forge-admin, please rerender`
  as a comment to the PR
- merge the PR once all tests have passed

Again, it may take up to 60 minutes for the new package to appear on all
mirrors.

See the
[conda-forge documentation](https://conda-forge.org/docs/maintainer/updating_pkgs.html)
for additional information.