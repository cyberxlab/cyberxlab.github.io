---
title: "From Bench to Bedside: Breakthroughs and Hard Limits of Google's Gemma 4 Life-Sciences Twin Models"
date: 2026-12-06
description: "A technical deep dive into Google's back-to-back Gemma 4 life-sciences releases—CellGemma and MedGemma 2: single-GPU virtual cell perturbation, agentic clinical workflows, TPC-1 wet-lab decoupling, the MedSigLIP regression, and HAI-DEF compliance."
summary: "Within 48 hours in December 2026, Google released CellGemma and MedGemma 2 on the Gemma 4 backbone, bridging preclinical drug discovery and bedside clinical agents. Here is an unfiltered breakdown of their architecture, benchmarks, regressions, and deployment boundaries."
tags:
  [
    "AI",
    "Life Sciences",
    "CellGemma",
    "MedGemma 2",
    "Gemma 4",
    "Healthcare AI",
    "Cyber·X·Labs",
  ]
draft: false
---

![Cover: From Bench to Bedside on Gemma 4](cover.jpg)

In early December 2026, Google released two open-weight foundation models for life sciences and healthcare within three days on the Gemma 4 architecture: **CellGemma** (December 1, by Google DeepMind) and **MedGemma 2** (December 3, by Google Research). Together, they mark Google's first end-to-end open-weight bridge connecting upstream cellular and drug discovery with downstream clinical workflow orchestration.

CellGemma is a non-conversational virtual cell perturbation model. With just 4.5B active parameters (roughly one-sixth the size of its predecessor, C2S-Scale 27B), it predicts human cellular transcriptomic responses to small-molecule drugs, cytokines, CRISPR edits, and real-world tumor therapies on a single workstation GPU. According to its official technical preprint, it is the only model to outperform the population mean baseline across all 32 held-out benchmark splits. MedGemma 2, meanwhile, evolves from static medical Q&A into a multimodal clinical agent backbone—natively integrating FHIR/SQL EHR querying, sandboxed Python clinical score calculation, and grounded guideline citations across a 26B MoE (3.8B active) server tier and an E4B (4/8-bit offline) edge tier.

Behind the headline numbers, however, both models carry critical technical boundaries and engineering trade-offs. While CellGemma raises recoverable biological signal capture to 49% (versus 33% for the mean baseline), over half of the signal remains uncaptured, and its comparative figures come from an un-peer-reviewed December 1 preprint without full per-split competitor tables (e.g., STATE-SE, TxPert, GEARS, C2S-Scale) published on the model card. In a prospective thyroid cancer CAR-T wet-lab validation with the University of Pennsylvania, the lead compound successfully sensitized two cell lines—yet exhibited biological decoupling in a third line (TPC-1), where surface target protein rose without meaningful killing gains. On the MedGemma 2 side, unifying multimodality and native tool calling led Google to drop the domain-pretrained MedSigLIP vision encoder in favor of Gemma 4's native general-purpose vision encoder. While this boosted anatomical bounding-box localization, it caused a sharp regression on 2D chest X-ray, histopathology, and dermatology classification for the 4B model. Moreover, absolute F1 on real-world SQL EHR retrieval (`AgentEHR`) sits at just 23.3–30.7, and MedGemma 2 is governed by the gated HAI-DEF Terms of Use rather than CellGemma's permissive Apache 2.0 license.

---

## 1. Strategic Positioning & Full-Stack Specification Comparison

Within Google's life-sciences AI portfolio, AlphaFold 3 predicts 3D biomolecular structures and interactions, while AlphaGenome (and AlphaGenome 2) interprets how DNA variants affect gene regulation. CellGemma and MedGemma 2 fill the remaining two links from sequence and structure to cellular phenotype response and clinical workflows—forming a clear **Bench-to-Bedside** dual-wing architecture.

Although both share the Gemma 4 open backbone, their top-level designs diverge sharply:

- **Upstream CellGemma** is a non-conversational scientific compute pipeline. It encodes baseline cells as "cell sentences" alongside drug structures or local protein networks, feeding them through a 20,000-gene custom vocabulary, a residual prediction backbone, and lightweight MLP decoders under Apache 2.0 for single-GPU virtual screening.
- **Downstream MedGemma 2** is a conversational, agentic multimodal clinical backbone. It ingests EHRs, medical imaging, and clinical audio, coupling chain-of-thought reasoning with native tool calling for FHIR/SQL retrieval, Python scoring sandboxes, and guideline grounding under HAI-DEF terms for hospital servers or offline edge devices.

