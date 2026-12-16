# ScholarAgent: An Agentic RAG Framework for Trustworthy Research Assistance

**Author:** Aditi Priya

> **Status:** The design stage (research, architecture and evaluation plan) is complete. The code in `src/` is a skeleton; the working system will be built in the next stage. No results are reported yet.

## Overview
LLMs answer research questions fluently but hallucinate facts and citations. Naive RAG retrieves once and never checks its answer.
**ScholarAgent** is designed as a multi-agent RAG system that plans, retrieves, reasons and **checks each claim against its cited source**.

| Agent | Role |
|---|---|
| Planner | Classifies the question and splits complex ones into sub-questions |
| Retriever | Hybrid BM25 + dense search, RRF fusion, cross-encoder re-ranking |
| Reasoner | Writes the answer with an inline citation for every claim |
| Critic / Verifier | Splits the answer into atomic claims, checks each with NLI, triggers re-retrieval if evidence is weak |

![Architecture](assets/architecture.png)

## Planned data and benchmarks
Open-access AI/ML papers (arXiv / Semantic Scholar) · QASPER · HotpotQA · SciFact · custom research-question set.

## Planned evaluation
Recall@k, MRR, nDCG · RAGAS faithfulness, answer relevance, context precision · citation precision/recall · hallucination rate · latency and cost.
Baselines: LLM-only, naive RAG, advanced (hybrid + re-rank) RAG.

## Planned tech stack
Python · LangGraph · Sentence-Transformers (BGE) · BM25 · FAISS / ChromaDB · cross-encoder re-ranker · DeBERTa NLI · GROBID / PyMuPDF · open-weight LLMs (Ollama / vLLM) · FastAPI · Streamlit

## Repository structure
```
assets/      Architecture diagrams and figures
src/         Code skeleton for the implementation stage
requirements.txt
```

## Status
- [x] Design: literature review, gap analysis, architecture and evaluation design
- [ ] Implementation: ingestion, baselines, agents + verifier loop, benchmarks, web demo

## Key references
- Lewis et al., *Retrieval-augmented generation for knowledge-intensive NLP tasks*, NeurIPS 2020.
- Yao et al., *ReAct*, ICLR 2023 · Asai et al., *Self-RAG*, ICLR 2024 · Es et al., *RAGAS*, EACL 2024.

## Contact

Aditi Priya · [aditipriya@myyahoo.com](mailto:aditipriya@myyahoo.com)
