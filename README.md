



AKLM --- Adaptive Knowledge Lifecycle Management
A research prototype for keeping Retrieval-Augmented Generation (RAG)
knowledge bases up to date as source websites change.

AKLM is designed to detect meaningful content changes, distinguish them
from presentation-only changes, identify stale knowledge chunks, and
selectively update the affected parts of a vector index instead of
rebuilding the entire knowledge base after every website update.

Live demonstration: https://adcetportal.vercel.app\
Frontend and deployed AI API:
https://github.com/GayatriSutar2004/adcetportal\
Research repository:
https://github.com/GayatriSutar2004/aklm-prototype-

Contents
Overview
Problem statement
Proposed solution
Project objectives
System architecture
Knowledge lifecycle workflow
Research dataset
Machine-learning components
Retrieval and answer generation
Technology stack
Repository structure
Prerequisites
Installation
Environment configuration
Running the pipeline
Running the local API
Evaluation
Live ADCET demonstration
API integration
Reproducibility and outputs
Security and responsible use
Limitations and scope
Future improvements
Related repository
Contributing
License
Overview
Traditional Retrieval-Augmented Generation systems commonly rely on a
vector index created from a snapshot of source documents. When the
source website changes, the index can become outdated. A straightforward
refresh strategy is to crawl and embed all content again. That can waste
processing time and resources when only a small portion of the website
has changed.

Adaptive Knowledge Lifecycle Management (AKLM) explores a more
selective approach.

The system builds a lifecycle around website knowledge:

Crawl a website and extract its content.
Split extracted text into manageable chunks.
Track content using hashes and lifecycle metadata.
Detect which pages or chunks have materially changed.
decide whether stored embeddings need refreshing.
Replace stale chunks and remove obsolete entries.
Retrieve relevant current knowledge for user questions.
Generate answers grounded in retrieved source content.
Evaluate retrieval and update behaviour against benchmark data.
The project uses the ADCET college portal as a real-world demonstration
target and also includes a larger synthetic benchmark for lifecycle
experiments.

Problem statement
A RAG assistant is only as useful as the knowledge available to its
retriever. If a source website changes but its vector index does not,
the assistant may retrieve old information or fail to find newly
published information.

A full rebuild can be unnecessarily expensive when:

Only a few pages have changed.
A page has been redesigned without changing its meaning.
Some chunks are new, while most existing chunks remain valid.
Old chunks need to be removed without disturbing unrelated
knowledge.
AKLM investigates how to maintain the knowledge index as a continuously
managed resource rather than a one-time embedding output.

Proposed solution
AKLM combines content extraction, chunking, embeddings, vector
retrieval, change detection, selective replacement, and evaluation.

Its central design principle is:

Update the knowledge that changed; preserve the knowledge that did
not.

The research pipeline uses Python components and a Qdrant vector index.
Trained machine-learning components support retrieval decisions and
stale-content lifecycle decisions.

The deployed ADCET chatbot is a lightweight companion implementation. It
uses a precomputed vector snapshot and a serverless Node.js API,
avoiding the need to run the full research pipeline for every visitor
request.

Project objectives
Build a repeatable website-to-knowledge ingestion pipeline.
Represent website content as traceable chunks with source metadata.
Detect content changes using page and chunk-level lifecycle
information.
Distinguish meaningful content changes from presentation-only
changes where the available signals permit.
Identify stale or obsolete chunks.
Selectively refresh affected vector records.
Retrieve relevant website information for natural-language
questions.
Generate answers grounded in retrieved content.
Evaluate retrieval quality and lifecycle behaviour using
reproducible datasets and reports.
System architecture
The project has two related but distinct execution paths.

A. Research and lifecycle pipeline
Website
   |
   v
Firecrawl extraction
   |
   v
Cleaned page content
   |
   v
Text chunking
   |
   v
Chunk metadata and hashes
   |
   v
Embedding generation
   |
   v
Qdrant vector index
   |
   +------------------------------+
   |                              |
   v                              v
Retrieval and evaluation      Change detection
                                  |
                                  v
                         Stale-chunk decisions
                                  |
                                  v
                         Selective replacement
                                  |
                                  v
                         Updated vector index
B. Deployed ADCET question-answering path
Visitor asks a question
        |
        v
POST /api/ask
        |
        v
Vercel serverless Node.js function
        |
        +--> Read precomputed api/vectors.json
        |
        +--> Gemini query embedding
        |
        +--> Cosine similarity ranking
        |
        +--> Select top 5 chunks
        |
        +--> Gemini grounded answer generation
        |
        v
Answer and source metadata
Important distinction: The deployed /api/ask endpoint uses the
precomputed api/vectors.json snapshot in the frontend repository. The
Python/Qdrant lifecycle pipeline in this repository is used for
research, preparation, model training, and evaluation; it is not
executed from scratch for every live chat request.

