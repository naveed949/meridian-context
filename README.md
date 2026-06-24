# Meridian Context

**Grounded context retrieval for production LLM applications.**

Meridian Context is a retrieval stack—not a demo notebook—built for teams that need **hybrid search**, **reranking**, **citation-backed answers**, and a **real evaluation loop**. It targets the failure modes that keep showing up in the wild: weak chunking, dense-only retrieval, no rerank, and no way to know if a change actually helped.

## What this is

**Implemented today (Phase 1):**

- Dense RAG baseline notebook (`notebooks/phase1_dense_rag_baseline.ipynb`) — embed, index, retrieve, answer  
- A tiny corpus under `data/phase1/` to run the baseline end to end  
- ANN theory docs to ground the retrieval choices  

**Planned (roadmap):**

- Hybrid retrieval (semantic + lexical) and a second-stage reranker  
- Query API designed for **provenance** (citation-backed sources you can show to users and auditors)  
- Eval harness (golden sets + automated metrics) so refactors don’t fly blind  
- Docker-friendly layout for shipping, not just local tinkering  

See the **[learning plan & roadmap](docs/learning-plan.md)** for the full phased picture.

## Documentation

- **[Learning plan & roadmap](docs/learning-plan.md)** — phased curriculum, target architecture, checklist, and “done” criteria  
- **[Docs index](docs/README.md)**  
- **[Phase 1 — Step 0 setup](docs/phase1-step0.md)** — Python 3.11+ venv, `requirements-phase1.txt`, corpus `data/phase1/`, notebook `notebooks/phase1_dense_rag_baseline.ipynb`

## Repository

**GitHub:** [`naveed949/meridian-context`](https://github.com/naveed949/meridian-context)

## Getting started (local)

Clone the repo, create a Python 3.11+ virtual environment, install the Phase 1 dependencies, and open the baseline notebook:

```bash
git clone https://github.com/naveed949/meridian-context.git
cd meridian-context

python3.11 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install -r requirements-phase1.txt

jupyter lab notebooks/phase1_dense_rag_baseline.ipynb
```

For the full walkthrough — environment setup, the corpus in `data/phase1/`, and running the dense baseline step by step — see **[docs/phase1-step0.md](docs/phase1-step0.md)**.

## Status

Active development. Implementation follows a phased plan: ingestion → hybrid + rerank → eval → production hardening.

## License

MIT — see [LICENSE](LICENSE).
