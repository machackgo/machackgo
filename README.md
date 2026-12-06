# Mohammed Mubashir Uddin Faraz

M.S. Artificial Intelligence student at [Worcester Polytechnic Institute](https://www.wpi.edu/) (expected Aug 2027).
I build and study large language models: **reasoning, knowledge distillation and evaluation**, and the infrastructure
that makes ML experiments reproducible.

**Research interests:** LLM reasoning and termination · knowledge distillation · deep learning · reinforcement learning ·
NLP and retrieval · MLOps and reproducible ML infrastructure

[LinkedIn](https://www.linkedin.com/in/mohammed-mubashir-uddin-faraz-a74675259/) ·
[Hugging Face](https://huggingface.co/MOHDMUBASHIR) ·
[ULTRON / VERL-X research code](https://github.com/machackgo/ULTRON-VERLX)

---

## Flagship research

### [ULTRON / VERL-X](https://github.com/machackgo/ULTRON-VERLX) — teaching reasoning models when to stop thinking

WPI CS541 (Deep Learning) group project, which I led: training, distillation and the released 27B models. Reasoning LLMs
often fail on code because they do not *stop*: they exhaust their reasoning budget or close too early. ULTRON asks
whether a large teacher's own stop signal (its probability of `</think>`) can be distilled into a 27B student.

- **27B distillation on 24 GB GPUs** — a 173 GB FP8 mixture-of-experts teacher scored on one A30 by a layer-streamed
  forward pass; a Qwen3.8-27B QLoRA student trained across two A30s with host-staged placement.
- **Methods** — verified self-training (S), logit-level teacher distillation with a bucketed KL that keeps an exact
  `</think>` bucket (D1), a termination-aware variant that trains on traces cut at teacher-ranked, sandbox-verified stop
  points (D2: designed and implemented, withdrawn before training), and an exploratory stop-token-weighted pilot
  (D2-pilot, trained).
- **Research engineering** — bit-identical deterministic resume, diagnosis of silent GPU-to-GPU weight corruption,
  sandboxed code verification, held-out isolation, leakage screening and pre-registered decision rules enforced in code.
- **Findings so far** — the teacher's stop signal turned out to be nearly binary, so the registered D2 arm was withdrawn
  before training. A 10-task exploratory comparison found every trained arm passing 7 of 10 tasks but stopping on its
  own in only 2–3, so the reasoning budget, not the training method, decided how most attempts ended (the base model
  was not part of that comparison, so no training effect is shown). The registered
  confirmatory evaluation was **not completed**, and no confirmatory result is claimed.

**Released:** code and 640 CPU tests ([GitHub](https://github.com/machackgo/ULTRON-VERLX)); 27B LoRA adapters on Hugging Face —
[S](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-S) · [D1](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-D1) ·
[D2-pilot](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-D2) · [pilot runs](https://huggingface.co/MOHDMUBASHIR/ULTRON-Pilot-Models) ·
[intermediate adapters](https://huggingface.co/MOHDMUBASHIR/ULTRON-27B-Intermediate-Adapters); the intermediate and exploratory
reports ([reports](https://github.com/machackgo/ULTRON-VERLX/tree/main/reports)).

`PyTorch` `Transformers` `PEFT/QLoRA` `bitsandbytes` `Knowledge distillation` `Slurm/HPC` `Apptainer`

---

## Engineering projects

### [VeriBridge AI](https://github.com/machackgo/veribridge-ai) — AI-assisted verification and evidence platform for hiring

A full-stack platform that turns a student's project work into evidence a recruiter can inspect. Students attach
proof to a project; the system analyses it and produces a **Verified Build Report** with evidence labels for each
claimed skill. Students choose what to publish on a public **Work Passport**, and recruiters search and compare
published passports.

- **Evidence workflows** — GitHub repository analysis through the GitHub API; website proofs recorded with a Chrome
  extension and re-checked with Playwright browser runs and sentence-transformer similarity; PDF/DOCX document
  proofs; a recorded "Project Defense" Q&A; candidate attribution kept separate from project evidence; optional LLM
  claim synthesis with a deterministic fallback.
- **Architecture** — Python/FastAPI API; Next.js 16 / React 19 / TypeScript web app on Vercel; Supabase Auth and
  PostgreSQL (78 ordered SQL migrations) with Supabase Storage; a Chrome Manifest V3 recorder extension
  ([published on the Chrome Web Store](https://chromewebstore.google.com/detail/veribridge-website-proof/gdogdgnaioldjldljniffcmkcdpdjlme))
  whose recorder contract is shared with the web app's tests.
- **Security controls** — JWT verification that fails closed on unexpected algorithms, ownership and role checks in
  application code, Row Level Security on every migrated table as defence in depth, random-token public links that resolve
  only while the owner's passport is public, response filtering for emails, storage paths and internal IDs,
  production startup guards (no demo fallback, no wildcard CORS), and baseline security headers.
- **Testing** — about 5,180 API tests (pytest), about 1,950 web unit tests (Vitest), extension tests and Playwright
  end-to-end suites; production database policies were audited and hardened before release.

Status: the website at [veribridgeai.com](https://veribridgeai.com) is live in **portfolio-preview mode**. The
hosted API is currently paused, so sign-in workspaces, shared reports and other backend-dependent features are
temporarily unavailable; the landing page and its product demonstration (sample data) work, and the full system
runs locally from the repository. Source is MIT-licensed.

`Python` `FastAPI` `Next.js` `TypeScript` `Supabase` `PostgreSQL` `Playwright` `Chrome Extension`

### [Resume AI](https://github.com/machackgo/Resume-AI) — evidence-grounded RAG for job applications

A retrieval and generation pipeline that tailors application documents only from verifiable evidence about the
candidate, with a human approving every step that leaves the system.

- **Retrieval** — MiniLM sentence embeddings, structural chunking with exact character offsets, provenance on every
  chunk, semantic / BM25 / hybrid retrieval with reciprocal rank fusion, and requirement decomposition so each part
  of a job description retrieves its own evidence.
- **Grounding** — every generated document goes through a claim validator: banned or disputed claims, numbers that
  do not appear in the evidence, and ongoing work presented as finished all fail validation.
- **Workflow** — job-description matching and an SQLite application tracker whose database triggers refuse a
  submission without the candidate's recorded approval. The system never submits an application by itself.

A synthetic, CPU-only demo and about 300 tests run with `pytest` in a few seconds.

`Python` `sentence-transformers` `RAG` `SQLite` `Qwen` `pytest`

---

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [Boston accident-risk rerouting (Google Cloud)](https://github.com/machackgo/boston-smart-accident-risk-rerouting-google-cloud) | Four-person team project: accident-risk model on MassDOT crash data (2015–2024) served as an API and used to rank alternative routes | FastAPI, Cloud Run, Cloud SQL, scikit-learn |
| [Boston rerouting — MLOps edition](https://github.com/machackgo/boston-smart-accident-risk-rerouting-mlops) | Containerised serving and deployment variant of the same system | Docker, FastAPI |
| [CS3 QA monitoring](https://github.com/machackgo/cs3-qa-monitoring) | Prometheus/Grafana monitoring for two QA services ([API-based](https://github.com/machackgo/qa-api), [local model](https://github.com/machackgo/qa-local)) — MLOps coursework | Docker, Prometheus, Grafana, GitHub Actions |
| [Object detection app](https://github.com/machackgo/cs1-object-detection) | Gradio app for DETR ResNet-50 inference, deployed as a [Hugging Face Space](https://huggingface.co/spaces/MOHDMUBASHIR/cs1-object-detection) | Gradio, Hugging Face |
| [Posture detection](https://github.com/machackgo/Posture_Detection) | Webcam posture classification from MediaPipe pose landmarks | OpenCV, MediaPipe, scikit-learn |
| [Stroke prediction](https://github.com/machackgo/Stroke-Prediction-Model-) | Decision-tree risk model with evaluation (ROC/PR) and a web front end | scikit-learn, TypeScript |
| [FightingICE CNN agent](https://github.com/machackgo/Fighting_ICE_Using_CNN) | CNN-based agent for the FightingICE game, trained from visual game state | Python, TensorFlow/Keras |
| [CPA completion forecaster](https://github.com/machackgo/Hackathon_CPA_Forecaster) | Hackathon build: random-forest classifier behind a Next.js app | scikit-learn, Next.js |
| [Rescue-mission LoRA adapter](https://huggingface.co/MOHDMUBASHIR/team15-qwen3.5-2b-rescue-mission-lora) | Code Metal Forge Hackathon (Nov 2026), team adapter: Qwen3.5-2B LoRA for advisory mission-step generation | PEFT, Qwen |

---

## Skills

- **ML / LLMs:** PyTorch, Hugging Face Transformers, PEFT (LoRA/QLoRA), knowledge distillation, model evaluation, scikit-learn
- **NLP / retrieval:** RAG, sentence embeddings, semantic search, evidence provenance
- **Systems:** Python, Java, SQL, TypeScript, Linux, Slurm/HPC, FastAPI, Next.js, PostgreSQL/Supabase, Docker/Compose, GitHub Actions
- **Cloud / MLOps:** Google Cloud Run, AWS and Azure coursework, Terraform, Ansible, Prometheus, Grafana
