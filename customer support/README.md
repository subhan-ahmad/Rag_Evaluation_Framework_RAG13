# RAGBench: Combinatorial Retrieval-Augmented Generation Evaluation Framework

## Overview

This project implements an end-to-end Retrieval-Augmented Generation (RAG) evaluation framework inspired by the **RAGBench** methodology. It systematically evaluates multiple RAG architectures by combining different chunking, embedding, and vector search strategies, and measures their performance using the **TRACe evaluation protocol**.

The framework performs exhaustive architecture exploration, identifies the best-performing pipeline, and produces production-ready recommendations.

---

## Features

- End-to-End RAG Pipeline
- Multiple Chunking Strategies
- Multiple Embedding Models
- Multiple Vector Search Techniques
- Exhaustive Grid Search (27 combinations)
- Paper-aligned TRACe Evaluation
- Hallucination Detection
- Performance Dashboard
- Automatic Architecture Recommendation
- Production-ready Indexing Pipeline

---

## Architecture

```
                Documents
                     │
                     ▼
            Document Processing
                     │
      ┌──────────────┼──────────────┐
      │              │              │
      ▼              ▼              ▼
 Fixed Chunk     Parent-Child   Semantic Chunk
      │              │              │
      └──────────────┼──────────────┘
                     ▼
            Embedding Generation
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
 MiniLM        BGE Embeddings   E5 Embeddings
                     │
                     ▼
            Vector Database
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
 Similarity       MMR          Hybrid Search
                     │
                     ▼
                Retrieved Context
                     │
                     ▼
                Groq LLM Generator
                     │
                     ▼
                Generated Answer
                     │
                     ▼
             TRACe Judge Evaluation
                     │
                     ▼
            Dashboard & Analytics
```

---

## Pipeline

### Phase 1

Environment initialization

- Install dependencies
- Load embedding models
- Configure Groq API
- Initialize datasets

---

### Phase 2

Combinatorial Engine

Evaluates every combination of

- Chunking
- Embedding
- Vector Search

Total combinations:

```
3 × 3 × 3 = 27
```

---

### Phase 3

TRACe Evaluation

Each generated answer is evaluated for

- Context Relevance
- Context Utilization
- Completeness
- Adherence (Hallucination Detection)

---

### Phase 4

Grid Search

Runs every architecture against the benchmark dataset.

---

### Phase 5

Analytics Dashboard

Produces

- Architecture comparison
- TRACe score visualization
- Component ranking
- Best configuration

---

### Phase 6

Architecture Recommendation

Computes

- Best chunking strategy
- Best embedding model
- Best retrieval algorithm
- Production recommendation

---

### Phase 7

Production Pipeline

Freezes the winning architecture and creates a production-ready vector index.

---

## Technologies

- Python
- LangChain
- FAISS
- Sentence Transformers
- HuggingFace Datasets
- Groq API
- Pandas
- NumPy
- Matplotlib

---

## Evaluation Metrics

The framework evaluates every RAG architecture using the TRACe metrics.

| Metric | Description |
|---------|-------------|
| Context Relevance | Retrieved context matches the query |
| Context Utilization | Generated answer uses retrieved context |
| Completeness | Required information is covered |
| Adherence | Measures hallucination-free responses |

---

## Project Structure

```
RAGBench/
│
├── Environment Setup
├── Combinatorial Engine
├── TRACe Judge
├── Grid Search
├── Dashboard
├── Recommendation Engine
└── Production Indexing
```

---

## Highlights

- 27 Architecture Variations
- Automatic Best Architecture Discovery
- Production-ready RAG Pipeline
- Paper-aligned TRACe Evaluation
- Hallucination Detection
- Comparative Analytics Dashboard

---

## Future Improvements

- Hybrid Retrieval
- Cross Encoder Re-ranking
- BM25 Integration
- Multi-vector Retrieval
- Reranker Evaluation
- Distributed Vector Database
- Agentic RAG
- Multimodal RAG

---

## References

- RAGBench Paper
- LangChain
- FAISS
- HuggingFace
- Groq