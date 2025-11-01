# IntraMind — Showcase

IntraMind is an offline‑first Retrieval‑Augmented Generation (RAG) system with Neuro‑Weaver context optimization. It reduces tokens before generation, improving latency and memory while keeping deployments fully on‑prem.

Why it matters
- Private by default: runs inside your network; no data egress
- Fast and predictable: high cache hit rates and token‑aware optimization
- Reproducible: publication-grade charts with methods and validation

What’s in this repo
- Visuals & Proofs (300 DPI charts + validation docs): [public-showcase/showcase/](./public-showcase/showcase/)
- Docs (architecture, reproducibility, FAQ): [docs/](./docs/)
- Assets (SVGs, logos, social preview): [assets/](./assets/)
- Showcase index (convenience): [showcase/](./showcase/)

Highlights (v1.0 → v1.1)
- 3.75× faster batch uploads • ≈1500× faster cached queries • 3.75× faster OCR • ~40% lower memory
- ~16.7% average token reduction via Neuro‑Weaver with stable accuracy

Quick links
- Architecture → [docs/Architecture.md](./docs/Architecture.md)
- Research & Validation → [docs/Research-Validation.md](./docs/Research-Validation.md)
- Reproducibility → [docs/Reproducibility.md](./docs/Reproducibility.md)

How to contribute
- Read [CONTRIBUTING.md](./CONTRIBUTING.md) for the PR process, style, and how to propose docs and visuals.
- Open issues for ideas, bugs in docs, or requests for new figures.
- Please include alt text and captions for any new images.

Licensing
- Documentation and visual assets (including everything under public-showcase/ and assets/): CC BY‑NC 4.0.
- Any code samples in this repository (if/when added): Apache‑2.0 unless stated otherwise.
- This repository is a Showcase. Production code may live in private repositories with separate licenses.

Cite
Kodi, M. (2025). IntraMind: Offline‑First RAG System with Neuro‑Weaver Optimization. CruxLabx Technical Report TR‑2025‑001. https://github.com/crux-ecosystem/IntraMind-Showcase