# Azeroth Core

**An AI-powered knowledge workspace for Warcraft lore research and content development.**

## 1. Overview

Azeroth Core is an AI-powered workspace designed to organize, retrieve, and leverage knowledge from the Warcraft universe.

It is a tool geared toward creating World of Warcraft content for YouTube channels, enabling users to streamline and shorten various stages of the production process.

Azeroth Core is designed to support the content production workflow of Warcraft-focused YouTube creators, with a specialization in Warcraft lore.

Rather than treating research, writing, and production as isolated activities, the platform connects them through an integrated workspace. Its domain entities work together to support the development of content from initial research to audiovisual preparation.

The project combines knowledge ingestion, vector embeddings, semantic search, and Retrieval-Augmented Generation (RAG) to support research and content development grounded in indexed reference material.

### Integrated Production Workflow

Research: investigate Warcraft lore, historical events, characters, factions, and relationships using the platform's knowledge base.

Ideas: transform research findings into structured content ideas, maintaining connections with their supporting research.

Screenplays: develop structured scripts from selected ideas, using retrieved knowledge to support factual accuracy and narrative development.

Voice Narration: support the voice production stage of the content creation process.

Captions: support caption preparation as part of the audiovisual production workflow.

### Connected Workspace

Research, ideas, screenplays, voice narration, and captions are organized as interconnected parts of the same production environment.

This approach helps creators maintain continuity between research and editorial development, reducing fragmentation across the different stages of content production.

## 2. Project Goals

The project addresses the challenge of researching and working with a vast and fragmented body of information regarding a mythology or narrative universe. The process of creating explanatory content for a target audience entails many steps that precede the actual use of editing software; this project enhances that phase of the workflow.

Its primary goals are:

- **Knowledge Centralization:** organize Warcraft-related reference material into a structured knowledge base.
- **Semantic Retrieval:** retrieve relevant information based on meaning and context rather than relying exclusively on exact keyword matches.
- **Context-Aware Generation:** provide relevant retrieved information to language models to support more grounded responses and content generation.
- **Interconnection between entities:** All video production involves research, ideas, scripts, narration and subtitles.
- **Modular Architecture:** build a maintainable foundation that separates ingestion, retrieval, orchestration, and application responsibilities.

Azeroth Core explores how modern AI infrastructure and retrieval techniques can be applied to a specialized knowledge domain, combining software engineering principles with practical applications of LLMs.

## 3. Key Features

- **Knowledge Ingestion:** ingest and process Warcraft-related reference material, transforming unstructured content into an organized knowledge base.

- **Semantic Search:** retrieve relevant information through vector embeddings and similarity-based search, going beyond exact keyword matching.

- **Retrieval-Augmented Generation (RAG):** combine retrieved knowledge with language models to generate responses grounded in relevant reference material.

- **Conducting research:** support the exploration of lore, historical events, characters, factions, and relationships through contextual information retrieval.

- **Idea development:** assists in structuring and developing content ideas based on researched information. These ideas are organized into video chapters, accompanied by an editorial note.

- **Screenplay Generation:** generate structured scripts with narrative blocks and visual directions, using retrieved context to support factual accuracy. It generates script blocks for each of the chapters derived from the concept.

- **Voice Generation:** Generate AI voice for each of the script blocks in every chapter, using local voice model. 

- **Caption Generation:** Generate a caption for each of the completed AI-generated narrations, organized by block and chapter. 

- **Project Organization:** organize research, ideas, screenplays, voices and captions within dedicated projects, providing a centralized workspace for content development.

- **Interface and workspace:** each of the elements mentioned—research, idea, script, voice, and caption—has its own dedicated page, in addition to the projects page. On the projects page, you can view all entities related to a project, along with their specific details. Other entities include a selector for linking to a project or idea, and they display their own individual details.

- **File export:** All entities and their details (chapters and blocks) are organized within the interface. There is an option to export them to your local machine, where they will be saved in a directory with the files organized.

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

The generated output is integrated into the appropriate workspace functionality, supporting research, idea development, screenplay creation, voice and caption generation.

---

**Workflow Overview**

`Reference Sources → Ingestion → Document Chunks → Embeddings → Vector Storage → Semantic Retrieval → Context Building → LLM Generation → Application Output`

## 5. Architecture

Azeroth Core is built around a modular backend architecture that separates application responsibilities, knowledge retrieval, AI orchestration, and data persistence.

The system uses a Next.js frontend connected to a Python backend built with FastAPI. Its knowledge infrastructure relies on PostgreSQL and pgvector to support document storage and vector similarity search.

### Architecture Overview

![Azeroth Core Architecture](./architecture-diagram.png)

### Core Components

**1. Frontend Layer**

Built with Next.js, the frontend provides the user-facing workspace and interfaces for managing projects, research, ideas, and screenplays.

**2. API and Application Layer**

The FastAPI backend exposes application endpoints and coordinates business operations through dedicated domain services. This layer handles application workflows, user interactions, and communication with the underlying infrastructure.

**3. Knowledge Ingestion Pipeline**

Responsible for processing reference material, organizing documents into chunks, generating embeddings, and storing the resulting knowledge in the database.

**4. RAG Orchestration Layer**

Coordinates the retrieval and generation workflow, managing the interaction between knowledge retrieval, context construction, prompt preparation, and language model generation.

**5. Retrieval Layer**

Responsible for finding relevant information from the indexed knowledge base. It combines knowledge retrieval logic with vector similarity search powered by pgvector.

