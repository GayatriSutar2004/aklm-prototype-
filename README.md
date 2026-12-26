
# AKLM — Adaptive Knowledge Lifecycle Management

**An intelligent knowledge lifecycle management framework for maintaining up-to-date Retrieval-Augmented Generation (RAG) systems through content change detection, stale knowledge identification and selective vector database updates.**

🔗 **Live Demonstration:** https://adcetportal.vercel.app

📂 **Research Repository:** https://github.com/GayatriSutar2004/aklm-prototype-

🌐 **Frontend Repository:** https://github.com/GayatriSutar2004/adcetportal

---

## 📌 Overview

Adaptive Knowledge Lifecycle Management (AKLM) is a research-oriented framework designed to address one of the major challenges in Retrieval-Augmented Generation systems: maintaining the accuracy and freshness of stored knowledge as source websites continuously evolve.

Traditional RAG systems commonly depend on static knowledge bases. When source documents or websites change, their vector indexes may become outdated.

Rebuilding the entire knowledge base after every modification can introduce unnecessary computational overhead, especially when only a small portion of the original content has changed.

AKLM explores an adaptive approach that identifies meaningful content changes, detects stale knowledge chunks and selectively updates affected vector records while preserving unchanged information.

The framework combines:

- Website crawling and content extraction.
- Intelligent text chunking.
- Semantic vector embeddings.
- Vector database storage and retrieval.
- Content change detection.
- Stale knowledge identification.
- Machine-learning-based lifecycle decisions.
- Selective chunk replacement.
- Retrieval evaluation and benchmarking.

The framework is demonstrated using the ADCET college portal, connecting the research workflow with a practical AI-powered question-answering application.

## 🎯 Problem Statement

Conventional RAG architectures often treat knowledge ingestion as a one-time process or periodically rebuild their entire vector index.

This creates several challenges:

1. **Knowledge Staleness:** Updated website information may not be reflected in the vector database.
2. **Unnecessary Reprocessing:** Unchanged documents may be embedded repeatedly.
3. **Computational Overhead:** Full re-indexing can consume additional processing time and API resources.
4. **Content Version Conflicts:** Old and updated information may coexist in the knowledge base.
5. **Retrieval Inconsistency:** Outdated chunks can negatively affect answer accuracy.

AKLM investigates a more efficient knowledge maintenance strategy by introducing content-aware lifecycle management.

## 💡 Proposed Solution

AKLM introduces an adaptive workflow that monitors changes in source knowledge and determines which portions of the vector index require updates.

Instead of rebuilding the complete knowledge base, the framework aims to:

- Detect modified website content.
- Identify newly introduced information.
- Identify outdated or removed content.
- Compare page and chunk-level information.
- Determine which existing embeddings can be retained.
- Selectively replace affected vector records.
- Maintain traceability through source and lifecycle metadata.

**Core Principle:**

> Update only what has changed. Preserve what remains relevant.

## 🎯 Project Objectives

- Develop a website-to-knowledge ingestion pipeline.
- Extract and preprocess website content.
- Generate meaningful text chunks.
- Create semantic embeddings.
- Maintain a searchable vector database.
- Detect content modifications using hashes and lifecycle metadata.
- Identify stale knowledge chunks.
- Support selective vector index updates.
- Integrate machine-learning-based lifecycle decisions.
- Evaluate retrieval quality and update behaviour.
- Demonstrate the framework through an AI-powered college information assistant.

## 🏗️ System Architecture

```text
                 SOURCE WEBSITE
                       |
                       v
                Website Crawling
                    Firecrawl
                       |
                       v
                Content Extraction
                       |
                       v
                 Text Processing
                       |
                       v
                  Chunking
                       |
                       v
                Embedding Generation
              Sentence Transformers
                       |
                       v
                 Vector Database
                     Qdrant
                       |
             +---------+----------+
             |                    |
             v                    v
       Semantic Retrieval    Change Detection
                                  |
                                  v
                          Stale Content Analysis
                                  |
                                  v
                         ML-Based Decisions
                                  |
                                  v
                         Selective Replacement
                                  |
                                  v
                         Updated Vector Index
                                  |
                                  v
                         Retrieval Evaluation
```

## 🔄 Knowledge Lifecycle Workflow

### 1. Website Crawling

The framework uses Firecrawl to extract website content and convert web pages into structured text suitable for downstream processing.

The crawler workflow supports extracting information from multiple website pages.

### 2. Content Preprocessing

Extracted content is cleaned and prepared for chunking and embedding generation.

