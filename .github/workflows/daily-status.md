---
on:
  schedule: daily

permissions:
  contents: read
  issues: read
  pull-requests: read

model: gpt-5.4

engine:
  id: copilot
  env:
    COPILOT_PROVIDER_BASE_URL: ${{ secrets.AZURE_FOUNDRY_BASE_URL }}
    COPILOT_PROVIDER_API_KEY: ${{ secrets.AZURE_FOUNDRY_API_KEY }}
    COPILOT_PROVIDER_MODEL_ID: gpt-5.4
    COPILOT_PROVIDER_WIRE_MODEL: gpt-5.4
    COPILOT_PROVIDER_WIRE_API: responses
    COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}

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
