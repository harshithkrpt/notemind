# NoteMind

**NoteMind** is an AI‑powered personal knowledge search application.
Upload your documents (e.g., PDFs, notes), automatically extract and
embed the text, and perform lightning‑fast semantic search to find the
answers you need.

This project demonstrates an **end‑to‑end AI system** built with:

-   **React** → Modern front‑end for uploading files and searching your
    knowledge base.\
-   **Python (FastAPI)** → Document ingestion, text extraction,
    embeddings, and summarization.\
-   **Rust (Axum)** → High‑performance vector index and search service
    (ANN with HNSW).\
-   **AWS Free Tier** → S3 for storage, DynamoDB for metadata, EC2 for
    hosting, all wired with Docker Compose.

------------------------------------------------------------------------

## 🚀 Features

-   Upload PDF/notes → automatically chunked & embedded.\
-   Store files in **S3**, metadata in **DynamoDB**.\
-   Search queries return relevant text snippets in milliseconds.\
-   Simple **React UI** for uploads and chat‑like search results.\
-   Modular design: start Python‑only, extend with Rust for low‑latency
    vector search.

------------------------------------------------------------------------

## 🏗️ Architecture

``` mermaid
flowchart LR
    UI[React Web (S3 static site)] -- Upload/Search --> API[(EC2 - Docker Compose)]
    subgraph EC2 (Backend Services)
      RUST[Rust Service - ANN Search (Axum + hnsw)]
      PY[Python Service - Embeddings + Extraction (FastAPI)]
      BUS[(Redis - jobs/queue)]
    end
    UI <-- Search Results --- RUST
    PY -- embeddings/metadata --> DDB[(DynamoDB)]
    UI -- file upload --> S3[(S3 bucket)]
    PY <-- file read --- S3
    RUST --- IDs ---> DDB
```

------------------------------------------------------------------------

## 📂 Repository Layout

    notemind/
      apps/
        web/          # React + Vite frontend
        rust-index/   # Rust ANN search service
        py-embed/     # Python ingestion + embeddings
      infra/
        docker-compose.yml
      README.md

------------------------------------------------------------------------

## ⚡ Quick Start (local)

1.  Clone repo

    ``` bash
    git clone https://github.com/<your-username>/notemind.git
    cd notemind
    ```

2.  Run with Docker Compose

    ``` bash
    docker compose up --build
    ```

3.  Open frontend

    -   Web app at: http://localhost:5173\
    -   Python API at: http://localhost:8000\
    -   Rust search API at: http://localhost:8080

------------------------------------------------------------------------

## 🌩️ Deploy to AWS (Free Tier)

-   **S3** → file storage + static site for UI.\
-   **DynamoDB** → document metadata.\
-   **EC2 t3.micro** → run Docker Compose backend.\
-   **IAM Role** → limit S3 + DynamoDB access.

------------------------------------------------------------------------

## 📌 Roadmap

-   ✅ Python-only MVP (hnswlib, embeddings, PDF ingestion)\
-   🔜 Rust ANN search microservice\
-   🔜 Reranker with cross-encoder\
-   🔜 Auth & multi-user support\
-   🔜 Benchmarks & dashboards

------------------------------------------------------------------------

## 📖 License

MIT License © 2025