At the systems level, both reuse the lightweight Gemma 4 E4B base (4.5B active parameters, ~8B total including per-layer embeddings, 42 layers, 512 sliding-window hybrid attention), customized for each domain:

| Dimension                   | CellGemma (`cellgemma-e4b`)                                                                  | MedGemma 2 E4B (`medgemma-2-E4B-it`)                                                                   | MedGemma 2 26B MoE (`medgemma-2-26B-A4B-it`)                                    |
| :-------------------------- | :------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| **Release Date & Org**      | 2026-12-01 / Google DeepMind & Google Research                                               | 2026-12-03 / Google Research (HAI-DEF)                                                                 | 2026-12-03 / Google Research (HAI-DEF)                                          |
| **Base Architecture**       | Gemma 4 E4B (dense autoregressive Transformer)                                               | Gemma 4 E4B (dense decoder-only Transformer)                                                           | Gemma 4 26B A4B (MoE: 128 routed experts, top-8 + 1 shared)                     |
| **Total / Active Params**   | ~8B (w/ embeddings) / 4.5B active                                                            | ~8B (w/ per-layer embeddings) / 4.5B active                                                            | 25.2B total / 3.8B active (~4B/token)                                           |
| **Depth & Attention**       | 42 layers; 512 sliding window + global hybrid attention                                      | 42 layers; 512 sliding window, local:global = 5:1, p-RoPE                                              | 30 layers; 1,024 sliding window, local:global = 5:1, p-RoPE                     |
| **Context Window**          | 16K tokens                                                                                   | Long-context capable; 128K tokens validated                                                            | 256K architectural cap; 128K tokens validated                                   |
| **Vocabulary**              | Base vocab + ~20,000 dedicated human protein-coding gene tokens                              | 262K native Gemma 4 vocab                                                                              | 262K native Gemma 4 vocab                                                       |
| **I/O Modalities**          | Cell gene sentence + drug/protein context → ranked residual gene list (+ MLP decoded values) | Text, 2D/3D imaging, video, native audio (16 kHz / ≤30 s) → Text                                       | Text, 2D/3D imaging, video (no native audio) → Text                             |
| **External Encoders**       | None (no vision/audio); 12 dataset-specific MLP decoders                                     | Gemma 4 native vision (~150M) + audio (~300M)                                                          | Gemma 4 native vision (~550M)                                                   |
| **Interaction & Reasoning** | Non-conversational; strict fixed prompt template, no think tokens                            | Conversational & agentic; `<\|think\|>` mode & native tool calling                                     | Conversational & agentic; `<\|think\|>` mode & native tool calling              |
| **BF16 VRAM / Hardware**    | ~18 GB VRAM / single workstation GPU (4-bit runs on 16 GB T4)                                | ~18 GB / 24 GB+ GPU or Mac; 4/8-bit `.litertlm` needs 4–5 GB (12 GB+ phone/PC offline)                 | ~58 GB / single 80 GB+ GPU (A100/H100/RTX PRO 6000); community Q4 GGUF ~17.5 GB |
| **License**                 | Apache 2.0 (permissive open source, commercial use & modification allowed)                   | HAI-DEF Terms of Use (gated on Hugging Face; commercial use allowed with regulatory & liability terms) | HAI-DEF Terms of Use (same as left)                                             |

This split reflects a deliberate risk-isolation strategy: CellGemma targets preclinical lab research far removed from direct patient care and ships under Apache 2.0 to standardize academic and pharma virtual screening pipelines. MedGemma 2 sits directly adjacent to clinical decisions and EHRs, so gated HAI-DEF terms shift regulatory clearance and clinical liability onto downstream developers, insulating Google from being classified as a medical device "manufacturer."

---

## 2. Deep Dive: CellGemma — Virtual Cell Perturbation on a Single GPU

Traditional drug discovery is bottlenecked by costly wet-lab trial and error across tens of thousands of compounds and ~20,000 human genes. Just a year after partnering with Yale on the 27B-parameter C2S-Scale model in 2025, Google DeepMind compressed compute requirements by 6x with CellGemma while substantially improving cell-specific drug response accuracy.

### 2.1 Architectural Innovations & Three Core Designs

CellGemma's efficiency stems from three domain-specific structural modifications over Gemma 4 E4B:

