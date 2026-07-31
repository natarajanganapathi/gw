---
on:
  schedule: daily

permissions:
  contents: read
  issues: read
  pull-requests: read

model: gpt-4o

engine:
  id: copilot
  env:
    COPILOT_PROVIDER_BASE_URL: ${{ secrets.AZURE_FOUNDRY_BASE_URL }}
    COPILOT_PROVIDER_API_KEY: ${{ secrets.AZURE_FOUNDRY_API_KEY }}
    COPILOT_PROVIDER_TYPE: azure
    COPILOT_PROVIDER_WIRE_API: responses

network:
  allowed:
    - defaults
    - YOUR-RESOURCE.openai.azure.com  # Replace with your Azure Foundry resource domain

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