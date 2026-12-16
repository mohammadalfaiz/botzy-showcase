# Botzy

**Build a chatbot from your PDFs, check the sources behind its answers, and embed it on a website.**

[Live website](https://botzy-ai.vercel.app/) · [Try the demo](https://botzy-ai.vercel.app/demo) · [Architecture](docs/architecture.md) · [Evaluation](docs/evaluation.md)

Botzy brings document upload, search, chat, and deployment into one workspace. It uses retrieval-augmented generation (RAG): find relevant passages in the owner’s documents, then give that evidence to a language model to answer the question. Filenames, page references, and source previews let users inspect the result.

![Botzy document workspace with two fictional PDFs uploaded](assets/screenshots/knowledge.jpg)

*Authenticated local capture with fictional studio documents, shown awaiting indexing. [More product screenshots and capture details →](assets/screenshots/README.md)*

## Selected engineering results

| Area | Verified result | Experiment |
|---|---|---|
| Retrieval quality | **1/8 → 8/8 queries retrieved every required source** after deduplication | 5,000 duplicate-heavy entries; eight unique queries with cached Gemini vectors. |
| Token efficiency | **20.6% fewer input tokens** | 29 targeted, same-model cases; includes four responses handled without generation. |
| Client setup latency | **104.1 ms → 0.09 ms** median with client reuse | Eight serial requests per arm, with the upgraded prompt held fixed. |
| Functional checks | **15/24 → 23/24 resolved** in the first upgrade | New cases targeting dialogue, document ingestion, and untrusted inputs. |
| Backend tests | **49/49 passed** | Temporary SQLite/Chroma stores and mock model clients. |

These are separate local experiments. Answer scores use provisional automated review. [Evaluation details](docs/evaluation.md) explain the baselines, measurement boundaries, trade-offs, and the latest candidate’s incomplete coverage.

## My contributions

I built the full-stack product and led the RAG experiments.

- **Product engineering:** React/TypeScript workspace, FastAPI services, document management, access roles, and configurable public chat.
- **Retrieval engineering:** PDF ingestion, page-aware search, source references, OCR/table handling, and conversation context for follow-up questions.
- **Reliability:** Verified index revisions, failed-rebuild recovery, document revocation, client reuse, and regression tests.
- **Experimental work:** Literature review, paired comparisons, retrieval and token-budget experiments, latency profiling, and failure analysis that guided implementation choices.

## How it works

![Botzy architecture showing the browser, API, authentication, storage, and models](assets/diagrams/system-architecture.svg)

The React client calls FastAPI for bot and document operations. SQL stores users, permissions, and document metadata; Chroma stores searchable passage vectors. Supabase integrates authentication and file storage. Gemini provides embeddings and response generation through LangChain.

The engineering challenge is keeping answers tied to the right evidence as documents change. The current local implementation stages and verifies a replacement index before making it active, preserves references when passages are deduplicated, and rechecks source access before returning an answer. Scanned pages and tables carry extraction warnings; insufficient evidence can produce a fallback instead of a generated answer.

[System design and deployment scope](docs/architecture.md) · [Ingestion and retrieval pipeline](docs/retrieval-pipeline.md)

## Product workflow

Create a bot, upload PDFs, index them, and test questions against the retrieved sources. Then customize its appearance and enable a standalone chat page or iframe embed.

![Saved chatbot appearance settings and the embedded chat preview](assets/screenshots/appearance.jpg)

*Real configuration saved through the local application. The preview shows the fictional assistant’s welcome state.*

**Stack:** React, TypeScript, Vite, Tailwind CSS · Python, FastAPI, SQLAlchemy · PostgreSQL/SQLite, Supabase, Chroma · LangChain, Gemini, PyMuPDF, Tesseract.

This repository is a technical showcase. Production source code, prompts, operational configuration, and unpublished research implementations remain private. New reliability features and the reported experiments describe local development; deployment status is documented separately.
