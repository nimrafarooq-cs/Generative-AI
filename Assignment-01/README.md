# Generative AI Assignment 1: RAG from Websites and PDFs

**Student:** Nimra Farooq
**Course:** Generative AI Lab
**Notebook:** `Generative_AI_Assignment_1_Nimra_Farooq_final.ipynb`

This project builds and tests two retrieval-augmented generation (RAG) workflows. Both answer questions using only retrieved passages and show where the supporting evidence came from.

| Task | Data source | What it does |
|---|---|---|
| **Task 1** | Three official Jazz Pakistan web pages | Compares 2 chunking methods x 2 vector databases (4 runs) |
| **Task 2** | UMT Undergraduate Participants' Handbook 2025-2026 (PDF) | Answers handbook questions with PDF page citations |

---

## How a RAG pipeline works here

```
Documents -> clean -> chunk -> embed -> vector database
                                              |
Question -> embed -> retrieve top-k chunks <--+
                          |
              FLAN-T5 writes an answer from the chunks
                          |
              Answer + source (URL or PDF page) + chunk ID
```

If the best retrieved chunk is not similar enough to the question, the assistant answers **"Insufficient evidence"** and shows no citation, instead of inventing an answer.

---

## Tools and models

| Component | Used |
|---|---|
| Embedding model | `sentence-transformers/all-MiniLM-L6-v2` (same in both tasks) |
| Generation model | `google/flan-t5-base` (runs locally, no API key needed) |
| Vector databases | ChromaDB and Qdrant (Task 1), ChromaDB (Task 2) |
| PDF reading | PyMuPDF (`fitz`) |
| Web page loading | Jina Reader (direct requests to the site were blocked) |
| Environment | Google Colab |

No API keys are used anywhere in the notebook.

---

## Task 1: Telecom website RAG (Jazz Pakistan)

### Pages indexed

| Page | URL |
|---|---|
| Jazz FAQs | https://jazz.com.pk/faqs/ |
| Jazz Help Center | https://jazz.com.pk/help-center/knowledge-and-learning/process-help-center |
| Jazz Roaming (3 GB World Data Package, prepaid) | https://jazz.com.pk/international-roaming/world-data-roaming-package-3-gb-prepaid |



### Cleaning

The pages come back as markdown. Cleaning removes the site menu (everything before the first heading), lines that are only links or images, and URLs inside links. Every chunk keeps its **source URL, page name, and chunk ID**.

### Chunking methods compared

| Method | Description | Size | Overlap |
|---|---|---|---|
| **Fixed-size** | Cuts the text every N characters | 1000 characters | 150 characters |
| **Recursive** | Cuts at the best natural break, trying paragraph, then line, then sentence, then word | 1000 characters | 150 characters |

### The four runs

Pages, embedding model, questions and top-k (3) are identical in every run, so only the chunking method and database change.

| Run | Chunking | Database |
|---|---|---|
| 1 | Fixed | Chroma |
| 2 | Fixed | Qdrant |
| 3 | Recursive | Chroma |
| 4 | Recursive | Qdrant |

### Test questions

| ID | Question | Expected source |
|---|---|---|
| Q1 | How can a Jazz prepaid customer check their remaining balance? | FAQs |
| Q2 | How can a Jazz prepaid customer subscribe to the 3GB World Data Roaming Package? | Roaming page |
| Q3 | How can a Jazz postpaid customer activate International Roaming? | Help Center |
| Q4 | A driving-licence question the pages do not answer | none (insufficient-evidence test) |

**Success rule:** a question counts as supported only if the top-3 chunks from the correct source URL contain at least **2 of its expected evidence strings**.

### Results



| Chunking | Database | Chunk size | Overlap | Top-k | Chunk count | Questions supported |
|---|---|---|---|---|---|---|
| Fixed | Chroma | 1000 | 150 | 3 | 3 | 3 / 3 |
| Fixed | Qdrant | 1000 | 150 | 3 | 3 | 3 / 3 |
| Recursive | Chroma | 1000 | 150 | 3 | 2 | 2 / 3 |
| Recursive | Qdrant | 1000 | 150 | 3 | 2 | 2 / 3 |

