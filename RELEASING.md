# Releasing

How the TypeScript package (`@vunly/sdk`) and the Python package (`vunly`) are built and, when a maintainer decides, published
to npm and PyPI. The other SDKs in this repository are installed from the repository and have no registry release here.

The workflow is `.github/workflows/release.yml`. It publishes with **trusted publishing** (OIDC): no npm token and no PyPI token
exist in this repository, in its settings or in the workflow.

## The rule

**The files that are published are the files that were built and checked.** The `build` job builds once, checks, prints the
sha256 of every file and uploads them as an artifact. The publish jobs download that artifact, check it against `SHA256SUMS` and
upload those files. Nothing is rebuilt in between.

## One version, two packages

`typescript/package.json`, `typescript/src/version.ts`, `python/pyproject.toml` and `python/src/vunly/_version.py` carry the same
version (the workflow stops if the two manifests differ). Before 1.0 a minor version may contain a breaking change; each one is
listed under "Breaking" in the CHANGELOG of the package. A version that has been published cannot be replaced: a fix is a new
version.

## Dry run (default, no secret)

A pull request that touches `typescript/`, `python/` or the workflow runs the `build` job. So does **Actions, Release, Run
workflow** with mode `dry-run`. The job:

1. checks that both manifests carry the same version;
2. type-checks, tests and packs the TypeScript package (`node scripts/pack-public.mjs`);
3. builds the Python wheel and source distribution (`SOURCE_DATE_EPOCH` set to the commit time), runs `twine check` and the tests;
4. runs `npm publish --dry-run` on the tarball, with no credential;
5. prints `SHA256SUMS` in the run summary and uploads the three files and `SHA256SUMS` as the artifact `release-files`.

It has no environment and no `id-token` permission, so it cannot publish.

## Publishing

Needs, once: the registry accounts and trusted publishers below, and the `release` environment. Then, for each release:

1. Merge the version change and the CHANGELOG entry (dated, no "Unreleased" heading) to `main`.
2. Run the workflow on `main` with mode `dry-run`. Read the summary: version, sha256 of each file, every step green.
3. The release approver writes the decision naming the version and the sha256 values of the run.
4. Run the workflow on `main` with mode `publish` and `confirm` set to exactly `publish <version>` (for example `publish 0.2.0`).
   Any other text, any other branch or any other repository skips both publish jobs.
5. The `release` environment asks a required reviewer to approve `publish-npm`, then `publish-pypi` (npm first; PyPI runs only if
   npm succeeded). The reviewer compares the sha256 values in the run with the decision, then approves.
6. Check from outside, in a clean directory: `npm view @vunly/sdk@<version> dist.integrity`, the provenance badge on the npm page,
   `pip install vunly==<version>` in a new virtual environment, and that the PyPI page shows the attestation. A prerelease version
   (one with a hyphen) is published under the npm tag `next`.

## One-time setup

**GitHub.** Settings, Environments, `release`: required reviewers (at least one person other than the one who starts the run;
"Prevent self-review" on), deployment branches limited to `main`, no secrets. Branch protection on `main`.
**If the only reviewer on `release` is the repository administrator who starts the run, the approval is a self-approval**: GitHub lets an administrator approve their own deployment on a repository where "Prevent self-review" cannot be satisfied by anyone else. It is then a deliberate confirmation step, not a second pair of eyes (the same caveat as the Stripe matrix environment); a second reviewer account removes it.

**npm.** The organization (scope `@vunly`) with two owners and two-factor authentication required. The package `@vunly/sdk` must
exist before a trusted publisher can be attached to it: on the package's Settings page, Trusted Publisher, GitHub Actions:
owner and repository of this repository, workflow filename `release.yml`, environment `release`. Then set the package to require
two-factor authentication and disallow tokens.

**PyPI.** Account with two-factor authentication. The first upload can use a pending publisher (Your account, Publishing, add a
pending publisher): project name `vunly`, owner and repository of this repository, workflow filename `release.yml`, environment
`release`. A pending publisher creates the project on the first successful run.

## If something goes wrong

- A publish job failed before upload: fix and run again; nothing was published.
- npm published and PyPI did not: use **Re-run failed jobs** on the same run. It re-runs `publish-pypi` with the artifact of
  that run (kept 30 days), after a reviewer approves again. Do not start a new run: its npm job would fail on the version that
  already exists.
- A bad version: do not remove it. npm: `npm deprecate @vunly/sdk@<version> "<what is wrong and which version to use>"`. PyPI:
  yank the release on its page. Then publish a fixed version.
- A leaked credential: none is stored here. If a maintainer's registry account is compromised, rotate its password and
  two-factor devices, review the registry's access and publish history, and report it as described in `SECURITY.md`.
