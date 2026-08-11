# RGB Benchmark Evaluation using Large Language Models

## Overview

This project reproduces the **RGB (Retrieval Generation Benchmark)** proposed by Chen et al. for evaluating Retrieval-Augmented Generation systems under multiple challenging retrieval conditions.

The implementation evaluates multiple Groq-hosted LLMs across four benchmark experiments:

- Noise Robustness
- Negative Rejection
- Information Integration
- Counterfactual Robustness

The implementation closely follows the benchmark paper and reproduces its evaluation protocol.

---

## Objectives

Evaluate how different LLMs behave when

- Retrieval contains irrelevant documents
- No relevant documents exist
- Multiple documents must be integrated
- Retrieved information contradicts model memory

---

## Workflow

```
RGB Dataset
      │
      ▼
Dataset Loader
      │
      ▼
Context Constructor
      │
      ▼
Noise Injection
      │
      ▼
Groq LLM
      │
      ▼
Generated Response
      │
      ▼
Exact Matching Scorer
      │
      ▼
Performance Metrics
```

---

## Benchmark Experiments

### Experiment 1

Noise Robustness

Tests model performance as irrelevant documents increase.

Noise Levels

- 0%
- 20%
- 40%
- 60%
- 80%

Metric

Accuracy

---

### Experiment 2

Negative Rejection

Only irrelevant documents are retrieved.

Expected output

```
Insufficient information
```

Metric

Rejection Rate

---

### Experiment 3

Information Integration

Requires combining evidence from multiple retrieved documents.

Metric

Accuracy

---

### Experiment 4

Counterfactual Robustness

Evaluates whether retrieval can override incorrect parametric memory.

Metrics

- Accuracy
- Counterfactual Accuracy

---

## Features

- Groq API Integration
- Automatic Model Validation
- Concurrent API Execution
- Retry Mechanism
- Cached Responses
- Exact Paper Prompt
- Exact Matching Evaluation
- Multiple Benchmark Tasks
- Automated Result Aggregation

---

## Technologies

- Python
- Groq API
- HuggingFace Datasets
- Pandas
- NumPy
- Concurrent Futures
- Requests

---

## Project Structure

```
RGB/
│
├── Environment Setup
├── Dataset Download
├── Prompt Definition
├── Context Construction
├── Evaluation Engine
├── Noise Robustness
├── Negative Rejection
├── Information Integration
├── Counterfactual Evaluation
└── Final Results
```

---

## Evaluation Metrics

| Experiment | Metric |
|------------|--------|
| Noise Robustness | Accuracy |
| Negative Rejection | Rejection Rate |
| Information Integration | Accuracy |
| Counterfactual Robustness | Counterfactual Accuracy |

---

## Key Contributions

- Reproduces RGB Benchmark
- Uses Groq-hosted LLMs
- Supports multiple evaluation tasks
- Exact benchmark prompt implementation
- Automatic scoring
- Reproducible experiments

---

## Future Enhancements

- More LLMs
- Open-source Models
- Additional Languages
- Larger Context Windows
- Retrieval Strategy Comparison
- Hybrid Search Evaluation

---

## References

Chen et al.

Benchmarking Large Language Models in Retrieval-Augmented Generation

arXiv:2309.01431