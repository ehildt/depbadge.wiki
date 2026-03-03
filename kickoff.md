# Kickoff

By design, **depbadge** is platform-agnostic and can run independently of any CI/CD pipeline—anywhere JavaScript is available.

Getting started with Depbadge is straightforward: create a `depbadgerc.yml` file at the root of your project.

Below is a minimal example configuration. In this setup, dependencies defines the source section in your manifest (e.g., package.json). Depbadge will:

- Synchronize only the dependencies explicitly listed under items
- Ignore any manifest dependencies not declared in this list

```yaml
dependencies:
  items:
    - name: chalk
    - name: colord
    - name: js-yaml
    - name: "@iarna/toml"
```

This explicit listing ensures deterministic syncing and prevents unintended dependencies from being processed. Each item in the list accepts all `BadgeStyle` properties as configuration options:

```ts
export type BadgeStyle = {
  color?: string;
  labelColor?: string;
  isError?: boolean;
  namedLogo?: string;
  logoSvg?: string;
  logoColor?: string;
  logoWidth?: number;
  style?: string;
  cacheSeconds?: number;
  link?: string;
};
```

This enables explicit, per-item badge configuration at the item level:

```yaml
dependencies:
  items:
    - name: vue
      labelColor: '#333'
      isError: false
      namedLogo: npm
      logoSvg: ''
      logoWidth: 40
      style: for-the-badge
      cacheSeconds: 3600
      link: https://vuejs.org/
```

The same configuration pattern can be applied to `devDependencies` and `peerDependencies`.

### GitHub Actions

Example setup using GitHub Actions:

```yml
name: DEPBADGE_CI

on:
  push:
    branches:
      - main
      - dev

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  HUSKY: 0

permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    name: Bump Badges
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: true

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 10
          run_install: false

      - name: Setup Node.js (with pnpm cache)
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: pnpm

      - name: Install Dependencies
        run: pnpm install --ignore-scripts --frozen-lockfile

      - name: Run Depbadge
        uses: ehildt/depbadge@v1.0.0-rc.2

      - name: Commit Badge Updates
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add -A
          git diff --cached --quiet && echo "No badge changes detected." || (
            git commit -m "DEPBADGE UPDATE [skip ci]"
            git push origin HEAD:${{ github.ref_name }}
          )
```

### Npm

Add the package and run it:

```sh
npm install @ehildt/depbadge
npx depbadge
```