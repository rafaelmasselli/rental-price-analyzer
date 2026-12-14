# Rental Price Analyzer

LangGraph pipelines that search OLX listings, clean them up with an LLM and tell you which
ones are good deals: second-hand products (checked against Mercado Livre prices) and rentals
(checked against the neighbourhood's price per m²). Every run lands in SQLite with embeddings,
so you can query and chat with your price history later.

Runs on **Gemini (Vertex AI)** or fully local on **Ollama**.

## How it works

Each pipeline is a LangGraph `StateGraph` of small agents; each agent depends only on ports
(`src/core/ports`), and the concrete scrapers, LLMs and stores live in `src/infra`.

**Products** (`npm run dev`)

```
expand ─► search ─► sanitize ─► rate ─► history ─► analyze
```

| Step       | What it does                                                                        |
| ---------- | ----------------------------------------------------------------------------------- |
| `expand`   | LLM writes search variations of your query                                          |
| `search`   | Scrapes OLX listings for every variation (Playwright, with delays between requests) |
| `sanitize` | Drops excluded categories, prices below the minimum and outliers                    |
| `rate`     | LLM extracts the components of each ad; prices are checked against Mercado Livre    |
| `history`  | Stores listings + embeddings in SQLite, computes price deltas, finds similar ads    |
| `analyze`  | LLM ranks the top 5 deals and summarizes min / average / max prices                 |

**Rentals** (`npm run rent`)

```
expand ─► search ─► sanitize ─► normalize ─► refine ─► benchmark ─► history ─► analyze
```

| Step        | What it does                                                                                              |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| `sanitize`  | Drops short-term stays, sales, parking spots and totals outside the configured range                      |
| `normalize` | LLM extracts structured fields: type, area, bedrooms, suites, bathrooms, parking, neighbourhood, furnished |
| `refine`    | Removes republished ads of the same unit and drops R$/m² outliers against the local median                |
| `benchmark` | Compares each ad with comparables from the same neighbourhood (last 45 days); far below market is flagged as suspicious, not as a deal |

## Setup

Requirements: Node.js 20+, and either a GCP service account with Vertex AI or a local
[Ollama](https://ollama.com).

```sh
npm install
npx playwright install chromium
cp ia-credentials.example.json ia-credentials.json
```

Edit `ia-credentials.json`:

- **Vertex AI (default):** paste your service account JSON fields; the model defaults to
  `gemini-2.0-flash-001`.
- **Ollama:** set `"llmBackend": "ollama"` and `"embeddingBackend": "ollama"`; the service
  account fields are then ignored. Defaults: `qwen2.5:14b` and `bge-m3`
  (`ollama pull qwen2.5:14b && ollama pull bge-m3`).

The same file holds the tuning knobs: OLX region, max listings, scraper delays, outlier
multipliers, rental price range and benchmark window. `ia-credentials.json` and `data/` are
git-ignored.

## Usage

```sh
npm run dev -- "iphone 13"                        # product investigation
npm run dev -- "kit am5 | ryzen 7600 b650"        # your own variations, no LLM expansion
npm run rent -- "apartamento 2 quartos" --region estado-sp

npm run query -- --rating good_deal --days 7      # filter the stored history
npm run query -- --similar "placa mãe am5 ddr5"   # semantic search over past listings
npm run analyze -- --days 30                      # LLM analysis of the history
npm run chat                                      # chat with your history (tool calling)
npm run models                                    # which LLM / embedding backend is active
```

The chat assistant answers from the SQLite history with three tools: `search_history`
(structured filters), `semantic_search` (embeddings) and `get_listing_details`.
CLI output is in Portuguese.

## Project layout

```
src/
  index.ts, rentals.ts   composition roots of the two pipelines
  config/                ia-credentials.json loading and validation
  core/
    ports/               interfaces: LLM, embeddings, listing sources, stores, price lookups
    agents/              product pipeline agents (prompt + zod schema per agent)
    rental/              rental pipeline agents and graph
    pipeline/            product LangGraph
    services/            history analysis and chat (LangChain tools)
    models/              per-model profiles: prompt style, batch size, context window
  infra/                 Gemini/Ollama providers, OLX and Mercado Livre scrapers, SQLite stores
  presentation/          terminal report renderers
  scripts/               query, analyze, chat, models
```

## Notes

Scraping is meant for personal research: keep the request delays and respect the sites' terms
of use.

## License

[MIT](LICENSE)
