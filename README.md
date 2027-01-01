<div align="center">

# Hi, I'm Varun Sahu 👋

**AI & Data Science · Systems-First Agentic Tooling, Hybrid RAG & LLM Internals**

Building measurable, open-source AI systems from first principles — with strict static audits, reproducible evaluations, and end-to-end observability.

<p>
  <a href="https://varunport.me/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-varunport.me-0F172A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/varunvs7692/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:varunvs7692@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://twitter.com/varunvs7692"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter" /></a>
</p>

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1400&color=38BDF8&center=true&vCenter=true&width=640&lines=Agentic+Code+Intelligence+%26+MCP+Servers;Hybrid+RAG+%26+Neural+ColBERT+Retrieval;First-Principles+PyTorch+LLM+%26+LoRA+Internals;Eval-Driven+Engineering+with+Honest+Baselines" alt="Focus areas" />
</p>

</div>

---

## Featured Open-Source AI Systems

All four core repositories are licensed under **Apache-2.0** with automated GitHub Actions CI, CodeQL scanning, strict typing, and reproducible evaluation scripts.

| Project | Release & CI | Stack | Highlights |
|---|---|---|---|
| **[`forge-agent`](https://github.com/varunvs7692/forge-agent)** | [![CI](https://github.com/varunvs7692/forge-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/varunvs7692/forge-agent/actions/workflows/ci.yml) `v0.4.2` | Python · Tree-sitter · FastMCP · NetworkX · OpenTelemetry | Polyglot (`Python/JS/TS/TSX`) PageRank RepoMap CLI, 7-tool IDE MCP server, reusable SARIF v2.1.0 PR Auditor Action, sandboxed `git worktree` / Docker test runner, UCB1 MCTS search & `SWE-bench_Lite` localization. |
| **[`rag-bench`](https://github.com/varunvs7692/rag-bench)** | [![CI](https://github.com/varunvs7692/rag-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/varunvs7692/rag-bench/actions/workflows/ci.yml) `v0.2.1` | Python · PyTorch · BGE · MS-MARCO · FastAPI · pgvector · Redis | Eval-driven Hybrid RAG engine: BM25 + BGE + RRF, Neural ColBERT `MaxSim`, NetworkX GraphRAG, CRAG, Contextual Retrieval + HyDE, DeBERTa NLI / CrossEncoder judge calibration, SSE streaming & PR Eval-Gate Action. |
| **[`lora-forge`](https://github.com/varunvs7692/lora-forge)** | [![CI](https://github.com/varunvs7692/lora-forge/actions/workflows/ci.yml/badge.svg)](https://github.com/varunvs7692/lora-forge/actions/workflows/ci.yml) `v0.2.1` | Python · PyTorch · Transformers · FastAPI | First-principles LLM internals: BPE tokenizer, RoPE + SwiGLU Transformer, GQA (`8Q/2KV`) + CoW `PagedKVCache`, FlashAttention-2 online softmax, continuous batching, custom `LoRA` / `DoRA` / 4-bit `NF4 QLoRA`, DPO/GRPO & OpenAI-compat API. |
| **[`ai-systems-console`](https://github.com/varunvs7692/ai-systems-console)** | [![CI](https://github.com/varunvs7692/ai-systems-console/actions/workflows/ci.yml/badge.svg)](https://github.com/varunvs7692/ai-systems-console/actions/workflows/ci.yml) `v0.3.1` | React 19 · TypeScript · Vite · Playwright | Unified 5-tab control plane connecting `forge-agent`, `rag-bench`, and `lora-forge` via server-side `/proxy/*` routes with live SSE waterfalls, syntax diffs, Prometheus `/metrics` telemetry, `Ctrl+K` palette & K8s/Grafana manifests. |

### Selected Verified Benchmarks (Public Repos)

| Benchmark | Result | Scope / Notes |
|---|---|---|
| **`forge-agent` live tool-calling eval** | `28/36` (**`77.8%` pass@1**) | `gemini-3.5-flash-lite`, 12 self-contained tasks × 3 seeds (`0` provider errors); Multi-Agent + Critic reached `12/12` on `seed=42` (`n=12`, directional). |
| **`forge-agent` `SecBench` & `SWE-bench_Lite` loc** | **`10/10`** blocked · **`100.0%`** Recall@5 | Author-written guardrail probes; cloned `pallets/flask` (`avg 97 .py files`), `bm25` `0.528` MRR / `hybrid_rrf` `0.500` MRR. |
| **`rag-bench` full `BeIR/scifact` (`5,183 × 300`)** | **`0.6752`** nDCG@10 (`MaxSim`) | Full test split: `Hybrid RRF (BM25 + BGE, k=20)` `0.6610`, `BM25` `0.6367`, fine-tuned BGE dense `0.6121` vs `0.5849` zero-shot (`p=0.001`). |
| **`rag-bench` Live HyDE (`5,183 × 50`)** | **`0.7138`** vs `0.6408` dense | `+0.0730` nDCG@10 (`p=0.010`); marginal lift saturates once fused with BM25 RRF + MS-MARCO (`0.7447 → 0.7459`, n.s.). |
| **`lora-forge` `SmolLM2-135M` PEFT & serving** | `0% → 100%` unseen JSON | `66.7%` exact match (`NF4QLoRALinear` `427.88 MB` vs `514.89 MB` LoRA); FlashAttn-2 `3.576e-7` max diff vs SDPA; `2.26×` fewer forward ops via continuous batching. |

<sub>*Note: `lora-forge` timings and `NanoLLM` ablations ran in eager PyTorch on CPU (educational implementations, not custom CUDA/Triton kernels). Full honest limitations and reproduction commands live in each repository's README.*</sub>

---

## More Public Projects

- **[`upi-shield-ai`](https://github.com/varunvs7692/upi-shield-ai)** (`Python`) — Real-time AI/ML UPI fraud detection platform combining ML/DL & anomaly-detection models, mule-ring graph analysis, TreeSHAP feature attributions, and a FastAPI + WebSocket SOC dashboard.
- **[`CrossField`](https://github.com/varunvs7692/CrossField)** (`Kotlin · C++`, `v1.0`) — Strategic Android board game inspired by the traditional Indian game *Lau Kata Kati*, backed by a native C++ engine and AI opponent.

---

## Tech Stack

<p>
  <strong>Languages & Core:</strong><br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
</p>

<p>
  <strong>AI / ML & Retrieval:</strong><br/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Tree--sitter-2F855A?style=flat-square" alt="Tree-sitter" />
  <img src="https://img.shields.io/badge/MCP-111827?style=flat-square" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
</p>

<p>
  <strong>Backend, Frontend & Infrastructure:</strong><br/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure" />
</p>

---

## GitHub Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/varunvs7692/varunvs7692/output/pacman-contribution-graph-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/varunvs7692/varunvs7692/output/pacman-contribution-graph.svg" />
    <img alt="Pac-Man contribution graph" src="https://raw.githubusercontent.com/varunvs7692/varunvs7692/output/pacman-contribution-graph.svg" />
  </picture>
</div>

<br/>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=varunvs7692&theme=tokyonight&hide_border=true" alt="GitHub Streaks" />
</div>

---

<div align="center">
  <sub>Open to AI Systems &amp; ML Engineering roles, collaborations, and thoughtful discussions on evaluation-driven engineering.</sub>
</div>