### What was observed

- **Tie (Chroma vs Qdrant):** for the same chunking method, both databases gave the same results. They use the same embeddings and the same cosine similarity, and the index is small (about 130 chunks), so the top-k results are identical. At this size the database does not affect retrieval quality.
- **Difference (Fixed vs Recursive, Q3):** in the diagnostic run, fixed-size chunking ranked the supporting chunk 1st for Q3, while recursive chunking ranked it 5th, outside the top-3. The recursive chunk was complete and held all three expected evidence items, so the evidence was not split. Other chunks about postpay eligibility, number restoration and handset settings ranked higher, probably because they share words with the question. This is a ranking miss caused by chunking, not by the database.

### Cited answer example

Q2 returns an answer built from the Jazz Roaming page, with the source printed like this:

```
Chunk ID: Jazz Roaming_fixed_9
URL: https://jazz.com.pk/international-roaming/world-data-roaming-package-3-gb-prepaid
```

### Insufficient evidence

Q4 is not covered by the indexed pages. Its best similarity score falls below the 0.30 threshold, so the assistant replies "Insufficient evidence" and cites nothing.

---

## Task 2: UMT Student Handbook RAG

### Document

- **Title:** UMT Undergraduate Participants' Handbook
- **Edition:** 2025-2026
- **Source:** UMT Office of the Registrar (official PDF)
- **Size:** 65 PDF pages, 64 contain text

Every chunk keeps the **document title, edition, PDF page number and chunk ID**.

### Pipeline

| Step | Setting |
|---|---|
| Extraction | PyMuPDF, page by page |
| Chunking | 150 words per chunk, 30-word overlap (222 chunks) |
| Embeddings | all-MiniLM-L6-v2 |
| Index | Separate ChromaDB collection `umt_handbook` (not mixed with the Jazz pages) |
| Retrieval | top-3, answer built from the best 2 passages |
| Threshold | similarity below 0.45 gives "Insufficient evidence" |

### Questions tested

| # | Question | Result |
|---|---|---|
| 1 | What does the handbook say about class attendance? | Answered, PDF page 9 (section 2.8: 75% minimum attendance) |
| 2 | How does a student add or drop a course? | Answered, PDF page 9 (section 2.6: add/drop week, advisor approval) |
| 3 | What steps does the handbook describe for requesting a semester freeze? | Answered, PDF page 10 (section 2.9: clearance, PRS approval) |
| 4 | A question the handbook does not cover (the Registrar's pet parrot) | Insufficient evidence, no page cited |

### Checking the citations

For every cited passage, the notebook:
1. checks that the excerpt text really appears on the cited PDF page (`Excerpt found on cited PDF page: True`), and
2. displays the original PDF page image so it can be checked by eye.

---

## How to run

1. Open `Generative_AI_Assignment_1_Nimra_Farooq_final.ipynb` in Google Colab.
2. Run **Runtime > Run all** (first run downloads the models, which takes a few minutes).
3. In Task 2, the handbook PDF is downloaded automatically from the UMT website. If that fails, the notebook asks you to upload the PDF manually.
4. Save the notebook with its outputs before submitting.

## Repository contents

```
.
|--RAG_Student_Assignment_1_Questions
|-- Generative_AI_Assignment_1_Nimra_Farooq_final.ipynb   # Task 1 and Task 2, executed
|-- README.md
```

## Limitations

- FLAN-T5-base is a small model, so generated answers can be short or copy parts of the passage. The cited passage is the reliable evidence.
- Retrieval success is measured on only three answerable questions per task, so the numbers show behaviour on this test set, not general accuracy.
- The Jazz pages were captured on the access date above and may change.
- The similarity thresholds (0.30 for Jazz, 0.45 for the handbook) were chosen by looking at the scores of answerable and unrelated questions in this project.
