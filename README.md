# Verified Hybrid RAG — AI RAG Starter Kit

**A production-shaped RAG system that doesn't just answer — it verifies every claim against its sources.**

Most RAG templates stop at "retrieve some chunks, generate an answer, hope it's right." Verified Hybrid RAG adds the step that matters in production: a **verification agent** that checks each claim in the drafted answer against the retrieved sources and reports exactly how many claims are supported — before your users ever see the answer.

> 🔒 **This is the public demo repository.** It contains screenshots, documentation, and a link to the hosted demo. The full source code is a commercial product — see [Pricing](#pricing) below.

---

## See it in action

<!-- Screenshot: replace with fresh captures from the final packaged build before launch.
     Draft placeholder: ~/workspace/portfolio-audit/project-images/rag.png (1440×900) -->
![Verified Hybrid RAG — question answering with sources and claim verification](docs/images/rag-main.png)

*Ask a question, get an answer with cited sources, relevance scores, and a verification result: "Verified · 4/4 claims supported".*

**▶ Live demo:** `<!-- TODO: hosted demo URL (offline mode) -->`
The live demo runs in offline fallback mode, so you can try the full pipeline — ingestion, retrieval, drafting, verification — with no API key.

---

## What it does

Upload your documents, ask questions in plain language, and get answers that are:

- **Grounded** — every answer is built only from your documents, with the source chunks and relevance scores shown alongside it.
- **Verified** — a dedicated verifier agent cross-checks each claim in the draft answer against the sources and flags anything unsupported.
- **Traceable** — the retrieve → draft → verify pipeline is visible step by step (including live streaming), so you can debug *why* an answer came out the way it did.

## Key features

- **3-agent pipeline** — Retriever → Drafter → Verifier, orchestrated by a FastAPI backend with a streaming (SSE) pipeline endpoint.
- **Hybrid retrieval** — semantic embeddings **plus** BM25 keyword search, fused and reranked, with query expansion and semantic chunking. Catches both "what does X mean" and exact-term lookups that pure vector search misses.
- **Claim-level verification** — the differentiator: answers ship with a supported-claims report, not just a confidence vibe.
- **Bring your own provider** — any OpenAI-compatible API (presets for OpenAI, OpenRouter, Groq, and more), local models via Ollama, or **no key at all**: a built-in offline extractive fallback and a pure-Python vector-store fallback mean it runs anywhere, including serverless.
- **Real document ingestion** — TXT, Markdown, PDF, CSV, and JSON, with document management (list, inspect, delete) via API and UI.
- **Polished React UI** — React 18 + Vite + Tailwind frontend with document upload, a settings panel for provider/model configuration, and dedicated pipeline and verification views.
- **Deploy-ready** — local development with uvicorn, and a solved Vercel serverless deployment path (slim serverless requirements vs. full local requirements).
- **Tested** — 102 automated tests across the backend, so you can refactor retrieval and prompts without breaking the pipeline silently.
- **Tunable** — chunk size/overlap, top-K, reranker, query-expansion strategy, and verification confidence threshold are all configurable via environment variables.

## Architecture at a glance

```
Documents ──► Ingestion & semantic chunking ──► Index (vector store + BM25)
                                                        │
Question ──► Query expansion ──► Hybrid retrieval ──► Reranking
                                                        │
                                          Draft answer (LLM or offline)
                                                        │
                                     Claim verification against sources
                                                        │
                              Answer + cited sources + verification report
```

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic |
| Agents | Retriever, Drafter, Verifier (claim-level source checking) |
| Retrieval | Hybrid BM25 + semantic embeddings, fusion, reranking, query expansion |
| Vector store | ChromaDB, with a built-in pure-Python fallback |
| LLM providers | Any OpenAI-compatible API · Ollama (local) · offline fallback (no key) |
| Frontend | React 18, Vite, Tailwind CSS |
| Deployment | Local (uvicorn) or Vercel serverless |

## Who this is for

- Developers building a **document Q&A / support / internal-knowledge product** who need a working, verifiable RAG foundation instead of a weekend tutorial project.
- Indie hackers and agencies who want to ship a RAG feature **without spending weeks** on retrieval tuning, provider plumbing, and verification.
- AI engineers who want a **readable, tested reference implementation** of hybrid retrieval + claim verification to build on.

## Pricing

The full source code, documentation, and demo pack are sold as a commercial starter kit:

| | **Starter — $29** | **Pro — $49** | **Commercial — $99** |
|---|---|---|---|
| Full backend + frontend source | ✅ | ✅ | ✅ |
| All 3 agents, incl. claim verification | ✅ | ✅ | ✅ |
| Install & configuration docs | ✅ | ✅ | ✅ |
| Demo document pack + sample Q&As | ✅ | ✅ | ✅ |
| Use in projects | 1 project | Up to 5 projects | Unlimited own + client projects |
| SaaS / commercial product use | — | ✅ (1 product) | ✅ |
| Updates | — | 12 months | Lifetime for v1.x |
| Email support | — | ✅ | ✅ Priority |

**Buy on Gumroad:** `<!-- TODO: Gumroad product URL -->`
**Buy on Lemon Squeezy:** `<!-- TODO: Lemon Squeezy product URL -->`

*(Also coming to CodeCanyon — the kit is sold non-exclusively, so the price and contents are the same on every channel.)*

## License

The full source code is **commercial software**, licensed per tier above (single-project use for Starter; broader use for Pro and Commercial) — it is **not** open source, and redistribution or resale of the source is not permitted. Full license terms ship with the product and are shown at checkout.

This demo repository (screenshots and documentation) is © 2026 Nithinkrishna T D and is provided for evaluation only.

## FAQ

**Do I need a paid LLM API key?**
No. The kit runs end-to-end in an offline fallback mode with a bundled local vector store. Add any OpenAI-compatible provider key (or run Ollama locally) for higher-quality drafting and verification.

**Which providers are supported?**
Any API that speaks the OpenAI-compatible chat/embeddings format — presets are included for popular providers — plus Ollama for fully local runs.

**Can I use it in a client or SaaS project?**
Yes — that's what the Commercial tier is for. Starter covers one project; see the pricing table.

**What do I get after buying?**
A clean download with the complete source (backend, frontend, agents, tests), install/configuration documentation, a demo document pack with sample questions and expected verified answers, and the license for your tier.

---

Built by **Nithinkrishna T D** — AI engineering portfolio: https://nithincodesx.vercel.app/
