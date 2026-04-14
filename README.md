# Market Sentiment

Market Sentiment is a signal-first research tool for stocks and crypto. It scrapes price action, financial news, and public forum discussion for a given asset, then turns those signals into an explainable recommendation such as `Buy`, `Avoid`, or `Short`.

The goal is not to automate trading. The goal is to help a person make a more informed market decision by combining structured market data with unstructured public sentiment in one place.

## Problem

Investors and traders often have to piece together market context from disconnected sources:

- Price charts show movement but not narrative.
- News explains events but not crowd reaction.
- Forums reveal sentiment but are noisy and unreliable on their own.

This project combines those inputs into a single decision-support workflow.

## MVP Goal

The first version focuses on a single job:

1. Accept an asset such as `BTC`, `ETH`, `TSLA`, or `NVDA`.
2. Collect recent price data, news, and forum chatter.
3. Score each source for sentiment, recency, and reliability.
4. Produce a directional output: `Buy`, `Avoid`, or `Short`.
5. Show the evidence behind the recommendation.

## How It Works

The planned pipeline is straightforward:

1. Normalize the asset identifier.
2. Fetch recent market data.
3. Scrape or ingest recent news and forum posts.
4. Clean and deduplicate the collected content.
5. Run sentiment analysis on each item.
6. Weight the signals by source quality and freshness.
7. Aggregate the result into a final recommendation and confidence score.

## Planned Features

- Price scraper for stocks and crypto assets
- News scraper for recent market-moving headlines
- Forum and community scraper for public sentiment
- Sentiment scoring and signal aggregation
- Explainable recommendation engine
- API or report output for a single asset query
- Historical storage for future backtesting and trend comparison

## Example Output

An analysis result should eventually look something like this:

```json
{
  "asset": "TSLA",
  "recommendation": "Avoid",
  "confidence": 0.71,
  "bullish_signals": [
    "Positive delivery-related news coverage",
    "Improving short-term price momentum"
  ],
  "bearish_signals": [
    "Negative forum sentiment accelerated over the last 24h",
    "High headline volatility around regulatory risk"
  ],
  "summary": "Mixed market context with stronger negative sentiment than positive conviction.",
  "generated_at": "2026-04-15T00:00:00Z"
}
```

## Architecture

The project is expected to grow around these components:

- `app/`
  Application code for ingestion, scoring, APIs, and reporting.
- `scripts/`
  Helper scripts for scraping, backfills, or local jobs.
- `nginx/`
  Reverse proxy or deployment-facing web server configuration.
- `terraform/`
  Infrastructure provisioning for deployment and data services.
- `.github/`
  CI/CD workflows and automation.

## Recommendation Logic

The MVP recommendation engine should combine:

- Price direction and volatility context
- News sentiment and headline frequency
- Forum sentiment and discussion velocity
- Source reliability weighting
- Recency weighting

The output should always be explainable. A recommendation without supporting evidence is not useful.

## Guardrails

- Forum sentiment should never be treated as trustworthy on its own.
- Recommendations should become less confident when sources conflict.
- The system should prefer transparent scoring over opaque hype.
- Every output should include a clear disclaimer that it is not financial advice.

## Roadmap

### Phase 1

- Single-asset lookup flow
- Minimal set of price, news, and forum sources
- Simple recommendation report with confidence and rationale

### Phase 2

- Better source weighting and ticker disambiguation
- Historical analysis and storage
- Watchlists and repeated scans

### Phase 3

- Alerts and automation
- Backtesting against historical outcomes
- Portfolio and multi-asset views

## Status

This repository is currently in bootstrap stage. The README defines the product direction and the initial MVP scope.

## Disclaimer

This project is for research and decision support only. It should not be treated as financial advice, investment advice, or an automated trading guarantee.
