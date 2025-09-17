# **MyPDFBuddy (AI Layer)** — Streaming RAG Chat for PDFs  
_Grounded answers • Page citations • Table extraction • Optional OCR_

[![LLM](https://img.shields.io/badge/LLM-GPT--4%20class-412991?logo=openai&logoColor=white)](#)
[![RAG](https://img.shields.io/badge/Retrieval-Hybrid%20RAG-8A2BE2)](#)
[![Streaming](https://img.shields.io/badge/UX-Token%20Streaming-10b981)](#)
[![Privacy](https://img.shields.io/badge/Privacy-PII%20redaction%20%7C%20Ephemeral-0ea5e9)](#)
[![License](https://img.shields.io/badge/License-MIT%20or%20Private-999999)](#)

> 📄 **Goal:** Turn long PDFs into **fast, citation-first conversations**. Every answer is grounded in retrieved pages, streams as it’s generated, and can extract tables or numbers without hallucinating.

---

## 📌 Table of Contents
1. [What This Provides](#-what-this-provides)  
2. [Architecture](#-architecture)  
3. [Data & Indexing](#-data--indexing)  
4. [Tools & Output Contracts](#-tools--output-contracts)  
5. [Prompting Strategy](#-prompting-strategy)  
6. [Safety & Guardrails](#-safety--guardrails)  
7. [Latency & Cost Controls](#-latency--cost-controls)  
8. [Evaluation & QA](#-evaluation--qa)  
9. [Observability](#-observability)  
10. [Configuration](#-configuration)  
11. [API Surface](#-api-surface)  
12. [Quick Start](#-quick-start)  
13. [Example Responses](#-example-responses)  
14. [Roadmap](#-roadmap)  
15. [License](#-license)  
16. [TL;DR](#tldr)

---

## 🚀 What This Provides
- **Ingestion** of PDFs (native text or scanned) with layout-aware parsing.  
- **Hybrid retrieval** (embeddings + BM25) with metadata filters.  
- **Streaming answers** that **must** include page citations.  
- **Table/figure helpers**: extract tables to CSV or Markdown; quote exact spans.  
- **Optional OCR** path for scanned PDFs.  
- **Privacy-first** processing and groundedness checks.

---

## 🧭 Architecture

flowchart LR
  U[Web App] -->|SSE Chat| AI[AI Service]
  U -->|Upload| ING[Ingest]
  ING --> PARSE[Parse PDF]
  PARSE --> IDX[Index]
  AI --> RET[Retriever]
  RET --> VDB[Vector Store]
  AI --> LLM[LLM Engine]
  AI --> API[Backend API]
