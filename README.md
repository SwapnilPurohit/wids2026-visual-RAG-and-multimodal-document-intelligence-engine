![Project Banner](assets/banner.png)

# Visual RAG & Multimodal Document Intelligence Engine

**IIT Bombay WiDS 6.0 Guided Project** | 6 Weeks | Python | Google Colab / Kaggle (Free Tier)

## Why This Project?

Standard Retrieval-Augmented Generation (RAG) pipelines follow a familiar recipe: run OCR or a PDF parser to dump pages into plain text, split that text into fixed-size chunks, embed the chunks, and retrieve the top-$k$ matches.

That pipeline breaks as soon as documents look like real-world knowledge—research papers, financial reports, engineering manuals, and slide decks:

- **Charts & Plots:** Trends, axis values, and legends vanish or turn into disordered labels.
- **Multi-Column Tables:** Row/column alignment collapses into unreadable token soup.
- **Equations & Diagrams:** Mathematical notation (`\frac`, subscripts, Greek symbols) and architecture schematics are stripped or garbled.
- **Context Splits:** Splitting across arbitrary character boundaries separates captions from figures and headers from rows.

In this project, you will build the classic text-RAG baseline first, systematically document where and why it fails, and then replace it piece by piece with a **vision-native multimodal document intelligence system**:

1. **Patch-level visual retrieval** (ColPali / ColQwen) directly over page images—no brittle OCR required.
2. **Vision-Language Model (VLM) reasoning** with **exact bounding-box visual grounding** back to the source region.
3. **Anti-hallucination verification** using claim-level faithfulness checks and strict abstention when evidence is missing.
4. **Quantitative benchmarking** comparing flat Text-RAG against Verified Visual RAG, shipped inside an interactive web app (Streamlit / Gradio).

---

## 6-Week Roadmap

> **Note:** This repository starts with **Week 1** unlocked. Modules for **Weeks 2–6** unlock progressively each week as we move through the guided project.

| Week | Focus | Core Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **Week 1** | Embeddings, Vector Search & Classic Text-RAG Baseline (Onboarding + Build) | Working `PyMuPDF` + `all-MiniLM-L6-v2` + `FAISS` pipeline & 10-query failure log | [Unlocked (`week-1/`)](week-1/README.md) |
| **Week 2** | Failure Analysis on Visually Dense PDFs & Intro to Vision-Language Models | Categorized failure taxonomy & first VLM page-image Q&A experiments | Unlocks Week 2 |
| **Week 3** | Visual Document Retrieval with Patch-Level VLM Embeddings (ColPali / ColQwen) | Late-interaction (MaxSim) visual retriever over rendered PDF pages | Unlocks Week 3 |
| **Week 4** | VLM Multimodal Reasoning & Exact Bounding-Box Visual Grounding | Grounded answers with highlighted region bounding boxes on source pages | Unlocks Week 4 |
| **Week 5** | Anti-Hallucination Engine (Claim-Level Faithfulness Verification & Strict Abstention) | Claim decomposition, evidence verification, and calibrated abstention | Unlocks Week 5 |
| **Week 6** | Quantitative Benchmarking (Flat Text RAG vs. Verified Visual RAG) & Interactive Web App | Evaluation report (Recall@k, faithfulness, abstention) + Streamlit/Gradio app | Unlocks Week 6 |

---

## Repository Structure

```text
.
├── assets/                 # Project visual assets (drop banner.png here)
├── week-1/
│   ├── README.md           # Week 1 learning guide, curated readings & milestone
│   ├── starter_text_rag.ipynb  # Colab-ready baseline Text-RAG notebook
│   └── failure_log_template.md # Structured template for logging Text-RAG failures
├── requirements.txt        # Minimal Week 1 Python dependencies
├── .gitignore              # Standard Python / Jupyter / cache exclusions
└── README.md               # Project overview & roadmap
```

---

## Quickstart Setup

All GPU-heavy work in later weeks runs on **free Google Colab or Kaggle notebooks**. Week 1 runs comfortably on CPU (either locally or in Colab).

### Option A: Google Colab (Recommended for Onboarding)

1. Fork or clone this repository to your GitHub account.
2. Open **Google Colab** (`colab.research.google.com`) and upload `week-1/starter_text_rag.ipynb` (or open it directly from your GitHub fork).
3. Run the installation cell at the top of the notebook—no paid API keys are required to test PDF extraction, embedding, and FAISS retrieval.

### Option B: Local Python Environment

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd <repo-folder>

# 2. Create and activate a virtual environment
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows (PowerShell):
.venv\Scripts\Activate.ps1

# 3. Install Week 1 dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook week-1/starter_text_rag.ipynb
```

---

## Start Here

Head straight to **[Week 1: Embeddings, Vector Search & Classic Text-RAG Baseline](week-1/README.md)** for your onboarding readings, starter notebook walkthrough, and Week 1 milestone instructions.
