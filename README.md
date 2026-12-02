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
The original externship sample contains 10 pages, organized by the pipeline into 8 logical documents and 28 chunks across 7 document types. A completed 10-question evaluation reported 90% answer accuracy and 3.02 seconds mean response time. These are small-sample historical results, not a production benchmark. Automatic routing can select an incorrect document type, and API rate limits can affect repeated runs. Similarity scores are not calibrated probabilities of correctness.

## Running the project
Open the original capstone notebook in Google Colab, install its dependencies, enter your own Groq API key when prompted, and upload the externship sample PDF. The notebook includes the chatbot, OCR test and evaluation code. Never commit API keys.

## Attribution
Externship portfolio project; not an official Pfizer product or production deployment.
