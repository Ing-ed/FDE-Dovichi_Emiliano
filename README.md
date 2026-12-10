# Expense Receipt Extractor & Validation (LLM + Pydantic)

Multimodal receipt and expense extraction pipeline built with **Python**, **OpenAI vision models**, and **Pydantic** schema validation, featuring a human-in-the-loop confirmation step before persisting data.

## Overview

Processes receipt images or manual text entries to extract and normalize structured expense data (merchant, total amount, currency, category, and confidence score), presenting a clear summary for user confirmation or correction prior to storage.

## Current Capabilities

- **Structured extraction:** Parses receipt/expense inputs into validated schemas using Pydantic.
- **Human-in-the-loop:** Prompts the user to confirm or adjust extracted fields before saving.
- **Multimodal LLM support:** Designed around vision-capable models (e.g., `gpt-4o-mini` / `gpt-4o`) and text fallbacks.

## Roadmap / In Progress

- PDF invoice support alongside image inputs.
- Expense & per-diem policy validation using RAG against company rules.

## Tech Stack

- **Language:** Python 3.10+
- **Validation:** Pydantic
- **LLM:** OpenAI multimodal models (configured via environment variables)

## Setup

```bash
git clone <YOUR_REPO_URL>
cd <REPO_NAME>
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
