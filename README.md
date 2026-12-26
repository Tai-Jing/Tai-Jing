<p align="center">
  <img src="assets/banner.svg" alt="Tai Jing — Efficient LLM Inference, Quantization &amp; Multimodal Systems" width="100%"/>
</p>

<p align="center">
  <a href="https://tai-jing.github.io/"><img src="https://img.shields.io/badge/Homepage-tai--jing.github.io-5A1869?style=flat-square&logo=googlechrome&logoColor=white" alt="Homepage"/></a>
  <a href="mailto:jingtai0427@gmail.com"><img src="https://img.shields.io/badge/Email-jingtai0427%40gmail.com-2E103B?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/ICLR%202027-Accepted-6B21A8?style=flat-square" alt="ICLR 2027"/>
  <img src="https://img.shields.io/badge/Kaggle-Silver%20Medal%20(Top%204%25)-4C1D95?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle Silver"/>
</p>

### About Me

Hi! I'm **Tai Jing (景泰)**, an incoming **M.S. student in Computer Technology at Tsinghua University** (B.S. in Information and Computing Science, Hebei University of Technology — **Rank 1/98, GPA 3.97/4.00**, National Scholarship).

My research and engineering focus on **making Large Language Models and Multimodal LLMs faster, leaner, and deployable across heterogeneous hardware** — spanning post-training quantization & structured sparsity, inference engine kernel optimization (`vLLM`, `CUDA/Triton`, **Huawei Ascend 910B NPU**), post-training distillation, and leak-free large-scale evaluation pipelines.

---

### Accepted Publication

- **ICLR 2027** (Accepted) — **GapSQ: Closing the Pruning-Induced Gap for Joint Sparsification and Quantization of LLMs**
  - Identifies the post-pruning *Dead Zone* around zero that wastes low-bit quantization levels, and introduces a training-free, plug-in group-wise inward shifting method compatible with `SparseGPT`, `Wanda`, and `OBR`.
  - Improves Llama 3-8B (50% sparsity + 3-bit) zero-shot average accuracy from **57.2% → 62.5%** and reduces WikiText-2 PPL from **30.52 → 11.72** over `SparseGPT+GPTQ`, with **3.48×** A100 kernel speedup via `Sparse-Marlin` and **369.17 → 207.49 ms** GH200 end-to-end latency in `vLLM`.

---

### Open-Source Projects & Engineering Benchmarks

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| [**Ascend910B-vLLM-Benchmark**](https://github.com/Tai-Jing/Ascend910B-vLLM-Benchmark) | Domestic NPU Inference & Profiling | Full precision alignment (`100%` Top-1/Top-5 match, `0.0082` logprob diff), `ACLGraph` **3.50× TPOT speedup** & **1,178.5 tok/s** throughput, `torch_npu.profiler` (`MatMulV2 76.1%`), and GapSQ 2:4 sparse-quantization validation on **Huawei Ascend 910B3** (`CANN 9.2` + `vLLM-Ascend`). |
| [**llm-batch-eval-kit**](https://github.com/Tai-Jing/llm-batch-eval-kit) | Automated Evaluation & Data Engineering | Multi-GPU sharded batch inference with atomic JSONL checkpoint/resume, `pixel_sha256` leak-free dataset deduplication, paired bootstrap CI, and automatic Markdown/LaTeX ablation table aggregation. |
| [**llmquant**](https://github.com/Tai-Jing/llmquant) | Low-bit LLM Quantization Lab | Post-training quantization & residual analysis experiments across 1–4 bit regimes (`BiLLM`, `GPTQ`, rotation/smoothing, `Qwen3-8B` perplexity & bit-stats analysis). |
| [**BirdCLEF-2025**](https://github.com/Tai-Jing/BirdCLEF-2025) | Bioacoustic Audio & Edge Deployment | **Kaggle Silver Medal (91 / 2129, Top 4%, Private AUC 0.951)** — 206-class audio modeling, multi-backbone Mel-Spectrogram ensemble, and `PyTorch → ONNX → OpenVINO` FP16 deployment. |
| [**Tai-Jing.github.io**](https://github.com/Tai-Jing/Tai-Jing.github.io) | Personal Academic Homepage | Bilingual (`EN / 中文`), dark/light single-page portfolio with interactive Ascend 910B3 benchmark charts and publication previews. |

---

### Technical Stack

- **Inference Systems & Hardware:** `vLLM` (custom quantization layers), `CUDA / Triton`, `Sparse-Marlin` (INT4 & 2:4 sparsity), **Huawei Ascend 910B** (`CANN`, `torch_npu`, `vLLM-Ascend`, `ACLGraph`, `torch_npu.profiler`), `ONNX`, `OpenVINO`, `MNN`
- **Model Compression & Post-Training:** `GapSQ`, `GPTQ`, `AWQ`, `SparseGPT`, `Wanda`, `DeepSpeed (ZeRO-2/3)`, `Accelerate`, `LoRA`, `On-Policy Self-Distillation (OPD)`, `BF16`, `Gradient Checkpointing`, `FlashAttention-2`
- **Evaluation & Engineering:** `lm-evaluation-harness`, `VLMEvalKit`, multi-GPU sharded batch inference, leak-free splitting & statistical auditing, `Python`, `PyTorch`, `Transformers`, `C++`, `Linux`

---

### Honors & Highlights

- **ICLR 2027** Paper Acceptance
- **National Scholarship (国家奖学金)**, 2024–2025
- **Kaggle BirdCLEF+ 2025 Silver Medal** (Rank 91 / 2129, Top 4%, Private AUC 0.951)
- **Rank 1 / 98** (GPA 3.97 / 4.00), Hebei University of Technology (Project 211)
