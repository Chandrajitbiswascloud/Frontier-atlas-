# FrontierAtlas — AI Ecosystem Intelligence Pipeline

> An asynchronous, fault-tolerant data ingestion, LLM enrichment, and entity-resolution pipeline for tracking AI startups, products, research papers, live job postings, and real-time news signals.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![AsyncIO](https://img.shields.io/badge/Concurrency-httpx%20%2B%20asyncio-009688)](https://www.python-httpx.org/)
[![Pydantic](https://img.shields.io/badge/Validation-Pydantic%20v2-E92063?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Architecture Diagram

```mermaid
flowchart LR
  subgraph Sources["Async Scrapers (src/scrapers/)"]
    PAP["papers.py (ArXiv + GitHub API)"]
    ENT["entities.py (Startups + Products)"]
    SIG["signals.py (News + Job Feeds)"]
  end

  subgraph Core["Enrichment & Resolution"]
    HTML["clean_and_chunk_html()"]
    LLM["llm_engine.py (Gemini -> Groq -> DeepSeek)"]
    SCH["schemas.py (Pydantic Validation)"]
    RES["resolver.py (RapidFuzz Matching)"]
  end

  subgraph Out["Outputs"]
    JSON["data/*.json"]
    EXP["src/export_csv.py"]
    CSV["data/csv/*.csv"]
  end

  PAP --> JSON
  ENT & SIG --> HTML --> LLM --> SCH --> RES --> JSON
  JSON --> EXP --> CSV
```

## Architecture Overview

1. **Asynchronous Acquisition (`src/scrapers/`):**
   - `papers.py`: Concurrently queries ArXiv APIs for AI/ML research papers, extracts linked GitHub repositories, and enriches records with live star counts via the GitHub REST API.
   - `entities.py`: Acquires structured startup records and AI product catalogs with non-blocking HTTP concurrency (`httpx.AsyncClient` + `asyncio.Semaphore`).
   - `signals.py`: Monitors 5 AI news feeds and 5 AI job boards concurrently, enforcing strict 24-hour freshness via `dateparser` UTC normalization and SHA-256 URL hash deduplication.
   - `antibot_demo.py`: Demonstrates headless browser rendering with randomized profiles, asset blocking, and optional proxy routing for JS-heavy domains.
2. **Multi-Tier LLM Orchestrator (`src/llm_engine.py`):**
   - Strips boilerplate HTML tags (`<script>`, `<style>`, `<nav>`, `<footer>`) and truncates payloads to prevent `413 Payload Too Large` errors.
   - Routes extraction across a 3-tier fallback chain (**Gemini Flash → Groq Llama → DeepSeek**) with exponential backoff and random jitter to handle `429 Too Many Requests`.
   - Enforces strict Pydantic schema validation (`src/schemas.py`) with explicit `null` handling to eliminate hallucinated fields.
3. **Deterministic Entity Resolution (`src/resolver.py`):**
   - Normalizes corporate suffixes (`Inc.`, `LLC`, `PBC`, `Ltd.`, `Labs`) and applies `rapidfuzz` WRatio matching against a canonical seed registry, logging raw-to-canonical mappings.
4. **CSV Export (`src/export_csv.py`):**
   - Flattens nested JSON outputs (`startups`, `products`, `papers`, `jobs`, `news`, `entity_mapping_log`) into analysis-ready CSV tables under `data/csv/`.

---

## Project Structure

```text
.
├── architecture.pdf          # System architecture diagram & notes
├── requirements.txt          # Pinned Python dependencies
├── src/
│   ├── __init__.py
│   ├── schemas.py            # Strict Pydantic output schemas
│   ├── llm_engine.py         # 3-tier LLM fallback orchestrator
│   ├── resolver.py           # Canonical entity resolution with RapidFuzz
│   ├── export_csv.py         # JSON-to-CSV flattener and exporter
│   ├── antibot_demo.py       # Headless browser rendering demo
│   └── scrapers/
│       ├── papers.py         # ArXiv + GitHub star enrichment scraper
│       ├── entities.py       # Startup & product catalog scraper
│       └── signals.py        # AI news & job board signal monitor
├── LICENSE
└── README.md
```

---

## Setup & Execution

### 1. Clone & Create Virtual Environment

```bash
git clone https://github.com/Chandrajitbiswascloud/Frontier-atlas-.git
cd Frontier-atlas-
python -m venv venv

# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
# Optional, for antibot_demo.py:
pip install playwright
playwright install chromium
```

### 3. Configure Environment Variables

Create a `.env` file in the project root with keys for the LLM providers you use (never commit `.env`):

```env
GEMINI_API_KEY=your_gemini_api_key
GROQ_API_KEY=your_groq_api_key
DEEPSEEK_API_KEY=your_deepseek_api_key
GITHUB_TOKEN=optional_github_token_for_higher_rate_limits
```

### 4. Export Collected Data to CSV

Once JSON artifacts are generated in `data/`, flatten and export them to `data/csv/`:

```bash
python src/export_csv.py
```

---

## Tech Stack

- **Language:** Python 3.10+
- **Async HTTP & Parsing:** `httpx`, `asyncio`, `beautifulsoup4`, `feedparser`, `dateparser`
- **LLM Providers:** Google GenAI (`google-genai`), Groq (`groq`), OpenAI-compatible DeepSeek (`openai`)
- **Validation & Deduplication:** `pydantic`, `RapidFuzz`, `tenacity`
- **Configuration:** `python-dotenv`

---

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