Knowledge lifecycle workflow
1. Crawl
The source website is crawled to extract page content. Firecrawl is used
by the crawler scripts to turn web pages into text/Markdown suitable for
downstream processing.

Relevant scripts include:

testFirecrawl.py
testCrawler.py
testAllPages.py
2. Chunk
Extracted page content is divided into smaller text segments. The
repository uses LangChain's RecursiveCharacterTextSplitter in the
chunking workflow.

The repository guide documents a chunk size of 1,000 characters and an
overlap of 200 characters for that workflow.

Output: chunks.json and related chunk metadata.

3. Embed
Text chunks are converted into dense vector representations using the
configured Sentence Transformers model (BAAI/bge-small-en-v1.5) in the
research pipeline.

Embeddings allow semantically related questions and content to be
compared in vector space.

4. Store
The research pipeline stores vectors and metadata in Qdrant, using the
aklm_knowledge collection in local embedded mode by default.

5. Retrieve
A question is embedded using the research retrieval workflow, and the
vector index is searched for relevant chunks. The retrieval and
evaluation scripts support top-K retrieval and quality measurement.

6. Detect changes
The lifecycle workflow uses versioned content and metadata such as page
hashes and chunk-level differences to determine what has changed.

A presentation-only update should not automatically require all
knowledge embeddings to be regenerated. The system aims to base refresh
decisions on changes to the underlying content.

7. Selectively replace
The replacement workflow applies the update plan to the vector index:

Upsert refreshed chunks.
Remove obsolete chunks.
Preserve unaffected chunks.
This is the key lifecycle concept explored by AKLM.

8. Evaluate
Retrieval and lifecycle behaviour are evaluated using the repository's
benchmark data and evaluation scripts. The project includes retrieval
metrics such as Recall and MRR, along with lifecycle audit information.

Research dataset
The repository's README documents the following benchmark scale:

Dataset component Documented quantity

Gold question-answer pairs 5,200
Stale-change cases 2,000
Conflict cases 200
Transformed chunks 36,000
Simulated websites 200
Lifecycle audit checks 62

The dataset includes versioned website content and lifecycle metadata
such as page hashes, chunk differences, and selective replacement plans.

The repository documentation reports an audit result of PASS (62/62
checks) for the benchmark.

These are the project's documented benchmark figures, not a claim that
every possible real-world website has been tested.

Machine-learning components
The repository includes scripts for training and saving models used in
the lifecycle and retrieval workflow.

Component Training script Documented model artifact

Retrieval-gating train_retrieval_model.py models/aklm_retrieval_model.joblib
classifier

Stale-content detection train_aklm_model.py models/aklm_stale_detection_model.joblib

Chunk replacement train_aklm_model.py models/aklm_chunk_replacement_model.joblib
decision
The models support decisions about whether retrieval is needed and how
the knowledge lifecycle should respond to content changes.

Model scores should be interpreted in the context of the benchmark and
its data-generation assumptions. Synthetic benchmark performance does
not, by itself, establish equivalent performance on every production
website.

Retrieval and answer generation
The project contains separate research and deployed answer paths.

Research retrieval and generation
The Python workflow includes:

Sentence Transformer embeddings.
Qdrant vector storage and similarity retrieval.
Context construction from retrieved chunks.
Gemini-based grounded answer generation.
Source metadata in the answer workflow.
Relevant scripts include retrieve.py, generate_answer.py, and
api.py.

Deployed ADCET assistant
The live assistant is implemented in the companion frontend repository
as a Vercel serverless function.

It:

Reads the precomputed api/vectors.json file.
Embeds the visitor's question using Gemini's gemini-embedding-001.
Computes cosine similarity against the stored vectors.
Selects the top five chunks.
Sends the question and retrieved context to Gemini for answer
generation.
Returns an answer with source chunk IDs, URLs, and scores.
The deployed function is intentionally lightweight and does not load the
research Qdrant database or sklearn model files on each request.

Technology stack
Area Technology

Main research language Python

Website extraction Firecrawl

Text splitting LangChain Text Splitters

Research embeddings Sentence Transformers
(BAAI/bge-small-en-v1.5)

Vector database Qdrant

Numerical operations NumPy

Machine learning scikit-learn / joblib-based model
artifacts

Generative AI Google Gemini API

Local API framework FastAPI

ASGI server Uvicorn

Data validation Pydantic

HTTP client HTTPX

Deployed assistant Node.js serverless function on
Vercel

Frontend React + Vite

Version control Git and GitHub
The deployed assistant and the research pipeline use different
embedding/retrieval implementations. Do not assume the local BGE/Qdrant
research index is identical to the Gemini-embedding snapshot consumed by
the live serverless function.

