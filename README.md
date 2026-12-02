# Pharmaceutical Document Intelligence

**AI-powered PDF processing, document classification and source-grounded question answering**

Developed during the Pfizer AI-Powered Document Insights & Data Extraction externship through Extern.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cassandraellis/pharmaceutical-document-intelligence/blob/main/Pharmaceutical_RAG_Chatbot.ipynb)

[Project presentation](Pharmaceutical_RAG_Capstone.pptx) · [Technical architecture](docs/architecture.md) · [Evaluation methodology](docs/evaluation.md) · [Sample PDF](pharma-blob-sample.pdf)

## Business problem

Pharmaceutical supplier documentation packages combine certificates, specifications, declarations and qualification records. Finding a specific lot number, storage requirement or compliance statement requires navigating multiple document types. This prototype automates document preparation and provides a searchable question-answering interface with page-level evidence.

## What the system does

- Extracts digital PDF text and applies OCR when text is insufficient.
- Identifies document types and logical document boundaries.
- Builds a searchable vector index with page-level metadata.
- Routes questions automatically or applies a user-selected document filter.
- Generates answers with numbered sources, retrieval scores and response times.
- Supports multiple PDF uploads through a Gradio interface.

## Application preview

![Original Gradio chatbot showing document processing and packaging revision Q&A](assets/chatbot-interface.png)

Original capstone screenshot: the uploaded 10-page PDF is segmented into eight logical documents and 28 chunks. The answer panel displays packaging revision information and retrieval details.

[View automatic routing example](assets/automatic-routing.png) · [View manual filter experiment](assets/manual-filter.png)

The temperature examples illustrate the earlier routing experiment, not the final evaluation. They also show why exact numerical wording and source verification matter.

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


## Technology stack

| Layer | Tools |
| --- | --- |
| Language | Python |
| Extraction | PyMuPDF, Tesseract, Pillow |
| Segmentation and generation | GPT-OSS-20B via Groq |
| Chunking | LangChain text splitters |
| Embeddings | BAAI/bge-small-en-v1.5 |
| Retrieval | LlamaIndex VectorStoreIndex |
| Interface | Gradio |
| Environment | Google Colab |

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


## Engineering challenges

**Incorrect routing:** Storage requirements and operating specifications can use similar language. Document-type descriptions and explicit distinctions were added to the routing prompt.

**API limits:** RateLimitError handling retries transient failures with a 60-second delay.

**Traceability:** Metadata is preserved during chunking so retrieved evidence can be linked to the original PDF and page.

## Repository guide

| File | Purpose |
| --- | --- |
| [Pharmaceutical_RAG_Chatbot.ipynb](Pharmaceutical_RAG_Chatbot.ipynb) | Complete implementation and evaluation |
| [pharma-blob-sample.pdf](pharma-blob-sample.pdf) | Original sample document package |
| [Pharmaceutical_RAG_Capstone.pptx](Pharmaceutical_RAG_Capstone.pptx) | Original capstone presentation |
| [docs/architecture.md](docs/architecture.md) | Technical implementation and design trade-offs |
| [docs/evaluation.md](docs/evaluation.md) | Evaluation methodology and limitations |

## Run the project

1. Open the notebook using the Colab badge above.
2. Run the dependency installation and enter your own Groq API key when prompted.
3. Run the pipeline and Gradio interface, then upload the sample PDF and process it.
4. Ask a question, such as the maximum operating pressure or BSE/TSE expiry date.
5. Run the evaluation section using the original sample PDF.

Never commit API keys. Use authorized sample documents only: document text is sent to the hosted model, and the Gradio share link is public while active.

## Current scope

This is a working document intelligence prototype, not a production compliance platform. The index is in memory, retrieval similarity is not calibrated confidence, and evaluation on unseen documents remains future work.
