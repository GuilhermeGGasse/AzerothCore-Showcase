# Azeroth Core

**An AI-powered knowledge workspace for Warcraft lore research and content development.**

## 1. Overview

Azeroth Core is an AI-powered workspace designed to organize, retrieve, and leverage knowledge from the Warcraft universe.

The project combines knowledge ingestion, vector embeddings, semantic search, and Retrieval-Augmented Generation (RAG) to support research and content development grounded in indexed reference material.

It brings together information retrieval and AI-assisted generation in a unified environment, allowing users to explore historical events, characters, factions, and other aspects of Warcraft lore through contextual interactions.

## 2. Project Goals

The project addresses the challenge of researching and working with a large, fragmented body of lore information.

Its primary goals are:

- **Knowledge Centralization:** organize Warcraft-related reference material into a structured knowledge base.
- **Semantic Retrieval:** retrieve relevant information based on meaning and context rather than relying exclusively on exact keyword matches.
- **Context-Aware Generation:** provide relevant retrieved information to language models to support more grounded responses and content generation.
- **Research Efficiency:** reduce the effort required to locate and connect information across multiple reference sources.
- **Modular Architecture:** build a maintainable foundation that separates ingestion, retrieval, orchestration, and application responsibilities.

Azeroth Core explores how modern AI infrastructure and retrieval techniques can be applied to a specialized knowledge domain, combining software engineering principles with practical applications of LLMs.

## 3. Key Features

- **Knowledge Ingestion:** ingest and process Warcraft-related reference material, transforming unstructured content into an organized knowledge base.

- **Semantic Search:** retrieve relevant information through vector embeddings and similarity-based search, going beyond exact keyword matching.

- **Retrieval-Augmented Generation (RAG):** combine retrieved knowledge with language models to generate responses grounded in relevant reference material.

- **AI-Assisted Research:** support the exploration of lore, historical events, characters, factions, and relationships through contextual information retrieval.

- **Idea Development:** assist in structuring and developing content ideas based on researched knowledge.

- **Screenplay Generation:** generate structured scripts with narrative blocks and visual directions, using retrieved context to support factual accuracy.

- **Project Organization:** organize research, ideas, and screenplays within dedicated projects, providing a centralized workspace for content development.

## 4. How It Works

Azeroth Core follows a Retrieval-Augmented Generation (RAG) workflow, connecting structured knowledge ingestion, semantic retrieval, and AI-powered generation.

### 1. Knowledge Ingestion

Reference material from Warcraft-related sources is collected and processed by the ingestion pipeline. Documents are organized into smaller chunks, preserving relevant source information and metadata.

### 2. Embedding and Storage

The processed chunks are converted into vector embeddings, allowing their semantic meaning to be represented numerically. These embeddings, alongside the corresponding document content and metadata, are stored in PostgreSQL using the pgvector extension.

### 3. Semantic Retrieval

When a user submits a request, the system generates a query embedding and performs vector similarity searches against the indexed knowledge base. Relevant document chunks are retrieved based on their semantic similarity to the request.

### 4. Context Building and Generation

The retrieved material is assembled into a contextual reference and passed to the language model alongside the user's instructions. This allows the model to generate responses using relevant information from the indexed knowledge base.

### 5. Application Workflows

The generated output is integrated into the appropriate workspace functionality, supporting research, idea development, and screenplay creation.

---

**Workflow Overview**

`Reference Sources → Ingestion → Document Chunks → Embeddings → Vector Storage → Semantic Retrieval → Context Building → LLM Generation → Application Output`

## 5. Architecture

Azeroth Core is built around a modular backend architecture that separates application responsibilities, knowledge retrieval, AI orchestration, and data persistence.

The system uses a Next.js frontend connected to a Python backend built with FastAPI. Its knowledge infrastructure relies on PostgreSQL and pgvector to support document storage and vector similarity search.

### Architecture Overview

flowchart TD
    A[Next.js Frontend] -->|HTTP Request| B[FastAPI Backend]

    B --> C[Application and Domain Services]
    C --> D[RAG Orchestration Layer]

    D --> E[Knowledge Retrieval]
    E --> F[Vector Retrieval]

    F -->|Similarity Search Query| G[(PostgreSQL + pgvector)]
    G -->|Relevant Document Chunks| F

    F -->|Retrieved Knowledge| H[Context Builder]
    H -->|Prepared Context| I[LLM Generation]

    I -->|Generated Output| B
    B -->|HTTP Response| A

    J[Knowledge Ingestion Pipeline] --> K[Document Processing]
    K --> L[Chunking and Embeddings]
    L -->|Store Documents and Embeddings| G

### Core Components

**1. Frontend Layer**

Built with Next.js, the frontend provides the user-facing workspace and interfaces for managing projects, research, ideas, and screenplays.

**2. API and Application Layer**

The FastAPI backend exposes application endpoints and coordinates business operations through dedicated domain services. This layer handles application workflows, user interactions, and communication with the underlying infrastructure.

**3. Knowledge Ingestion Pipeline**

Responsible for collecting and processing reference material, organizing documents into chunks, generating embeddings, and storing the resulting knowledge in the database.

**4. RAG Orchestration Layer**

Coordinates the retrieval and generation workflow. It connects the knowledge retrieval components, context construction, prompt preparation, and language model generation.

**5. Retrieval Layer**

Responsible for finding relevant knowledge from the indexed documents. It combines knowledge retrieval logic with vector similarity search powered by pgvector.

**6. Persistence Layer**

PostgreSQL provides persistent storage for application data and the indexed knowledge base. The pgvector extension enables vector operations, while SQLAlchemy provides database interaction and Alembic manages schema migrations.

### Architectural Principles

- **Modularity:** separate responsibilities across dedicated application components.
- **Separation of Concerns:** distinguish business logic, retrieval, orchestration, and persistence.
- **Extensibility:** provide a foundation for introducing additional knowledge sources and application capabilities.
- **Maintainability:** organize backend responsibilities to facilitate testing, maintenance, and further development.

## 6. Tech Stack

Azeroth Core combines modern web technologies, backend engineering, and AI infrastructure to deliver a knowledge-driven application.

### Backend
- **Python** — primary backend programming language.
- **FastAPI** — API development and application endpoints.
- **SQLAlchemy** — database interaction and ORM.
- **Alembic** — database schema migrations.

### Frontend
- **Next.js** — React-based frontend framework.
- **TypeScript** — static typing and application development.
- **Tailwind CSS** — utility-first styling.

### Database and Storage
- **PostgreSQL** — relational database and persistent storage.
- **pgvector** — vector storage and similarity search.

### AI and Retrieval
- **Vector Embeddings** — numerical representations of documents and queries.
- **Retrieval-Augmented Generation (RAG)** — contextual knowledge retrieval combined with language model generation.
- **Semantic Search** — similarity-based information retrieval.
- **Large Language Models (LLMs)** — context-aware text generation.

### Development and Infrastructure
- **Docker** — containerized database environment.

## 9. Project Status

**Azeroth Core is under active development.**

The project has an established frontend and backend architecture, with core application workflows and the RAG infrastructure implemented.

Current development focuses on improving knowledge retrieval, refining content processing, expanding application capabilities, and strengthening the overall reliability of the system.

The showcase will continue to evolve alongside the application, documenting its functionality, architecture, and technical progress.