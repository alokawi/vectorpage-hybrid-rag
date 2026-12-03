# VectorPage AI — Hybrid RAG & Threshold-Gated LLM Platform

> **Frontend Showcase & Architecture Explorer** — Privacy-first Hybrid RAG (`AllMiniLM-L6-v2` + `BM25` + `RRF` + `pgvector`) with threshold & manual confirmation gating before calling external LLMs (**Google Gemini** / **OpenAI**).

## Live Static Frontend (GitHub Pages)
This repository hosts the standalone static web application (`index.html`, `properties.html`, `admin.html`, `favicon.svg`, and architecture/cloud diagrams under `images/`).

- **Home:** Interactive playground layout, About VectorPage AI, and System Architecture & AI Workflow
- **Design:** Full workflow & Hybrid RRF / Dual Query Encoding deep-dive diagrams
- **Deployment:** Single-container runtime + Docker `pgvector` + Multi-Provider LLM Gateway architecture
- **Clouds:** Google Cloud (GCP) & AWS deployment topologies
- **Contact:** Developer portfolio & links

> **Note:** When served from static hosting (such as GitHub Pages) without the Spring Boot backend attached, the UI runs gracefully in **Static UI Mode** — all diagrams, navigation tabs, and documentation remain interactive, while PDF upload and RAG search activate automatically once connected to the backend API.

## Running Locally as Static Files
Serve the folder with any static HTTP server (or enable **GitHub Pages** from `Settings -> Pages -> Deploy from branch: main / (root)`).
