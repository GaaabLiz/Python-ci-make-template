# CI and Releases

GitHub Actions runs the checks and release steps for you. The workflow files call the same Make targets that you can run on your own computer.

See the [editable CI, release, and template setup diagrams](ci-workflows.drawio) for the workflow triggers, jobs, dependencies, parallel release branches, and optional publishers.

## When someone creates a repository from this template

GitHub copies all files from the template's default branch. On the new repository's initial push to `main`, `template-context-cleanup.yml` removes `AGENTS.md`, `AI_CONTEXT.md`, `CLAUDE.md`, `GEMINI.md`, `.aider.conf.yml`, `.windsurfrules`, `.github/copilot-instructions.md`, `.clinerules/project-context.md`, `.cursor/rules/project.mdc`, and their README link. It then commits the cleanup and deletes its own workflow. GitHub has no dedicated Actions event for template instantiation, so the workflow listens to `push` on `main`; its job condition limits the cleanup to a newly created branch and skips this source repository and other templates. Regular pushes to `main` can show a skipped workflow run while the cleanup workflow remains in the source template. It needs Actions enabled and permission for `GITHUB_TOKEN` to write repository contents; repository rules that block that write can prevent the cleanup commit.

## What happens on a change

The `ci.yml` workflow runs for:

- Pushes to any branch
- Pull requests when opened, synchronized, or reopened
- Merge queue checks (`merge_group`)
- Manual runs (`workflow_dispatch`)
- Calls from another workflow (`workflow_call`); the release workflow uses this to validate a tagged commit

Its jobs run in this order:

1. `workflow-lint` checks every workflow file with actionlint. It runs independently.
2. `ci-config` runs `make ci-export-config`. Make resolves the settings from `project.mk` and passes them to the Python helper in `.mk/ci_config.py`. The target validates the settings before exporting job outputs, including the Python version, test OS matrix, uv version, and release-notes path.
3. `quality` and `tests` start after `ci-config` and run in parallel. Quality checks run on Ubuntu. Tests use the configured Python version on each OS in `CI_TEST_OS_MATRIX`.
4. `build-package` waits for `ci-config`, `quality`, and every test job to succeed. On ordinary runs `make build` serially cleans artifacts, generates the project metadata module, and calls `build-uv`. On a version tag the job verifies the tag version, generates release notes with pinned `git-cliff` via `uvx`, and builds release distributions with those notes in the PyPI description. It smoke-tests both distributions and uploads them as `python-package-dist`. Tag runs also upload a `release-notes` artifact. `build-uv` remains available as a standalone target.

The quality, test, and package jobs use the local `setup-project` action to install uv and sync the locked development dependencies. The action also installs Make on Windows and sets `UV_PYTHON` to `CI_PYTHON_VERSION`, so uv commands use the configured CI interpreter even if `.python-version` specifies another version.

Tests are always required. If you use a test runner other than pytest, set `CI_TEST_COMMAND` in `project.mk`.

## What happens on a release

The `release.yml` workflow runs when you push a version tag such as `v1.2.3`. Its `ci-config` job validates the release settings, exports the values read by later jobs, and checks that the tagged commit is already part of `RELEASE_TARGET_BRANCH`. The reusable CI gate also checks that the tag version matches the one in `pyproject.toml`.

The local `release-*-tag` Make targets run the version bump and metadata generation in order, commit and push the bump to the release branch, and only then tag that pushed commit. A failed bump, generation, commit, rebase, or branch push stops the sequence before tag creation.

After the reusable CI gate succeeds, `release-notes-and-draft` creates a draft GitHub Release while the optional API-docs PR, enabled native app builds, and PyPI publication run as independent branches. `release-ready` requires valid configuration, a successful CI gate, the draft release, and every enabled native build; disabled native builds are accepted as skipped. The final GitHub Release waits for `release-ready` and for PyPI when PyPI publishing is enabled. Optional Docker Hub, Chocolatey, Homebrew, and WinGet publishers run after the GitHub Release is published; Homebrew also requires PyPI publication to succeed.

The three native jobs share the `build-release-assets` action. The action uses the `build` profile of `setup-project` to sync the `dev` and `build` groups together, then calls `make ci-build-release-assets`. Next, `make ci-stage-release-artifacts` resolves `RELEASE_ARTIFACTS`, checks each expected executable or bundle and the enabled Windows installer, and stages the selected files in a temporary directory. The action uploads that directory under the platform artifact name, retaining paths such as `dist/` and `Output/` for downstream jobs.

The notes become the draft release body and a downloadable file on the GitHub Release. The same notes are included in the PyPI package description for that version. They are not committed to the repository. Python packages and platform app files are built once and reused for their release uploads. For windowed apps, Linux builds on Ubuntu 22.04 and stages an x86_64 AppImage with its `.zsync` metadata. macOS uses a two-entry runner matrix (Intel x86_64 and Apple Silicon arm64); each runner stages a `.app.zip` update asset and a DMG installer. The macOS assets are unsigned and not notarized. Windows stages the configured executable and, when enabled, the Inno Setup installer.

The optional release-docs, Chocolatey, Homebrew, and WinGet jobs use the development profile of `setup-project`. Chocolatey packs a download script that points to the installer published with the GitHub Release. WinGet downloads `release-assets-windows` and calculates the installer checksum from the same build.

All optional publishers are disabled until you configure them. Homebrew waits for the PyPI job because its formula installs the Python package from PyPI.

## Settings to review

Set these values in `project.mk`:

- `CI_PYTHON_VERSION` and `CI_TEST_OS_MATRIX`: the one Python version and the operating systems to use
- `CI_TEST_COMMAND`: how to run your tests
- `CI_QUALITY_TARGETS`: which code-quality checks to run
- `CI_BUILD_LINUX`, `CI_BUILD_MACOS`, and `CI_BUILD_WINDOWS`: which app builds to run
- `RELEASE_ARTIFACTS` selects native assets and defaults to `dist/*`. Include the output path of the Windows installer when enabled. `INNO_PRIVILEGES_REQUIRED` accepts admin or lowest; lowest installs per-user without UAC.
- `RELEASE_TARGET_BRANCH`: the branch that release tags must belong to; optional API documentation PRs target this branch
- `CI_ENABLE_..._PUBLISH`: optional publication jobs; see each publisher's guide

Set `CI_PYTHON_VERSION` to the project's chosen Python major and minor version. CI uses that same version for tests, quality checks, and builds. Keep `requires-python` in `pyproject.toml` consistent with that choice; the example is restricted to Python 3.14.

## Check settings before pushing

Run these commands locally:

```sh
make ci-log-config
make ci-validate-config
make qa
```

`ci-log-config` prints the active settings. It uses `uv` when the system `python3` is older than 3.11 or unavailable. `ci-validate-config` uses `python3` (3.11 or newer) to report missing or inconsistent options. `qa` runs the configured checks and tests.

## Dependencies and generated changes

`make install-dev` installs the `dev` dependency group, which includes test and code-quality tools. Optional tools are kept in separate groups: `build` for PyInstaller, `typing` for `ty`, `docs` for `pdoc`, and `graphics` for app icons.

If you change dependencies, update `uv.lock` and commit it. The CI workflow uses the lock file so it installs the versions selected by the project.

Release notes are published with each release and are not written back to the source branch. API documentation is included in a separate generated-files pull request only when `CI_ENABLE_RELEASE_DOCS=1`; configure the repository's Actions pull-request permission or `RELEASE_AUTOMATION_TOKEN` for that optional feature.
