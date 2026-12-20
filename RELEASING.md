# Releasing

New versions reach npm through the **Release** workflow (`.github/workflows/release.yml`). It
runs when a GitHub release is published and uses npm **trusted publishing**: npm checks the
workflow's GitHub identity instead of a token, and every version gets a provenance attestation
that links it to its commit and workflow run.

Nobody publishes from a laptop. The package only accepts two-factor or trusted publishing, and
no npm token exists for it.

## Choose the version number

The package follows [semantic versioning](https://semver.org). While it is below 1.0:

- A **breaking change** (anything that can break code using the package) bumps the middle
  number: `0.1.4` to `0.2.0`. Use `minor` below.
- **Everything else** (fixes, new exports, wording) bumps the last number: `0.1.4` to `0.1.5`.
  Use `patch` below.

A version number can never be used twice on npm, even after an unpublish. A mistake means
publishing the next number.

Changes to documentation or CI alone do not need a release.

## Steps

1. Start a branch from an up-to-date `main`:
   ```sh
   git switch main
   git pull
   git switch -c release/0.1.5
   ```
2. Add a section for the new version at the top of `CHANGELOG.md`: what changed, in a few
   lines, and how to upgrade if it is a breaking change.
3. Bump the version. This edits `package.json` and `package-lock.json` only (no commit, no tag):
   ```sh
   npm version patch --no-git-tag-version
   ```
   Use `minor` instead of `patch` for a breaking change.
4. Commit, push and open a pull request into `main`. Merge it once the CI checks
   `test (22)` and `test (24)` pass.
5. Create the release on the merged `main`. The tag is `v` followed by the version in
   `package.json`:
   ```sh
   gh release create v0.1.5 --target main --generate-notes
   ```
6. Watch the **Release** workflow in the Actions tab. When it succeeds, npm may take a few
   minutes to show the new version ("Your package is being processed"). Then check:
   ```sh
   npm view @curiouserlabs/kube-engine version
   ```
   The package page on npmjs.com shows the provenance badge ("Built and signed on GitHub
   Actions").

npm does not check that the tag matches `package.json`; a mismatch only makes the tags
misleading. If you tag the wrong version, see below.

## If something goes wrong

- **The workflow failed before publishing** (install, type checks, tests or build): nothing
  reached npm, so the version is still free. Fix the problem through a pull request, then
  delete the release and its tag and create it again:
  ```sh
  gh release delete v0.1.5 --cleanup-tag --yes
  gh release create v0.1.5 --target main --generate-notes
  ```
- **The publish step failed with a 403 or 404**: trusted publishing did not match. Check that
  the workflow file is still `.github/workflows/release.yml` in `CuriouserLabs/kube-engine`,
  and that the job still has `id-token: write`. A maintainer can list the setting with
  `npm trust list @curiouserlabs/kube-engine`.
- **The version already exists on npm**: bump again (a new patch version) and release that.
- **A published version is broken**: publish a fixed version, then warn people off the bad one
  with `npm deprecate @curiouserlabs/kube-engine@0.1.5 "Broken, use 0.1.6"`. Do not unpublish.

## Do not

- **Add an `NPM_TOKEN` or `NODE_AUTH_TOKEN` secret.** The package disallows tokens, and a token
  makes npm skip trusted publishing.
- **Rename or move `release.yml`** without updating the trusted publisher on npm
  (`npm trust github ...`). The setting names that exact file.
- **Remove the `0.0.0-stage` version.** npm created it as a placeholder when the package was
  first published; removing it can break the package name and its trusted publishing.
- **Run `npm publish` from a laptop.** It only works with the maintainer's two-factor code,
  and the version would have no provenance. Keep it for an emergency the workflow cannot cover.