The objective is to reduce irrelevant formatting information while preserving meaningful content.

### 3. Intelligent Chunking

The framework uses LangChain's `RecursiveCharacterTextSplitter` to divide documents into manageable chunks.

The documented baseline configuration includes:

- Chunk size: 1,000 characters.
- Chunk overlap: 200 characters.

Chunk metadata maintains relationships with source pages and content versions.

### 4. Embedding Generation

The research pipeline uses Sentence Transformers with:

`BAAI/bge-small-en-v1.5`

Each chunk is converted into a dense vector representation for semantic retrieval.

### 5. Vector Database Storage

Qdrant is used to store embeddings and associated metadata.

The research workflow uses the collection:

`aklm_knowledge`

The index supports similarity-based retrieval and selective updates.

### 6. Content Change Detection

The lifecycle workflow tracks website content changes using metadata such as:

- Page hashes.
- Chunk hashes.
- Content versions.
- Chunk-level differences.
- Source metadata.

This helps distinguish changed content from content that can remain in the existing knowledge base.

### 7. Stale Knowledge Identification

Machine-learning-based lifecycle components support the identification of stale content and decisions about which chunks require replacement.

### 8. Selective Vector Updates

Instead of rebuilding the entire database, the replacement workflow supports:

- Updating modified chunks.
- Inserting newly created chunks.
- Removing obsolete chunks.
- Preserving unaffected records.

### 9. Retrieval and Evaluation

The updated knowledge base is evaluated using retrieval metrics and lifecycle audit checks.

## 🤖 Machine Learning Components

The research repository includes machine-learning components for supporting adaptive retrieval and knowledge lifecycle decisions.

| Component | Training Script | Model Artifact |
|---|---|---|
| Retrieval Gating | `train_retrieval_model.py` | `aklm_retrieval_model.joblib` |
| Stale Content Detection | `train_aklm_model.py` | `aklm_stale_detection_model.joblib` |
| Chunk Replacement Decision | `train_aklm_model.py` | `aklm_chunk_replacement_model.joblib` |

These models are used within the research workflow to support decisions about retrieval and knowledge updates.

## 📊 Research Dataset and Benchmark

The project documentation describes a benchmark dataset containing simulated website content, versioned documents, question-answer pairs and lifecycle-change scenarios.

### Dataset Statistics

| Dataset Component | Quantity |
|---|---:|
| Gold Question-Answer Pairs | 5,200 |
| Stale Change Cases | 2,000 |
| Conflict Cases | 200 |
| Transformed Chunks | 36,000 |
| Simulated Websites | 200 |
| Lifecycle Audit Checks | 62 |

### Benchmark Validation

The documented benchmark audit reports:

**62/62 checks passed.**

The benchmark is designed to evaluate retrieval quality, stale-content identification, content versioning and selective replacement behaviour.

These figures describe the documented research dataset and audit results, not universal production performance.

## 🔍 Retrieval-Augmented Generation (RAG)

The framework incorporates semantic retrieval and generative AI to provide context-aware answers.

### Retrieval Workflow

1. Receive a user question.
2. Generate its embedding.
3. Search the Qdrant vector database.
4. Retrieve relevant knowledge chunks.
5. Construct a contextual prompt.
6. Generate an answer using the retrieved information.
7. Return the answer with source information.

### Retrieval Evaluation Metrics

The project includes evaluation using:

- **Recall:** Measures whether relevant documents are retrieved.
- **MRR (Mean Reciprocal Rank):** Evaluates the ranking position of the first relevant result.
- **Top-K Retrieval:** Measures retrieval performance across selected result counts.
- **Lifecycle Audit:** Checks the consistency of knowledge updates and benchmark metadata.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Website Crawling | Firecrawl |
| Text Processing | LangChain |
| Embedding Model | BAAI/bge-small-en-v1.5 |
| Vector Database | Qdrant |
| Machine Learning | Scikit-learn |
| Model Persistence | Joblib |
| Numerical Computing | NumPy |
| Generative AI | Google Gemini API |
| Backend API | FastAPI |
| ASGI Server | Uvicorn |
| Data Validation | Pydantic |
| HTTP Client | HTTPX |
| Frontend Demonstration | React, Vite |
| Deployment | Vercel |
| Version Control | Git, GitHub |

## 📂 Repository Structure

