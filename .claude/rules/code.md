---
paths:
  - "init.rb"
  - "app/**"
  - "lib/**"
  - "config/**"
  - "assets/**"
---

# Plugin code

- Must run on Redmine 5.0 to 7.0 (Rails 6.1 to 8) and Ruby 2.7+. Models inherit from `ApplicationRecord` only when it exists (Redmine 5 has none); keep the version switches such as `serialize ... coder:`.
- Webhooks answer fast: API calls go to `RefreshJob`, never into the request.
- Only issues of active projects with the module enabled that allow the repository are linked or updated (`RedminePullRequests.allowed_issues`).
- Tokens and webhook secrets (`SECRET_SETTINGS`) are never rendered into forms or written to logs.
- Journals the plugin writes are authored by `RedminePullRequests.bot_user`. Text from GitHub or GitLab that goes into a journal is quoted, shortened and has Redmine macros escaped.
- A webhook redelivery must not repeat a side effect: record it once (`PullRequestActivity.claim`, `merge_fixes_applied_at`).
- User-facing text goes in all 8 files in `config/locales/`, with the same `%{placeholders}`.
