# Pull Requests for Redmine

A Redmine plugin (id and folder `redmine_pull_requests`) that links GitHub pull requests and GitLab merge requests to issues. Users and admins read `README.md` (also in Spanish, Japanese and Simplified Chinese); this file is for people and coding agents changing the code.

## Layout

- `init.rb`: registration, version, settings defaults, permissions, patches.
- `lib/redmine_pull_requests/`: the logic. `github_client.rb` / `gitlab_client.rb` read the APIs and turn webhook payloads into a `WebhookEvent` and an `Activity`; `webhook_processor.rb` links issues and applies fixing keywords; `issue_updater.rb` writes history notes and status changes; `refresh_job.rb` reloads details in the background; `reference_parser.rb` finds `#123` references.
- `app/`: controllers (webhooks, the issue panel, project settings), models (`PullRequest`, `IssuePullRequest`, `PullRequestProjectSetting`, `PullRequestActivity`), views. `db/migrate/`: schema. `config/locales/`: 8 languages.
- `e2e/`: Playwright tests against Redmine in Docker plus a mock GitHub/GitLab API (`e2e/mock-api/server.mjs`); `e2e/seed.rb` creates the test users and projects.

## Commands

All in Docker against stock Redmine images (see `CONTRIBUTING.md`).

- `cd e2e && npm ci && npx playwright install chromium` once, then `npm test` (Redmine 7.0) or `REDMINE_IMAGE=redmine:5.1 npm test` (and `6.1`).
- With a running stack: `E2E_SKIP_STACK=1 npx playwright test <file>`. The stack runs in production mode, so after a Ruby change recreate Redmine (`docker compose up -d --wait --force-recreate redmine`) and run the seed again (see `stack:up` in `e2e/package.json`).
- `e2e/install-test.sh 6.1`: installs a release archive of HEAD into a fresh container, migrates and uninstalls.
- `npm run stack:down` removes the containers.

## Rules

The rules live in `.claude/rules/`, one file per topic. A file's `paths` frontmatter lists the files it applies to; a file without `paths` applies everywhere. Read the matching rule files before changing code.
