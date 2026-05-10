# Runbook

## Deployment

### Production Deployment

```bash
# Build Docker image
docker build -t snow-rag:latest .

# Push to registry
docker push snow-rag:latest

# Deploy (example for Kubernetes)
kubectl apply -f k8s/deployment.yaml
```

### Streamlit Deployment

```bash
streamlit run app.py --server.port 8501 --server.address 0.0.0.0
```

## Health Checks

### Endpoints

| Endpoint | Method | Status |
|----------|--------|--------|
| `/health` | GET | 200 OK (placeholder) |

### Verify Services

1. **Azure OpenAI**: Check API key and endpoint
2. **Azure AI Search**: Verify index exists and is accessible
3. **Streamlit**: Confirm UI loads on port 8501

## Common Issues

### Index Creation Fails

**Symptoms**: Error creating Azure Search index

**Fix**:
1. Check `AZURE_SEARCH_ENDPOINT` and `AZURE_SEARCH_API_KEY`
2. Verify index doesn't already exist
3. Re-run ingestion: `python azure_agent.py` → Option 1

### Embeddings Call Fails

**Symptoms**: `401 Unauthorized` or `404 Not Found`

**Fix**:
1. Verify `AZURE_OPENAI_API_KEY` is correct
2. Check `AZURE_OPENAI_ENDPOINT` points to correct region
3. Confirm deployment name matches Azure portal

### Retrieval Returns Poor Results

**Symptoms**: Low relevance scores, irrelevant tickets

**Fix**:
1. Increase `TOP_K` in `app.py` (default: 3)
2. Re-ingest with updated embeddings model
3. Check CSV data quality

## Rollback

```bash
# Rollback Docker deployment
kubectl rollout undo deployment/snow-rag

# Revert to previous index version
# 1. Export current index
az search index export ...

# 2. Restore from backup
az search index import ...
```

## Monitoring

### Logs

```bash
# Streamlit logs
streamlit run app.py 2>&1 | tee app.log

# Azure SDK logs (verbose)
export AZURE_LOG_LEVEL=INFO
```

### Metrics

Monitor:
- Query latency
- Token usage (Azure OpenAI)
- Search query count (Azure AI Search)

## Escalation

| Severity | Response Time | Action |
|----------|---------------|--------|
| P1: Complete outage | 15 min | Check Azure status, validate credentials |
| P2: Degraded performance | 1 hour | Review logs, check rate limits |
| P3: Incorrect results | 24 hours | Review index, re-ingest data |