Repository structure
The repository contains the following documented top-level files and
folders. Some generated data and local runtime folders may be created
when the pipeline is executed.

aklm-prototype-/
│
├── Dataset/
│   └── AKLM_FINAL_v3_FINAL/
│       └── Benchmark dataset and lifecycle data
│
├── INFO_LOG/
│   └── Experiment notes and execution logs
│
├── bot_template/
│   └── Bot-related template assets
│
├── docs/
│   └── Design and decision documentation
│
├── models/
│   └── Trained model artifacts (.joblib)
│
├── .env.example
├── .gitignore
├── README.md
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
Important scripts
File Responsibility

testFirecrawl.py Checks Firecrawl connectivity.

testCrawler.py Tests crawling of a source page.

testAllPages.py Crawls multiple pages from the
configured website.

chunk_data.py Splits extracted content into
chunks.

create_embeddings.py Generates research text embeddings.

store_embeddings.py Stores embeddings in Qdrant.

build_index.py Orchestrates index construction or
refresh.

retrieve.py Retrieves relevant chunks from the
research index.

generate_answer.py Generates an answer using retrieved
context.

api.py Local FastAPI application for the
research answer workflow.

train_retrieval_model.py Trains the retrieval-gating model.

train_aklm_model.py Trains stale-detection and
replacement models.

apply_replacements.py Applies selective chunk updates to
the index.

evaluate_retrieval.py Evaluates retrieval performance.

inspect_dataset.py Inspects benchmark data.

run_pipeline.py Provides pipeline orchestration.

aklm_lib.py Shared AKLM functionality.
For exact implementation details and the full file-by-file guide, see
REPO_GUIDE.md.

Prerequisites
Python 3.10 or a compatible version supported by the pinned
dependencies.
pip.
Git.
A Google Gemini API key.
A Firecrawl API key for website crawling.
Sufficient disk space for datasets, model artifacts, embeddings, and
the local vector index.
Some embedding and machine-learning dependencies may require additional
installation time and disk space.

Installation
1. Clone the repository
git clone https://github.com/GayatriSutar2004/aklm-prototype-.git
cd aklm-prototype-
2. Create a virtual environment
Windows:

python -m venv .venv
.venv\Scripts\Activate.ps1
macOS/Linux:

python3 -m venv .venv
source .venv/bin/activate
3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
For CI-oriented installation, the repository also includes
requirements-ci.txt.

Environment configuration
Create a local .env file from the example:

Windows:

Copy-Item .env.example .env
macOS/Linux:

cp .env.example .env
Update the values:

GEMINI_API_KEY=your_gemini_api_key
FIRECRAWL_API_KEY=your_firecrawl_api_key
SITE_URL=https://your-website.com/
ADCETPORTAL_REPO=/absolute/path/to/your/adcetportal
Optional Qdrant Cloud configuration:

QDRANT_URL=https://your-cluster-url
QDRANT_API_KEY=your_qdrant_api_key
When the Qdrant Cloud variables are not configured, the project
documentation describes local embedded Qdrant storage as the default.

Environment variable descriptions
Variable Required for Purpose

GEMINI_API_KEY Gemini embedding and Authenticates requests
generation operations to Google Gemini.

FIRECRAWL_API_KEY Website crawling Authenticates Firecrawl
extraction requests.

SITE_URL Crawling and ingestion Identifies the website
to process.

ADCETPORTAL_REPO Optional live sync Points to the frontend
workflow repository used by the
sync pipeline.

QDRANT_URL Optional cloud vector Qdrant Cloud endpoint.
storage

QDRANT_API_KEY Optional cloud vector Qdrant Cloud
storage authentication.
Never commit .env or real API keys. Use .env.example only as a
template and provide your own credentials.

Running the pipeline
Run commands from the repository root with the virtual environment
activated.

Build or refresh the index
python build_index.py
The repository documentation describes this command as an idempotent
index build/refresh workflow.

Train the stale-detection and replacement models
python train_aklm_model.py
Train the retrieval-gating model
python train_retrieval_model.py
Apply a selective replacement plan
python apply_replacements.py --website W001 --plan-limit 3
The example applies a limited replacement plan for benchmark website
W001. The exact options and available website identifiers should be
checked with the script's help output and dataset configuration before
running a different experiment.

Inspect the dataset
python inspect_dataset.py
Run the complete pipeline
The repository includes run_pipeline.py for orchestration. Check its
available options before execution:

python run_pipeline.py --help
Some pipeline stages require API credentials and may crawl or update
local generated artifacts.

Running the local API
The repository includes a FastAPI application in api.py.

Start it with Uvicorn:

uvicorn api:app --reload
If the application object or startup configuration differs in your
checkout, inspect api.py and use the module/application target defined
there.

The local research API is separate from the deployed Vercel endpoint
used by the live ADCET website.

