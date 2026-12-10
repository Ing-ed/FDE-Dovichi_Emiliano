# Expense Receipt Extractor & Policy Validator

Python pipeline for structured expense extraction from receipt images and PDFs using **Pydantic**, **OpenAI structured outputs**, and **ChromaDB** retrieval against company expense policies.

## Architecture

1. **Input & Preprocessing (`src/contrato.py`, `src/motor.py`):** Validates file metadata and extension (`Entrada`), extracts text from PDFs (`PyPDF2`) or preprocesses images (`OpenCV`), and parses structured fields (`Salida`) via OpenAI structured outputs.
2. **Policy Retrieval (`src/rag.py`, `docs/Politica_de_gastos.md`):** Chunks markdown expense policies with metadata (`categoria`, `rol`) and queries a persistent `ChromaDB` collection using OpenAI embeddings (`text-embedding-3-small`).
3. **Rule Evaluation (`src/validacion.py`):** Combines extracted expense data with retrieved policy sections to return a structured decision (`APROBADO`, `RECHAZADO`, or `EN_REVISION`) and rationale (`Validator`).

## Tech Stack

- **Language:** Python 3.10+
- **Schema & Validation:** Pydantic
- **LLM & Embeddings:** OpenAI API (`gpt-4o` / `gpt-4o-mini`, `text-embedding-3-small`)
- **Vector Store & Document Processing:** ChromaDB, OpenCV, PyPDF2, python-dotenv

## Project Structure

```text
├── docs/
│   └── Politica_de_gastos.md   # Company expense & per-diem policy rules
├── src/
│   ├── contrato.py             # Input, extracted receipt, and validation schemas
│   ├── motor.py                # Image/PDF preprocessing and structured extraction
│   ├── rag.py                  # Policy ingestion and ChromaDB retrieval
│   └── validacion.py           # Policy evaluation against retrieved rules
├── test_data/                  # Sample receipts and edge-case test inputs
├── pruebas.py                  # Batch evaluation script (latency, tokens, cost, validation)
├── .env.example                # Environment variable template
└── requirements.txt
```
## Setup
1. **Clone the repo in your PC**
```bash
git clone <YOUR_REPO_URL>
cd <REPO_NAME>
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

2. **Configure environment variables:**
Create a `.env` file in the project root (see `.env.example`):
```env
OPENAI_API_KEY=your_openai_api_key_here
```
3. **Ingest policy rules (if rebuilding the local vector store) and run evaluation cases:**
```bash
python -m src.rag
python pruebas.py
```
