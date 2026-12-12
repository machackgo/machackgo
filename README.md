# Mohammed Mubashir Uddin Faraz

**AI / ML Engineer · LLM fine-tuning and knowledge distillation · Agentic AI and RAG · MLOps and cloud**

M.S. in Artificial Intelligence at [Worcester Polytechnic Institute](https://www.wpi.edu/) (expected Aug 2027).
I train, distil and evaluate large language models, build agentic and retrieval systems that stay grounded in
evidence, and ship them as tested, deployed software.

[LinkedIn](https://www.linkedin.com/in/mohammed-mubashir-uddin-faraz-a74675259/) ·
[Hugging Face](https://huggingface.co/MOHDMUBASHIR) ·
[VeriBridge AI (live)](https://veribridgeai.com)

| Area | What I have built |
|---|---|
| **AI and ML engineering** | End-to-end model work in PyTorch and Hugging Face, from data to training, evaluation and release |
| **LLM fine-tuning** | LoRA, QLoRA (4-bit NF4), PEFT and supervised fine-tuning (SFT): Gemma-3-1B, Qwen2.5-1.5B, Qwen3.5-2B and a 27B student |
| **Knowledge distillation** | Logit-level teacher distillation with a bucketed KL loss, verified self-training and termination-aware variants at 27B |
| **Agentic AI and RAG** | Tool-calling agents with deterministic guards and human approval gates; BM25, embedding and hybrid retrieval |
| **AI research** | Pre-registered study design, exploratory vs confirmatory evidence, negative results reported as such |
| **HPC and GPU engineering** | Slurm and Apptainer on a university A30 cluster; a 173 GB FP8 teacher scored on one 24 GB GPU; deterministic two-GPU QLoRA |
| **MLOps and DevOps** | Docker, GitHub Actions CI, image registries, reproducible runs, monitoring with Prometheus and Grafana |
| **Microsoft Azure and cloud** | Production API on Azure Container Apps (custom domain, managed TLS, scale to zero); Google Cloud Run and AWS projects |
| **Full-stack engineering** | FastAPI, Next.js / React / TypeScript, Supabase PostgreSQL with row-level security, a Chrome extension |
| **Data engineering** | SQL migrations and data pipelines, provenance tracking, public crash-data pipelines for risk modelling |

---

## Featured work

### 1. [VeriBridge AI](https://github.com/machackgo/veribridge-ai) — evidence platform for hiring, live in production

A full-stack product that turns a student's project work into evidence a recruiter can inspect: GitHub repository
analysis, website proofs recorded by a Chrome extension and re-checked with Playwright, document proofs, a recorded
"Project Defense" Q&A, a Verified Build Report per project and a public Work Passport.

- **Production (Dec 2026):** the API runs on **Microsoft Azure Container Apps**. A Docker image is built and tested by
  GitHub Actions, served at `api.veribridgeai.com` with a managed TLS certificate, and scales to zero. The website is on
  Vercel and the data on Supabase.
- **Verified on the live domain:** 38/38 production API checks (13 public smoke checks and 25 signed-in workflows), and
  76/76 page loads on desktop and mobile. The evidence and the deployment and rollback runbook are in the repository.
- **Engineering:** FastAPI, Next.js 16 / React 19 / TypeScript, Supabase Auth and PostgreSQL (78 migrations, RLS on every
  migrated table), Chrome Manifest V3 extension ([Chrome Web Store](https://chromewebstore.google.com/detail/veribridge-website-proof/gdogdgnaioldjldljniffcmkcdpdjlme)),
  over 5,180 API tests and about 1,950 web unit tests.

`Python` `FastAPI` `Next.js` `TypeScript` `Supabase` `PostgreSQL` `Docker` `Azure Container Apps` `GitHub Actions` `Playwright`

### 2. [CS541-ULTRON-Team-Research](https://github.com/machackgo/CS541-ULTRON-Team-Research) — when should a reasoning model stop?

WPI CS541 Deep Learning team research (Fall 2026), which I led as team lead and 27B track owner. Self-training, teacher
distillation and termination training for code-reasoning LLMs from 0.6B to 27B parameters, with all four members' code
and the released models.

- **My 27B track:** a 173 GB FP8 mixture-of-experts teacher scored on one 24 GB A30 by a layer-streamed forward pass; a
  Qwen3.8-27B QLoRA student trained across two A30s; bit-identical deterministic resume; sandboxed code verification.
- **Results are exploratory.** The teacher's stop signal turned out to be nearly binary, and the registered confirmatory
  evaluation was not completed, so no confirmatory result is claimed.
- **Team:** Mina Fahmy (4B track), Janhavi Gajanan Belnekar (0.6B and 1.7B tracks) and Sandhia Maheshwari (distillation
  efficiency). Their code is published with their permission and remains theirs.

`PyTorch` `Transformers` `PEFT / QLoRA` `bitsandbytes` `Knowledge distillation` `Slurm` `Apptainer`

### 3. [ULTRON-VERLX](https://github.com/machackgo/ULTRON-VERLX) — the 27B distillation stack and adapters

My original release of the 27B training and evaluation code (640 CPU tests) and the model cards for the 27B LoRA adapters
on Hugging Face: [S](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-S) · [D1](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-D1) ·
[D2-pilot](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-D2) · [pilot runs](https://huggingface.co/MOHDMUBASHIR/ULTRON-Pilot-Models) ·
[intermediate adapters](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-Intermediate-Adapters).

### 4. [Resume-AI](https://github.com/machackgo/Resume-AI) — evidence-grounded job-application agent

Component-aware RAG over a candidate's own evidence: the LLM proposes, deterministic validators decide, and every
irreversible step stays with a human. MiniLM embeddings with exact character offsets, requirement decomposition,
a claim validator, supervised agents and database triggers that refuse a submission without recorded approval.
Synthetic data only; 387 CPU tests.

`RAG` `sentence-transformers` `Agents` `Human-in-the-loop` `SQLite` `pytest`

### 5. [llm-fine-tuning-lora-qlora](https://github.com/machackgo/llm-fine-tuning-lora-qlora) — LoRA vs QLoRA on Gemma-3-1B

Parameter-efficient fine-tuning for extractive QA with abstention (SQuAD v2), plus BM25 retrieval on SciQ, measured on a
single T4. LoRA r=8 raised Exact Match from 64 to 74 and abstention on unanswerable questions from 24% to 74% while
training 0.65% of the parameters; QLoRA cut loaded weights from 1.86 GB to 1.47 GB but peak training memory only from
9.76 GB to 9.00 GB. Adapter: [gemma-3-1b-it-squad2-lora-r8](https://huggingface.co/MOHDMUBASHIR/gemma-3-1b-it-squad2-lora-r8).

`PEFT` `LoRA` `QLoRA` `bitsandbytes` `BM25` `Hugging Face`

### 6. [agentic-ai-trading-system](https://github.com/machackgo/agentic-ai-trading-system) — tool-using LLM paper-trading agent

Qwen2.5-1.5B-Instruct with a LoRA adapter, multi-turn tool calls for prices, indicators and news, BM25 reflection memory,
and a deterministic risk layer between every proposal and the (paper-only) broker API. Results are reported honestly:
the agent lost money in every setting evaluated. Adapter:
[qwen2.5-1.5b-trading-agent-lora](https://huggingface.co/MOHDMUBASHIR/qwen2.5-1.5b-trading-agent-lora).

`Tool calling` `LoRA` `BM25` `Risk guards` `Alpaca paper API`

### Hackathon: [Code Metal Forge — Team 15 search-and-rescue ground robot](https://github.com/CodeMetalForge-Hackathon/Team-15-SAR-ground-robot)

Team project at the Code Metal Forge Hackathon (Nov 2026). I was the team's integrator and software / ML lead: perception,
LiDAR and ranging services, a guarded Qwen advisory client with deterministic fallback, a dual-robot rescue simulation
(1,540 simulated runs), CI workflows and documentation. Team adapter:
[team15-qwen3.5-2b-rescue-mission-lora](https://huggingface.co/MOHDMUBASHIR/team15-qwen3.5-2b-rescue-mission-lora)
(evaluated on a synthetic benchmark; the live demo used the base model with RAG).

---

## ULTRON repositories: which one to open

| Repository | What it is |
|---|---|
| [CS541-ULTRON-Team-Research](https://github.com/machackgo/CS541-ULTRON-Team-Research) | **Start here.** The complete team project: all four tracks, models, report artifact map |
| [ULTRON-VERLX](https://github.com/machackgo/ULTRON-VERLX) | The original 27B code release and model cards (the team repository contains a superset of this code) |
| [CS541-ULTRON-Final-Project](https://github.com/machackgo/CS541-ULTRON-Final-Project) | Earlier public team release, kept for its history; superseded by the team repository |
| [Hugging Face collection](https://huggingface.co/collections/MOHDMUBASHIR/ultron-verl-x-termination-aware-distillation) | Released adapters, including Mina Fahmy's 4B models (credited to her) |

---

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [Boston accident-risk rerouting (Google Cloud)](https://github.com/machackgo/boston-smart-accident-risk-rerouting-google-cloud) | Four-person team project: accident-risk model on MassDOT crash data (2015–2024) served as an API and used to rank alternative routes | FastAPI, Cloud Run, Cloud SQL, scikit-learn |
| [Boston rerouting — MLOps edition](https://github.com/machackgo/boston-smart-accident-risk-rerouting-mlops) | Containerised serving and deployment variant of the same system | Docker, FastAPI |
| [CS3 QA monitoring](https://github.com/machackgo/cs3-qa-monitoring) | Prometheus/Grafana monitoring for two QA services ([API-based](https://github.com/machackgo/qa-api), [local model](https://github.com/machackgo/qa-local)) | Docker, Prometheus, Grafana, GitHub Actions |
| [Object detection app](https://github.com/machackgo/cs1-object-detection) | Gradio app for DETR ResNet-50 inference, deployed as a [Hugging Face Space](https://huggingface.co/spaces/MOHDMUBASHIR/cs1-object-detection) | Gradio, Hugging Face |
| [Posture detection](https://github.com/machackgo/Posture_Detection) | Webcam posture classification from MediaPipe pose landmarks | OpenCV, MediaPipe, scikit-learn |
| [Stroke prediction](https://github.com/machackgo/Stroke-Prediction-Model-) | Decision-tree risk model with evaluation (ROC/PR) and a web front end | scikit-learn, TypeScript |
| [FightingICE CNN agent](https://github.com/machackgo/Fighting_ICE_Using_CNN) | CNN-based agent for the FightingICE game, trained from visual game state | Python, TensorFlow/Keras |
| [CPA completion forecaster](https://github.com/machackgo/Hackathon_CPA_Forecaster) | Hackathon build: random-forest classifier behind a Next.js app | scikit-learn, Next.js |

---

## Skills

- **LLMs and ML:** PyTorch, Hugging Face Transformers, PEFT (LoRA, QLoRA), SFT, knowledge distillation, post-training,
  reasoning models, model evaluation and optimization (4-bit quantization, memory-bounded training), scikit-learn
- **Agents and retrieval:** tool calling, guarded agent loops, human-in-the-loop approval, RAG, BM25, sentence embeddings,
  hybrid retrieval
- **Infrastructure:** Slurm, Apptainer, A30 GPUs, Docker, GitHub Actions, GHCR, Azure Container Apps, Google Cloud Run,
  AWS, Terraform, Ansible, Prometheus, Grafana
- **Software and data:** Python, TypeScript, Java, SQL, FastAPI, Next.js, React, PostgreSQL / Supabase, SQLite, Playwright

<sub>AI coding assistants were used in several of these projects under my direction and review; the repositories say where.</sub>
