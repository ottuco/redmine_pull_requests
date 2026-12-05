---
paths:
  - "init.rb"
  - "CHANGELOG.md"
---

# Release

1. Bump `version` in `init.rb` and turn *Unreleased* in `CHANGELOG.md` into a section for that version.
2. CI green on `main`.
3. Tag `vX.Y.Z` and push it. The release workflow checks that the tag matches `init.rb`, runs the E2E suite and publishes the archives with the changelog section; a tag with a suffix (`v1.2.0-rc.1`) becomes a pre-release.
