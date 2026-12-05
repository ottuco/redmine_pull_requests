---
paths:
  - "db/migrate/**"
---

# Migrations

- Never edit or remove a released migration: sites have run it. Add a new numbered one (`NNN_description.rb`, `ActiveRecord::Migration[6.1]`), reversible with `change`.
- New tables and columns of the plugin's own models get removed by uninstalling (`redmine:plugins:migrate VERSION=0`); `e2e/install-test.sh` checks migrating up and down.
