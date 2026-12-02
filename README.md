# Pharmaceutical Document Intelligence

AI-powered document extraction and retrieval-augmented generation (RAG) chatbot developed during the Pfizer AI-Powered Document Insights & Data Extraction externship through Extern.

## Problem
Pharmaceutical supplier documentation packages combine certificates, specifications, declarations and qualification records. Finding specific compliance information requires identifying document boundaries and retrieving relevant evidence across mixed document types.

## Architecture
```mermaid
flowchart TD
 A[PDF upload] --> B[PyMuPDF text extraction]
 B --> C{Insufficient text?}
 C -->|Yes| D[Tesseract OCR]
 C -->|No| E[Page classification and segmentation]
 D --> E
 E --> F[Chunking and metadata]
 F --> G[BGE embeddings and LlamaIndex]
 Q[User question] --> R[Query routing and metadata filters]
 R --> H[Semantic retrieval]
 G --> H
 H --> I[GPT-OSS-20B answer generation]
 I --> J[Gradio interface with sources]
```

## Technology
Python, PyMuPDF, Tesseract, LlamaIndex, BAAI/bge-small-en-v1.5, LangChain text splitters, Groq-hosted GPT-OSS-20B and Gradio.

## Evaluation
The original externship sample contains 10 pages, organized into 8 logical documents and 28 chunks across 7 document types.

| Metric | Original run | Updated run |
| --- | ---: | ---: |
| Answer accuracy (manual comparison to expected answers) | 90% | 100% |
| Page-level Recall@5 | 90% | 100% |
| Page-based Precision@5 | 46% | 52% |
| Page-level MRR | 0.90 | 1.00 |
| Mean response time | 3.02 s | 8.74 s |

The updated run completed all 10 original questions after improving document-type routing and adding API rate-limit retry handling. All expected answers matched and the relevant page ranked first for every question. Precision uses a fixed denominator of five retrieved chunks. These are small-sample results on the same document and questions used to refine routing, not an independent or production benchmark. Latency varies with API conditions; similarity scores are not calibrated probabilities of correctness.

## Running the project
Open the original capstone notebook in Google Colab, install its dependencies, enter your own Groq API key when prompted, and upload the externship sample PDF. The notebook includes the chatbot, OCR test and evaluation code. Never commit API keys.
