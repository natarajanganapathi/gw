# GitHub Agentic Workflows with Azure Foundry

This repository uses [GitHub Agentic Workflows (gh-aw)](https://github.com/github/gh-aw) with **Azure Foundry OpenAI** as the AI provider via the Copilot BYOK (Bring Your Own Key) mode.

## Required Secrets & Variables

Set these in your GitHub repository under **Settings > Secrets and variables > Actions**:

### Secrets

| Secret | Description |
|--------|-------------|
| `AZURE_FOUNDRY_BASE_URL` | Your Azure Foundry endpoint URL (e.g. `https://YOUR-RESOURCE.openai.azure.com/openai/v1`) |
| `AZURE_FOUNDRY_API_KEY` | Your Azure Foundry API key |
| `COPILOT_GITHUB_TOKEN` | GitHub token with `copilot-requests: write` permission (optional if using BYOK) |

### Variables

| Variable | Description |
|----------|-------------|
| `GH_AW_DEFAULT_MAX_AI_CREDITS` | Max AI credits per run (default: `1000`) |

## Step-by-Step: Get Azure Foundry Values

### 1. Get Azure Foundry Base URL & API Key

1. Go to [Azure AI Foundry Portal](https://ai.azure.com)
2. Navigate to your project
3. Go to **Model deployments** and select a deployment
4. Click **View code** and copy the **Endpoint** URL (format: `https://YOUR-RESOURCE.openai.azure.com/openai/v1`)
5. In the same section, copy the **API Key** (or generate one in **Keys** under the Azure OpenAI resource)
6. Get the domain from the URL (e.g. `YOUR-RESOURCE.openai.azure.com`)

### 2. Set GitHub Secrets

```bash
gh secret set AZURE_FOUNDRY_BASE_URL --body "https://YOUR-RESOURCE.openai.azure.com/openai/v1"
gh secret set AZURE_FOUNDRY_API_KEY --body "your-api-key-here"
```

### 3. Update `network.allowed` in the Workflow

In `.github/workflows/daily-status.md`, replace `YOUR-RESOURCE.openai.azure.com` with your actual Azure Foundry domain:

```yaml
network:
  allowed:
    - defaults
    - YOUR-RESOURCE.openai.azure.com
```

Then recompile:

```bash
gh aw compile daily-status --approve
```

### 4. Run the Workflow

```bash
gh aw run daily-status
```

## Troubleshooting

### "Authentication failed with provider" (HTTP 401)

**Cause:** `AZURE_FOUNDRY_API_KEY` is missing or incorrect.

**Fix:** Verify the key in GitHub Secrets matches the key in Azure AI Foundry.

### "Lock File Out of Sync"

**Cause:** The `.md` file was edited without recompiling.

**Fix:**
```bash
gh aw compile --all --approve
git add .github/workflows/*.lock.yml
git commit -m "Recompile workflows"
git push
```
