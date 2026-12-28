<div align="center">

![Arl-1: From-Scratch Chessformer Neural Chess Engine by PayTrizz Research](https://raw.githubusercontent.com/Paytrizz-Research/Arl-1/main/assets/arl1_banner.png)

# PayTrizz Research

**Independent AI research: built lean, benchmarked honestly, released in the open.**

[![Website](https://img.shields.io/badge/Website-paytrizz.com-D4AF37?style=flat-square)](https://paytrizz.com)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-PaytrizzResearch-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/PaytrizzResearch)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

</div>

---

## About

**PayTrizz Research** is an independent AI research team founded by **Syahril Haryono** ([paytrizz.com](https://paytrizz.com)). We build compact, modern neural architectures and reproducible systems designed to train and run cleanly on consumer hardware.

- **Consumer-hardware first:** meaningful research without needing a data center.
- **Honest, open evaluation:** raw match logs, PGNs, and clear comparisons (including known limits).
- **Apache-2.0 open weights:** commercial use allowed with attribution (`NOTICE`).

---

## Featured Projects & Models

| Project | Stack | Highlights | Links |
|---|---|---|---|
| **[`Arl-1`](https://github.com/Paytrizz-Research/Arl-1)** | PyTorch · Rust (`PyO3` + `shakmaty`) · FastAPI | **From-scratch 2026 Chessformer** (`Mini 5.84M` · `Base 14.00M` · `Pro 25.78M`): **`~2,938 Elo`** vs Stockfish 19 (Rust MCTS 1,200 sims), `95%` vs `Maia3-79M 2600`, 350 open games | [GitHub](https://github.com/Paytrizz-Research/Arl-1) · [Hugging Face](https://huggingface.co/PaytrizzResearch/Arl-1) |
| **`Noe-1`** | GGUF · LoRA · Self-Distillation | Compact **2B** conversational assistant (Indonesian & English) built on `Qwen3.5-2B` (formerly under *Noexelabs*) | [Hugging Face](https://huggingface.co/PaytrizzResearch/Noe-1) |

---

## `Arl-1 Pro` (`25.78M`): Verified 3-Tier Snapshot

Trained from scratch on **20.54M** high-quality Lichess/Stockfish positions (1 epoch, 0 tactical puzzles) and tested across **350 official paired-opening games** (`temp=0.0`):

| Tier / Backend | Sims | Result | Est. Elo |
|---|---:|---|---:|
| **Base Model (`0-Search`)** | `1` | `45%` vs SF 2200 · `30%` vs SF 2000 | **`~2,009`** |
| **Python Batched GPU MCTS** | `400` | `10-0` vs SF 2200 & 2400 · `85%` vs SF 2600 · **`55%` vs SF 2800** · **`95%` vs `Maia3-79M 2600`** | **`~2,868`** |
| **Native Rust Batched MCTS** | `1,200` | **`70%` unbeaten (`4W-6D-0L`) vs SF 2800** · **`40%` (`1W-6D-3L`) vs SF 3000** | **`~2,938`** |

![Arl-1 Elo Scaling and Stockfish 19 / Maia3-79M Official Match Benchmarks](https://raw.githubusercontent.com/Paytrizz-Research/Arl-1/main/assets/arl1_benchmarks.png)

### Next Up: `Arl-2`
Next-generation **Chessformer v2** with Multi-PV soft policy targets, ~7M Lichess Tactical Puzzles, auxiliary centipawn head, and high-depth annealing (`depth ≥ 26`), targeting **`2,300–2,550+ Elo` pure `0-search`** and **`3,100+ Elo` with Rust MCTS**.

---

## Connect

- **Website:** [https://paytrizz.com](https://paytrizz.com)
- **Models:** [https://paytrizz.com/models](https://paytrizz.com/models)
- **Hugging Face:** [https://huggingface.co/PaytrizzResearch](https://huggingface.co/PaytrizzResearch)
- **Research & Newsroom:** [https://paytrizz.com/research](https://paytrizz.com/research) · [https://paytrizz.com/newsroom](https://paytrizz.com/newsroom)

*Licensed under **Apache-2.0**. Commercial redistributions must retain `LICENSE` and `NOTICE` with clear attribution to **PayTrizz Research**.*
