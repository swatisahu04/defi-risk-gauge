# CLAUDE.md — DeFi Risk Gauge

## Overview

A Streamlit-based DeFi risk assessment tool that bridges Traditional Finance (TradFi) risk metrics with DeFi transparency data. Single-file Python application (`app.py`, ~1,400 lines) that fetches live data from DeFiLlama and CoinGecko APIs, computes a composite risk score, and renders interactive visualizations.

## Quick Start

```bash
pip install -r requirements.txt
streamlit run app.py
# Open http://localhost:8501
```

## Tech Stack

- **Python** — all application logic
- **Streamlit** (>=1.28.0) — web UI framework
- **Plotly** (>=5.17.0) — interactive charts (gauge, bar, line)
- **Pandas** (>=2.0.0) — data manipulation
- **NumPy** (>=1.24.0) — numerical computations
- **Requests** (>=2.31.0) — HTTP client for external APIs

## Project Structure

```
defi-risk-gauge/
├── app.py                    # Entire application (single file)
├── requirements.txt          # Python dependencies (5 packages)
├── .streamlit/config.toml    # Streamlit theme & server config
├── README.md                 # Quick start guide
├── APP_DESCRIPTION.md        # Feature description
├── DEPLOYMENT_GUIDE.md       # Deployment instructions
├── LOGGING_GUIDE.md          # Logging documentation
├── LEARNING_SUMMARY.md       # AI development insights
├── PLATFORM_SELECTION_RATIONALE.md
├── PROJECT_DELIVERABLES.md
├── PROMPT_RECORD_APPENDIX.md
└── DEPLOY_GIT.md
```

## Architecture (app.py layout)

The file follows a linear top-to-bottom structure:

| Section | Lines (approx) | Purpose |
|---------|----------------|---------|
| Logging setup | 22–54 | File + console logging with daily rotation |
| Streamlit config | 63–90 | Page config, custom CSS |
| Protocol registry | 95–144 | `PROTOCOLS` dict — DeFiLlama slugs, CoinGecko IDs, audit scores |
| Sidebar controls | 146–176 | Protocol selector, comparison toggle, auto-refresh |
| Data fetching | 183–521 | `fetch_tvl()`, `fetch_tvl_history()`, `fetch_volatility()` |
| Risk engine | 556–601 | `compute_risk_score()` — weighted multi-factor model |
| Visualization | 623–800+ | Gauge chart, risk breakdown, TVL history |
| Scenario analysis | 1021–1205 | Volatility shock simulations |
| Protocol comparison | 1209–1365 | Multi-protocol side-by-side analysis |
| Educational content | 1370–1425 | Methodology explanation |

## Key Conventions

### Code Style
- **PEP 8** naming: `snake_case` functions/variables, `UPPER_SNAKE_CASE` constants
- Comprehensive docstrings on all functions (Args/Returns)
- No linter configured — follow existing patterns
- 4-space indentation

### API Call Pattern
All external API calls follow this pattern:
```python
@st.cache_data(ttl=3600, show_spinner=False, max_entries=50)
def fetch_something(param):
    """Docstring with Args/Returns."""
    logger.info(f"Fetching {param}")
    for attempt in range(max_retries):
        try:
            response = requests.get(url, timeout=30)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.Timeout:
            logger.warning(f"Timeout attempt {attempt}")
        except Exception as e:
            logger.exception(f"Error: {e}")
            return fallback_value
```

Key aspects:
- **Caching**: `@st.cache_data(ttl=3600)` — 1-hour TTL
- **Retries**: 3 attempts with exponential backoff
- **Timeouts**: 30-second request timeout
- **Rate limiting**: Progressive delays (`2.5s + index * 0.5s`) in comparison mode
- **Graceful degradation**: Return fallback values on failure, never crash

### Logging
```python
logger = setup_logging()
logger.info("User-facing action")
logger.debug("Diagnostic detail")
logger.warning("Recoverable issue")
logger.error("Failure with context")
logger.exception("Exception with traceback")
```
- Log file: `logs/defi_risk_gauge_YYYYMMDD.log`
- Format: `TIMESTAMP - LOGGER - LEVEL - FUNCTION:LINE - MESSAGE`
- Logs are git-ignored

### Risk Model
Weighted composite score (0–100):
- **Market Risk** (40%) — price volatility (24h + 7d)
- **Liquidity Risk** (30%) — TVL-based tiers
- **Protocol Risk** (30%) — audit score from registry

### Adding a New Protocol
Add an entry to the `PROTOCOLS` dict:
```python
PROTOCOLS = {
    "New Protocol": {
        "slug": "defillama-slug",
        "coingecko_id": "coingecko-id",
        "audit_score": 8,  # 1-10
        "description": "Brief description"
    },
    ...
}
```

## External APIs (No Auth Required)

| API | Base URL | Purpose |
|-----|----------|---------|
| DeFiLlama | `https://api.llama.fi` | TVL data, protocol metrics |
| CoinGecko | `https://api.coingecko.com/api/v3` | Price, volatility, market cap |

Both are free public APIs — no keys needed. Rate limits apply (CoinGecko is stricter).

## Configuration

### .streamlit/config.toml
- Theme: blue primary (`#1f77b4`), white background
- Server: headless mode, port 8501, XSRF protection enabled, CORS disabled

## Deployment

Push to GitHub → Streamlit Cloud auto-deploys from main branch. No Docker or build step required. See `DEPLOYMENT_GUIDE.md` for details.

## Common Tasks

| Task | Command |
|------|---------|
| Run locally | `streamlit run app.py` |
| Install deps | `pip install -r requirements.txt` |
| Check logs | `cat logs/defi_risk_gauge_*.log` |

## Important Notes

- **Single-file architecture**: All code lives in `app.py`. No module imports from local packages.
- **No automated tests**: Test manually by running the app and interacting with each feature.
- **No build step**: Streamlit runs Python source directly.
- **Streamlit reactive model**: The entire script re-executes on every user interaction. Use `@st.cache_data` for expensive operations.
- **Session state**: Not currently used — app is stateless between reruns (caching handles data persistence).