```text
aklm-prototype-/
│
├── Dataset/
│   └── AKLM_FINAL_v3_FINAL/
│
├── INFO_LOG/
│
├── bot_template/
│
├── docs/
│
├── models/
│
├── .env.example
├── .gitignore
├── README.md
│
├── PROJECT_SUMMARY.md
├── REPO_GUIDE.md
├── CHECKPOINT_finix.md
│
├── aklm_lib.py
├── api.py
├── apply_replacements.py
├── build_index.py
├── chunk_data.py
├── create_embeddings.py
├── evaluate_retrieval.py
├── generate_answer.py
├── inspect_dataset.py
├── retrieve.py
├── run_pipeline.py
├── store_embeddings.py
│
├── testAllPages.py
├── testCrawler.py
├── testFirecrawl.py
│
├── train_aklm_model.py
├── train_retrieval_model.py
│
├── chunks.json
├── requirements.txt
└── requirements-ci.txt
```

## 📁 Important Files and Scripts

| File | Description |
|---|---|
| `aklm_lib.py` | Shared AKLM functionality. |
| `testFirecrawl.py` | Tests Firecrawl connectivity. |
| `testCrawler.py` | Tests website crawling. |
| `testAllPages.py` | Tests extraction across multiple pages. |
| `chunk_data.py` | Splits extracted content into chunks. |
| `create_embeddings.py` | Generates text embeddings. |
| `store_embeddings.py` | Stores embeddings in Qdrant. |
| `build_index.py` | Builds or refreshes the vector index. |
| `retrieve.py` | Performs semantic retrieval. |
| `generate_answer.py` | Generates answers from retrieved context. |
| `api.py` | FastAPI application. |
| `train_retrieval_model.py` | Trains the retrieval model. |
| `train_aklm_model.py` | Trains lifecycle-related models. |
| `apply_replacements.py` | Applies selective vector updates. |
| `evaluate_retrieval.py` | Evaluates retrieval performance. |
| `inspect_dataset.py` | Inspects benchmark data. |
| `run_pipeline.py` | Pipeline orchestration. |

For additional implementation details, refer to `REPO_GUIDE.md`.

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or compatible version supported by project dependencies.
- pip.
- Git.
- Google Gemini API Key.
- Firecrawl API Key.

### 1. Clone the Repository

```bash
git clone https://github.com/GayatriSutar2004/aklm-prototype-.git
```

### 2. Navigate to the Project

```bash
cd aklm-prototype-
```

### 3. Create a Virtual Environment

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For CI-oriented dependencies:

```bash
pip install -r requirements-ci.txt
```

## 🔑 Environment Configuration

Create a `.env` file using the provided example.

**Windows:**

```powershell
Copy-Item .env.example .env
```

**Linux/macOS:**

```bash
cp .env.example .env
```

Configure the required credentials:

```env
GEMINI_API_KEY=your_gemini_api_key
FIRECRAWL_API_KEY=your_firecrawl_api_key
SITE_URL=https://your-website.com/
ADCETPORTAL_REPO=/absolute/path/to/adcetportal
```

Optional Qdrant Cloud configuration:

```env
QDRANT_URL=https://your-qdrant-cluster-url
QDRANT_API_KEY=your_qdrant_api_key
```

### Environment Variables

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API authentication. |
| `FIRECRAWL_API_KEY` | Firecrawl website extraction. |
| `SITE_URL` | Website selected for crawling. |
| `ADCETPORTAL_REPO` | Optional frontend repository path for synchronization workflows. |
| `QDRANT_URL` | Optional Qdrant Cloud endpoint. |
| `QDRANT_API_KEY` | Optional Qdrant Cloud authentication. |

**Security:** Never commit `.env` files or API credentials to GitHub.

## ▶️ Running the Project

Run commands from the repository root.

### Build or Refresh the Vector Index

```bash
python build_index.py
```

### Train the Retrieval Model

```bash
python train_retrieval_model.py
```

### Train AKLM Lifecycle Models

```bash
python train_aklm_model.py
```

### Apply Selective Chunk Replacement

```bash
python apply_replacements.py --website W001 --plan-limit 3
```

### Inspect the Dataset

```bash
python inspect_dataset.py
```

### Run the Complete Pipeline

```bash
python run_pipeline.py --help
```

Check the available options before executing the full workflow.

## 🚀 Running the FastAPI Application

The research repository includes a FastAPI application.

Start the application using Uvicorn:

```bash
uvicorn api:app --reload
```

The default local development address is generally:

```text
http://127.0.0.1:8000
```

API documentation, when enabled by the application:

```text
http://127.0.0.1:8000/docs
```

The exact available routes depend on the implementation in `api.py`.

## 🧪 Evaluation

