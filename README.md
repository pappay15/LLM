# Grounded AI Troubleshooting & Telemetry Platform

A modular Python & FastAPI engineering system combining **hybrid RAG technical troubleshooting**, **predictive telemetry anomaly detection**, and a **bounded finite-state tool-calling controller**. Designed around deterministic validation, strict schema contracts, and verifiable evidence grounding rather than prompt-only guesswork.

## System Architecture

```text
                        ┌───────────────────────────────────────┐
                        │   Bounded Tool-Calling State Machine  │
                        │ (Budget, Schema Validation, Dedupe)   │
                        └───────────┬───────────────┬───────────┘
                                    │               │
                 ┌──────────────────▼──┐         ┌──▼──────────────────┐
                 │  RAG Troubleshooting │         │ Telemetry Anomaly   │
                 │  & Retrieval Engine │         │ Detection Pipeline  │
                 └──────────┬──────────┘         └──┬──────────────────┘
                            │                       │
      ┌─────────────────────▼──────┐         ┌──────▼─────────────────────┐
      │ Pre-Chunking Quarantine +  │         │ FastAPI Ingestion + Pandas │
      │ Regex Code Filter + Hybrid │         │ Features + Scikit-Learn    │
      │ Search + Abstention Gate   │         │ + PostgreSQL & React UI    │
      └────────────────────────────┘         └────────────────────────────┘

├── app/
│   ├── agent/
│   │   ├── state_machine.py      # Finite-state loop, budget caps & doom-loop dedupe guard
│   │   ├── registry.py           # Tool whitelist & Pydantic argument validator
│   │   └── retry.py              # Exponential backoff, jitter & transient/semantic routing
│   ├── rag/
│   │   ├── ingestion.py          # Document loader, metadata schema checks & quarantine logger
│   │   ├── retrieval.py          # Regex code extractor, metadata pre-filter & hybrid search
│   │   └── abstention.py         # Rerank score threshold & citation verification gate
│   ├── telemetry/
│   │   ├── pipeline.py           # Pandas rolling features & Scikit-Learn anomaly scoring
│   │   └── models.py             # PostgreSQL models & query helpers
│   └── api.py                    # Unified FastAPI routes & Pydantic request/response schemas
├── frontend/                     # React telemetry & troubleshooting dashboard
├── data/
│   ├── sample_manuals/           # Sample technical manuals & malformed ingestion fixtures
│   └── sample_telemetry.csv      # Synthetic normal and fault-injected telemetry dataset
├── tests/
│   ├── test_ingestion.py         # Validates quarantine diagnostics on malformed documents
│   ├── test_retrieval.py         # Validates exact-code filtering & abstention on missing evidence
│   ├── test_state_machine.py     # Validates doom-loop exit, schema rejection & retry logic
│   └── test_telemetry.py         # Validates telemetry payload contracts & anomaly scoring
├── .env.example
└── requirements.txt

# 1. Clone the repository and create a virtual environment
git clone [https://github.com/](https://github.com/)<your-username>/<repo-name>.git
cd <repo-name>
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. Configure environment variables
cp .env.example .env

# 3. Ingest sample technical manuals and run telemetry anomaly batch
python -m app.rag.ingestion --input data/sample_manuals
python -m app.telemetry.pipeline --input data/sample_telemetry.csv

# 4. Start the FastAPI server
uvicorn app.api:app --reload

# 5. Run the full verification & edge-case test suite
pytest -v
