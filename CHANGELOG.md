# Changelog

## [Unreleased]

## [0.6.0] - 2026-12-29

- Read the URL of the repo that triggered the pipeline from `CUSTOM_CIRCLE_REPOSITORY_URL` when it is set,
  for pipelines where CircleCI leaves `CIRCLE_REPOSITORY_URL` empty, e.g. one from a Codeberg repo of a standalone
  organization
- Validate the SSH identity against the host of the repo URL, e.g. `codeberg.org`, instead of GitHub only
- List only the names of env vars in debug mode, so their values, secrets included, stay out of the log
- Log whether `CHECKOUT_KEY`, `SSH_PRIVATE_KEY_B64` and `GITHUB_TOKEN` are set instead of printing their values
- Update shell-gr to 0.10.0, which:
  - adds Codeberg host keys to `known_hosts`
  - fails the SSH validation only when `ssh` itself fails, and reports its real exit code
  - keeps the GitHub token out of the printed repo URL

[Unreleased]: https://github.com/rynkowsg/checkout-orb/compare/v0.6.0..main
[0.6.0]: https://github.com/rynkowsg/checkout-orb/compare/v0.5.1..v0.6.0
