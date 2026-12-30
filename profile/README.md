<div align="center">

<img src="https://raw.githubusercontent.com/Paytrizz-Research/.github/main/assets/paytrizz_banner.png" alt="PayTrizz Research" width="100%" />

# PayTrizz Research

**Independent AI research: built lean, benchmarked honestly, released in the open.**

[![Website](https://img.shields.io/badge/Website-paytrizz.com-D4AF37?style=flat-square)](https://paytrizz.com)
[![Models](https://img.shields.io/badge/Models-paytrizz.com%2Fmodels-1E293B?style=flat-square)](https://paytrizz.com/models)
[![Research](https://img.shields.io/badge/Research-paytrizz.com%2Fresearch-1E293B?style=flat-square)](https://paytrizz.com/research)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-PaytrizzResearch-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/PaytrizzResearch)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

</div>

---

## About

**PayTrizz Research** is an independent AI research lab founded by **Syahril Haryono** ([paytrizz.com](https://paytrizz.com)). We design and release compact neural architectures, search and reasoning systems, efficient training pipelines, and applied AI tools built to train and run cleanly on consumer hardware.

---

## Research Focus & Principles

- **Efficient Architectures:** Compact, modern models that prioritize architectural clarity and data quality over brute-force parameter counts.
- **Systems & Search Engineering:** Low-overhead data streaming, native Rust extensions, GPU acceleration, and practical deployment tooling.
- **Honest, Reproducible Benchmarks:** Public evaluation logs, raw artifacts, and transparent reporting of both strengths and limitations.
- **Open Weights (Apache-2.0):** Commercial use and redistribution allowed with clear attribution (`NOTICE`) to PayTrizz Research.

---

## Open Releases

| Release | Domain & Architecture | Summary | Links |
|---|---|---|---|
| **`Arl-2`** | Game AI / Adaptive Looped Chessformer (`41.62M`) + Rust Hybrid MCTS v2.2 | From-scratch 24-ch tactical engine trained on 200.2M positions with CUDA Graph & Syzygy 3-4-5 | [GitHub](https://github.com/Paytrizz-Research/Arl-2) · [Hugging Face](https://huggingface.co/PaytrizzResearch/Arl-2) · [Lichess BOT](https://lichess.org/@/Arl2Pro) |
| **`Arl-1`** | Game AI / Chessformer (`Mini 5.84M` · `Base 14.00M` · `Pro 25.78M`) + Rust MCTS | First-generation from-scratch Chessformer family with 350 open benchmark PGNs | [GitHub](https://github.com/Paytrizz-Research/Arl-1) · [Hugging Face](https://huggingface.co/PaytrizzResearch/Arl-1) · [Lichess BOT](https://lichess.org/@/Paytrizz) |
| **`Noe-1`** | Conversational LLM / `Qwen3.5-2B` LoRA + Self-Distillation (GGUF) | Compact 2B Indonesian & English assistant (`Q4_K_M`, `Q8_0`, optional vision `mmproj`) | [Hugging Face](https://huggingface.co/PaytrizzResearch/Noe-1) |

---

## Explore & Connect

- **Website:** [https://paytrizz.com](https://paytrizz.com)
- **Models & Technical Reports:** [paytrizz.com/models](https://paytrizz.com/models) · [paytrizz.com/research](https://paytrizz.com/research) · [paytrizz.com/newsroom](https://paytrizz.com/newsroom)
- **Hugging Face:** [https://huggingface.co/PaytrizzResearch](https://huggingface.co/PaytrizzResearch)
- **GitHub:** [https://github.com/Paytrizz-Research](https://github.com/Paytrizz-Research)

*All public releases are licensed under **Apache-2.0**. Redistributions and derivative works must retain `LICENSE` and `NOTICE` with clear attribution to **PayTrizz Research** (founded by Syahril Haryono).*
