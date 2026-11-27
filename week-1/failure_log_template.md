# Week 1 Failure Log Template

Use this table to document how your baseline `PyMuPDF` + `all-MiniLM-L6-v2` + `FAISS` pipeline performs across **10 test queries** on your 3–5 visually dense PDFs:
- **5 Pure Text Queries** (answers in standard prose paragraphs)
- **5 Visual / Structured Queries** (answers inside charts, tables, equations, or diagrams)

> **Tip:** You can also populate and export these rows using the logging helper in [`starter_text_rag.ipynb`](starter_text_rag.ipynb).

---

## Failure Mode Legend

| Tag | Meaning |
| :--- | :--- |
| `Passed` | Correct chunk retrieved and ground-truth answer accurately supported |
| `OCR Garbled` | Text extraction scrambled columns, merged table cells, or mangled math symbols |
| `Chart Missed` | Information exists only in a figure/plot/diagram and was invisible to text extraction |
| `Context Split` | Chunk boundary separated a figure caption, table header, or section title from its values |
| `Hallucination` | Retriever missed or provided partial context, and the LLM guessed/fabricated an answer |

---

## Evaluation Log (10 Queries)

Replace the example row below with your 10 queries.

| # | Query | Query Type (Text / Chart / Table / Equation) | Expected Ground Truth | Retrieved Chunks | Failure Mode (OCR Garbled / Chart Missed / Context Split / Hallucination) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *Example: What is the latency at batch size 16 shown in Figure 3?* | Chart | ~42 ms (from bar chart in Fig. 3, p. 5) | Chunk 14 (p. 5): *"Figure 3 compares latency across batch sizes..."* (no bar values extracted) | Chart Missed |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |

---

## Key Takeaways (Write 2–3 Sentences)

- **Text queries passed:** `X / 5`
- **Chart / Table / Equation queries passed:** `Y / 5`
- **Most striking failure observed:** *(Describe one specific example where flat text extraction lost critical visual or structural information.)*
