---
name: update-github-info
description: Refresh GitHub Info with practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info site current with practical developer guidance grounded in official GitHub updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  edit: true
  web-fetch: {}
  bash: false
  cli-proxy: false
network:
  allowed:
    - github.blog
    - github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch
both `https://github.blog/latest/` and `https://github.blog/changelog/` with the
web-fetch tool. Use their recent items to identify updates that offer practical
value to GitHub developers and fit the site's editorial themes.

Keep summaries short and useful. Preserve the existing page's structure and
include a direct source link for every update based on the Blog or Changelog.
Do not duplicate existing content, speculate beyond the sources, or edit any
file other than `site/content/github-info.md`.

If either source or either required repository file is unavailable, do not
guess; report the task as incomplete. If there are no relevant, novel updates,
use `noop` with a brief reason. When a meaningful update is warranted, edit the
page and use the configured `create-pull-request` safe output to open one pull
request for Mona to review. Never write directly to the repository's main
branch or use another path to create the pull request.
