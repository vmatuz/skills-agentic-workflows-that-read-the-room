---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com

model-routing: false

engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these sources:
- `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise,
practical updates for readers and include source context when content comes
from the GitHub Blog or GitHub Changelog. Use web fetch to read
https://awesome-copilot.github.com/workflows/ as an additional source.

Commit all changed files, including this agentic workflow markdown and the updated compiled `.lock.yml` file, and push the latest commits to the existing `create-mona-updater` branch.

Open a pull request into `main` if one does not already exist. Use the exact title `Update Mona website updater workflow`.
Do not write directly to `main`; rely on `safe-outputs` with `create-pull-request`.