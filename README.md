# PDF Embedding Cost Calculator

A Jupyter notebook that reads a PDF, sends its text to an embedding model, and reports the exact token usage and cost — before and after the API call.

## Features

- **PDF text extraction** — reads all pages via `pypdf`
- **Token-aware chunking** — splits text into overlapping chunks using `tiktoken`, respecting each model's context window
- **Dry-run mode** — estimates token count and cost locally without sending a single API request
- **Live API call** — embeds all chunks in batches and captures the exact usage reported by the API
- **Cost breakdown** — compares estimated vs. actual spend per run

## Supported Models

| Model                    | Provider  | Cost / 1M tokens |
| ------------------------ | --------- | ---------------- |
| `text-embedding-3-small` | OpenAI    | $0.020           |
| `text-embedding-3-large` | OpenAI    | $0.130           |
| `text-embedding-ada-002` | OpenAI    | $0.100           |
| `voyage-3`               | Voyage AI | $0.060           |
| `voyage-3-lite`          | Voyage AI | $0.020           |

## Requirements

- Python 3.10+
- An [OpenAI API key](https://platform.openai.com/api-keys)

## Setup

```bash
# 1. Clone the repo
git clone https://github.com/your-username/calc-cost-embedding.git
cd calc-cost-embedding

# 2. Install dependencies
pip install pypdf tiktoken openai jupyter

# 3. Set your API key
export OPENAI_API_KEY="sk-..."

# 4. Launch the notebook
jupyter notebook embedding_cost_calculator.ipynb
```

## Usage

Open the **Konfiguration** cell and adjust the four variables at the top:

```python
PDF_PATH        = "dokument.pdf"           # path to your PDF
EMBEDDING_MODEL = "text-embedding-3-small" # model to use
CHUNK_SIZE      = 512                      # tokens per chunk
DRY_RUN         = True                     # False to actually call the API
```

Then run all cells top to bottom.

### Dry-run (default)

`DRY_RUN = True` counts tokens locally with `tiktoken` and prints an estimated cost — no API call, no charges.

```
===========================================
  Modell:            text-embedding-3-small
  Token (geschätzt): 14,302
  Kosten/1M Token:   $0.020
  Geschätzte Kosten: $0.000286
  DRY_RUN=True → kein API-Aufruf
===========================================
```

### Live run

Set `DRY_RUN = False` to send the chunks to the API and get the exact usage from the response:

```
===========================================
  ERGEBNIS (nach API-Aufruf)
===========================================
  Modell (API):      text-embedding-3-small
  Token verbraucht:  14,318
  Tatsächl. Kosten:  $0.000286
  Embeddings:        28 Vektoren
  Vektordimension:   1536
===========================================
```

## Project Structure

```
calc-cost-embedding/
├── embedding_cost_calculator.ipynb   # main notebook
└── README.md
```
