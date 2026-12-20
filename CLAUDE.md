# CLAUDE.md

## No GitHub Actions

GitHub Actions is off on every repo in this account (Casey, 2026-12-20, after the account's Actions storage ran out). Don't add files under `.github/workflows`, don't re-enable or dispatch a workflow, and don't wait on or plan around CI checks on a pull request, because none will run. Build and test on Casey's Mac through a Remote Control session, or in the cloud session itself. The GitHub Pages deploy workflow (`deploy.yml`, built the site from `mickey`) was removed, so a push no longer redeploys the Pages site; the site stays as last deployed.
