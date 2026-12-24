# witty-terminal.github.io

[![Deploy Organization GitHub Pages](https://github.com/witty-terminal/witty-terminal.github.io/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/witty-terminal/witty-terminal.github.io/actions/workflows/pages.yml)

Official GitHub Pages root portal for **Witty Terminal**, published at [https://witty-terminal.github.io/](https://witty-terminal.github.io/).

## How Deployment Works

All website source code, documentation, and verification scripts live in [`witty-terminal/website`](https://github.com/witty-terminal/website).

[`.github/workflows/pages.yml`](.github/workflows/pages.yml) performs a token-free public checkout of `witty-terminal/website` (`main`), syncs the latest verified runtime benchmarks from [`witty-terminal/benchmarks`](https://github.com/witty-terminal/benchmarks), builds the Astro site, runs `scripts/verify-site.mjs`, and deploys `dist/` via GitHub Actions Pages.

Triggers:
- Push to `main`
- Manual `workflow_dispatch`
- `repository_dispatch` (`website-updated`)
- Hourly `schedule` (`0 * * * *`)
