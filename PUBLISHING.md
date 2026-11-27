# Publish the SimplePost n8n node

This repository publishes `n8n-nodes-simplepost` from GitHub Actions with npm
provenance, as required for [n8n community node verification](https://docs.n8n.io/connect/create-nodes/deploy-your-node/submit-community-nodes/).

## Set up trusted publishing

The npm package already exists. Add a GitHub Actions trusted publisher for
`simple-post/n8n-nodes-simplepost`, workflow `publish.yml`, with direct publishing
allowed and the environment field blank. The npm package settings and the CLI
manage the same configuration. [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/)

```bash
npm trust github n8n-nodes-simplepost \
  --repo simple-post/n8n-nodes-simplepost --file publish.yml --allow-publish
```

## Release

1. Update `package.json` and the lockfile together with
   `npm version <version> --no-git-tag-version`, review the change, and merge it
   to `main` once **Check n8n node** passes.
2. Tag the merge commit with `v<version>` and push that tag. The workflow
   validates the tag against the package version, runs the tests, and publishes
   through the n8n CLI with provenance.

   ```bash
   git switch main
   git pull --ff-only
   VERSION=$(node -p "require('./package.json').version")
   git tag "v$VERSION"
   git push origin "refs/tags/v$VERSION"
   ```

3. Verify the exact npm version. The scanner should report this repository as
   the source and complete all checks.

   ```bash
   npm view "n8n-nodes-simplepost@$VERSION" version dist.attestations
   npx --yes @n8n/scan-community-package "n8n-nodes-simplepost@$VERSION"
   ```

4. For a release that addresses reviewer feedback, return to the
   [n8n Creator Portal submission](https://creators.n8n.io/nodes/n8n-nodes-simplepost/integration)
   and choose **Resubmit package**.
