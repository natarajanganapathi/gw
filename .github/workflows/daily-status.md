---
on:
  schedule: daily

permissions:
  contents: read
  issues: read
  pull-requests: read

model: claude-sonnet-4.5

engine:
  id: copilot

models:
  allowed:
    - claude-sonnet-4.5

network:
  allowed:
    - defaults

safe-outputs:
  create-issue:
    title-prefix: "[status] "
    labels: [report]
    close-older-issues: true
---

# Daily Repository Status

Analyze the repository and create a concise daily status report covering:
- Open issues and their priority
- Recent PR activity
- Upcoming work items
