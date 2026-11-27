# Week 1: Embeddings, Vector Search & Classic Text-RAG Baseline

Welcome to Week 1! No prior RAG, computer vision, or LLM experience is required. By the end of this week, you will understand how classic text-based Retrieval-Augmented Generation (RAG) works from first principles, build a working baseline in Python, and collect concrete evidence of where flat text pipelines break on visually rich PDFs.

---

## Learning Objectives

1. **Chunking:** Understand why long PDFs must be split into smaller overlapping passages before indexing, and how fixed-size boundaries affect context continuity.
2. **Dense Embeddings:** Build intuition for how models like `all-MiniLM-L6-v2` map variable-length text into fixed-dimensional vectors (`384`-d) where semantic similarity corresponds to geometric proximity.
3. **Cosine Similarity:** Understand how normalizing vectors to unit length turns inner product (`IndexFlatIP`) into cosine similarity for ranking relevant passages.
4. **FAISS Vector Indexing:** Use Meta's FAISS (`faiss-cpu`) to store chunk vectors and run fast top-$k$ nearest-neighbor search.
5. **End-to-End Text-RAG & Failure Diagnosis:** Connect PDF extraction (`PyMuPDF`), retrieval, and a pluggable answer step—then stress-test the pipeline on charts, tables, and equations.

---

## Core Concepts (Intuition First)

```text
PDF Pages ─▶ PyMuPDF Text Extraction ─▶ Overlapping Chunks ─▶ Sentence-Transformer ─▶ FAISS Index
                                                                                          │
User Query ─▶ Sentence-Transformer ─────────────────────────▶ Top-k Cosine Search ◀───────┘
                                                                        │
                                                                        ▼
                                                        Prompt Context + LLM Answer
```

- **Why overlap chunks?** A fact or sentence near the boundary of a 500-character window could be cut in half; a 100-character overlap preserves local continuity (though it still cannot fix broken tables or missing plots).
- **Why normalize embeddings?** Two vectors pointing in the same direction have cosine similarity `1.0` regardless of magnitude. With L2-normalized vectors, dot product equals cosine similarity, so `faiss.IndexFlatIP` directly returns cosine similarity scores.
- **Why start with Text-RAG?** You cannot appreciate—or rigorously benchmark—a Visual RAG engine without first seeing the exact failure modes of OCR and text extraction.

---

## Curated Reading & Watching List

Work through these resources in order—start with the conceptual RAG guides, skim the tool quickstarts before running the notebook, and finish with the ColPali preview to see where Week 3 is headed.

### 1. RAG Foundations
- **IBM Guide to RAG:** https://www.ibm.com/think/topics/retrieval-augmented-generation
- **Pinecone RAG Overview:** https://www.pinecone.io/learn/retrieval-augmented-generation/
- **Hugging Face Advanced RAG Cookbook:** https://huggingface.co/learn/cookbook/en/advanced_rag

### 2. Embeddings & Vector Search Tooling
- **Sentence-Transformers Quickstart:** https://github.com/huggingface/sentence-transformers/blob/main/docs/quickstart.rst
- **FAISS Official Wiki:** https://github.com/facebookresearch/faiss/wiki

### 3. Sneak Peek: Why Vision-Native RAG?
- **ColPali Blog (Sneak Peek):** https://huggingface.co/blog/manu/colpali
- **ColPali Paper (arXiv):** https://arxiv.org/abs/2407.01449
- **Vision-Native Document RAG Video:** https://www.youtube.com/watch?v=tWws0FR_EEQ

---

## Week 1 Milestone

Your goal this week is to build the baseline and empirically expose its blind spots.

### Step-by-Step Instructions

1. **Collect 3–5 visually dense PDFs**
   Choose PDFs that mix prose with visual elements—for example:
   - Machine learning or STEM papers (architecture diagrams, bar/line plots, equations)
   - Annual/financial reports (multi-column tables, KPI charts)
   - Technical datasheets or lecture slides (schematics, comparison matrices)

2. **Run [`starter_text_rag.ipynb`](starter_text_rag.ipynb)**
   - Open the notebook in Google Colab or local Jupyter.
   - Point it to your 3–5 PDFs (or upload them in Colab).
   - Run extraction, overlapping chunking, embedding generation, and FAISS indexing.
   - *(Optional)* Plug in a free-tier LLM API key (or use the built-in zero-key context inspection / local HF option) to generate answers from the retrieved chunks.

3. **Design 10 Test Queries**
   Write **10 concrete questions** with known ground-truth answers from your PDFs:
   - **5 Pure Text Queries:** Answers explicitly stated in body paragraphs (e.g., definitions, stated hyperparameters, qualitative claims).
   - **5 Visual / Structured Queries:** Answers that require reading a **chart/plot**, **multi-column table**, **equation**, or **diagram**.

4. **Log Your Findings in [`failure_log_template.md`](failure_log_template.md)**
   - Copy or edit `failure_log_template.md` (you can also export rows directly from the helper cell in `starter_text_rag.ipynb`).
   - Record all 10 queries—especially the failures—tagging each failure mode (`OCR Garbled`, `Chart Missed`, `Context Split`, `Hallucination`, or `Passed` for working text queries).

---

## Submission Checklist

- [ ] `starter_text_rag.ipynb` runs cleanly on your 3–5 chosen PDFs.
- [ ] Completed failure log with **10 queries** (5 text + 5 chart/table/equation) and verified ground truth.
- [ ] Brief 2–3 sentence reflection at the bottom of your failure log summarizing the hardest failure mode you observed.
