# Environment Variables

Required variables for Azure OpenAI and Azure AI Search integration.

## Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key | `abcd1234...` |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint | `https://your-resource.openai.azure.com` |
| `AZURE_SEARCH_ENDPOINT` | Azure AI Search endpoint | `https://your-service.search.windows.net` |
| `AZURE_SEARCH_API_KEY` | Azure AI Search API key | `xyz789...` |

## Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `AZURE_SEARCH_INDEX` | Index name for support tickets | `support-agent-v2-azure-embeddings` |
| `AZURE_DEPLOYMENT_EMBEDDINGS` | Embedding model deployment name | `text-embedding-3-small` |
| `AZURE_DEPLOYMENT_LLM` | LLM deployment name | `gpt-4o` |
| `AZURE_API_VERSION` | API version for Azure OpenAI | `2024-02-15-preview` |

## Setting Up `.env`

Create a `.env` file in the project root:

```bash
AZURE_OPENAI_API_KEY=your_api_key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_SEARCH_ENDPOINT=https://your-service.search.windows.net
AZURE_SEARCH_API_KEY=your_search_api_key
```