1. **Genome-Wide Gene Vocabulary & "Cell Sentence" Representation**  
   Standard LLM tokenizers shred gene symbols like `GPNMB` into meaningless subword fragments, wasting context and breaking entity semantics. CellGemma adds ~20,000 dedicated tokens—one per human protein-coding gene—allowing any baseline cell to be rank-ordered by expression into a compact "cell sentence" (e.g., the top 1,000 active genes as `Source:`).
2. **Cross-Modal Perturbation Context Injection**  
   Rather than treating perturbations as opaque IDs, CellGemma injects rich biological priors: drug names, SMILES structures, and concentrations for small molecules; local protein–protein interaction neighborhoods around target genes for CRISPR edits or cytokines. This enables zero-shot generalization to unseen compounds and multi-gene edits.
3. **Population-Mean Residual Modeling & Two-Stage Decoding**  
   Different perturbations trigger large shared stress responses while thousands of housekeeping genes remain static. Instead of wasting model capacity re-fitting this shared background, CellGemma feeds the dataset-level Mean Global prediction into the prompt and tasks the backbone solely with predicting the cell-specific residual deviation.

Inference proceeds in two strict stages:

- **Stage 1 (Autoregressive Residual Ranking)**: The Gemma 4 E4B backbone outputs a compact, significance-ranked list of altered genes prefixed with `+GENE` or `-GENE`.
- **Stage 2 (Continuous Value Decoding)**: Lightweight, dataset-specific MLP decoders (`ExpressionDecoder`) map those discrete ranked lists back to continuous expression values and log-fold-change vectors.

Two practical engineering constraints apply:

- While 12 pre-trained decoders ship with the repo, teams applying CellGemma to new assay platforms or sequencing protocols must retrain the Stage-2 MLP decoder on their own assay;
- CellGemma is strictly non-conversational—altering the fixed prompt template, adding system instructions, or enabling think tokens degrades predictions, and default sampling (`temperature=0.7`, `MAX_NEW_TOKENS=8192`) introduces run-to-run variance in the generated gene list.

### 2.2 Pretraining Scale & Benchmark Scrutiny

CellGemma was pretrained on over 564 million human single-cell profiles (~500 billion tokens) and fine-tuned across 10 perturbation datasets spanning 15,905 interventions, 235 cell lines, and 20 tissue lineages—covering small molecules, cytokines, CRISPR edits (including combinatorial edits for tumor escape pathways), and real patient tumor treatment responses.

![CellGemma biological signal recovery and Tahoe held-out drug split performance](cellgemma-medgemma2-1.png)

Evaluating these benchmarks requires three caveats:

- **Beating the Mean Shift Baseline**: Most broad-coverage single-cell models fail to beat a simple statistical mean baseline on strict held-out splits. Across 32 held-out splits in 10 datasets, DeepMind reports that prior broad-coverage models captured at most 31% of recoverable biological signal (below the 33% mean baseline), whereas CellGemma reached **49%**, beating the mean baseline on all 32/32 splits. In a narrower comparison against Rhaister (which supports 13/32 splits), CellGemma led 50.5% to 42.9% in normalized signal recovery (10W-1D-2L on raw Pearson Δ), and hit 0.56 Pearson Δ (vs. 0.26 baseline) on the Tahoe held-out drug split. Chinese tech media analyses of report charts also noted C2S-Scale 27B and scGPT at 16.2% and 12.8% signal recovery, respectively.
- **Transparency & Independent Verification Gap**: Public model cards and blog summaries currently only display head-to-head tables against the mean baseline, omitting full per-split tables against STATE-SE, C2S-Scale, TxPert, GEARS, and Tx1. Until independent peer-reviewed reproductions appear, comparative claims remain vendor-reported preprint results.
- **Practical Ceiling**: A 49% capture rate means ~51% of measurable biological signal is still missed. CellGemma is a high-throughput virtual triage engine to narrow tens of thousands of candidates down to a prioritized wet-lab shortlist—not a full-cell physical simulator.

### 2.3 Prospective Wet-Lab Validation: Thyroid Cancer GPNMB CAR-T Sensitization

To test prospective generalization, Google DeepMind and University of Pennsylvania researchers targeted a major bottleneck in solid-tumor CAR-T therapy: low surface antigen density. Using CellGemma, they ran over 1 million virtual simulations across ~20,000 genes and 15,000 compounds (all screened hits unseen in training/eval) to find small molecules that upregulate surface **GPNMB** on resistant thyroid cancer cells.

