# Dana
### AI-Powered Organizational Document Assistant

> Dana is an early-stage organizational knowledge assistant designed to make information stored in organizational documents easier to access and use.

> It provides a centralized environment for document management, document-based question answering, and user access and usage management.
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)](#)
[![Frontend](https://img.shields.io/badge/Frontend-React%2019-61DAFB?logo=react&logoColor=black)](#)
[![Vector DB](https://img.shields.io/badge/Vector%20DB-ChromaDB-FF6B6B)](#)
[![Orchestration](https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C)](#)
[![DB](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql&logoColor=white)](#)
---
> **Project status:** Early-stage development and evaluation. The features described below reflect the current usable product scope, not a production-readiness claim.

## Overview

Organizations store valuable information across documents and files. Finding relevant information often requires manually searching through multiple sources.

Dana aims to simplify this process by combining document management with AI-powered question answering.

## Current Features

### 1. Document-Based Question Answering
- Ask natural-language questions about available documents.
- Retrieve relevant information from document collections.
- Generate answers based on retrieved document content.
- Display source references in supported workflows.

### 2. Document Management
- Upload documents.
- Browse and manage stored files.
- Replace and delete documents in supported workflows.
- Use a centralized document library.

### 3. User Access and Usage Management
- Manage user access through the application.
- Monitor message quotas.
- Monitor file quotas through the dashboard.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Python, FastAPI |
| Workflow Orchestration | LangGraph |
| Vector Database | ChromaDB |
| Retrieval | Vector Search + BM25 |
| Retrieval Fusion | Weighted Reciprocal Rank Fusion (RRF) |
| Embedding Model | BGE-M3 |
| Persian Text Processing | Hazm |

## High-Level Architecture

```mermaid
flowchart LR
    Browser[React + Vite Frontend] -->|HTTP /api/v1| API[FastAPI Backend]
    API --> Auth[JWT / Role Dependencies]
    API --> Services[RAG · File · Workspace Services]
    Services --> PG[(PostgreSQL)]
    Services --> Disk[(Uploads & Caches)]
    Services --> Graph[LangGraph Workflow]
    Graph --> Retrieval[Hybrid Retrieval]
    Retrieval --> Chroma[(ChromaDB)]
    Retrieval --> BM25[(BM25 Cache)]
    Graph --> LLM[LLM Provider]
    Indexer[Background Indexer] --> Chroma
    Indexer --> BM25
    Indexer --> PG
```

### Answer Flow (Agentic RAG)

```mermaid
flowchart TD
    Q[User Query] --> R[Retrieve: Dense + BM25]
    R --> U[Accessible Uploads Filter]
    U --> D[Agent Decision LLM]
    D -->|Rewrite| RW[Rewrite Query]
    RW --> R
    D -->|Ask / Request Doc| ASK[Clarification Session]
    ASK -->|Follow-up| Q
    D -->|Generate| G[Answer + Citations]
    D -->|Insufficient Evidence| A[Abstain]
    G --> J[LLM Judge]
    J -->|Pass ≥2 Metrics| OK[Approved]
    J -->|Fail| A
```


This diagram illustrates the document question-answering flow at a conceptual level.


## Demo

The current demo focuses on the following workflows:

1. Uploading documents.
2. Managing the document library.
3. Asking questions about document content.
4. Reviewing generated answers and available source references.
5. Managing user access.
6. Monitoring message and file quotas.

A working demo should be used to evaluate the current application behavior.

## Installation and Setup

Installation instructions are not included in this version because the exact dependency files, environment variables, database configuration, and startup commands must first be verified against the repository.

Before running the application, the following information should be documented:

- Required Python version.
- Required Node.js version.
- Backend dependency installation.
- Frontend dependency installation.
- Environment variable configuration.
- Database and vector-store configuration.
- Backend startup command.
- Frontend startup command.

**Do not add production credentials, API keys, passwords, or private environment files to the repository.**

## Current Limitations

Dana is an early-stage product. The following capabilities are not currently available as working demo features:

- Production-ready integrations with Jira or other enterprise systems.
- Automatic knowledge extraction from employee conversations.
- Automated identification of organizational knowledge gaps.
- A complete knowledge review and approval workflow.
- Automated knowledge recommendations during decision-making.
- A complete organizational knowledge management lifecycle.

The quality of question answering and retrieval should be evaluated against the target organization's actual documents and use cases.

## Security and Deployment Considerations

The presence of user access management does not, by itself, establish enterprise-grade security.

Before organizational deployment, the following areas require technical assessment:

- Authentication and authorization.
- Document-level access enforcement.
- Data storage and retention policies.
- External AI service dependencies and data transfer.
- Logging and auditability.
- Backup and recovery.
- Deployment architecture and operational monitoring.

No production-readiness, compliance, or confidentiality guarantees are made by this repository description.

## Roadmap

Potential areas for further evaluation and development include:

- Improving retrieval and answer quality.
- Expanding document processing capabilities.
- Strengthening access control and administration.
- Improving reliability and operational observability.
- Evaluating integrations with organizational systems.

Roadmap items are development directions, not currently available features.

## Contributing

Contribution guidelines will be added as the development workflow and project collaboration process are formalized.

## License

No license has been specified yet.

Do not assume that this repository is open source or that its code may be reused without permission. Add an appropriate license before inviting external reuse.

---

**Dana — An early-stage organizational document assistant.**

---

<div align="center">

**Built with FastAPI · React · LangGraph · ChromaDB · BM25 · BAAI/bge-m3**

</div>