Run the retrieval evaluation script:

```bash
python evaluate_retrieval.py
```

The evaluation workflow supports measuring retrieval behaviour against the benchmark dataset.

Key evaluation areas include:

- Retrieval Recall.
- Mean Reciprocal Rank.
- Top-K retrieval.
- Source website filtering.
- Stale knowledge detection.
- Selective replacement consistency.
- Lifecycle audit validation.

The documented benchmark audit reports 62 successful checks out of 62.

For reproducible results, execute the evaluation scripts using the repository's documented environment and dataset.

## 🌐 Live ADCET Demonstration

The AKLM research project is connected to a practical demonstration through the ADCET Portal.

**Live Website:**

https://adcetportal.vercel.app

The website includes an AI assistant called **Ask ADCET AI**.

### Deployed AI Workflow

```text
User Question
      |
      v
React Frontend
      |
      v
Vercel Serverless API
      |
      v
Gemini Query Embedding
      |
      v
Cosine Similarity Search
      |
      v
Top 5 Relevant Knowledge Chunks
      |
      v
Gemini Answer Generation
      |
      v
Answer with Source Metadata
```

### Important Implementation Distinction

The research repository contains the Python-based crawling, embedding, Qdrant indexing, model training and evaluation workflow.

The deployed ADCET chatbot is implemented separately in the frontend repository using a Node.js Vercel serverless function and a precomputed `api/vectors.json` knowledge snapshot.

The live chatbot does not execute the complete Python research pipeline for every user query.

## 📡 Live API Integration

The deployed chatbot exposes the following endpoint:

```http
POST https://adcetportal.vercel.app/api/ask
```

### Request

```json
{
  "question": "How many intake seats are offered for the BBA program?"
}
```

### Response Example

```json
{
  "answer": "Generated answer based on retrieved website content.",
  "sources": [
    {
      "chunk_id": "page_3_chunk_1",
      "source_url": "https://adcetportal.vercel.app/courses",
      "score": 0.7
    }
  ]
}
```

The response is illustrative; actual output depends on the deployed knowledge snapshot.

## 📈 Research Contributions

The project explores several important areas of knowledge lifecycle management:

1. **Content-Aware Knowledge Management:** Tracking website content and its versions.
2. **Stale Knowledge Detection:** Identifying information that may no longer represent the source website.
3. **Adaptive Retrieval:** Supporting decisions about when retrieval is required.
4. **Selective Vector Replacement:** Updating affected chunks instead of rebuilding the entire index.
5. **Knowledge Traceability:** Maintaining source information and lifecycle metadata.
6. **Benchmark-Based Evaluation:** Measuring retrieval and lifecycle behaviour against structured datasets.

## ⚠️ Limitations

- Benchmark results are based partly on simulated website and lifecycle scenarios.
- Change detection depends on extracted content and available metadata.
- Retrieval quality depends on embedding quality, chunking and source coverage.
- Generated answers may be incomplete if relevant information is missing from the index.
- The live ADCET assistant uses a precomputed knowledge snapshot.
- The research Qdrant index and deployed Gemini-based vector snapshot are separate implementations.
- External APIs may be affected by usage limits, service availability and model updates.

## 🔮 Future Enhancements

- Automated scheduled website crawling.
- Advanced semantic content comparison.
- Improved knowledge version tracking.
- Automated stale-content monitoring.
- Dashboard for vector index health.
- Better lifecycle decision explainability.
- Automated synchronization between the research pipeline and deployed chatbot.
- Expanded real-world benchmark evaluation.

## 📚 Project Documentation

Additional documentation is available in the repository:

| Document | Purpose |
|---|---|
| `PROJECT_SUMMARY.md` | Overall project summary and architecture. |
| `REPO_GUIDE.md` | Repository structure and implementation guide. |
| `CHECKPOINT_finix.md` | Documented project checkpoint and baseline information. |
| `docs/` | Supporting design and decision documentation. |

## 🔗 Related Repository

### ADCET Portal

https://github.com/GayatriSutar2004/adcetportal

The frontend repository contains:

- React-based college information portal.
- Ask ADCET AI interface.
- Vercel serverless AI API.
- Precomputed production knowledge snapshot.

## 👩‍💻 Author

**Gayatri Suresh Sutar**

- GitHub: [@GayatriSutar2004](https://github.com/GayatriSutar2004)
- LinkedIn: [Gayatri Sutar](https://www.linkedin.com/in/gayatri-sutar-2004/)

---

⭐ If you find this research project interesting, consider giving the repository a star!