Of 5 tested candidates in vitro, 3 increased surface GPNMB in at least one cell line. Lead compound **NVP-BHG712** strongly sensitized two resistant lines—B-CPAP (weak baseline response) and IHH-4 (undetectable baseline response)—enabling potent tumor clearance when co-cultured with GPNMB-targeted human CAR-T cells over 48-hour live-cell imaging.

However, a third cell line—**TPC-1**—served as a crucial cautionary counterexample: NVP-BHG712 successfully elevated surface GPNMB on TPC-1, yet yielded minimal CAR-T killing benefit. This highlights three translational gaps between transcriptomic screening and clinical efficacy:

1. Higher mRNA transcription does not guarantee proportional functional surface protein presentation;
2. Cell-intrinsic resistance mechanisms can block CAR-T killing even when target density is sufficient;
3. In vitro dishes cannot model the in vivo tumor microenvironment or check whether the drug also elevates GPNMB on healthy human tissues (risking severe on-target, off-tumor toxicity).

---

## 3. Deep Dive: MedGemma 2 — Toward Clinical Agents & Offline Edge Deployment

Since the original MedGemma launched in 2025, the family has surpassed 10 million downloads, 60,000 users, 1,000+ community fine-tunes, and 2,000+ academic citations (with its foundational medical VLM paper published in _Nature Medicine_ in 2026). MedGemma 2 shifts the paradigm from static Q&A to multi-turn clinical agent orchestration.

### 3.1 Architecture Evolution, Dual-Tier Split & Engineering Best Practices

MedGemma 2 retains Gemma 4's decoder topology (5:1 local-to-global attention ratio, global p-RoPE `p = 0.25` at 1M base frequency, local RoPE at 10k, 262K vocab) and supports `<|think|>` internal reasoning (`<|channel>thought`) when placed at the start of the system prompt. Google splits it into two deployment tiers:

- **MedGemma 2 26B MoE (Hospital Servers / Private Cloud)**: 25.2B total parameters with 128 routed experts (top-8 active) + 1 shared expert, activating only 3.8B parameters per token. It fits on a single 80 GB GPU (A100/H100/RTX PRO 6000, ~58 GB BF16), supports a 256K architectural context (128K validated), and pairs with a ~550M vision encoder for 2D, 3D (CT/MRI slice series), and video inputs (no native audio; pair with MedASR if needed).
- **MedGemma 2 E4B (Workstations & Offline Edge)**: 4.5B active (~8B total) dense model with 128K validated context, a ~150M vision encoder, and a dedicated ~300M native audio encoder accepting 16 kHz clinical dictation clips up to 30 seconds (must be segmented by the host app; no continuous ambient listening). Beyond 16-bit workstation inference (~18 GB), Google ships 4/8-bit mixed-precision `.litertlm` edge builds requiring just 4–5 GB RAM for completely offline execution on 12 GB+ phones (Pixel 11 Pro, Galaxy S26), tablets, and laptops.

Key engineering guidelines from the model card:

1. **Variable Vision Token Budget (`max_soft_tokens`)**: Configurable across 70, 140, 280 (default), 560, and 1,120 tokens—use 1,120 for high-res 2D scans, and 70 or 140 per slice for multi-slice 3D CT/MRI (with triple-window HU RGB normalization) or whole-slide pathology (WSI).
2. **Modality Ordering & Sampling**: Always place images before text and audio after text; use Gemma 4 default sampling (`temperature=1.0, top_p=0.95, top_k=64`).
3. **Turn History Management**: Strip prior `<|channel>thought` blocks in standard multi-turn chat, retaining them only across consecutive tool-calling turns.

### 3.2 Native Clinical Tool Calling & Benchmark Breakdown

MedGemma 2 couples thinking mode with structured function calling to execute three core clinical agent workflows: generating FHIR/SQL queries across EHR and PACS databases, writing sandboxed Python code to compute guideline-based clinical risk scores, and retrieving PubMed or local hospital guidelines with verifiable citations.

![MedGemma 2 clinical tool calling, SQL EHR retrieval, and 4B reasoning benchmarks](cellgemma-medgemma2-2.png)

| Task / Dataset            | Metric           | MedGemma 2 4B | MedGemma 1.5 4B | Gemma 4 E4B | MedGemma 2 26B MoE | Gemma 4 26B |
| :------------------------ | :--------------- | :-----------: | :-------------: | :---------: | :----------------: | :---------: |
| **EHRQA\* (Text)**        | Accuracy (%)     |     97.4      |      89.6       |    97.1     |        97.7        |    97.0     |
| **EHRQA\* (FHIR)**        | Accuracy (%)     |     95.6      |      58.0       |    94.6     |        95.2        |    94.7     |
| **EHRNoteQA**             | Accuracy (%)     |     93.7      |      80.4       |    92.1     |        95.0        |    94.3     |
| **DischargeMe (Brief)**   | Composite (0–10) |     7.08      |      5.93       |    7.09     |        7.29        |    7.31     |
| **DischargeMe (Summary)** | Composite (0–10) |     7.35      |      4.59       |    7.26     |        7.58        |    7.49     |

