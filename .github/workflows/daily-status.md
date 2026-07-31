---
on:
  schedule: daily

permissions:
  contents: read
  issues: read
  pull-requests: read

model: openai/gpt-5.4

env:
  OPENAI_BASE_URL: ${{ vars.AZURE_FOUNDRY_BASE_URL }}

engine:
  id: opencode

models:
  allowed:
    - gpt-5.4

network:
  allowed:
    - defaults
    - aif-adlc-blr.openai.azure.com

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
