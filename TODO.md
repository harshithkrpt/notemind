# NoteMind – End-to-End TODOs (Rust + Python Path)

This checklist assumes **Python handles ingestion + embeddings** and **Rust handles ANN search** from the start.

---

## Planning
- [ ] **Scope** — Confirm MVP slice  
  - Priority: H | Est: 0.5h  
  - Subtasks: • Upload single PDF → searchable in UI • Top‑k snippet list + short summary  
  - Deliverable: Scope doc in README  
  - Acceptance: Clear MVP checklist in README

- [ ] **Repo** — Create mono-repo structure  
  - Priority: H | Est: 0.5h  
  - Subtasks: • apps/web, apps/py-embed, apps/rust-index, infra/  
  - Deliverable: Repo skeleton  
  - Acceptance: Folders created; build passes

---

## Local Dev
- [ ] **Tooling** — Docker Compose baseline  
  - Priority: H | Est: 1h  
  - Subtasks: • Services: web, py-embed, rust-index, redis • Shared network/ENV  
  - Deliverable: docker-compose.yml  
  - Acceptance: Compose up runs; health endpoints pass

- [ ] **DX** — Dev scripts  
  - Priority: M | Est: 0.5h  
  - Subtasks: • Makefile or just scripts/*.sh • Hot-reload for web & py  
  - Deliverable: make dev/build targets  
  - Acceptance: `make dev` boots all

---

## Python Service (Ingestion + Embeddings)
- [ ] **FastAPI scaffolding** — API service `py-embed`  
  - Priority: H | Est: 1h  
  - Subtasks: • Routes: /health, /embed, /ingest • Pydantic models  
  - Deliverable: FastAPI app  
  - Acceptance: curl returns 200 for health; JSON schema valid

- [ ] **NLP Model** — SentenceTransformer setup  
  - Priority: H | Est: 0.5h  
  - Subtasks: • all-MiniLM-L6-v2 download • Normalize embeddings  
  - Deliverable: Model cache  
  - Acceptance: Embeddings shape [n,384]; unit-norm

- [ ] **Parsing** — PDF → text extraction  
  - Priority: H | Est: 1h  
  - Subtasks: • pypdf extractor • Handle edge cases  
  - Deliverable: Extractor module  
  - Acceptance: Given PDF, returns >90% text lines

- [ ] **Chunking** — Text chunker  
  - Priority: H | Est: 0.5h  
  - Subtasks: • Window size 800–1000 chars • Overlap 100 chars  
  - Deliverable: Chunker module  
  - Acceptance: Chunk count sensible; no empty chunks

- [ ] **Index call** — Send vectors → Rust service  
  - Priority: H | Est: 1h  
  - Subtasks: • HTTP/gRPC client • Batch payloads  
  - Deliverable: ingestion client  
  - Acceptance: Vectors appear in Rust ANN index

---

## Rust Service (ANN Search)
- [ ] **Axum scaffolding** — Search service `rust-index`  
  - Priority: H | Est: 1h  
  - Subtasks: • Routes: /health, /index, /search • JSON models  
  - Deliverable: Rust binary  
  - Acceptance: cargo run serves health endpoint

- [ ] **ANN Index** — HNSW implementation  
  - Priority: H | Est: 2h  
  - Subtasks: • hnsw_rs crate • Index create/load/save • Params: M=16, ef=200  
  - Deliverable: index.bin  
  - Acceptance: Top‑k results returned in <100ms (local)

- [ ] **Persistence** — Store index on disk  
  - Priority: H | Est: 0.5h  
  - Subtasks: • Data volume • Load on boot  
  - Deliverable: index file reuse  
  - Acceptance: Restart service; search still works

---

## Frontend (React)
- [ ] **Scaffold** — Vite + React app  
  - Priority: H | Est: 0.5h  
  - Subtasks: • Routes: /upload, /search  
  - Deliverable: Web app boot  
  - Acceptance: Local dev server renders routes

- [ ] **Upload flow** — PDF upload UI  
  - Priority: H | Est: 1h  
  - Subtasks: • File selector • Pre-signed S3 PUT • Trigger /ingest  
  - Deliverable: Upload page  
  - Acceptance: File processed end-to-end

- [ ] **Search flow** — Query UI  
  - Priority: H | Est: 1h  
  - Subtasks: • Input → call Rust /search • Render snippets & answer  
  - Deliverable: Search page  
  - Acceptance: Results visible in <500ms

---

## Data & Storage
- [ ] **S3** — File storage  
  - Priority: H | Est: 1h  
  - Subtasks: • Pre-signed PUT from web • Python reads from S3  
  - Deliverable: Bucket + code  
  - Acceptance: Successful upload + backend read

- [ ] **DynamoDB** — Metadata table  
  - Priority: H | Est: 1h  
  - Subtasks: • Schema: docId PK, chunkIndex SK • Write/read items  
  - Deliverable: Table + integration  
  - Acceptance: Items appear per chunk

---

## AWS Infra
- [ ] **EC2** — Provision instance  
  - Priority: H | Est: 1h  
  - Subtasks: • Install Docker/Compose • Open SG ports  
  - Deliverable: Running EC2  
  - Acceptance: Compose up works

- [ ] **IAM** — Instance role  
  - Priority: H | Est: 0.5h  
  - Subtasks: • S3 limited bucket • DynamoDB table access  
  - Deliverable: Role attached  
  - Acceptance: STS identity matches role

- [ ] **CI/CD** — GitHub Actions  
  - Priority: M | Est: 1h  
  - Subtasks: • Build + push images • Deploy Compose  
  - Deliverable: Workflow file  
  - Acceptance: Push to main deploys

---

## Observability & Testing
- [ ] **Logs** — Structured logging  
  - Priority: M | Est: 0.5h  
  - Subtasks: • Request IDs • Timings  
  - Deliverable: JSON logs  
  - Acceptance: grep by requestId works

- [ ] **E2E Tests** — Playwright for web  
  - Priority: M | Est: 1h  
  - Subtasks: • Upload flow • Search flow  
  - Deliverable: playwright tests  
  - Acceptance: CI run green

---

## Stretch Goals
- [ ] **Reranker** — Cross-encoder reranker  
- [ ] **Auth** — Basic JWT for multi-user  
- [ ] **Highlighting** — Return offsets + highlight in UI