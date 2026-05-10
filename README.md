# L3 Support RAG Agent

A RAG workflow for L3 support incidents using Azure OpenAI and Azure AI Search. The project ingests resolved support tickets (CSV), indexes them in Azure AI Search, then answers new incidents by retrieving similar past tickets and composing an answer.

**What it uses**
- **LangChain** chains and connectors (Azure OpenAI LLM + embeddings)
- **Azure AI Search** for vector storage and retrieval
- **Streamlit** for web UI
- Simple CSVs as the knowledge base
- `python-dotenv` for environment configuration

**Repository Files**
- `app.py`: Streamlit RAG UI to query the knowledge base and show sources
- `azure_agent.py`: Terminal agent using Azure OpenAI embeddings/LLM + Azure AI Search
- `ingest_notebooks.py`: Ingest Jupyter notebooks into Azure AI Search
- `rag/intent_router.py`: Intent-based routing for queries
- `rag/intent.py`: Query intent definitions
- `retrievers/notebook_retriever.py`: Custom notebook retriever
- `support_tickets.csv`: Resolved tickets used to build the index
- `new_tickets.csv`: Example incoming incidents

**Quick Start**

1. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your Azure credentials
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Ingest support tickets:
```bash
python azure_agent.py
# Choose option 1 to ingest CSV data
```

4. Run the Streamlit app:
```bash
streamlit run app.py
```

**Architecture**

```
User Query → Intent Detection → Route to:
  ├─ Support Ticket Index (Azure AI Search)
  └─ Notebook Index (Azure AI Search)
       ↓
  Retrieve Relevant Docs → RAG Chain → LLM Answer
```

**Components**

| Component | Description |
|-----------|-------------|
| `intent_router` | Classifies queries into intents (access, schema, pipeline, general) |
| `AzureSearchRetriever` | Retrieves tickets from Azure AI Search |
| `AzureNotebookRetriever` | Retrieves notebook cells from Azure AI Search |
| `LLM` | Azure OpenAI GPT-4o for answer generation |

**Files of Interest**
- `support_tickets.csv` — resolved tickets used to build the KB
- `new_tickets.csv` — sample incoming incidents
- `notebooks/` — Jupyter notebooks for engineering reference

**Prerequisites**
- Python 3.10+
- Azure OpenAI account (with text-embedding and LLM deployments)
- Azure AI Search account

**Environment Variables**

| Variable | Required | Description |
|----------|----------|-------------|
| `AZURE_OPENAI_API_KEY` | Yes | Azure OpenAI API key |
| `AZURE_OPENAI_ENDPOINT` | Yes | Azure OpenAI endpoint |
| `AZURE_SEARCH_ENDPOINT` | Yes | Azure AI Search endpoint |
| `AZURE_SEARCH_API_KEY` | Yes | Azure AI Search API key |

See `.env.example` for template.

**Troubleshooting**

- **Index creation fails**: Check `AZURE_SEARCH_API_KEY` and Azure Search quota
- **Embeddings fail**: Verify deployment name matches Azure portal
- **Poor retrieval**: Increase `TOP_K` or re-ingest with better data

**License & Author**
- Internal use. Author: Gunjan Lunkad