**6. Context and Generation Components**

The Context Builder organizes retrieved document chunks into a structured reference context. The generation components prepare the prompt and interact with language models to produce context-aware outputs.

**7. Persistence Layer**

PostgreSQL provides persistent storage for application data and the indexed knowledge base. The pgvector extension enables vector operations, while SQLAlchemy provides database interaction and Alembic manages schema migrations.

### Architectural Principles

- **Modularity:** separate system responsibilities into dedicated application components.
- **Separation of Concerns:** isolate business logic, knowledge retrieval, orchestration, and data persistence.
- **Extensibility:** establish a foundation for integrating additional knowledge sources and expanding application capabilities.
- **Maintainability:** promote organized components and clear responsibilities to facilitate testing, maintenance, and future development.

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

## 7. Demonstration

### Examples

Some examples of real-world use of AzerothCore, involving the product's primary features.

#### 1. All chapters of the generated concept "Thrall's Story"
![idea-all-chapters-thrall-idea](./images/idea-all-chapters-thrall-idea.png)

#### 2. Chapters of the generated concept "Varian Story"
![all-screenplays-varian](./images/all-screenplays-varian.png)

#### 3. Voice for a "History of Gnomeregan" script segment in the queue
![voice-1-queued-voice](./images/voice-1-queued-voice.png)

#### 4. The same voice from a "History of Gnomeregan" script block being processed (its turn in the queue)
![voice-1-processing-voice](./images/voice-1-processing-voice.png)

#### 5. A generated caption from a script segment about the "history of the island of Theramore"
![caption-generate-button](./images/caption-generate-button.png)

#### 6. List of generated subtitles from the "History of the Isle of Theramore" script segment
![caption-list-generated-captions](./images/caption-list-generated-captions.png)

## 8. Engineering Highlights

### Decisions

#### 1.  Modular RAG Architecture

Azeroth Core adopts a modular RAG architecture that separates knowledge retrieval, context construction, prompt preparation, and LLM generation into dedicated components coordinated by an orchestration layer.

Rather than concentrating the entire workflow within a single service, each component has a specific responsibility, allowing retrieval strategies, context management, and generation processes to be independently maintained, tested, and refined.

This architectural decision improves maintainability, supports independent component evolution, and provides a foundation for expanding the system's AI capabilities.

### Tests

#### 1. Automated Testing and Validation

Azeroth Core uses Pytest to support automated testing and validation of backend components.

Testing has been applied to critical application infrastructure, including authentication and security mechanisms, helping verify expected behavior and identify implementation issues during development.

Security-related tests have been successfully executed, validating the implemented authentication and security utilities.

This testing approach provides a foundation for improving reliability, detecting regressions, and maintaining the system as its architecture and functionality evolve.

### Main Problems, development of solutions and results

### First Problem - Narrative Continuity and Generation Quality

#### 1. Problem Description
 Narrative continuity between chapters and sections: each generation treated parts of the content as if the context needed to be reintroduced, even when certain events had already been presented or explored in greater depth previously.

This led to three consequences:
- Repetition of information and explanations.
- A waste of space on unnecessary recontextualization.
- Reduced historical coverage, as the repeated content occupied space that could have been used to develop other events.

#### 2. Investigation and Root Cause Analysis

The issue was investigated across the screenplay generation pipeline, examining how prompt construction, previous section content, and contextual information influenced the generated output.

The investigation highlighted the importance of maintaining awareness of previously developed material across multiple generation stages. Without sufficiently clear continuity instructions, individual sections could reintroduce information that had already been adequately explained, instead of progressing the narrative.

#### 3. Generation and Continuity Improvements

The screenplay generation process was refined to establish clearer continuity between chapters and narration blocks.

Previous content is considered when generating subsequent sections, allowing the model to distinguish between information that has already been covered and material that requires further development.

Generation instructions were also refined to discourage unnecessary repetition while preserving the ability to revisit established events when introducing new perspectives, relevant details, causes, or consequences.

#### 4. Results and Improvements

These improvements established a more coherent narrative progression across multi-section screenplays.

The generation process became better at avoiding redundant explanations and unnecessary historical recontextualization, allowing more room for previously underdeveloped events and relevant information.

The result is a more connected screenplay structure, with greater emphasis on narrative continuity, historical coverage, and meaningful development throughout the content.


## 9. Project Status

**Azeroth Core is under active development.**

The project has an established frontend and backend architecture, with core application workflows and the RAG infrastructure implemented.

Current development focuses on improving knowledge retrieval, refining content processing, expanding application capabilities, and strengthening the overall reliability of the system.

The showcase will continue to evolve alongside the application, documenting its functionality, architecture, and technical progress.

## 10. Disclaimer

The project aims for maximized production efficiency, though "perfection" cannot be guaranteed. While the scripts are produced to a high standard of quality, they still require human review and correction.

The product is designed for a "human-in-the-loop" operational model rather than full, 100% automation. The value of the application lies in streamlining workflows, not in eliminating the need for human involvement.

## 11. Repository Notice

This repository is intended exclusively as a public showcase of the AzerothCore platform and its engineering work.

The application's source code, internal implementation, and proprietary assets are maintained in a separate private repository and are not publicly available.

This repository may include product descriptions, architecture documentation, technology references, screenshots, and demonstration materials for portfolio and presentation purposes.

All rights to the AzerothCore platform, its source code, and proprietary materials remain with their respective owner.

This repository does not contain the application's source code and is not intended for redistribution or reproduction of the platform.