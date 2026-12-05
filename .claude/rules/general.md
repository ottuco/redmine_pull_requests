# General

- This repo is public. No company-internal details anywhere (code, tests, docs, commit messages, pull requests): no hostnames, IPs, people's real names, ticket numbers, keys or internal processes. Test data stays fictional (`acme/web`, `octocat`).
- This is a fork. Features go upstream as one pull request per feature, from a branch based on upstream `main` that holds only that feature. Fork-only commits (these agent files, fork release builds) stay on the fork's `main`.
- A change is done when the E2E suite passes on Redmine 5.1, 6.1 and 7.0 and `e2e/install-test.sh` passes; CI runs all of them.
- New settings are off by default, so an upgrade changes nothing until an admin turns them on.
- Keep `README.md` and its translations (`README.es.md`, `README.ja.md`, `README.zh-CN.md`) in step with behaviour and settings, and add a `CHANGELOG.md` entry under *Unreleased*.
- Commit subjects are short imperative sentences without prefixes, like the existing history.
