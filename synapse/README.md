# Synapse — AI agent + web app

Adds an **AI layer** on top of the existing audit scrapers: you ask in one
sentence, an agent runs the audit, computes the exact over/under-billing figures
and writes a recommendation.

The scrapers (`../audit_automation.py`, `../coat_audit.py`, …) are **not
modified** — this wraps them.

## What's here

| File | What it is |
|---|---|
| `app.py` | The website (Streamlit): **🤖 Agent** and **📊 Dashboard** tabs |
| `agent.py` | The agent — Gemini *function calling*: decides to run the audit, then analyze |
| `synapse_core.py` | The brains: anonymize / mask, exact billing math, Gemini calls |
| `vin_batch.py` | Runs `../audit_automation.py` on the first *N* pending dealers |
| `diagnose.py` | AI diagnosis from the command line (no website) |
| `mask_file.py` | Readable masking of real scraped data, for sharing |
| `anonymize_file.py` | Physically strips names/addresses from a data file |
| `trim_columns.py` | Keeps only the columns actually used (55 → 12) |
| `list_models.py` | Lists which Gemini models your API key can use |

## Setup (once)

```powershell
cd synapse
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Get your own Gemini key at <https://aistudio.google.com/app/apikey>, then either
set it as an environment variable or paste it into the app's sidebar field:

```powershell
$env:GEMINI_API_KEY="your_key_here"
```

> **No API key is stored in this repo.** Every teammate uses their own.

## Run it

```powershell
streamlit run app.py     # opens http://localhost:8501
```

### Demo mode (recommended for presenting)
The sidebar has a **Demo mode** toggle (on by default). With it on, the agent
runs on an anonymized copy (`audit_demo.csv`) — **no browser, no login, no live
scraping** — so it answers in seconds and can't fail in front of an audience.
Click **Create / update demo copy** once to generate that copy.

Turn the toggle **off** to run the real thing: a browser opens, you log in to
VinSolutions, and the agent scrapes for real.

### How the agent works
Type something like:

> Run the script on 100 dealers and tell me how many are over-billing, how much
> money it adds up to, and what you recommend.

1. Gemini calls `run_vin_audit(limit=100)` → runs the real scraper via `vin_batch.py`
   (or simulates it over the copy, in demo mode).
2. Gemini calls `analyze_billing()` → **exact** counts and dollar totals,
   computed in Python.
3. Gemini writes the answer and recommendation, and you can download an
   anonymized CSV (Deal ID, Nombre, Precio, Categoria) and a Markdown report.

**The LLM never does the math.** All figures come from pandas; Gemini only
phrases them, so numbers can't be hallucinated.

## Privacy — how customer data is protected

Nothing identifiable ever reaches the AI:

| Data | What happens |
|---|---|
| Dealer name, address, parent name | **Deleted** |
| Account ID (CAID) | **Masked** — `CA11212546` → `CA11212XXX` |
| Product name | **Category code** — *Customer Texting…* → `TXT-042` |
| What is actually sent to Gemini | Only **aggregated totals**, never the rows |

Helper scripts (all non-destructive — they write new files):

```powershell
python mask_file.py         # audit.csv -> audit_masked.csv (+ private legend)
python anonymize_file.py    # audit.csv -> audit_clean.csv  (PII removed on disk)
python trim_columns.py      # audit.csv -> audit_slim.csv   (only used columns)
```

## Command line (no website)

```powershell
python diagnose.py               # AI diagnosis over the current data
python vin_batch.py --limit 5    # scrape just 5 dealers, to test the flow
```

## Troubleshooting

| Error | Fix |
|---|---|
| `404 ... model not available` | Pick another model in the sidebar **Model** dropdown |
| `429 RESOURCE_EXHAUSTED` | Free tier is limited per day **per model** — switch model (e.g. `gemini-2.5-flash-lite`). Resets every 24 h |
| `503 ... high demand` | Transient; the app retries automatically |
| Can't list models | Run `python list_models.py` to see what your key supports |
| `No Gemini API key` | Set `GEMINI_API_KEY` or paste it in the sidebar |

## Next steps
- Add COAT (`coat_audit.py`) as a second agent tool.
- Confirm the "confirmed over-billing" rule with the business (currently: billed
  but the VinSolutions feature is **not** enabled).
- Schedule a daily run and e-mail the report.
