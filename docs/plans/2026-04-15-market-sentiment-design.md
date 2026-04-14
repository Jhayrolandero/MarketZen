# Market Sentiment MVP Design

## Summary

This project is an MVP research tool that helps a user evaluate whether to buy, avoid, or short a stock or crypto asset. The system collects price data, financial news, and public forum discussion for a given asset, converts those signals into a weighted sentiment score, and produces an explainable directional recommendation.

The first version should optimize for clarity and speed rather than full coverage. It should support both stocks and crypto, but only for a small set of sources and assets at first. Recommendations are a product feature, but they must be presented as decision support rather than financial advice.

## Product Goal

Given an asset such as `BTC`, `ETH`, `TSLA`, or `NVDA`, the system should:

1. Pull recent price and volume context.
2. Collect recent news headlines and summaries.
3. Collect recent public forum and community discussion.
4. Score each source for sentiment, recency, and reliability.
5. Produce a recommendation such as `Buy`, `Avoid`, or `Short`.
6. Show the evidence behind the recommendation.

## Recommended Approach

### Option 1: Signal-first screener

Build a single pipeline around one asset lookup flow. The user enters an asset, the system gathers price, news, and forum inputs, then returns a recommendation with confidence and evidence.

Pros:
- Fastest path to a usable MVP.
- Clear README and product story.
- Easier to validate and iterate.

Cons:
- Narrow initial scope.
- Recommendation quality depends heavily on source selection and weighting.

### Option 2: Research workspace

Build a source aggregation and analysis tool first, but stop short of explicit recommendations.

Pros:
- Safer product framing.
- Easier to justify analytically.

Cons:
- Does not match the chosen product direction.
- Lower perceived value for a first demo.

### Option 3: Autonomous trading assistant

Expand the system into continuous monitoring, alerts, and portfolio-oriented outputs from the start.

Pros:
- Ambitious product narrative.
- Stronger long-term positioning.

Cons:
- High complexity for an MVP.
- Easy to overpromise relative to what can be built quickly.

Recommendation: use Option 1. It fits the desired MVP, keeps the system measurable, and makes the product easier to document and implement.

## System Design

### Inputs

- Asset identifier such as ticker or symbol.
- Optional asset class hint such as `stock` or `crypto`.
- Optional time window such as `24h`, `7d`, or `30d`.

### Data Sources

- Price feeds for market data.
- News sources for headlines and article summaries.
- Forums and community platforms for public sentiment.

The MVP should begin with a small, explicit source list. Each source should be tagged with a reliability weight so that noisy public discussion cannot dominate the output.

### Processing Flow

1. Normalize the asset input.
2. Fetch recent price and volume data.
3. Fetch recent news and forum posts.
4. Clean and deduplicate records.
5. Run sentiment analysis on each item.
6. Weight sentiment by source quality, recency, and relevance.
7. Aggregate the weighted signals into a final score.
8. Map the final score to `Buy`, `Avoid`, or `Short`.
9. Return the recommendation with confidence and supporting evidence.

## Core Components

### Scrapers and connectors

Responsible for fetching raw market, news, and forum data from configured providers.

### Normalization layer

Responsible for converting raw source data into a shared internal schema.

### Sentiment engine

Responsible for scoring text inputs and assigning positive, negative, or neutral sentiment.

### Signal engine

Responsible for combining price trend context, source reliability, and sentiment into a final directional recommendation.

### API or report layer

Responsible for exposing the result to a user through a CLI, web app, or API response.

## Output Contract

For every asset request, the system should return:

- Recommendation: `Buy`, `Avoid`, or `Short`
- Confidence score
- Summary rationale
- Top bullish signals
- Top bearish signals
- Source snapshots or citations
- Timestamp of analysis
- Disclaimer that the output is not financial advice

## Guardrails

- Never rely on a single source category.
- News and price context should carry more weight than anonymous forum chatter.
- Recommendations must be explainable.
- Confidence should drop when data is sparse or conflicting.
- The system should make it easy to inspect why a recommendation was produced.

## Risks

- Forum data is noisy and vulnerable to spam or manipulation.
- Asset symbols can be ambiguous across markets.
- Recommendation outputs create product and compliance risk if they sound too certain.
- Freshness matters; stale news can distort the signal.

## Testing Strategy

- Unit tests for normalization and scoring logic.
- Integration tests for source ingestion.
- Fixture-based tests for known bullish, bearish, and mixed scenarios.
- Regression tests for recommendation mapping logic.
- Manual evaluation on a small basket of stock and crypto assets.

## Initial Roadmap

### Phase 1

- Support a small asset universe.
- Integrate a minimal set of price, news, and forum sources.
- Produce a single-asset recommendation report.

### Phase 2

- Add more sources and source-level weighting.
- Improve entity resolution and ticker disambiguation.
- Add historical tracking and signal comparison.

### Phase 3

- Add alerts, watchlists, and backtesting.
- Add richer analytics and portfolio-level views.
