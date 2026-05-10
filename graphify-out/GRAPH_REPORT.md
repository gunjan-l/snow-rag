# Graph Report - .  (2026-05-10)

## Corpus Check
- Corpus is ~4,255 words - fits in a single context window. You may not need a graph.

## Summary
- 57 nodes · 69 edges · 7 communities detected
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.65)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Azure Agent Setup|Azure Agent Setup]]
- [[_COMMUNITY_Notebook Ingestion|Notebook Ingestion]]
- [[_COMMUNITY_Retrievers|Retrievers]]
- [[_COMMUNITY_Intent Routing|Intent Routing]]
- [[_COMMUNITY_Gemini Implementation|Gemini Implementation]]
- [[_COMMUNITY_OpenAI Implementation|OpenAI Implementation]]
- [[_COMMUNITY_Streamlit Gemini|Streamlit Gemini]]

## God Nodes (most connected - your core abstractions)
1. `ingest_notebooks()` - 6 edges
2. `AzureSearchRetriever` - 5 edges
3. `setup_vector_db()` - 5 edges
4. `QueryIntent` - 5 edges
5. `AzureNotebookRetriever` - 5 edges
6. `AzureSearchRetriever` - 4 edges
7. `start_chat_agent()` - 4 edges
8. `get_search_client()` - 3 edges
9. `create_search_index()` - 3 edges
10. `make_safe_id()` - 3 edges

## Surprising Connections (you probably didn't know these)
- `AzureSearchRetriever` --uses--> `QueryIntent`  [INFERRED]
  D:\glunkad\homespace\snow-rag\app.py → D:\glunkad\homespace\snow-rag\rag\intent.py
- `AzureSearchRetriever` --uses--> `AzureNotebookRetriever`  [INFERRED]
  D:\glunkad\homespace\snow-rag\app.py → D:\glunkad\homespace\snow-rag\retrievers\notebook_retriever.py
- `llm_intent_classifier()` --calls--> `QueryIntent`  [INFERRED]
  D:\glunkad\homespace\snow-rag\rag\intent_router.py → D:\glunkad\homespace\snow-rag\rag\intent.py

## Communities

### Community 0 - "Azure Agent Setup"
Cohesion: 0.33
Nodes (8): create_search_index(), get_index_client(), get_search_client(), INGEST MODE: Reads CSV, chunks it (1 row = 1 chunk), and uploads to Azure AI Sea, CHAT MODE: RAG Pipeline using Azure OpenAI and Azure AI Search., setup_vector_db(), start_chat_agent(), str

### Community 1 - "Notebook Ingestion"
Cohesion: 0.39
Nodes (8): classify_operation(), create_notebook_index(), get_index_client(), get_search_client(), ingest_notebooks(), make_safe_id(), parse_notebook_metadata(), Azure Search document keys may only contain     letters, digits, underscore, da

### Community 2 - "Retrievers"
Cohesion: 0.25
Nodes (5): AzureSearchRetriever, AzureSearchRetriever, BaseRetriever, AzureNotebookRetriever, Retrieves relevant engineering notebook cells from Azure AI Search

### Community 4 - "Intent Routing"
Cohesion: 0.43
Nodes (5): Enum, QueryIntent, detect_intent(), llm_intent_classifier(), rule_based_intent()

### Community 5 - "Gemini Implementation"
Cohesion: 0.4
Nodes (4): INGEST MODE: Reads CSV, chunks it (1 row = 1 chunk), and uploads to Pinecone., CHAT MODE: RAG Pipeline using Gemini Pro and Pinecone., setup_vector_db(), start_chat_agent()

### Community 6 - "OpenAI Implementation"
Cohesion: 0.4
Nodes (4): INGEST MODE: Reads CSV, chunks it (1 row = 1 chunk), and uploads to Pinecone., CHAT MODE: RAG Pipeline using Gemini Pro and Pinecone., setup_vector_db(), start_chat_agent()

### Community 7 - "Streamlit Gemini"
Cohesion: 0.5
Nodes (2): load_embeddings(), load_vectorstore()

## Knowledge Gaps
- **8 isolated node(s):** `INGEST MODE: Reads CSV, chunks it (1 row = 1 chunk), and uploads to Azure AI Sea`, `CHAT MODE: RAG Pipeline using Azure OpenAI and Azure AI Search.`, `Azure Search document keys may only contain     letters, digits, underscore, da`, `INGEST MODE: Reads CSV, chunks it (1 row = 1 chunk), and uploads to Pinecone.`, `CHAT MODE: RAG Pipeline using Gemini Pro and Pinecone.` (+3 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **Thin community `Streamlit Gemini`** (5 nodes): `st_snow_gemini.py`, `load_embeddings()`, `load_incidents()`, `load_llm()`, `load_vectorstore()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `AzureSearchRetriever` connect `Retrievers` to `App Initialization`, `Intent Routing`?**
  _High betweenness centrality (0.180) - this node is a cross-community bridge._
- **Why does `QueryIntent` connect `Intent Routing` to `Azure Agent Setup`, `Retrievers`?**
  _High betweenness centrality (0.137) - this node is a cross-community bridge._
- **Why does `AzureSearchRetriever` connect `Retrievers` to `Azure Agent Setup`?**
  _High betweenness centrality (0.080) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `AzureSearchRetriever` (e.g. with `QueryIntent` and `AzureNotebookRetriever`) actually correct?**
  _`AzureSearchRetriever` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Are the 2 inferred relationships involving `QueryIntent` (e.g. with `AzureSearchRetriever` and `llm_intent_classifier()`) actually correct?**
  _`QueryIntent` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `INGEST MODE: Reads CSV, chunks it (1 row = 1 chunk), and uploads to Azure AI Sea`, `CHAT MODE: RAG Pipeline using Azure OpenAI and Azure AI Search.`, `Azure Search document keys may only contain     letters, digits, underscore, da` to the rest of the system?**
  _8 weakly-connected nodes found - possible documentation gaps or missing edges._