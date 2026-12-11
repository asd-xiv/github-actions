# github-actions

Composite GitHub Actions to detect secrets, set up node_modules and release with
semantic-release, each as one step of a job your workflow owns.

## Quick start

```yaml
permissions:
  contents: read

jobs:
  detect-secrets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: asd-xiv/github-actions/detect-secrets@v1

  release:
    needs: [detect-secrets]
    runs-on: ubuntu-latest
    permissions:
      contents: write
      issues: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: asd-xiv/github-actions/setup-node-modules@v1
      - uses: asd-xiv/github-actions/semantic-release@v1
```

`@v1` moves to each new `1.x` release. Pin a full version, eg. `@v1.0.0`, to
decide when to update.

## Actions

### `detect-secrets`

Scan every commit of the checkout for secrets, with gitleaks. Needs a checkout
with the full history.

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
- uses: asd-xiv/github-actions/detect-secrets@v1
```

### `setup-node-modules`

Set up Node.js from `package.json`, and restore `node_modules` from the cache.
On a miss, install them and cache them. Needs a checkout first.

```yaml
- uses: asd-xiv/github-actions/setup-node-modules@v1
  with:
    # The node_modules folders to cache, one per line, eg. one per workspace.
    # Default: node_modules
    path: |
      node_modules
      libs/*/node_modules
```

- The Node.js version comes from `volta.node`, `devEngines.runtime` or
  `engines.node` in `package.json`, in this order
- The cache key is the runner's OS and CPU, the Node.js version, and the hash of
  `package-lock.json`

### `semantic-release`

Run semantic-release, and credit people for the release commit in place of
semantic-release's "semantic-release-bot". Needs `node_modules` with
semantic-release, and a checkout with the full history and a token that can
push.

```yaml
- id: release-token
  uses: actions/create-github-app-token@v3
  with:
    client-id: ${{ vars.RELEASE_APP_CLIENT_ID }}
    private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}

- uses: asd-xiv/github-actions/semantic-release@v1
  with:
    # The token for the GitHub API, to create the GitHub release and comment on
    # the issues and pull requests it closes. Default: github.token
    github-token: ${{ steps.release-token.outputs.token }}
    # The release command and its arguments, split on spaces. Put a command with
    # quotes, pipes or globs in a script, and pass its path.
    # Default: npx semantic-release
    command: npx multi-semantic-release
```

- The release commit's author is the person who wrote the last pushed commit, or
  started a manual run
- The committer is the person who pushed, or started the manual run
- When a ruleset blocks `github.token` from pushing to the branch, add a GitHub
  App to the ruleset's bypass list, and pass the App's token as `github-token`
- To publish to npm without a token, give the job `id-token: write`

## License

Apache-2.0
