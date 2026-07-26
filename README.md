# STUDIO TEKE.APP Backend — Multi-Modal AI Generation Studio Architecture

> **Notice:** This repository is an **Architectural Case Study**. Proprietary prompt engineering pipelines, API keys, and deployment credentials remain private.

---

## 🏛️ Executive Summary

**STUDIO TEKE.APP Backend** is a high-availability microservice backend powering multi-modal AI text, image, and visual content generation. Interfacing directly with **Google Vertex AI** (Gemini 2.5 Flash and Imagen 4.0), the platform delivers low-latency prompt synthesis and image rendering for creators and automated social workflows.

---

## ⚡ Key Engineering Highlights

- **Google Vertex AI SDK Pipeline:** High-throughput streaming integration with Gemini 2.5 models for dynamic text generation and Imagen 4.0 for high-fidelity image rendering.
- **Oracle Cloud Dedicated Deployment:** Deployed on Oracle Cloud Infrastructure (OCI Ubuntu 24.04 VPS) with Nginx reverse proxy, TLS encryption, and IP rate-limiting.
- **Asynchronous Task Queue:** Prevents HTTP connection dropouts during long diffusion model rendering by offloading tasks to background async queues.

---

## 📐 System Architecture

```
   ┌────────────────────────────────────────────────────────┐
   │             STUDIO TEKE.APP Frontend Client            │
   └───────────────────────────┬────────────────────────────┘
                               │ HTTPS / JSON
                               ▼
   ┌────────────────────────────────────────────────────────┐
   │         Nginx Reverse Proxy & SSL Termination          │
   └───────────────────────────┬────────────────────────────┘
                               │
                               ▼
   ┌────────────────────────────────────────────────────────┐
   │             FastAPI Async Generation Server            │
   └───────┬───────────────────┬────────────────────┬───────┘
           │                   │                    │
           ▼                   ▼                    ▼
  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
  │ Gemini 2.5 API  │ │ Imagen 4.0 API  │ │ OCI Storage     │
  │ (Prompt Stream) │ │ (Image Diffusion│ │ (Asset Cache)   │
  └─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## 📊 Technical Performance Benchmarks

| Metric | Benchmark Value |
|--------|-----------------|
| **Gemini First Token Latency** | < 380 ms |
| **Imagen 4.0 Image Gen Time** | ~2.8 seconds (1024x1024) |
| **Server Uptime (OCI Dedicated)**| 99.99% |

---
*Architected and engineered by **Enes Teke (tekedev)**.*
