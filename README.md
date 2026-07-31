# GitHub Agentic Workflows with Azure Foundry

This repository uses [GitHub Agentic Workflows (gh-aw)](https://github.com/github/gh-aw) with **Azure Foundry OpenAI** as the AI provider via the Copilot BYOK (Bring Your Own Key) mode.

## Required Secrets & Variables

Set these in your GitHub repository under **Settings > Secrets and variables > Actions**:

### Secrets

| Secret | Description |
|--------|-------------|
| `AZURE_FOUNDRY_BASE_URL` | Your Azure Foundry endpoint URL: `https://aif-adlc-blr.openai.azure.com/openai/v1` |
| `AZURE_FOUNDRY_API_KEY` | Your Azure Foundry API key |

### Model

The workflow uses model **`gpt-5.4`** (deployment name: `gpt-5.4`). Set `COPILOT_PROVIDER_MODEL_ID` to your deployment name if it differs.

### Copilot Token

This workflow does not require a `COPILOT_GITHUB_TOKEN` secret. It uses Azure BYOK for inference and grants `copilot-requests: write` in the workflow permissions, so gh-aw does not need the `COPILOT_GITHUB_TOKEN` secret for this setup.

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

### 3. `network.allowed` in the Workflow

The workflow already allows `aif-adlc-blr.openai.azure.com`. No changes needed unless you switch Azure resources.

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
