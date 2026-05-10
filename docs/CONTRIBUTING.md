# Contributing Guide

## Development Environment

### Prerequisites

- Python 3.10+
- Azure OpenAI account with embeddings and LLM deployments
- Azure AI Search account

### Setup

```bash
# Clone repository
git clone <repo-url>
cd snow-rag

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your Azure credentials
```

### Available Commands

| Command | Description |
|---------|-------------|
| `streamlit run app.py` | Run main Streamlit app |
| `python azure_agent.py` | Run Azure agent (ingest/chat) |
| `python ingest_notebooks.py` | Ingest Jupyter notebooks |
| `python other_implementations/agent_openai.py` | Run Pinecone-based OpenAI agent |
| `python other_implementations/agent_gemini.py` | Run Pinecone-based Gemini agent |

## Testing

Run the application and verify:
1. CSV files load correctly
2. Azure connections succeed
3. Queries return relevant results

## Code Style

- Follow PEP 8 guidelines
- Use type hints where possible
- Add docstrings for public functions

## Pull Request Checklist

- [ ] Tests pass
- [ ] Code formatted
- [ ] Documentation updated
- [ ] Environment variables documented