> Note: Figures from official Hugging Face model cards and Cloud Model Garden tables; \* denotes Google internal evaluation sets.

Three pragmatic takeaways emerge:

- **Genuine Post-Training Gains in Tools & Grounding**: At matched scale, MedGemma 2 26B MoE leads Gemma 4 26B by 5 points on `MedAgentBench` (86.3% FHIR task success). On sandboxed Python calculation (`MedCalc-Bench Verified`), the 4B model jumps from 37.9% to 59.1% (+56% relative), and 26B MoE reaches 72.8%. Grounded Clinical QA accuracy rises +5% (26B MoE, 95.6%) and +11% (E4B, 94.8%) over Gemma 4 bases.
- **Separating Gemma 4 Base Gains from Medical Fine-Tuning**: While MedGemma 2 4B leaps past MedGemma 1.5 4B on FHIR QA (95.6% vs. 58.0%) and discharge summaries (7.35 vs. 4.59), it tracks almost identically to the general-purpose Gemma 4 E4B base (94.6% and 7.26). The real differentiator for MedGemma 2 is medical knowledge precision (4B MedQA +8.3 pp over base), tool orchestration, and citation grounding.
- **Hard Ceilings on Autonomous SQL & Complex Reasoning**: On `AgentEHR` SQL retrieval, even the flagship 26B MoE scores only 30.7 F1 (common) and 26.5 F1 (rare). On open-ended diagnostic reasoning (`MedCaseReasoning`), the 4B model scores 23.2% (26B text-only score not published on the model card). Autonomous open-ended SQL querying or unverified diagnosis remains unsafe without deterministic API wrappers and clinician review.

### 3.3 The Imaging Trade-off: Dropping MedSigLIP

MedGemma 1 and 1.5 relied on **MedSigLIP**, a vision encoder specifically pretrained on de-identified medical imaging (chest X-rays, dermatology, ophthalmology, pathology). To support Gemma 4's flexible aspect ratios and variable vision token budgets, MedGemma 2 switched to **Gemma 4's native vision encoders**, which Google explicitly notes lack standalone medical pretraining.

![Trade-off of dropping MedSigLIP: localization gains vs. 4B 2D classification regression](cellgemma-medgemma2-3.png)

The result is sharply polarized:

- **Localization Surged**: On `Chest ImaGenome` anatomical bounding-box IoU, MedGemma 2 4B jumped from 38.0 (v1.5) to **53.7** (26B MoE: **54.2**).
- **4B 2D Classification Regressed**: With its smaller 150M general vision encoder, MedGemma 2 4B regressed across fine-grained 2D classification versus MedGemma 1.5 4B—`MIMIC-CXR` dropped 3.2 pp (86.3 vs. 89.5), `US-DermMCQA` dropped 5.0 pp (68.5 vs. 73.5), and `PathMCQA` dropped 6.7 pp (63.3 vs. 70.0). Even the 26B MoE (550M encoder), while surpassing 1.5 4B on chest X-ray (89.8) and dermatology (77.2), still trails 1.5 4B on histopathology `PathMCQA` (68.0 vs. 70.0).

Additionally, while the model card lists sections for 3D CT/MRI and 4B native medical audio dictation, quantitative benchmark scores for 3D imaging (`CT-RATE`) and audio dictation have not yet been publicly disclosed—teams should benchmark locally on de-identified internal data before assuming superiority over MedGemma 1.5 or MedASR.

---

## 4. Deployment, Licensing Compliance & Decision Checklist

Both models prioritize local, privacy-preserving execution without sending sensitive genomic data or Protected Health Information (PHI) to external public clouds.

### 4.1 Hardware & Inference Ecosystem

