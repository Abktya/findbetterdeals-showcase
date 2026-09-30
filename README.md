# FindBetterDeals 🔍

> AI-powered UK price comparison platform with semantic product search — findbetterdeals.co.uk

## About this repository

This is a portfolio showcase for a commercial product. The application source is private. The documentation describes the product, architecture and my engineering contribution.

## Overview

A production price comparison and affiliate platform featuring semantic search, AI-generated product descriptions, and integrations with major UK affiliate networks. Built solo using AI-assisted development.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Django + Celery + Redis |
| Frontend | Next.js |
| Database | PostgreSQL |
| AI Search | FAISS (vector embeddings) |
| AI Content | Anthropic Claude API |
| Affiliates | CJ Affiliate, Awin |
| AI Tools | Claude Code, Cursor, GitHub Copilot |

## Key Features

- **Semantic Product Search** — FAISS vector embeddings for intent-based search
- **AI Enrichment Pipeline** — Claude API auto-generates descriptions and specs for 2,700+ products
- **RAG Architecture** — Retrieval-Augmented Generation for product recommendations
- **Affiliate Integration** — CJ Affiliate and Awin network feeds
- **Async Processing** — Celery + Redis for background enrichment jobs

## AI-Assisted Development

- **Claude Code** — core feature development and architecture
- **Anthropic Claude API** — production AI pipeline (product enrichment, description generation)
- **RAG + FAISS** — semantic search pipeline built with AI pair programming

## Architecture

```
Next.js Frontend
      ↓
Django REST API
      ↓
PostgreSQL ← Celery Workers (Redis)
      ↑              ↑
   FAISS         Claude API
  (search)     (enrichment)
```

## Engineering ownership

I owned requirements, application design, implementation, deployment and ongoing maintenance. AI tools supported development; I remained responsible for reviewing changes, testing behaviour and operating the product.

## Status

🟢 **Live** — [findbetterdeals.co.uk](https://findbetterdeals.co.uk) · product enrichment and search workflows built for 2,700+ products

---
*Built by Ahmet Baktiaya · BKTY LTD · [bktyconsultancy.co.uk](https://bktyconsultancy.co.uk)*
