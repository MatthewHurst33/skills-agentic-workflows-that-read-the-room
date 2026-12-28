---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
intent: Keep Mona's GitHub Info website current with concise, practical guidance from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
permissions:
  contents: read
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - "site/content/github-info.md"
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
model: gpt-6-luna
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use web-fetch to read these sources:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise, practical guidance for developers.
Include source context whenever a change comes from the GitHub Blog, GitHub Changelog,
or Awesome Copilot workflows.

Open a pull request for Mona to review. Use a pull request title that mentions Mona or GitHub Info.
Do not write directly to `main`; rely on `safe-outputs` with `create-pull-request`.