Evaluation
Run the retrieval evaluation script:

python evaluate_retrieval.py
The evaluation workflow is intended to measure retrieval behaviour
against the repository's benchmark data. The project documentation
references metrics such as:

Recall: whether relevant expected chunks appear among retrieved
results.
MRR (Mean Reciprocal Rank): how highly the first relevant result
is ranked.
Same-website filtering: whether retrieval respects the intended
source-website boundary.
Lifecycle audit checks: whether dataset and update-plan
integrity checks pass.
The repository README documents a benchmark audit result of 62
successful checks out of 62. Re-run the evaluation in your own
environment to reproduce results rather than treating a previous report
as a guarantee for a new dataset or configuration.

Live ADCET demonstration
The deployed website includes an Ask ADCET AI assistant.

Open https://adcetportal.vercel.app.
Open the Ask ADCET AI widget.
Ask a question about information published on the portal.
Review the answer and, where returned, its source information.
Example question:

How many intake seats are offered for the BBA program?
The live API endpoint is:

POST https://adcetportal.vercel.app/api/ask
API integration
Request
POST /api/ask
Content-Type: application/json
{
  "question": "How many intake seats are offered for the BBA program?"
}
Response shape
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
The response above illustrates the API structure. Actual content and
scores depend on the current deployed knowledge snapshot.

cURL example
curl -X POST "https://adcetportal.vercel.app/api/ask" \
  -H "Content-Type: application/json" \
  -d '{"question":"How many intake seats are offered for the BBA program?"}'
Reproducibility and outputs
The repository is structured to support repeatable experiments through:

Versioned benchmark data.
Page and chunk lifecycle metadata.
Reusable scripts for crawling, chunking, embedding, and indexing.
Saved model artifacts.
Evaluation scripts and documented checkpoints.
The repository documentation reports a local Qdrant index containing
36,044 points in the described baseline: 36,000 benchmark chunks and 44
ADCET production chunks. The exact point count in a newly built index
depends on the data and pipeline state.

Useful documentation files:

PROJECT_SUMMARY.md --- concise project and architecture summary.
REPO_GUIDE.md --- detailed file inventory and workflow
explanation.
CHECKPOINT_finix.md --- documented verified baseline and restore
information.
docs/ --- design and decision material.
Security and responsible use
Keep API credentials in local environment variables or a secure
secrets manager.
Do not commit .env, API keys, or private credentials.
Respect the terms of service and crawling policies of websites you
process.
Do not ingest private or personal information without appropriate
authorization.
Treat generated answers as grounded summaries of retrieved source
material, not as a substitute for official institutional
communication.
Refresh the deployed knowledge snapshot when the source website
changes.
Review model outputs and retrieval sources when evaluating
correctness.
Limitations and scope
The benchmark contains synthetic websites and generated lifecycle
cases; benchmark results may not generalize directly to all live
websites.
Change detection depends on the quality of extracted text, chunking,
metadata, and change signals.
A grounded answer can still be incomplete if the relevant content
was not crawled, indexed, or retrieved.
The live ADCET bot uses a precomputed vector snapshot. It does not
automatically crawl and re-index the website on every visitor
request.
The research Qdrant index and deployed Gemini-based snapshot are
separate representations and should be refreshed through their
intended workflows.
External API availability, quotas, model changes, and network
conditions can affect crawling and answer generation.
Future improvements
Potential areas for further development include:

Automating scheduled website crawling and change checks.
Adding stronger semantic comparison for distinguishing content edits
from layout changes.
Improving chunk lineage and version history.
Expanding benchmark coverage to more real-world website structures.
Adding monitoring for stale or missing source content.
Building a dashboard for lifecycle decisions and index health.
Adding regression tests for answer grounding and source attribution.
Automating safe synchronization between the research pipeline and
deployed vector snapshot.
These are possible extensions, not claims that every item is currently
implemented.

Related repository
The deployed college portal and live AI assistant are maintained
separately:

ADCET Portal --- React/Vite frontend and Vercel
API

The two repositories have complementary responsibilities:

Repository Responsibility

adcetportal College portal frontend, deployed
/api/ask serverless function, and
production vector snapshot.

aklm-prototype- Research pipeline, benchmark
dataset, model training, Qdrant
index, selective replacement, and
evaluation.
Contributing
Contributions, issue reports, and suggestions are welcome.

Fork the repository.
Create a focused feature branch.
Make changes with reproducibility in mind.
Run the relevant pipeline or evaluation scripts.
Document any new environment variables or generated artifacts.
Submit a pull request describing the change and how it was tested.
License
No explicit license is currently documented in this repository. Unless a
license is added, the source code is not automatically granted an
open-source reuse license. Contact the repository owner before
redistributing or reusing the code.
