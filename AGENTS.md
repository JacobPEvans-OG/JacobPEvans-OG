# Profile repository guide

This is the GitHub profile repository of the personal account. GitHub shows `README.md`
at the top of that profile because the repository has the same name as the account.

## Repository structure

- `README.md`: the profile page
- `software-factory.svg`: the loop in the section "The software factory"
- `renovate.json`: dependency update config
- `.markdownlint-cli2.yaml`: Markdown lint rules
- `.readme-validator.yaml`: sections the README must contain
- `.github/workflows/ci-gate.yml`: Markdown lint, file size, and section checks on pull requests

## Colors

A color has one meaning, on tiles and in the loop:

- Amber (`tiles/people`): people. Sections "What I do" and "About me".
- Coral (`tiles/ai`): AI. Sections "Selected work" and "The software factory".
- Reef green (`tiles/platform`): platform and automation. Sections "The stack" and "Toolbox".

Every section has one color, never two. On every card the tile and the title are one link.

## Editing the profile

- Change `README.md` through a pull request. The CI gate requires the `### About me` section.
- The tiles and buttons come from the `tiles` folder of
  [JacobPEvans/JacobPEvans.github.io](https://github.com/JacobPEvans/JacobPEvans.github.io/tree/main/tiles).
- The map image comes from [JacobPEvans/repo-graph](https://github.com/JacobPEvans/repo-graph), which redraws it daily.
- The organization page is a separate file: `profile/README.md` in
  [JacobPEvans/.github](https://github.com/JacobPEvans/.github).
