Use this guide for any package that follows the “merge via pull request → GitHub release → npm publish” workflow. Update it if your tooling or branching strategy changes.

## Prerequisites

- Up-to-date local checkout with access to the `main` branch
- Node/Yarn environment that mirrors CI (currently Node 22)
- Permission to push tags and releases to GitHub and publish to npm
- npm logged in with `npm whoami`

## 1. Prepare a Release Branch

```bash
git checkout -b release/<version>
yarn test
```

## 2. Update Version & Changelog

1. Edit the package manifest(s) to the target version, e.g. `1.0.2`.
2. `(npm / yarn / bun etc) install` to ensure you have latest lockfiles
3. Update `CHANGELOG.md` (or add a section to the README) that summarises the release.
4. Commit the changes:

```bash
git add path/to/package.json CHANGELOG.md
git commit -m "chore: bump version to 1.0.2"
```

## 3. Open a Pull Request

```bash
git push origin release/<version>
```

- Open a PR targeting `main`.
- Include the changelog snippet in the description.
- Wait for CI + reviews.

## 4. Merge into `main`

After approval:

```bash
git checkout main
git pull origin main
git merge --ff-only release/<version>
git push origin main
```

## 5. Tag the Release

```bash
git checkout main
git pull origin main
git tag v1.0.2
git push origin v1.0.2
```

## 6. Publish GitHub Release

1. Go to GitHub → Releases → “Draft new release”.
2. Choose tag `v1.0.2`, target `main`.
3. Title: `v1.0.2`, paste the changelog.
4. Publish the release.

## 7. Publish to npm

```bash
yarn install
yarn build                 # or the project-specific build command
cd path/to/package
npm publish --access public
cd -
```

Ensure the version appears on npm (e.g. https://www.npmjs.com/package/<package-name>).

## 8. Verify & Clean Up

```bash
# optional smoke test in a consumer project
yarn add <package-name>@1.0.2

# delete release branch once merged
git branch -d release/<version>
git push origin --delete release/<version>
```

## Updating an Existing Release

Occasionally you need to ship a patch after `main` already contains a newer version.

1. Create a hotfix branch from the previous tag:

```bash
git checkout -b hotfix/1.0.3 v1.0.2
```

2. Apply fixes, bump version (e.g. `1.0.3`), update changelog, run tests, and commit.
3. Open a PR into `main` just like a normal release.
4. Merge, tag `v1.0.3`, create a GitHub release, and `npm publish`.

> **Tip:** If you only need to test a build in a consumer project before publishing, run `yarn build` (or the relevant build step) then `npm pack` inside the package directory and install the resulting `.tgz` file in the other project. This exactly matches what npm will deliver without relying on `yarn link`.

## Tag commands quick ref

``` bash
# local delete
git tag --delete v1.0.4

# remote delete
git push origin --delete v1.0.4

# update local with remote
git fetch --tags origin
```