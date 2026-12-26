# Contributing

Thank you for helping. By taking part you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Workflow
1. Open or pick an issue before starting work.
2. Fork the repository and branch from `main`.
3. Commit, push and open a pull request (PR).

## Branch naming
Format: `type/issue-number-short-description`, in lowercase with hyphens.

| Type | Use | Example |
|---|---|---|
| `feat` | New feature | `feat/12-arrival-estimate` |
| `fix` | Bug fix | `fix/27-map-crash` |
| `docs` | Documentation | `docs/8-api-guide` |
| `refactor` | Restructuring, same behaviour | `refactor/31-route-service` |
| `test` | Tests | `test/19-location-endpoint` |
| `chore` | Maintenance | `chore/5-update-deps` |

## Conventional Commits
Format: `type(scope): description`

    feat(api): add shuttle location endpoint
    fix(mobile): stop map crashing when offline
    docs: explain local setup

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `build`, `ci`, `chore`.
Mark a breaking change with `!` (`feat(api)!: rename route fields`) or a `BREAKING CHANGE:` footer.

## Pull request criteria
A PR is merged when it:
- [ ] links its issue (`Closes #12`)
- [ ] does one thing and is reasonably small
- [ ] follows the branch and commit rules
- [ ] includes tests for changed behaviour, and all checks pass
- [ ] updates documentation where needed
- [ ] contains no secrets or personal data
- [ ] has approval from at least one maintainer who is not the author

## Licensing of contributions
Contributions are released under AGPL-3.0. If the project later offers commercial licences, it will first ask contributors to sign a Contributor License Agreement (CLA).
