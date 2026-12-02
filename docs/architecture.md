# Technical architecture

The notebook implements two connected workflows: document ingestion and question answering.

## Ingestion

1. PyMuPDF extracts page text. Pages with fewer than 50 characters are rendered at 300 DPI and passed to Tesseract.
2. GPT-OSS-20B classifies each page and determines whether it begins a logical document using the preceding page and its type. Invalid JSON falls back to Other and a new document.
3. RecursiveCharacterTextSplitter splits each page into 512-character chunks with 100-character overlap.
4. Each chunk retains filename, document type, logical document ID, page number, chunk index and extraction method.
5. BAAI/bge-small-en-v1.5 embeds the chunks; LlamaIndex builds an in-memory vector index.

## Question answering

The user can select a document type or enable automatic routing. The routing prompt distinguishes storage from operating conditions and lot identification from packaging specifications. Retrieval applies an equality metadata filter when a type is selected, falling back to global search when no nodes are returned. GPT-OSS-20B receives retrieved text with numbered source labels and instructions to preserve exact values and acknowledge missing evidence.

Gradio displays answers, page references, similarity scores, chunk count and elapsed time. Chat history is displayed but is not passed to the generation model.

## Engineering trade-offs

| Decision | Benefit | Limitation |
| --- | --- | --- |
| OCR fallback | Supports image-only pages | Character threshold is heuristic |
| Page-level metadata | Traceable evidence | Chunks do not span page boundaries |
| Automatic routing | Narrows search | Wrong nonempty filter can exclude evidence |
| In-memory index | Simple notebook setup | Rebuilt each session |
| API retry | Handles transient rate limits | Up to four 60-second waits before final attempt |

## Security and deployment boundaries

API keys are entered through getpass. Document text is sent to the hosted model for classification and generation. The notebook is a prototype, not a validated pharmaceutical compliance system. Use only authorized sample documents; a public Gradio share link is not appropriate for confidential records.

[Back to project](../README.md)
