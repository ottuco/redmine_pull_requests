---
paths:
  - "e2e/**"
---

# Tests

- Test through the public entry points: the webhook routes, the REST API and the pages. Fake only GitHub and GitLab, through `e2e/mock-api`; never stub the plugin's own code.
- Tests run one at a time against shared state. A test that changes plugin settings (`setPluginSettings`) restores them in `finally`; pull request numbers come from `uniqueNumber()`.
- A test must fail without the behaviour it checks (assert the exact journal text, status or response, not just a 200).
- Seed data (`e2e/seed.rb`) is idempotent and fictional.
