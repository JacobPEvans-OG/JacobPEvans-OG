# Profile repository guide

This is the GitHub profile repository for
[@JacobPEvans-OG](https://github.com/JacobPEvans-OG). GitHub shows `README.md`
at the top of that profile because the repository has the same name as the account.

## Repository structure

- `README.md`: the profile page
- `renovate.json`: dependency update config
- `.markdownlint-cli2.yaml`: Markdown lint rules
- `.readme-validator.yaml`: sections the README must contain
- `.github/workflows/ci-gate.yml`: Markdown lint, file size, and section checks on pull requests

## Editing the profile

- Change `README.md` through a pull request. The CI gate requires the `### About Me` section.
- The map image comes from [JacobPEvans/repo-graph](https://github.com/JacobPEvans/repo-graph), which redraws it daily.
- The organization page is a separate file: `profile/README.md` in
  [JacobPEvans/.github](https://github.com/JacobPEvans/.github).