| Model & Precision                        | Memory / VRAM | Recommended Hardware                                                                           | Supported Frameworks                                                                    | Primary Use Case                                                       |
| :--------------------------------------- | :------------ | :--------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------- | :--------------------------------------------------------------------- |
| **CellGemma (`bfloat16`)**               | ~18 GB VRAM   | Single workstation GPU (24 GB+; 4-bit bitsandbytes fits 16 GB T4)                              | Hugging Face Transformers, Google Colab, Google AI Studio                               | Local lab virtual drug & CRISPR perturbation screening                 |
| **MedGemma 2 26B MoE (`bfloat16`)**      | ~58 GB        | Single 80 GB+ GPU (A100 80GB / H100 / RTX PRO 6000); community `ggml-org` Q4_K_M GGUF ~17.5 GB | HF Transformers, vLLM, Ollama, llama.cpp, Unsloth, MLX, Vertex AI Model Garden          | Hospital private-cloud high-throughput agents & advanced imaging       |
| **MedGemma 2 E4B (`bfloat16`)**          | ~18 GB        | Single 24 GB+ GPU (L4 / RTX 4090) or 24 GB+ MacBook Pro                                        | Same as above (full-precision fine-tuning & quantization export)                        | Lossless baseline eval & departmental workstation fine-tuning          |
| **MedGemma 2 E4B (`4/8-bit .litertlm`)** | ~4–5 GB       | 12 GB+ devices (Pixel 11 Pro, Galaxy S26, Android/iOS/desktop CPU/GPU/Pixel TPU)               | LiteRT-LM (CLI / OpenAI-compatible `litert-lm serve` / Kotlin, Swift, Python, C++ SDKs) | Rural/low-connectivity clinics, air-gapped networks, bedside dictation |

Note that LiteRT-LM currently supports E4B across mobile and desktop targets, while workstation-class LiteRT-LM support for 26B MoE remains under evaluation.

### 4.2 Licensing & Regulatory Red Lines

- **CellGemma (Apache 2.0)**: Both weights and code are ungated under Apache 2.0—free for commercial modification and closed integration. Risk is purely scientific: predictions are preclinical hypothesis prioritization only.
- **MedGemma 2 (HAI-DEF Terms of Use)**: While companion GitHub code is Apache 2.0, model weights are gated under HAI-DEF Terms of Use and Prohibited Use Policy. Commercial products are permitted, subject to four strict mandates:
  1. **No Unvalidated Clinical Use**: Never deploy for diagnosis, treatment, or patient management without task-specific fine-tuning, local clinical validation, and clinician oversight.
  2. **Regulatory & "Non-Manufacturer" Firewall**: Downstream terms must flow through; if your product falls under medical device regulations (e.g., FDA CDS/SaMD), you must secure clearance independently and never use the model in a way that positions Google as a medical device manufacturer.
  3. **As-Is, Indemnification & Remote Restriction**: Weights carry no warranties; developers must indemnify Google against third-party or regulatory claims, and Google retains rights to restrict access upon breach.
  4. **Production Evidence & HIPAA BAA**: Cited deployments (e.g., Jacaranda Health PROMPTS in Tanzania, AIIMS New Delhi) belong to earlier MedGemma generations—MedGemma 2 itself has no published clinical production deployments yet. For HIPAA-covered PHI on Google Cloud Vertex AI, organizations must execute a Business Associate Agreement (BAA) first.

### 4.3 Technical Team Decision Checklist

- **Early Oncology, Target Discovery & Drug Combinations**: Deploy **CellGemma** on a 24 GB GPU. Lock the official prompt template, budget for retraining Stage-2 `ExpressionDecoder` on new sequencing platforms, and validate across transcriptomic, surface-protein, and functional killing endpoints to catch TPC-1-style decoupling.
- **Hospital Clinical Agents, EHR Retrieval & Guideline Grounding**: Choose **MedGemma 2 26B MoE** on an 80 GB GPU. Leverage its 86.3% FHIR execution and 95.6% grounding accuracy, but wrap SQL access in deterministic APIs rather than allowing unconstrained open-ended SQL generation (`AgentEHR` F1 is 30.7).
- **Low-Resource Clinics & Offline Bedside Assistants**: Choose **MedGemma 2 E4B (LiteRT-LM 4/8-bit)**. Fits in 4–5 GB RAM with 128K context and 30 s dictation, but restrict scope to structured intake, triage, and guideline lookup given its 23.2% `MedCaseReasoning` ceiling.
- **Pure 2D Pathology, Dermatology, or Chest X-Ray Classification**: Do **not** blindly upgrade from MedGemma 1.5 to MedGemma 2 4B. Retain **MedSigLIP** or **MedGemma 1.5 4B** for pure 2D classification/retrieval, or fine-tune and benchmark **MedGemma 2 26B MoE** on your own specialty dataset first.
